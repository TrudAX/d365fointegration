---
sidebar_position: 3
title: Azure Blob Storage
description: File-based integration via an Azure Blob Storage container - inbound loading and outbound exports.
---

# Azure Blob Storage

**Azure Blob Storage** works like [Azure File Share](./azure-file-share.md): the same folders, the same setup, the same load and export logic. The difference is where the files live: blobs in a **container** instead of files on a share. Choose it when the external system already works with blob containers.

**Framework classes:** [`DEVIntegMessagesLoadAzureBlob`](https://github.com/TrudAX/XppTools/blob/master/DEVTutorial/DEVExternalIntegration/AxClass/DEVIntegMessagesLoadAzureBlob.xml) (inbound load and outbound upload), [`DEVIntegAzureBlobConnectionHelper`](https://github.com/TrudAX/XppTools/blob/master/DEVTutorial/DEVExternalIntegration/AxClass/DEVIntegAzureBlobConnectionHelper.xml) (connection handling).

## Setup

- **[Connection type](../forms/setup/connection-types.md)**: type *Azure blob storage* with the storage account **connection string**.
- **Message type**: the container name goes into **Share reference** (shown as **Blob container** on outbound message types). The read, archive and output locations are folders inside the container.
- **Test connection** checks that the container exists and lists the files in the folder.

## How it works

1. The *Load messages* batch job reads the files from the incoming folder, creates an *Incoming messages* record for each, and moves the file to the **Archive** folder.
2. [Periodic](../message-types/outbound-periodic.md) and [event-based](../message-types/outbound-event-based.md) file exports upload to the output folder. A file with the same name is overwritten.

In Blob Storage the folder is part of the file name (`Incoming/orders.csv`), so the archive and output folders appear with the first file and need no setup. Only the files directly in the incoming folder are loaded; subfolders are skipped.

## Tutorials

The [Azure File Share tutorials](./azure-file-share.md#tutorials) apply as they are; only the connection type is different.
