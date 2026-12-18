---
title: Overview
description: Payload formats supported by the External Integration Module - CSV, Excel, XML, JSON, PDF via AI, and standard DMF entities, with read and write examples for each.
---

# File formats

A connector delivers **bytes**; the processing class decides how to read them. The format is therefore independent from both the [message type](../message-types/index.md) and the [connector](../connectors/index.md) — the same CSV parser works whether the file arrived over [SFTP](../connectors/sftp.md), from an [Azure File Share](../connectors/azure-file-share.md) or [Blob Storage](../connectors/azure-blob-storage.md) container, or was [uploaded by hand](../connectors/manual.md) during testing.

| Format | Read with | Write with | Page |
|---|---|---|---|
| CSV | `DEVFileReaderCSV` | Bulk-export stream helpers, `DEVFileWriterExcel::getCSVStream` | [CSV](./csv.md) |
| Excel | `DEVFileReaderExcel` | `DEVFileWriterExcel` | [Excel](./excel.md) |
| XML | `DEVIntegXMLReadHelper` + `System.Xml` | `System.Xml.XmlDocument` | [XML](./xml.md) |
| JSON | `DEVIntegJObject`, `FormJsonSerializer` | `DEVIntegJsonWriter`, `FormJsonSerializer` | [JSON](./json.md) |
| PDF | AI recognition, returns JSON | not supported — read only | [PDF (AI)](./pdf-ai.md) |
| Standard entity files | DMF engine via `DEVIntegProcessDMF` | not wrapped — see the page | [DMF](./dmf.md) |

`DEVFileReaderCSV`, `DEVFileReaderExcel` and `DEVFileWriterExcel` live in the **DEVCommon** model and have no dependency on the integration framework — you can use them in any RunBase dialog. The JSON and XML helpers live in **DEVExternalIntegration**.

## Getting the payload in

An inbound message stores its payload once, and exposes it two ways:

```xpp
// binary payload — files from SFTP, Azure File Share, Azure Blob Storage, manual upload
System.IO.MemoryStream fileStream = messageTable.getFileStream();

// text payload — Service Bus messages, REST responses
str payload = messageTable.getDataString();
```

A class that must work over both file and non-file connectors asks the message type which one it is:

```xpp
str payload;

if (messageTable.messageTypeTable().isFileBasedConnection())
{
    System.IO.MemoryStream fileStream = messageTable.getFileStream();
    if (! fileStream)
    {
        throw error(strFmt("File %1 is empty", messageTable.Name));
    }
    payload = new System.IO.StreamReader(fileStream).ReadToEnd();
}
else
{
    payload = messageTable.getDataString();
}
```

Whatever the format, the parsed values go into **staging tables** first, and the D365FO document is built from staging in a second step. See [Inbound](../message-types/inbound.md) for why this two-step shape matters.

## Getting the payload out

Outbound code builds the payload, then hands it to a base-class method that knows the transport:

| Export style | Build | Send |
|---|---|---|
| [Periodic](../message-types/outbound-periodic.md) file | `initCSVStream()`, `writeHeaderLine()`, `writeDataLine()` | `sendFileToStorage()` |
| [Periodic](../message-types/outbound-periodic.md) queue message | any string, usually `DEVIntegJsonWriter` | `sendMessageToServiceBus()` |
| [Event-based](../message-types/outbound-event-based.md) file | a `System.IO.MemoryStream` you produce | `sendMessageFileStorageCache()` |
| [Event-based](../message-types/outbound-event-based.md) queue message | a string | `sendMessageServiceBusCache()` |
| [Event-based](../message-types/outbound-event-based.md) web call | a string | `sendWebMessage()` |

## Choosing a format

- **CSV** — the default for bulk file exchange and legacy/EDI partners. Fastest to read, smallest files, but no types and no nesting.
- **Excel** — when a *person* prepares or reviews the file. Real cell types and formatting, at roughly three times the parsing cost of CSV.
- **JSON** — the default for queues and web APIs, and the only comfortable choice for header/lines documents.
- **XML** — B2B document standards (OAGIS, EDIFACT-over-XML, carrier manifests) where the schema is dictated to you.
- **PDF** — only when the source genuinely has no structured feed; recognition results always need validating.
- **DMF** — standard entities with no custom logic; best for prototyping an interface before writing the real import.
