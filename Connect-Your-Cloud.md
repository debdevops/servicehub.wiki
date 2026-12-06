# Connect Your Cloud: Azure Service Bus, AWS SQS/SNS, Google Pub/Sub

Each guide starts in the cloud's own console (what to create and what to copy), then walks through ServiceHub screen by screen with annotated screenshots. The same guides are in the app under **Help**.

| | Azure | AWS | Google Cloud |
|---|---|---|---|
| **Service** | Service Bus | SQS and SNS | Pub/Sub |
| **You give ServiceHub** | A connection string from a ServiceHub-only policy | An access key for a ServiceHub-only IAM user | A service-account key file |
| **Counts dead letters** | Exactly, in the background | Approximately, when you press **Look now** | No counts: you press **Look now** |
| **Confirms a fix held** | Yes | After you switch on fix-confirming | After you switch on fix-confirming |
| **Step-by-step guide** | [Azure guide](https://github.com/debdevops/servicehub/blob/main/docs/clouds/azure.md) | [AWS guide](https://github.com/debdevops/servicehub/blob/main/docs/clouds/aws.md) | [Google Cloud guide](https://github.com/debdevops/servicehub/blob/main/docs/clouds/gcp.md) |

| Azure | AWS | Google Cloud |
|---|---|---|
| ![Azure Service Bus dead letters in ServiceHub](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/dead-letters-azure.png) | ![AWS SQS dead letters in ServiceHub](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/dead-letters-aws.png) | ![Google Pub/Sub dead letters in ServiceHub](https://raw.githubusercontent.com/debdevops/servicehub/main/docs/screenshots/readme/dead-letters-gcp.png) |

## What permissions to give it

- **To look:** read and receive on the queues you want watched.
- **To replay and purge:** add send and delete, only if you want ServiceHub to do those things.
- Prefer managed identity, IAM roles or workload identity over long-lived keys.
- Mark a connection **Production** and replay is refused on it, with no override.

## Add a PaaS component

Once a cloud is connected, you can switch on its components for that connection. ServiceHub checks access first, read-only, and nothing is saved until you press **Add**. Unticking a component keeps everything it recorded.

- **Azure:** Logic Apps, Event Grid, Storage Queues
- **AWS:** Step Functions, Kinesis and DynamoDB streams
- **Google Cloud:** Workflows, Eventarc, Cloud Scheduler

See [[Features]] for what each component can and can't do.

## Videos

Walkthroughs recorded against real development clouds, with captions, at 1920×1080. Each short clip is about 2 minutes and each full clip is 6 to 8 minutes.

| Azure | AWS | Google Cloud |
|:---:|:---:|:---:|
| [▶ Short](https://github.com/debdevops/servicehub/blob/main/docs/media/azure-short.mp4) · [▶ Full](https://github.com/debdevops/servicehub/blob/main/docs/media/azure-full.mp4) | [▶ Short](https://github.com/debdevops/servicehub/blob/main/docs/media/aws-short.mp4) · [▶ Full](https://github.com/debdevops/servicehub/blob/main/docs/media/aws-full.mp4) | [▶ Short](https://github.com/debdevops/servicehub/blob/main/docs/media/gcp-short.mp4) · [▶ Full](https://github.com/debdevops/servicehub/blob/main/docs/media/gcp-full.mp4) |
