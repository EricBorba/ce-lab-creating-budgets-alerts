# Budget Dashboard — Development Account

## Active Budgets

| Budget Name | Scope | Monthly Limit | Alerts |
|-------------|-------|---------------|--------|
| Monthly-Dev-Budget | All services | $50 | 50%, 80%, 100% actual + 100% forecasted |
| EC2-Monthly-Budget | EC2 only | $30 | 80%, 100% actual |
| Dev-Environment-Budget | Tag: Environment=development | $25 | 80%, 100% actual |

## Notification Channels

| Channel | Target | Status |
|---------|--------|--------|
| SNS Topic `budget-alerts` | eric.borba@gmail.com (email) | Confirmed |
| SNS Topic `budget-alerts` | `BudgetSlackNotifier` Lambda | Active |
| Lambda `BudgetSlackNotifier` | Slack webhook | Verified |

## Automated Actions

| Budget | Trigger | Action | Target | Approval |
|--------|---------|--------|--------|----------|
| Monthly-Dev-Budget | 100% actual | Apply `BudgetExceededDenyPolicy` | `developers` IAM group | AUTOMATIC |

## Deny Policy Scope

When triggered, the following actions are blocked in `us-east-1`:

- `ec2:RunInstances`
- `ec2:CreateVolume`
- `rds:CreateDBInstance`
- `lambda:CreateFunction`

Policy ARN: `arn:aws:iam::871939031886:policy/BudgetExceededDenyPolicy`
Execution role: `BudgetActionRole` (trusted principal: `budgets.amazonaws.com`)

## IAM Resources Created

| Resource | Name | Purpose |
|----------|------|---------|
| IAM Policy | BudgetExceededDenyPolicy | Deny resource creation when budget is exceeded |
| IAM Role | BudgetActionRole | Assumed by Budgets service to apply the policy |
| IAM Group | developers | Target group for the automated deny policy |

## Monthly Review Checklist

- [ ] Check actual vs. budgeted spend for each budget
- [ ] Review any alerts triggered during the month
- [ ] Verify SNS subscription is still active
- [ ] Adjust budget thresholds if spending patterns have changed
- [ ] Confirm automated action has not been triggered (or resolve if it has)
- [ ] Verify Slack webhook is still receiving notifications
