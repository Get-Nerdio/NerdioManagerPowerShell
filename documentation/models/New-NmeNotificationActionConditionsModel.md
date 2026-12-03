# New-NmeNotificationActionConditionsModel

Create an in-memory object for NotificationActionConditions.

**Output Type:** `NotificationActionConditions`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| NerdioConditionIds | Object | Yes |  |
| HealthAlertConditionIds | Object | No |  |

## Usage

```powershell
$model = New-NmeNotificationActionConditionsModel `
    -NerdioConditionIds "<NerdioConditionIds>"
```

