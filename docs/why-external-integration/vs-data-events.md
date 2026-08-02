---
sidebar_position: 3
title: vs Data Events
description: The performance cost of D365FO Data Events, why they cannot be filtered, and how the External Integration Module exports the same changes without slowing down the source transaction.
---

# vs Data Events

[Data events](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/data-events) are a new standard D365FO feature that lets you subscribe to table changes behind a data entity. You activate an entity in the **Data event catalogue**, and every create, update, or delete raises an event with the entity's fields:

![Data event catalogue - activating an entity](./img/data-event-catalogue.png)

## Measuring the performance impact of data events

Test scenario: update 100 records of `InventTableModule` — a table behind the **ProductV3** entity — with the data event for that entity active, traced with Trace Parser.

```xpp
ttsbegin;
while select forupdate inventTableModule
    order by inventTableModule.ItemId
{
    inventTableModule.Price += 1;
    inventTableModule.update();
}
ttscommit;
```

### Inside the update

One row update in the call tree:

![Trace Parser call tree of a single update with data events enabled](./img/data-event-trace-update.png)

| Step | Time |
|---|---|
| The actual `UPDATE` statement | ~1 ms |
| `BusinessEventsEntityChangeHandler::handleUpdating` (pre-write) | ~6 ms |
| `BusinessEventsEntityChangeHandler::handleUpdate` (post-write) | ~35 ms |

A 1 ms update becomes a ~43 ms update — **around 40 times slower**, before anything has been sent anywhere.

### At commit time

The rest of the work is deferred to the pre-commit stage, and for those 100 records it costs another **17.5 seconds**:

![Trace Parser call tree of ttsNotifyPreCommit](./img/data-event-trace-commit.png)

`BusinessEventsDataEventChangeProcessorBase::processTransactionPrecommit` takes 17.5 s of the 19.6 s spent in `ttsNotifyPreCommit`.

This delay is worse than it looks, because `ttsNotifyPreCommit` runs **after** the post-transaction work — including the `InventSum` update. `InventSum` is designed on the assumption that it is updated as one of the last steps of a transaction, so its locks are held briefly. Adding seconds after that point keeps those locks open and blocks every other session competing for the same items.

### And you cannot narrow it down

Once a data event is active, the cost applies to **every** update of **every** table behind that entity. There is no horizontal filtering (react only to the fields you care about) and no vertical filtering (react only to the records you care about) — so a subscription needed for a handful of items is paid for by all of them.

## How External Integration solves it

The [Outbound Event-based](../message-types/outbound-event-based.md) message type covers the same "publish a change" requirement with the filtering and visibility that data events lack:

- **You write the condition.** A `DataEventHandler` — or any other insert point — decides what qualifies. Comparing against `orig()` gives field-level filtering; any other check on the record gives record-level filtering:

  ```xpp
  [DataEventHandler(tableStr(PurchTable), DataEventType::Updated)]
  public static void PurchTable_onUpdated(Common sender, DataEventArgs e)
  {
      PurchTable purchTable = sender as PurchTable;
      if (purchTable.DocumentState == VersioningDocumentState::Confirmed &&
          purchTable.orig().DocumentState != purchTable.DocumentState)   // only this change, only these records
      {
          DEVIntegTutorialExportPurchOrder::construct().insertFromPurchTable(purchTable);
      }
  }
  ```

- **The transaction stays fast.** All that happens inside it is one row inserted into the [Export document log](../forms/logs.md#export-document-log) with status *To send*. Building the payload, calling the service, and processing the response all happen **after** the transaction — in the user session or in a batch job.
- **Every record has a status.** One log row per document shows whether it was sent, when, how many attempts it took, and the message body itself when full logging is on. A data event gives you no equivalent view.
- **Any target and any format.** Azure Service Bus, a REST/SOAP service, or a file — with the payload you build, not the entity schema.

| Capability | Data Events | External Integration |
|---|---|---|
| Field-level (horizontal) filtering | Not available — any field change raises the event | ✅ Your X++ condition decides which field changes matter |
| Record-level (vertical) filtering | Not available — every record of the table | ✅ Any condition on the record, including company and status |
| Impact on the source transaction | Event work runs inside the update **and** in the pre-commit stage | ✅ One insert into a log table; the payload is built and sent after the transaction |
| Per-record visibility | No status per record | ✅ One [Export document log](../forms/logs.md#export-document-log) row per document — status, history, retries |
| Payload | Fixed entity schema | ✅ Any format you build in X++ |
