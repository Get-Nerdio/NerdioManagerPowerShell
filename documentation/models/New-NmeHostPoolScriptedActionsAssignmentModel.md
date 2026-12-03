# New-NmeHostPoolScriptedActionsAssignmentModel

Create an in-memory object for HostPoolScriptedActionsAssignment.

**Output Type:** `HostPoolScriptedActionsAssignment`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Custom | [IHostPoolScriptedActions](New-NmeHostPoolScriptedActionsModel.md) | No |  |
| ProfileId | Int32 | No |  |

## Usage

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
$model = New-NmeHostPoolScriptedActionsAssignmentModel `
    -Custom $custom `
    -ProfileId 0
```

