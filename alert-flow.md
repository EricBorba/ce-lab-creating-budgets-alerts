# Budget Alert Flow

## Architecture

```
AWS Budgets → SNS Topic (budget-alerts) ──┬──► Email (eric.borba@gmail.com)
                                           └──► Lambda (BudgetSlackNotifier) → Slack
```

## Notification Sequence

| # | Trigger | Channel | Message |
|---|---------|---------|---------|
| 1 | 50% Actual spend | Email | "You've used half your $50 monthly budget" |
| 2 | 80% Actual spend | Email | "Warning — approaching budget limit ($40 of $50 spent)" |
| 3 | 100% Forecasted | Email | "Forecast indicates you will exceed your budget this month" |
| 4 | 100% Actual spend | Email + Slack + IAM Action | Deny policy auto-applied to `developers` group |

## Response Procedures

- **50%**: Review spending in Cost Explorer, check for unexpected services
- **80%**: Identify top cost drivers, consider stopping non-essential resources
- **100% Forecast**: Immediately audit running resources, stop anything unnecessary
- **100% Actual**: New resource creation is automatically blocked — contact team lead to review and lift the IAM restriction

## Automated Action Detail

When `Monthly-Dev-Budget` hits 100% actual spend, the `BudgetActionRole` (assumed by `budgets.amazonaws.com`) automatically attaches `BudgetExceededDenyPolicy` to the `developers` IAM group.

**Blocked actions when policy is active:**
- `ec2:RunInstances`
- `ec2:CreateVolume`
- `rds:CreateDBInstance`
- `lambda:CreateFunction`

**Scope:** `us-east-1` only (via `aws:RequestedRegion` condition)

**Approval model:** `AUTOMATIC` — no human approval required to trigger

## Slack Integration

Budget alerts are forwarded to Slack via the `BudgetSlackNotifier` Lambda function:

```
AWS Budgets → SNS → Lambda → Slack webhook
```

The Lambda is subscribed to the same `budget-alerts` SNS topic, so every budget notification reaches both email and Slack simultaneously. The Slack message includes subject, details, and a footer identifying the source pipeline.
