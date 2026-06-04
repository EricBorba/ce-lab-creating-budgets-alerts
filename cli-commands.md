# CLI Commands — Lab M7.05: Creating Budgets and Alerts

All commands executed chronologically during the lab. Variables used throughout:
- `SNS_ARN` — ARN of the `budget-alerts` SNS topic
- `ACCOUNT_ID` — AWS account ID (`871939031886`)
- `DENY_POLICY_ARN` — ARN of the `BudgetExceededDenyPolicy` IAM policy

---

## Step 1: Create SNS Topic and Email Subscription

```bash
SNS_ARN=$(aws sns create-topic \
  --name budget-alerts \
  --query 'TopicArn' --output text)
echo "SNS Topic ARN: $SNS_ARN"

aws sns subscribe \
  --topic-arn "$SNS_ARN" \
  --protocol email \
  --notification-endpoint eric.borba@gmail.com

aws sns list-subscriptions-by-topic \
  --topic-arn "$SNS_ARN" \
  --query 'Subscriptions[].{Endpoint: Endpoint, Status: SubscriptionArn}' \
  --output table
```

---

## Step 2: Create Monthly Cost Budget ($50)

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://monthly-budget.json

aws budgets describe-budgets \
  --account-id "$ACCOUNT_ID" \
  --query 'Budgets[?BudgetName==`Monthly-Dev-Budget`].{Name: BudgetName, Limit: BudgetLimit.Amount, TimeUnit: TimeUnit, Type: BudgetType}' \
  --output table
```

---

## Step 3: Configure Alert Thresholds (50%, 80%, 100% actual + 100% forecasted)

```bash
aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 50,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'

aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 80,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'

aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 100,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "ALARM"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'

aws budgets create-notification \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification '{
    "NotificationType": "FORECASTED",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 100,
    "ThresholdType": "PERCENTAGE",
    "NotificationState": "OK"
  }' \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'

aws budgets describe-notifications-for-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --query 'Notifications[].{Type: NotificationType, Operator: ComparisonOperator, Threshold: Threshold}' \
  --output table
```

---

## Step 4: Create EC2-Specific Budget ($30)

```bash
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://ec2-budget.json \
  --notifications-with-subscribers '[
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 80,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [{"SubscriptionType": "SNS", "Address": "'"$SNS_ARN"'"}]
    },
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 100,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [{"SubscriptionType": "SNS", "Address": "'"$SNS_ARN"'"}]
    }
  ]'

aws budgets describe-budgets \
  --account-id "$ACCOUNT_ID" \
  --query 'Budgets[?BudgetName==`EC2-Monthly-Budget`].{Name: BudgetName, Limit: BudgetLimit.Amount, TimeUnit: TimeUnit, Type: BudgetType}' \
  --output table
```

---

## Step 5: Create Tag-Based Budget ($25, Environment=development)

```bash
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://dev-tag-budget.json \
  --notifications-with-subscribers '[
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 80,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [{"SubscriptionType": "SNS", "Address": "'"$SNS_ARN"'"}]
    },
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 100,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [{"SubscriptionType": "SNS", "Address": "'"$SNS_ARN"'"}]
    }
  ]'

aws budgets describe-budgets \
  --account-id "$ACCOUNT_ID" \
  --query 'Budgets[].{Name: BudgetName, Limit: BudgetLimit.Amount, Type: BudgetType, Filters: CostFilters}' \
  --output table
```

---

## Step 6: Set Up Automated Budget Action (IAM Deny at 100%)

```bash
DENY_POLICY_ARN=$(aws iam create-policy \
  --policy-name BudgetExceededDenyPolicy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Deny",
      "Action": [
        "ec2:RunInstances",
        "ec2:CreateVolume",
        "rds:CreateDBInstance",
        "lambda:CreateFunction"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }]
  }' \
  --query 'Policy.Arn' --output text)
echo "Deny policy ARN: $DENY_POLICY_ARN"

aws iam create-role \
  --role-name BudgetActionRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "budgets.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam attach-role-policy \
  --role-name BudgetActionRole \
  --policy-arn arn:aws:iam::aws:policy/IAMFullAccess

TARGET_GROUP="developers"
aws iam create-group --group-name "$TARGET_GROUP" 2>/dev/null

REGION=$(aws configure get region)

aws budgets create-budget-action \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --notification-type ACTUAL \
  --action-type APPLY_IAM_POLICY \
  --action-threshold '{
    "ActionThresholdValue": 100,
    "ActionThresholdType": "PERCENTAGE"
  }' \
  --definition '{
    "IamActionDefinition": {
      "PolicyArn": "'"$DENY_POLICY_ARN"'",
      "Groups": ["'"$TARGET_GROUP"'"]
    }
  }' \
  --execution-role-arn "arn:aws:iam::${ACCOUNT_ID}:role/BudgetActionRole" \
  --approval-model AUTOMATIC \
  --subscribers '[{
    "SubscriptionType": "SNS",
    "Address": "'"$SNS_ARN"'"
  }]'

aws budgets describe-budget-actions-for-budget \
  --account-id "$ACCOUNT_ID" \
  --budget-name "Monthly-Dev-Budget" \
  --query 'Actions[].{ActionId: ActionId, Type: ActionType, Threshold: ActionThreshold.ActionThresholdValue, Status: Status}' \
  --output table
```

---

## Step 7: Test and Verify

```bash
aws sns publish \
  --topic-arn "$SNS_ARN" \
  --subject "Budget Alert Test" \
  --message "This is a test notification from your budget alert pipeline. If you received this, SNS delivery is working correctly."

aws budgets describe-budget-actions-for-account \
  --account-id "$ACCOUNT_ID" \
  --query 'Actions[].{Budget: BudgetName, ActionType: ActionType, Threshold: ActionThreshold.ActionThresholdValue, ApprovalModel: ApprovalModel, Status: Status}' \
  --output table
```

---

## Challenge 2: Slack Budget Alert Lambda

```bash
zip slack_notifier.zip slack_notifier.py

aws lambda create-function \
  --function-name BudgetSlackNotifier \
  --runtime python3.12 \
  --role "arn:aws:iam::${ACCOUNT_ID}:role/InstanceSchedulerRole" \
  --handler slack_notifier.lambda_handler \
  --zip-file fileb://slack_notifier.zip \
  --timeout 30 \
  --environment 'Variables={SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/WEBHOOK/URL}'

aws sns subscribe \
  --topic-arn "$SNS_ARN" \
  --protocol lambda \
  --notification-endpoint "arn:aws:lambda:us-east-1:${ACCOUNT_ID}:function:BudgetSlackNotifier"

aws lambda add-permission \
  --function-name BudgetSlackNotifier \
  --statement-id sns-invoke \
  --action lambda:InvokeFunction \
  --principal sns.amazonaws.com \
  --source-arn "$SNS_ARN"

aws sns publish \
  --topic-arn "$SNS_ARN" \
  --subject "Budget Alert Test" \
  --message "This is a test notification from your budget alert pipeline via Lambda → Slack."
```
