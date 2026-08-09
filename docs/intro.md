---
sidebar_position: 1
title: Introduction
description: What the External Integration Module for Dynamics 365 Finance and Operations is, and when to use it.
---

# Introduction

**External Integration** is a free, open-source X++ framework for building reliable and easy to support integrations in Microsoft Dynamics 365 Finance and Operations (D365FO). It gives you one repeatable model for designing, processing, testing, and operating every interface — inbound and outbound.

## The idea behind the framework

The framework is inspired by the standard **RunBaseBatch** framework. RunBaseBatch does not tell you what your job should do — it gives you a dialog, batch execution, and parameter packing, and you write only the logic of the task in a few predefined methods.

**External Integration** works the same way for integrations. It applies no restrictions on what an interface does. It supplies the parts every integration needs — the connection, the message log, staging, statuses, error handling, and monitoring — so you can focus on the task itself instead of implementing the same service functions again for each new interface.

Everything runs inside D365FO: no external components, services, or middleware to install or operate.

## Configuration philosophy

Some frameworks let you configure messages in the UI — Electronic Reporting is the most extreme example, where everything is configurable. That looks great at first, until you have to manage those configurations: match them with the existing code base, move them between environments, and troubleshoot message processing through them.

**External Integration** takes a different view: **the best configuration is the actual X++ code.** For every integration you see in the UI there is a class that contains all of its logic. X++ gives maximum flexibility, and testability comes with it — any integration can be run in a **test mode** by providing a file or the message text by hand, so a developer can reproduce a problem on their own machine, using data from whichever environment they are investigating, with no connection to the external system.

Writing the class is not the hard part either. The provided samples come from real production integrations rather than demo code, and with one of them as a template a coding assistant such as Claude Code can generate a new integration class in one shot.

## How it works

At a technical level, every integration built with the framework follows the same four-part model:

1. **Design** — gather the requirements with the sample [questionnaire](https://github.com/TrudAX/TRUDScripts/blob/master/Documents/Integration/Integration%20Data%20Flow%20Requirements.md), then pick one of the ready-to-use templates: *Inbound*, *Outbound Event-based*, *Outbound Periodic*, or *Service-based*.
2. **Load data** — use a sample [connector](./connectors/index.md): Azure Service Bus, SFTP, Azure File Share, REST API, AI (LLM), or manual upload.
3. **Process data** — import documents from CSV, Excel, XML, JSON, or PDF using sample implementations for sales lines, ledger journals, purchase lines, and vendors. See [Message types](./message-types/index.md) and [File formats](./file-formats/index.md).
4. **Test** — run any document manually without a connector, and measure throughput with the built-in performance test (up to 1 million journal lines).

For the complete project lifecycle — from the first business discussion through mapping, development, testing, and performance validation — follow [How to build a D365FO integration](./build-d365fo-integration.md).

At the centre of the design is a **message**: every inbound file, queue item, or API response becomes a record in the *Incoming messages* table with an attached payload, a status, staging data, and a processing log. Outbound documents are tracked the same way in export logs. This is what makes the integrations transparent to operate: a support engineer can see, download, reprocess, or cancel any message from the UI.

## Where to go next

- [How to build a D365FO integration](./build-d365fo-integration.md) — a five-step guide for business and technical teams.
- [Getting started](./getting-started.md) — install the models and run a first test import.
- [Why External Integration](./why-external-integration/index.md) — comparison with DMF, Business Events, and Message Processor.
- [Forms reference](./forms/setup/index.md) — every form in the module, explained.
- [Resources](./resources.md) — the full series of step-by-step tutorials on denistrunin.com.

## Where to get it

The framework is distributed as the `DEVExternalIntegration` model (plus `DEVExternalIntegrationSamples` with ready-to-run examples) in the [TrudAX/XppTools](https://github.com/TrudAX/XppTools) GitHub repository.
