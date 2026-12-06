# Getting Started: run ServiceHub on macOS, Linux or Windows

Pick the row for your machine. Each way opens the same app. Choose **Try it with sample data** to look around without a cloud account. If you don't want to install anything, try the [live demo](https://debdevops.github.io/servicehub/).

| Your machine | From source | Docker | You need |
|---|---|---|---|
| **macOS** (Intel or Apple silicon) | `./run.sh` → http://localhost:3000 | → http://localhost:8080 | git; or Docker Desktop |
| **Linux** (amd64 or arm64) | `./run.sh` → http://localhost:3000 | → http://localhost:8080 | git, bash, curl, tar; or Docker Engine |
| **Windows 10/11** (native, no WSL) | `run` → http://localhost:3000 | → http://localhost:8080 | git; or Docker Desktop |

> **From source or Docker?** Running from source uses a throw-away development encryption key that is public in the repository, so it's for trying ServiceHub out. Use **[[Docker]]** for real cloud credentials and anything you want to keep.

## macOS

You need git. The script downloads .NET 10 and Node.js into `~/.servicehub/tools` if they are missing. It needs no admin rights and installs nothing system-wide. To undo it, delete that folder.

```bash
git clone https://github.com/debdevops/servicehub.git
cd servicehub
./run.sh
```

The first start takes a few minutes. When it prints **ServiceHub is ready**, open http://localhost:3000. Press **Ctrl-C** to stop everything.

If Docker is installed and running, `./run.sh` first asks whether to run from source (1) or in Docker (2). Pressing Enter picks 1.

## Linux

The steps are the same as on macOS. On a minimal Debian or Ubuntu, install the basics first:

```bash
sudo apt install git curl tar
git clone https://github.com/debdevops/servicehub.git
cd servicehub
./run.sh
```

The same `./run.sh` also works inside **WSL 2** on Windows.

## Windows (native, no WSL)

You need [git for Windows](https://git-scm.com). In **Command Prompt**:

```
git clone https://github.com/debdevops/servicehub.git
cd servicehub
run
```

In **PowerShell**, type `.\run.cmd` instead of `run`. It runs `run.ps1` with the execution policy bypassed for that one process only. Open http://localhost:3000 and press **Ctrl-C** to stop.

## Useful options

| macOS / Linux | Windows | What it does |
|---|---|---|
| `./run.sh --check` | `run -Check` | Checks your machine and says what would be installed. Starts and installs nothing |
| `./run.sh --no-install` | `run -NoInstall` | Never downloads anything. Stops with instructions if a tool is missing |
| `./run.sh --docker` | `run -Docker` | Builds and runs it in Docker instead (see [[Docker]]) |
| `./run.sh --api-only` | `run -ApiOnly` | Starts only the API, on port 5153 |

## Check it works

```bash
curl -s http://localhost:3000/health/ready     # says Healthy (with Docker, use port 8080)
```

Then open http://localhost:3000/demo. All three clouds are connected with made-up data, and nothing is sent anywhere.

## Where your data lives

Everything ServiceHub remembers is **one SQLite file**, `servicehub.db`. When you run from source, it is in `services/api/src/ServiceHub.Api/data/`, or wherever `SERVICEHUB_DATA_DIR` points. Only one ServiceHub can use a data folder at a time: a second one refuses to start, so two writers can't corrupt the file.

## Next

- [[Connect Your Cloud]]: Azure Service Bus, AWS SQS/SNS or Google Pub/Sub.
- Full details, ports, settings and troubleshooting: [Local setup guide](https://github.com/debdevops/servicehub/blob/main/docs/LOCAL-SETUP.md).
