# Safety and Limits

## How it stays safe

- **A person decides by default.** Every replay, whether a person or the Agent starts it, goes through one gate that **fails closed**: if a check can't run, the replay is blocked.
- **No replay in production.** Replay is refused on any connection marked Production, with no override. Investigate there, and replay in dev and staging.
- **Honest results.** Where a cloud can't prove a fix held, the result says *verification required*, never *verified*.
- **Emergency stop.** It stops everything ServiceHub does on its own. Turning it on or off needs a reason and a typed word (`STOP` or `LIFT`), and both are recorded.
- **Evidence you can check offline.** Every recovery action goes into a hash-chained ledger that you can export and verify without ServiceHub.
- **Credentials encrypted at rest** (AES-GCM), with [key rotation](https://github.com/debdevops/servicehub/blob/main/docs/ENCRYPTION-KEY-ROTATION.md).

## Know the limits

- **Only Azure confirms fixes out of the box.** AWS and Google Cloud say "verification required" until you switch on fix-confirming for that connection (on its Configuration tab). Google Cloud often records no failure reason.
- **Anyone who can reach its port is the admin.** ServiceHub doesn't sign the browser in. Keep it on `localhost`, or behind a private network or a sign-in proxy. By default it answers only to `localhost`, `127.0.0.1` and `[::1]`, unless you set `AllowedHosts`.
- **Message content is stored unencrypted.** The first 500 characters of each dead-letter body, its properties and a hash are kept in the SQLite file, so protect the data folder as you would the queue.
- **One instance per data folder.** Keep the SQLite file on a local disk, not a network share.
- **Built for one person or a small team.** OIDC and Azure Easy Auth identify each signed-in person, but each gets a **separate workspace** with their own connections. To share connections, use API keys with roles.

## Running it for real

- **Hosting:** a small Azure VM, set up from the [CLI](https://github.com/debdevops/servicehub/blob/main/docs/HOSTING-AZURE-CLI.md) or the [Portal](https://github.com/debdevops/servicehub/blob/main/docs/HOSTING-AZURE-PORTAL.md). See the [full runbook](https://github.com/debdevops/servicehub/blob/main/docs/HOSTING-AZURE.md).
- **Backups:** Configuration → Backup in the app. See [Backup and restore](https://github.com/debdevops/servicehub/blob/main/docs/BACKUP-RESTORE.md). Keep your encryption key with the backup.

More detail: [SECURITY.md](https://github.com/debdevops/servicehub/blob/main/SECURITY.md).
