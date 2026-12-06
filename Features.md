# Features

A menu on the left, the page on the right, and the cloud you are looking at in the address (`/azure`, `/aws`, `/gcp`, or all of them). A link shows someone exactly what you see.

| | Azure | AWS | Google Cloud |
|---|---|---|---|
| **Home** | ![Azure Home](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/home-azure.png) | ![AWS Home](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/home-aws.png) | ![Google Cloud Home](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/home-gcp.png) |

## Dead-letter triage

- **Grouped by why they failed:** dead-lettered messages are grouped by reason, with each message's body, properties and delivery history.
- **Honest reasons:** where the cloud recorded no reason (AWS SNS subscriptions and Google pull subscriptions), ServiceHub says so instead of guessing.
- **Active messages:** browse the messages waiting in a queue, read-only.

## Safe replay

- **A preview before anything is sent:** how many messages, where to, the risk, and which checks ran.
- **Replay one message, several, or a whole group,** and stop a running replay at any time.
- **Checked afterwards:** each replay is marked *Verified*, *Came back* or *Unverified*.
- **Replay history:** every replay, with what happened to it.

## Automation that earns trust

| Auto Replay rules | Failure signatures | Agents |
|---|---|---|
| ![Auto Replay rules](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/auto-replay.png) | ![Failure signatures](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/advanced-signatures.png) | ![Agents](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/advanced-agents.png) |

- **Failure signatures** group failures by how they fail, across messages and queues.
- **Auto Replay rules and the Agent** replay a repeat failure on their own only after it has earned trust through enough verified fixes. Until then they ask a person (see **Pending approvals**), and they stop again if results turn bad.
- **Needs your attention** lists everything waiting for a person.
- **Emergency stop** halts everything ServiceHub does on its own.

## Evidence and audit

- **Hash-chained evidence ledger:** every recovery action is recorded. Export it and verify it offline, without ServiceHub: `python3 scripts/verify-recovery-chain.py <export.json>`. See [Recovery evidence](https://github.com/debdevops/servicehub/blob/main/docs/RECOVERY-EVIDENCE.md).

## What it covers

**Supported** means it has been run against a real cloud. **Being validated** means it is built and read-only but hasn't had that live run yet, so use it to *see* failures, not to act on them.

| Cloud | Component | What ServiceHub does | Status |
|---|---|---|---|
| Azure | Service Bus dead-letter queue | Replays a message and verifies it | Supported |
| Azure | Logic Apps failed runs | A person asks Azure to resubmit the run | Supported |
| Azure | Service Bus transfer dead-letter and deferred messages, Event Grid dead-letter blobs, Storage Queues poison queues | Read only, handed to a person | Being validated |
| AWS | SQS dead-letter queue | Replays a message, on approval | Supported |
| AWS | SNS subscriber dead-letter queues | Replays to the one subscriber queue | Supported |
| AWS | Step Functions failed runs | A person asks AWS to redrive the run from the step that failed | Supported |
| AWS | Lambda and EventBridge dead letters in SQS, Kinesis and DynamoDB stream failures | Reason shown, or read only | Being validated |
| Google Cloud | Pub/Sub dead-letter topics | Puts a message back on its topic, on approval | Supported |
| Google Cloud | Eventarc, Workflows, Cloud Scheduler | Read only, handed to a person | Being validated |

The full table, including what is out of scope and why, is in the [README](https://github.com/debdevops/servicehub#what-it-covers). It is generated from the code, and a test fails if it drifts.

## For engineers and AI tools

- **API keys** with Viewer, Operator, Approver and Admin roles let a second person or a script work on the same connections.
- **MCP server** gives AI assistants read-only access ([tools/mcp](https://github.com/debdevops/servicehub/blob/main/tools/mcp/README.md)), and there is a summary for AI tools in [`llms.txt`](https://github.com/debdevops/servicehub/blob/main/llms.txt).
- **Extend it:** [add a messaging provider](https://github.com/debdevops/servicehub/blob/main/docs/extending/adding-a-provider.md) or [add an agent](https://github.com/debdevops/servicehub/blob/main/docs/extending/adding-an-agent.md).
