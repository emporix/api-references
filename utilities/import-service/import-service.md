---
seo:
  title: Import Service Tutorials
  description: Learn how to queue files, trigger, schedule, monitor, and inspect import runs with the Import Service.
icon: graduation-cap
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
---

# Import Service Tutorial

The Import Service imports external master data into Emporix. A configuration groups one or more streams, where each stream extracts from a source connection, maps fields to an Emporix target type, and upserts idempotently. Imports run asynchronously. A requested run waits in a shared queue until a worker is free, then executes and streams per-stream progress over Server-Sent Events (SSE).

{% hint style="warning" %}
This tutorial covers queuing files for file-based streams, triggering, scheduling, monitoring, cancelling, and inspecting import runs. An import configuration must already exist for your tenant.

Creating and changing configurations, connections, streams, and mappings requires the `importtool.import_manage` scope. Defining where files come from is administrative; uploading and ordering the files a stream reads is an operating action and uses `importtool.import_trigger`.
{% endhint %}

The following diagram shows how the main Import Service resources relate to each other:

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
flowchart LR
  config(ImportConfig) --> streams(Streams)
  streams --> files(File queue)
  schedule(Schedule) --> run(ImportRun)
  config --> run
  streams --> run
  files --> run
  run --> sse(SSE progress)
  run --> records(Imported records)
  run --> errors(Run errors)

  style config fill:#A1BDDC, stroke:#4C5359
  style streams fill:#DDE6EE, stroke:#4C5359
  style files fill:#DDE6EE, stroke:#4C5359
  style schedule fill:#A1BDDC, stroke:#4C5359
  style run fill:#F2FAFE, stroke:#4C5359
  style sse fill:#DDE6EE, stroke:#4C5359
  style records fill:#DDE6EE, stroke:#4C5359
  style errors fill:#F2F6FA, stroke:#4C5359
```

A typical operational workflow follows these steps:

1. **List configurations** and choose the `configId` you want to run.
2. **Inspect streams** to confirm source entities, target types, and — for file-based streams — `sourceDataset` and `fileMode`.
3. For a file-based stream, **upload files** to the stream's queue and set the load order when the feed is incremental.
4. **Trigger a run** (defaults to run mode `DELTA`; use a `dryRun` first if you want to validate without writing).
5. **Monitor progress** by polling the run endpoint or subscribing to SSE events, and reconcile the run counters.
6. If the run ends as `PARTIAL` or `FAILED`, **retrieve errors** and fix the source data or mappings.
7. **Search imported records** to confirm the expected outcomes.

The sections below walk through each step in detail. All operations use the `importtool.import_trigger` scope documented in the [API Reference](api-reference/).

## Prerequisites

Make sure you have the following:

* A **service OAuth2 token** with the `importtool.import_trigger` scope. For more information, see [Authentication and Authorization](../../quickstart/authentication-and-authorization/README.md).
* An **enabled import configuration** with active streams already exists for your tenant.

## How to inspect import configurations

Before triggering a run, verify that the configuration you want to use exists and is enabled.

To list all import configurations for your tenant, send a request to the [Retrieving all import configurations](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/configurations#get-importtool-tenant-configs) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/configs' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

To retrieve a single configuration by its identifier, send a request to the [Retrieving an import configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/configurations#get-importtool-tenant-configs-id) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/configs/{id}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The response includes fields such as `name`, `enabled`, `deltaEnabled`, and `sourceConnId`. Note the configuration `id` — you need it for scheduling and triggering runs.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to inspect configuration streams

Each configuration contains one or more streams. A stream defines which source entity is extracted, how fields are mapped, and which Emporix target type receives the upserted records.

To list the streams for a configuration, ordered by sequence, send a request to the [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/configs/{configId}/streams' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

To retrieve a single stream, including its resolved target types, send a request to the [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/streams/{id}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Each stream response includes `sourceEntity`, `targetWriter`, `targetType`, and stream `mode`. The stream `mode` field indicates how the stream contributes to the target:

* `STANDALONE` – the stream upserts records independently.
* `COMPOSITE_CHILD` – the stream contributes child records to a composite parent. When `childStrategy` is `EMBED`, the parent writes those children inside its own instance.
* `COMPOSITE_MERGE` – the stream merges data into a composite parent.

A stream also reports how it addresses its source. Check these fields before you upload files or trigger a run:

* `fileMode` – present on a file-based stream. `SNAPSHOT` means each file is the whole picture; `INCREMENTAL` means each file is a change set. Defaults to `SNAPSHOT`. Changing `fileMode` is an administrative configuration change, not a run option.
* `sourceDataset` – how the stream reads its source. For a file stream, confirm that a natural key is set (`keyField`, or `keyFields` with `keyName`) and note any per-run `limit`. Full format and `arrays` details are in the [API Reference](api-reference/).
* `connectionId` – the source connection this stream reads from when it has its own. Omitted means the configuration's default connection is used.

If `fileMode` is absent, the stream does not read uploaded files. An upload to such a stream returns `409`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to import files for a stream

Use this workflow when a stream has `fileMode` set. The goal is to get a CSV, XML, or JSON file into Emporix, in the format set on the stream's connection: check limits, upload the file, set the load order when the feed is incremental, then [trigger a run](#how-to-trigger-an-import-run).

Uploading stores the bytes and records their content hash; nothing is imported until a run starts. The same bytes are never imported twice for that stream: a file the stream has already imported is refused rather than queued again. A file that previously failed (`status` `FAILED`) is accepted, because the usual reason is that it has been fixed. To import a failed file again without changing it, [queue it again](#queue-a-failed-file-again) instead of uploading it.

All file-queue operations use the `importtool.import_trigger` scope. Nothing in the queue changes a mapping, a connection, a target type, or a key.

### Check the upload limits

Before sending a large file, read the environment limits from the [Retrieving the file upload limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#get-importtool-tenant-streams-streamid-files-limits) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/streams/{streamId}/files/limits' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The response includes `maxUploadBytes`, whether that limit comes from the API gateway (`gatewayLimited`), and whether uploading is available at all (`uploadSupported`).

* If `uploadSupported` is `false`, file upload is not configured in this environment. Ask an administrator to enable storage before you continue.
* If the file is larger than `maxUploadBytes`, the upload returns `413`. An administrator can publish the file at an HTTP(S) URL and set that as the connection's file URL instead. Changing a connection requires the `importtool.import_manage` scope and is outside this tutorial.

### Upload a file

To queue a CSV, XML, or JSON file for the stream's next run, send a multipart request to the [Uploading a file for a stream to import](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#post-importtool-tenant-streams-streamid-files) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/importtool/{tenant}/streams/{streamId}/files' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -F 'file=@./vendors-2026-10-23.csv'
```

An XML or JSON file is uploaded the same way, for example `-F 'file=@./vendors-2026-10-23.xml'` or `-F 'file=@./vendors-2026-10-23.json'`. A JSON file can hold one JSON document or one JSON object per line (JSON Lines). The stream reads the file with the records path stored on the stream, so every file is cut into records the same way. A JSON stream with `recordsAtRoot` reads the file itself as the records instead.

On success, save the returned file `id`. You need it to reorder, remove, or queue the file again. The request is refused with `409` while the stream's job has a run in flight if the upload would replace bytes the stream already holds. A file the stream has not seen before is accepted at any time.

### List the queue and history

To see what is waiting and what the stream has already dealt with, send a request to the [Retrieving a stream's files](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#get-importtool-tenant-streams-streamid-files) endpoint. Use `historyLimit` to control how many already handled files `history` returns. The parameter does not limit `pending`.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/streams/{streamId}/files?historyLimit=50' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The response separates the work as follows:

* `pending` – files waiting to be imported, in the order they will be read. Each entry includes `id`, `fileName`, and `status` `PENDING`.
* `history` – files already dealt with, newest first. Statuses include `PROCESSED` (read to completion), `FAILED` (the file could not be read, or the import failed for another reason such as the target being unavailable), and `IN_PROGRESS` while a run has claimed the file.
* `pendingTruncated` / `pendingTotal` – when more files are waiting than the response carries, `pendingTruncated` is `true`. You cannot change the load order while it is true, because an order that cannot name every waiting file has no meaning.

Individual record failures do not put a file into `FAILED`. A stream that finishes with record failures still marks its file as imported.

### Set the load order for an incremental feed

When `fileMode` is `INCREMENTAL`, the order is part of the data: a later file's values win on a key an earlier one also carries. Send every waiting file's `id`, in load order, to the [Setting the order in which files are imported](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#put-importtool-tenant-streams-streamid-files-order) endpoint. Take the identifiers from the upload response or from `pending`. A list that is not exactly the waiting set is refused. Reordering is refused while a run is in flight, or while `pendingTruncated` is `true`.

```bash
curl -i -X PUT \
  'https://api.emporix.io/importtool/{tenant}/streams/{streamId}/files/order' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
    "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "c56a4180-65aa-42ec-a945-5fd21dec0538"
  ]'
```

When `fileMode` is `SNAPSHOT`, skip this step. Each file is the whole picture, so only the most recently arrived one is read in a run. Older pending files can be reported as superseded in that file's `message`. A record missing from a newer snapshot is not deleted.

### Remove a waiting file

To remove a waiting file and delete the stored bytes with it, send a request to the [Removing a file from the queue](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#delete-importtool-tenant-streams-streamid-files-fileid) endpoint. Only a waiting file can be removed. Removal is refused while a run is in flight, or when the file has already been claimed or imported.

```bash
curl -i -X DELETE \
  'https://api.emporix.io/importtool/{tenant}/streams/{streamId}/files/{fileId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

### Queue a failed file again

When a file's import failed (`status` `FAILED` in `history`) and you have fixed the cause, for example a mapping, put the file back in the queue. Send a request to the [Queuing a failed file again](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#post-importtool-tenant-streams-streamid-files-fileid-requeue) endpoint. The service reads the content it already holds for the file, so you do not need to upload it again. The file is added at the end of the queue with `status` `PENDING`.

```bash
curl -i -X POST \
  'https://api.emporix.io/importtool/{tenant}/streams/{streamId}/files/{fileId}/requeue' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The request is refused with `409` while a run is in flight, when the file has not failed, when it belongs to another stream, or when the service no longer holds its content. In the last case, upload the file again. An imported file (`status` `PROCESSED`) cannot be queued again, because importing an older snapshot again would overwrite newer data. A file imported with some records failing is also `PROCESSED`; retry those records with the [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) endpoint instead.

If a run finds no file waiting for a stream, the stream's `message` in the [run's progress](#how-to-monitor-an-import-run) starts with `No file was waiting, so nothing was imported`. When the latest file in `history` failed, the message names that file, so you know to queue it again. Otherwise, the message tells you to upload a file to the stream's queue first. This message does not appear for a dry run, for a retry, or for a stream whose connection reads its file from a file URL.

### Trigger the import

When the queue is ready, [trigger an import run](#how-to-trigger-an-import-run) for the configuration. The next run drains the waiting files according to `fileMode`. After the run finishes, [monitor the counters](#how-to-monitor-an-import-run) and, if needed, [retrieve errors](#troubleshooting).

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to schedule recurring imports

You can run a configuration automatically on a cron schedule.

To check whether a schedule already exists, send a request to the [Retrieving a schedule](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/schedules#get-importtool-tenant-configs-configid-schedule) endpoint. If no schedule is configured, the endpoint returns `204 No Content`.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/configs/{configId}/schedule' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

To create or update a schedule, send a request to the [Scheduling an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/schedules#put-importtool-tenant-configs-configid-schedule) endpoint with a Spring cron expression (six fields), time zone, and `enabled` flag.

```bash
curl -i -X PUT \
  'https://api.emporix.io/importtool/{tenant}/configs/{configId}/schedule' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "cron": "0 0 2 * * *",
    "timezone": "Europe/Berlin",
    "enabled": true
  }'
```

In this example, the configuration runs every day at 02:00 in the `Europe/Berlin` time zone. The saved schedule response includes `nextFireAt` when a next run time can be calculated.

If the configuration already has a run executing or queued when the schedule fires, the scheduled run waits behind that run instead of being skipped. A later scheduled request is folded into a queued real run of the whole configuration and counted in `supersededRequests`, with `lastRequestedAt` set to the time of that latest request. If the queued run is a dry run, a run of selected streams, or a retry, the scheduled run waits until that run starts and is then queued behind it.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to trigger an import run

To start an import manually, send a request to the [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) endpoint. The endpoint returns immediately with the run in the `QUEUED` status. The run usually starts within moments, when a worker is free, and then has the `RUNNING` status.

```bash
curl -i -X POST \
  'https://api.emporix.io/importtool/{tenant}/configs/{configId}/runs' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "mode": "DELTA"
  }'
```

Request body fields:

| Field | Required | Description |
| --- | --- | --- |
| `mode` | No | The run mode: `FULL` or `DELTA`. Defaults to `DELTA`. |
| `dryRun` | No | When `true`, maps and validates records without performing remote writes. |

To validate a configuration without writing data, trigger a dry run:

```bash
curl -i -X POST \
  'https://api.emporix.io/importtool/{tenant}/configs/{configId}/runs' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "mode": "DELTA",
    "dryRun": true
  }'
```

A configuration has at most one run executing and at most one run queued. While the configuration has a run in the `QUEUED`, `RUNNING`, or `RESUMABLE` status, a manual trigger returns `409 Conflict`.

If the tenant already has `maxConcurrentImports` runs executing, the new run stays queued until one finishes instead of returning `429 Too Many Requests`. Read the limit from the [Retrieving import limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/license#get-importtool-tenant-license) endpoint.

A real run returns `429 Too Many Requests` only when the tenant has used up its monthly import limit (`maxEntitiesPerMonth`), which caps how many records real runs can create or update in Emporix per calendar month (UTC). A retry is rejected the same way. A dry run is still accepted, and so is a run that deletes records. Check the [Retrieving import limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/license#get-importtool-tenant-license) endpoint for the month's usage in `monthlyUsage`, including `resetsAt`, the time the limit starts again.

If `enabled` is `false` in that response, the Import Service is switched off for the tenant: other requests return `403 Forbidden` and no scheduled run starts.

On success, the response includes the run `id`, `status`, `mode`, and counters such as `recordsRead`, `created`, `updated`, `skipped`, `failed`, and `deleted`. Save the run `id` for monitoring and troubleshooting. The trigger response does not include `mappingVersions`; those versions are fixed when the run starts executing and appear when you retrieve the run. After the run finishes, use the retrieved counters to reconcile the outcome as described in [How to monitor an import run](#how-to-monitor-an-import-run).

To list previous runs for a configuration, send a request to the [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/configs/{configId}/runs?page=0&size=20' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to monitor an import run

You can monitor a run by polling its status or by subscribing to the SSE progress stream.

### Poll run status

To retrieve a run together with per-stream progress, send a request to the [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/runs/{runId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The response contains a `run` object and a `streams` array. Each stream entry includes its own `status` and counters.

While the run is `QUEUED`, it has no per-stream progress. Check these fields on the retrieved run:

* `queueWaitingFor` – `WORKER` (use `queuePosition` for its place in the shared queue), `PREVIOUS_RUN` (the configuration's current run), or `TENANT_LIMIT` (`maxConcurrentImports` is reached).
* `startedAt` – when the run was requested.
* `executionStartedAt` – when execution began. `null` while the run is still queued.

A run can also report the `RESUMABLE` status after an interruption such as a service restart. That status is not final: the run resumes automatically from its last checkpoint. Terminal run statuses are `SUCCEEDED`, `PARTIAL`, `FAILED`, `CANCELLED`, and `ABORTED`. `ABORTED` means the service refused to start the run because of the import configuration, for example unpublished mappings. Nothing was read or written.

### Reconcile the run counters

On both the run and each of its streams, the counters reconcile as follows:

`recordsRead` = `created` + `updated` + `skipped` + `unresolvedParents` + `deleted` + `failed` + `collapsed` + `embedded` + `waiting`

A client that sums only some of these terms will not balance. The following counters are part of that equation:

* `created` / `updated` / `deleted` – records written to the target.
* `skipped` – records left unchanged, or left unread for writing when a license cap was reached.
* `failed` – records that failed.
* `unresolvedParents` – child records that were not imported because their parent could not be found.
* `collapsed` – source rows that repeated a key already present in the same batch. They are merged before the write (last row wins) and counted here. A repeat in a later batch is written again and counted as created or updated.
* `embedded` – child records a `COMPOSITE_CHILD` stream with `childStrategy` `EMBED` handed to its parent, which the parent then wrote inside its own instance. They are not counted as created or updated. If the parent turned out to be unchanged, failed, or absent, these are settled onto `skipped`, `failed`, or `unresolvedParents` once the parent's pass completes.
* `waiting` – records that reference a record that does not exist in Emporix yet, for example a subsidiary that comes before its parent legal entity in the feed, or a category that comes before its parent category. After all streams of the run have finished, the run tries the waiting records again in rounds called waiting passes, until a pass writes nothing more. Each record then moves to `created`, `updated`, or `failed`. A record whose reference is still missing fails with `MISSING_REFERENCE` (see [Resolve missing references](#resolve-missing-references)). On a run that finishes `SUCCEEDED` or `PARTIAL`, `waiting` is `0`. A run that is cancelled or fails before its waiting passes drops the waiting records without writing them.

The following records and links wait for the records they reference:

* A category waits for its parent category.
* A legal entity waits for its parent legal entity and for the locations it lists. When the stream's `whenParentMissing` target setting is `CREATE_THEN_LINK` and the parent is the only missing record, the subsidiary does not wait. Only the link to its parent waits (see [Resolve missing references](#resolve-missing-references)).
* A contact assignment waits for its customer and its legal entity.
* The link between a location and its legal entity waits for the legal entity.

For these references, the records of a feed and the streams of a run do not need to be ordered so that each referenced record comes first. `waiting` differs from `unresolvedParents`, which counts child records of a `COMPOSITE_CHILD` stream whose parent object is absent. Those child records do not wait for the waiting passes.

Each stream also reports `waitingPasses`, the number of waiting passes the run made over the stream's waiting records and links. It is `0` when nothing of the stream waited. `waitingPasses` is not part of the equation. The outcome of each record is in the other counters. Read the final counters once the run has a terminal status.

`duplicateKeys` is a separate signal outside that sum. It counts source rows that repeat a key already imported earlier in the same run and means the feed is not unique on its key.

For a file-based stream, the stream progress also reports file provenance and related signals:

* `filesRead` / `fileNames` – the opaque file locators this stream actually read, in order, and each locator's display name. A retry re-reads these same bytes rather than whatever has since replaced them.
* `capSkipped` – `true` when the licensed `maxRecordsPerEntity` left records read but not written. Raise the limit before those records can be imported; see [Retrieving import limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/license#get-importtool-tenant-license).
* `keylessSeen` – `true` when at least one source record had no value in its key column. Check the run errors for `NO_KEY` and fix the source data.
* `sweep` – `true` on the extra progress row produced by the unresolved-parent repair pass. Do not treat that row as a second stream when you aggregate results.

### Stream run progress over SSE

To receive live progress updates, open the [Streaming run progress](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-events) endpoint. You can open the stream while the run is still queued. The stream sends:

1. An initial `snapshot` event with the run and stream state.
2. A `stream` event for each processed batch.
3. A final `run` event when the run finishes.

```bash
curl -i -N -X GET \
  'https://api.emporix.io/importtool/{tenant}/runs/{runId}/events' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Accept: text/event-stream'
```

{% hint style="info" %}
`curl` is useful for debugging the event stream. In production, use an SSE-capable HTTP client or `EventSource`.
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to cancel an import run

To request cancellation of an active run, send a request to the [Cancelling a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-cancel) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/importtool/{tenant}/runs/{runId}/cancel' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

A `QUEUED` run is cancelled immediately and gets the `CANCELLED` status, with or without `force`.

For a run that is already executing, cancellation is cooperative by default — the run stops after the current batch completes. To stop the run immediately and unblock the configuration, pass `force=true`:

```bash
curl -i -X POST \
  'https://api.emporix.io/importtool/{tenant}/runs/{runId}/cancel?force=true' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

A run in the `RESUMABLE` status can be stopped only with `force=true`. Without `force`, the request returns `409 Conflict`.

On success, the endpoint returns `202 Accepted` with `accepted: true`. If the run is already finished or unknown, `accepted` is `false`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to inspect imported data

After a successful or partial run, verify what was imported.

### List imported data types

To see which target types currently hold imported records, send a request to the [Retrieving imported data types](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-types) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/data/types' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

### Search imported records by type

To search records of a given target type, send a request to the [Searching imported records](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-records) endpoint. The `type` query parameter is required. The optional `search` parameter filters by natural key.

{% hint style="warning" %}
The `search` parameter performs a case-insensitive substring match on the record's natural key only. It is not the Emporix query language, so field selectors and operators (for example `field:value`, comparisons, or boolean logic) are not supported.
{% endhint %}

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/data/records?type=product&search=SKU-1001&page=0&size=20' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Each record includes `naturalKey`, `targetType`, `fields`, `outcome` (for example `CREATED` or `UPDATED`), and `importedAt`.

### Search records for a specific stream

To search only the records produced by one stream, send a request to the [Searching a stream's imported records](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-streams-streamid-records) endpoint. The optional `search` parameter uses the same natural-key substring filter as the type-based search endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/data/streams/{streamId}/records?search=&page=0&size=20' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## Troubleshooting

When a run finishes with status `PARTIAL` or `FAILED`, inspect the recorded errors.

To retrieve paginated errors for a run, send a request to the [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/runs/{runId}/errors?page=0&size=50' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Each error record includes:

* `naturalKey` – the source natural key of the offending record.
* `streamId` – the stream where the error occurred.
* `stage` – the pipeline stage, for example extraction or mapping.
* `errorCode` – a machine-readable error code.
* `message` – a human-readable description.

Use these fields to identify which source records failed and at which stage of the import pipeline. The following `errorCode` values are especially useful when diagnosing a failed or partial run:

* `VALIDATION` – the mapped record failed validation before any write was attempted.
* `NO_KEY` – the record's key column was empty.
* `UPSERT` – the target rejected the write.
* `CONFIGURATION` – something to change in the import's own configuration, for example a missing base URL or a stream that names no parent. This is not an application fault.
* `EXTERNAL_SYSTEM` – another system answered with an error, for example the source returning 5xx.
* `REJECTED_BY_SOURCE` – the source rejected a single record because of its data, for example a CSV row whose nested list is longer than the stream allows. That record is not imported, but the rest of the file is. The `message` names the column, the number of elements, and the limit.
* `MISSING_REFERENCE` – the record references a record that does not exist in Emporix, and the run did not write that record either. The record waited until the end of the run and was not written. The `message` names the missing record. See [Resolve missing references](#resolve-missing-references).
* `LINK` – a link between two records could not be applied, for example a location could not be added to its legal entity. The records themselves were written. The `message` gives the reason. See [Resolve missing references](#resolve-missing-references).
* `STREAM_ERROR` – the stream failed as a whole; the record-level detail is in `message`.

For `CONFIGURATION` and `EXTERNAL_SYSTEM`, the `message` is a plain sentence naming what to change. The service does not treat them as application faults for alerting. Composite merge and embed failures use additional codes documented in the [API Reference](api-reference/); follow the `message` for the next action.

If the run finished `PARTIAL` because some records failed, fix the cause, then retry those records with the [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) endpoint. The retry starts a new run itself. If a file ended `FAILED`, either fix the configuration and [queue the file again](#queue-a-failed-file-again), or fix the source file and upload the corrected file. Then [trigger another run](#how-to-trigger-an-import-run).

### Resolve missing references

When a record waits for a record it references (see [Reconcile the run counters](#reconcile-the-run-counters)) and the run does not write the referenced record by its end, the waiting record fails with `MISSING_REFERENCE` and its stream finishes `PARTIAL`.

To list these records together with what each one needed, send a request to the [Retrieving run diagnostics](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-diagnostics) endpoint with `kind` set to `MISSING_REFERENCE`.

```bash
curl -i -X GET \
  'https://api.emporix.io/importtool/{tenant}/runs/{runId}/diagnostics?kind=MISSING_REFERENCE' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The response lists the records in its `rows` array. In each row, `streamName` names the stream, `naturalKey` identifies the source record whose write or link was not completed, and `waitingFor` names the records it needed, for example `legal entity 'XCO-9'`. When a record needed several records, `waitingFor` separates them with semicolons. `waitingFor` is text for people to read, not a list of keys. A link between records that was not applied because the record it links to is missing, for example a location that could not be added to its legal entity, also has a `MISSING_REFERENCE` row. Its run error has the error code `LINK`, and it is not counted in the counters, because the records themselves were written.

The rows are a sample with a cap per stream. When `sampleTruncated` is `true`, the response does not contain every record. The run errors with the error code `MISSING_REFERENCE` list every record that failed this way. The run's `failed` counter also includes records that failed for other reasons, so do not use it to count these records.

To resolve the failures, choose one of the following options:

* Add the missing records to the source, or correct the references in the failed records, then [trigger another run](#how-to-trigger-an-import-run). The run must include both the stream of the failed records and the stream that writes the missing records. Run the whole configuration, or list both streams in the `streamIds` field of the trigger request body. For file-based streams, upload a file to each stream the run must read. A file-based stream with no file in its queue imports nothing.
* If the missing records now exist in Emporix, for example because another configuration imported them, retry the failed records with the [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) endpoint. A retry also re-reads the run's other failed records, not only the `MISSING_REFERENCE` records, and runs as a new run with its own `id`. A retry is not available for a source that cannot fetch specific records by key, such as an HTTP source.
* If subsidiaries must exist even when their parent is missing, an administrator can set **When the parent is missing** to **Create as company, link later** in the legal entity stream's target settings in the Management Dashboard. This sets `whenParentMissing` to `CREATE_THEN_LINK` in the stream's `targetOptions`, so a subsidiary is created as a company at once and linked to its parent when the parent is written in the same run. For the details, see `targetOptions` in the [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}