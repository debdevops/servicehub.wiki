# Upgrading

Always keep the **same data folder (or Docker volume)** and the **same encryption key**. Take a backup first from Configuration → Backup.

| From | To | What happens |
|---|---|---|
| 5.0.0 | 5.0.1 | Nothing is migrated. Stop the old version and start the new one |
| 4.2.x | 5.0.x | The database is migrated in place on first start (`0016` to `0019`) |
| 4.0.0 | anything later | **No upgrade path.** 4.1.0 and later are a rewrite. Run the new version alongside 4.0.0 with its own name, port and volume, and connect your clouds again |

## From source (macOS, Linux or Windows)

```bash
# stop it with Ctrl-C, then:
git fetch --tags
git checkout v5.0.1
./run.sh            # Windows: run
```

## With Docker

```bash
docker pull ghcr.io/debdevops/servicehub:5.0.1
docker stop servicehub && docker rm servicehub     # removes the container, not the volume
docker run -d --name servicehub --restart unless-stopped \
  -p 127.0.0.1:8080:8080 -v servicehub-data:/data \
  -e SECURITY__ENCRYPTIONKEY="$SERVICEHUB_ENCRYPTION_KEY" \
  ghcr.io/debdevops/servicehub:5.0.1
```

What changed in each version: [Releases](https://github.com/debdevops/servicehub/releases) · [Changelog](https://github.com/debdevops/servicehub/blob/main/CHANGELOG.md).
