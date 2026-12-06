# FAQ

**How do I see why a message was dead-lettered in Azure Service Bus, AWS SQS or Google Pub/Sub?**
Connect the cloud and open its dead letters. ServiceHub shows each message's reason (when the cloud recorded one), body, properties and delivery history, grouped by why they failed. AWS SNS subscriptions and Google pull subscriptions record no reason, and ServiceHub says so instead of guessing.

**How do I replay dead-letter messages safely?**
Pick one message, several, or a group. You get a preview first: how many, where to, the risk, and which checks ran. Nothing is sent until you confirm, and you can stop a running replay.

**How do I know a replay fixed the problem?**
Each replay is watched and marked *Verified*, *Came back* or *Unverified*. Azure confirms this on its own. AWS and Google Cloud need fix-confirming switched on for that connection.

**Can it replay dead letters automatically?**
Yes, but only for a failure that has earned trust through enough verified fixes. Until then the Agent asks a person, and it stops again if results turn bad. There is also an Emergency stop.

**Can it replay in production?**
No. Replay is refused on any connection marked Production, with no override.

**Which services does it support?**
Azure Service Bus, AWS SQS and SNS, and Google Pub/Sub. It also covers failed runs of Logic Apps, Event Grid, Storage Queues, Step Functions, Kinesis and DynamoDB streams, Workflows, Eventarc and Cloud Scheduler. See [[Features]].

**Does it run on Windows, macOS and Linux?**
Yes. From source it runs natively on all three, with no WSL needed on Windows. The Docker image runs on `amd64` and `arm64`, including Apple silicon. See [[Getting Started]].

**Is it free? Where does my data go?**
It is free and open source (MIT), and self-hosted: everything stays on your machine or server. Nothing is sent to anyone.

**Can I try it without a cloud account?**
Yes. [Open the demo in your browser](https://debdevops.github.io/servicehub/), or run it locally and choose **Try it with sample data**.

**Can I keep an audit trail of who replayed what?**
Yes. The hash-chained [evidence ledger](https://github.com/debdevops/servicehub/blob/main/docs/RECOVERY-EVIDENCE.md) can be exported and verified offline.

**Can an AI assistant query it?**
Yes, read-only, through the [MCP server](https://github.com/debdevops/servicehub/blob/main/tools/mcp/README.md).

**Where do I report a bug or ask a question?**
Open an [issue](https://github.com/debdevops/servicehub/issues). For security problems, follow [SECURITY.md](https://github.com/debdevops/servicehub/blob/main/SECURITY.md).
