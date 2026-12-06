# Run ServiceHub with Docker

ServiceHub ships as one ready-made Docker image. Download it, start it with one command, and open it in your browser. Everything it remembers lives in one small database file in a Docker volume.

| | |
|---|---|
| **Image** | `ghcr.io/debdevops/servicehub` (public, no sign-in needed to pull) |
| **Tags** | `5.0.1` for one exact release, `5.0` for the newest 5.0.x patch, `latest` for the newest release. Pin an exact version for anything you depend on |
| **Platforms** | `linux/amd64` and `linux/arm64` (Intel and AMD machines, and Apple silicon) |
| **Opens at** | http://localhost:8080 |
| **Data** | The `servicehub-data` Docker volume, mounted at `/data` |
| **Runs as** | A non-root user, in `Production` mode, about 230 MB on disk |

## macOS and Linux

Start Docker Desktop (macOS) or Docker Engine (Linux) first.

```bash
# 1. Make an encryption key once, and keep it in a password manager
export SERVICEHUB_ENCRYPTION_KEY="$(openssl rand -hex 32)"
echo "$SERVICEHUB_ENCRYPTION_KEY"

# 2. Download and start
docker run -d --name servicehub --restart unless-stopped \
  -p 127.0.0.1:8080:8080 -v servicehub-data:/data \
  -e SECURITY__ENCRYPTIONKEY="$SERVICEHUB_ENCRYPTION_KEY" \
  ghcr.io/debdevops/servicehub:5.0.1
```

## Windows (PowerShell + Docker Desktop)

```powershell
# 1. Make an encryption key once, and keep it in a password manager
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$env:SERVICEHUB_ENCRYPTION_KEY = -join ($bytes | ForEach-Object { $_.ToString('x2') })
$env:SERVICEHUB_ENCRYPTION_KEY

# 2. Download and start
docker run -d --name servicehub --restart unless-stopped `
  -p 127.0.0.1:8080:8080 -v servicehub-data:/data `
  -e SECURITY__ENCRYPTIONKEY=$env:SERVICEHUB_ENCRYPTION_KEY `
  ghcr.io/debdevops/servicehub:5.0.1
```

A new PowerShell window doesn't remember the key, so set it again before you start ServiceHub with the same data.

## Check it and open it

```bash
docker ps --filter name=servicehub      # STATUS reads "healthy" after 20 to 60 seconds
curl -s http://localhost:8080/health    # Healthy
```

Open **http://localhost:8080**, then choose **Try it with sample data**, or connect a cloud ([[Connect Your Cloud]]).

## Daily use

| You want to | Run |
|---|---|
| See the logs | `docker logs -f servicehub` |
| Stop it (your data stays) | `docker stop servicehub` |
| Start it again | `docker start servicehub` |
| Use another port | Change the first `8080`, for example `-p 127.0.0.1:9090:8080` |

## Update to a newer version

```bash
docker pull ghcr.io/debdevops/servicehub:5.0.1
docker stop servicehub && docker rm servicehub     # removes the container, not the volume
# then run the docker run command again with the new tag and the SAME encryption key
```

## Build it from a clone instead

```bash
git clone https://github.com/debdevops/servicehub.git
cd servicehub
./run.sh --docker          # Windows: run -Docker
```

It offers to create a key at `~/.servicehub/docker.key` and runs `docker compose up --build -d`.

## Two things not to get wrong

1. **Keep the encryption key.** It must be the same every time ServiceHub starts on the same data. If you lose it, the saved cloud connections can't be read and you have to connect your clouds again.
2. **Keep `127.0.0.1` in `-p`.** It publishes the port on this machine only. ServiceHub doesn't sign the browser in, so anyone who can reach the port is the admin. Read [[Safety and Limits]] before you open it to a network.

Full guide, including backups, removal and troubleshooting: [Run with Docker](https://github.com/debdevops/servicehub/blob/main/docs/DOCKER.md).
