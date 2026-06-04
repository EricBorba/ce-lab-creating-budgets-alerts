# Lab M7.05 - Creating Budgets and Alerts

![AWS Budgets](https://img.shields.io/badge/AWS-Budgets-FF9900?logo=amazonaws&logoColor=white)
![AWS SNS](https://img.shields.io/badge/AWS-SNS-FF4F8B?logo=amazonaws&logoColor=white)
![AWS IAM](https://img.shields.io/badge/AWS-IAM-DD344C?logo=amazonaws&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)

## What I Did

- Created an SNS topic (`budget-alerts`) and confirmed email subscription for budget alert delivery
- Set up a monthly $50 cost budget with escalating alerts at 50%, 80%, 100% actual spend and 100% forecasted spend
- Created a service-specific EC2 budget ($30) and a tag-based dev environment budget ($25, `Environment=development`)
- Configured an automated budget action that applies an IAM deny policy to the `developers` group when the 100% threshold is breached — no human approval required
- Extended the alert pipeline with a Lambda function (`BudgetSlackNotifier`) that forwards every SNS budget notification to Slack via webhook
- Documented the full configuration in a [budget dashboard](budget-dashboard.md) and [alert flow](alert-flow.md)

## Architecture

```
AWS Budgets → SNS Topic (budget-alerts) ──┬──► Email
                                           └──► Lambda (BudgetSlackNotifier) → Slack
                              │
                              └── Budget Action → IAM Deny Policy → developers group
```

## Budgets Created

| Budget | Scope | Limit | Thresholds |
|--------|-------|-------|------------|
| Monthly-Dev-Budget | All services | $50 | 50%, 80%, 100% actual + 100% forecasted |
| EC2-Monthly-Budget | EC2 only | $30 | 80%, 100% actual |
| Dev-Environment-Budget | Tag: Environment=development | $25 | 80%, 100% actual |

## SNS Subscription Confirmed

Email subscription confirmed before any budgets were created — SNS requires confirmation before delivering notifications.

![SNS subscription confirmation email](screenshots/01-sns-subscription-email-received.png)
![SNS subscription confirmed page](screenshots/02-sns-subscription-confirmed.png)

## Monthly Budget and Thresholds

The monthly $50 budget was created via CLI with a JSON definition file, then four notification thresholds were attached individually.

![Monthly budget created via CLI](screenshots/04-monthly-budget-created-cli.png)
![All four thresholds verified](screenshots/09-all-thresholds-verified.png)

## EC2-Specific Budget

EC2 spend is tracked separately since compute typically dominates cloud bills.

![EC2 budget verified](screenshots/10-ec2-budget-verified.png)

## Automated Budget Action

When `Monthly-Dev-Budget` hits 100% actual spend, `BudgetExceededDenyPolicy` is automatically attached to the `developers` IAM group — blocking `ec2:RunInstances`, `ec2:CreateVolume`, `rds:CreateDBInstance`, and `lambda:CreateFunction` in `us-east-1`. The action is in `STANDBY` state, armed and ready.

![Budget action created — STANDBY status](screenshots/11-budget-action-created-standby.png)
![Budget action verified at account level](screenshots/13-budget-action-account-verified.png)

## End-to-End Notification Test

A test SNS publish confirmed the full pipeline works: AWS Budgets → SNS → Email + Lambda → Slack.

![Test email received via SNS](screenshots/12-sns-test-email-received.png)

## Slack Integration (Challenge 2)

`BudgetSlackNotifier` is a Python 3.12 Lambda subscribed to the `budget-alerts` SNS topic. It formats the notification as a Slack Block Kit message and POSTs it to a webhook. Every budget alert now hits both email and Slack simultaneously.

![Lambda deployed and SNS subscribed](screenshots/15-lambda-deployed-sns-subscribed.png)
![Test email received via Lambda pipeline](screenshots/14-lambda-slack-test-email-received.png)
![Slack budget alert received](screenshots/16-slack-budget-alert-received.png)

## Key Findings

- Multi-threshold alerts (50/80/100%) give the team time to react before costs peak — a single 100% alert is too late
- Forecasted alerts can warn days in advance before actual spend crosses the threshold
- Tag-based budgets require cost allocation tags to be activated in the Billing console first
- Automated IAM actions act as a financial circuit breaker — enforcement beyond just notifications
- The SNS → Lambda → Slack pattern adds a real-time team channel with zero additional AWS cost beyond Lambda invocations

## Files

| File | Description |
|------|-------------|
| [monthly-budget.json](monthly-budget.json) | $50 all-services monthly budget definition |
| [ec2-budget.json](ec2-budget.json) | $30 EC2-scoped budget definition |
| [dev-tag-budget.json](dev-tag-budget.json) | $25 tag-based budget for Environment=development |
| [slack_notifier.py](slack_notifier.py) | Lambda function forwarding SNS alerts to Slack |
| [alert-flow.md](alert-flow.md) | Alert sequence and response procedures |
| [budget-dashboard.md](budget-dashboard.md) | Full budget governance reference |
| [cli-commands.md](cli-commands.md) | All CLI commands executed during the lab |
