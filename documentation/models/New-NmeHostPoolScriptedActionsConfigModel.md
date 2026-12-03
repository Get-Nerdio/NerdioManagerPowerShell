# New-NmeHostPoolScriptedActionsConfigModel

Create an in-memory object for HostPoolScriptedActionsConfig.

**Output Type:** `HostPoolScriptedActionsConfig`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Enabled | Boolean | Yes |  |
| ScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | Yes | Pass as array. |
| ActiveDirectoryId | Int32 | No |  |
| OnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |

## Usage

```powershell
$scriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$model = New-NmeHostPoolScriptedActionsConfigModel `
    -Enabled $true `
    -ScriptedActions $scriptedActions
```

