# ServiceHub: open-source dead-letter queue (DLQ) recovery for Azure, AWS and Google Cloud

**See why your messages dead-lettered, replay them safely, and check that the fix held.** ServiceHub is a free, open-source (MIT), self-hosted tool for **Azure Service Bus**, **AWS SQS/SNS** and **Google Cloud Pub/Sub**. It also covers the failed runs of **Logic Apps**, **Step Functions**, **Workflows** and more, all in one place.

**[▶ Try the live demo in your browser](https://debdevops.github.io/servicehub/)**: made-up data on all three clouds, nothing to install.

![ServiceHub Home, all clouds: what is connected, what is dead-lettered and what needs a person](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/home-all.png)

**Latest release: [5.0.1](https://github.com/debdevops/servicehub/releases/tag/v5.0.1)** · Docker image: `ghcr.io/debdevops/servicehub:5.0.1`

## The problem

When a consumer can't process a message, the cloud retries a few times and then moves it to a **dead-letter queue**. The cloud console mostly gives you a count, such as "4,218 dead-lettered". It doesn't tell you which messages, why they failed, or whether it is safe to send them back.

## What ServiceHub does

| The problem | What ServiceHub does |
|---|---|
| The console shows you a count | Groups dead-lettered messages by **why they failed**, and shows each message's body, properties and delivery history |
| Replaying a DLQ is risky | **Previews every replay** (what will be sent, where, and which safety checks ran) before anything is sent. Replay one message, a few or a whole group, and stop at any time |
| Nobody knows if the replay worked | **Watches afterwards** and marks each replay *Verified*, *Came back* or *Unverified* |
| Three clouds, three consoles | **One app** for Azure, AWS and Google Cloud, and it says plainly what each cloud can't do |
| The same failure keeps coming back | **Auto Replay rules and the Agent** replay a repeat failure on their own only after it has earned trust. Until then a person approves |
| "Who replayed that, and why?" | A tamper-evident, hash-chained **evidence ledger** you can export and verify offline |

It runs on your own machine as one process with one SQLite file. Nothing is sent to anyone.

## Start here

| I want to… | Go to |
|---|---|
| Install and run it on macOS, Linux or Windows | [[Getting Started]] |
| Run it with Docker | [[Docker]] |
| Connect Azure Service Bus, AWS SQS/SNS or Google Pub/Sub | [[Connect Your Cloud]] |
| See every feature and component | [[Features]] |
| Understand the safety model and limits | [[Safety and Limits]] |
| Move from an older version | [[Upgrading]] |
| Get a quick answer | [[FAQ]] |

## Is it for you?

**It is best for one person or a small team on a private network, working with dev and staging dead letters.**

| Good fit | Not a fit |
|---|---|
| You want to see why messages failed and replay them from dev or staging, with a preview first | You need to replay **in production**: ServiceHub refuses, with no override |
| You can keep it on `localhost`, or behind a private network or a sign-in proxy | You need a shared, highly available service with browser sign-in |
| A short preview of each message body may be stored on that machine | You can't store any message content |

---

The full documentation lives in the repository and is kept in step with the code: [README](https://github.com/debdevops/servicehub#readme) · [User guide](https://github.com/debdevops/servicehub/blob/main/docs/USER-GUIDE.md) · [Changelog](https://github.com/debdevops/servicehub/blob/main/CHANGELOG.md). These wiki pages are short guides that point to it.
