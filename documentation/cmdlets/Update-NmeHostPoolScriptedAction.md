# Update-NmeHostPoolScriptedAction

**Endpoint:** `PATCH /api/v1/arm/hostpool/{subscriptionId}/{resourceGroup}/{hostPoolName}/scripted-actions`

## Description

Patch scripted actions assignment for ARM host pool

**Output Type:** `IHostPoolScriptedActionsAssignment`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| HostPoolName | String | Yes |  |
| ResourceGroup | String | Yes |  |
| SubscriptionId | String | Yes |  |
| Custom | [IHostPoolScriptedActions](../models/New-NmeHostPoolScriptedActionsModel.md) | No |  |
| ProfileId | Int32 | No | Shared scripted actions profile ID. |

## Examples

```powershell
$onCreateScriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$custom = New-NmeHostPoolScriptedActionsModel `
    -OnCreateEnabled $true `
    -OnCreateScriptedActions $onCreateScriptedActions `
    -OnHostCreateEnabled $true `
    -OnHostCreateScriptedActions $onHostCreateScriptedActions `
    -OnRemoveEnabled $true `
    -OnRemoveScriptedActions $onRemoveScriptedActions `
    -OnStartEnabled $true `
    -OnStartScriptedActions $onStartScriptedActions `
    -OnStopEnabled $true `
    -OnStopScriptedActions $onStopScriptedActions
Update-NmeHostPoolScriptedAction `
    -HostPoolName "<HostPoolName>" `
    -ResourceGroup "<ResourceGroup>" `
    -SubscriptionId "<SubscriptionId>" `
    -Custom $custom
```

