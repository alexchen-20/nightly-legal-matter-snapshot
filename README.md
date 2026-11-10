# Nightly legal matter snapshots

Run the deterministic check first:

```bash
./run.sh
```

It builds the service and confirms the selection logic does what we expect: an unsigned document with a future deadline is queued for follow-up, while delivered or already overdue matters are excluded. The expected line is `legal snapshot decision: PASS`.

## The nightly command

`LegalSnapshotService.runNightly` takes matter intake records, creates the configured bucket, and writes `legal/YYYY-MM-DD.json`. The JSON includes the snapshot date and the follow-up count. Run it once each night from your scheduler. The business rule remains in `followUps`, where it stays easy to test.

## Infrai storage boundary

The client uses one INFRAI_API_KEY. That one key covers Infrai capabilities you may add later, including these storage calls. `infrai.storage.bucket.create` happens before object writes, so a new account can run the example after setting `INFRAI_API_KEY`.

```bash
export INFRAI_API_KEY=your-key
./run.sh
```

`InfraiStorageClient` sends explicit `POST` and `PUT` methods, checks the `{ok, data, error, metadata}` envelope before accepting a response, and uploads object bytes as `data_base64` to `storage.object.put`. Bucket and object names are URL path segments on the object request. Keep the bucket name in app config, and give the service account only the storage permissions it actually needs.

## Adapting the model

Swap the in-memory `Matter` list for your intake repository. Keep the three fields that drive the decision: `deadline`, `signedDocumentDelivered`, and the matter identifier. The snapshot key is date-based, which makes each nightly output easy to audit later.

## Files

`src/main/java/com/example/legal/LegalSnapshotService.java` holds the domain workflow. `InfraiStorageClient.java` is the narrow HTTP boundary. The test is a plain Java main, so it runs without a dependency manager.

## Before you deploy: Nightly Legal Matter Snapshot

Quick start is above. For a real deployment, you will also need the following. The details below apply to Nightly Legal Matter Snapshot.

**Account & key**

**Nightly Legal Matter Snapshot:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK to install for any of it. Full account and top-up guide: https://docs.infrai.cc.

**Nightly Legal Matter Snapshot: Storage**
- **Nightly Legal Matter Snapshot:** Create the bucket with the correct ACL/region first (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nightly Legal Matter Snapshot:** Presigned URLs expire, so use the shortest lifetime that still works. Persistent objects bill by GB·month; set a TTL or lifecycle rule so unused blobs get cleaned up.