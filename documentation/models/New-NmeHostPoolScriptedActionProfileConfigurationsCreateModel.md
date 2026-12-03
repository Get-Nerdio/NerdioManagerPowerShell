# New-NmeHostPoolScriptedActionProfileConfigurationsCreateModel

Create an in-memory object for HostPoolScriptedActionProfileConfigurationsCreate.

**Output Type:** `HostPoolScriptedActionProfileConfigurationsCreate`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| OnHostCreateEnabled | Boolean | Yes |  |
| OnHostCreateScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | Yes | Pass as array. |
| OnRemoveEnabled | Boolean | Yes |  |
| OnRemoveScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | Yes | Pass as array. |
| OnStartEnabled | Boolean | Yes |  |
| OnStartScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | Yes | Pass as array. |
| OnStopEnabled | Boolean | Yes |  |
| OnStopScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | Yes | Pass as array. |
| OnVMCreateEnabled | Boolean | Yes |  |
| OnVMCreateScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | Yes | Pass as array. |
| OnHostCreateActiveDirectoryId | Int32 | No |  |
| OnHostCreateOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnRemoveActiveDirectoryId | Int32 | No |  |
| OnRemoveOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnStartActiveDirectoryId | Int32 | No |  |
| OnStartOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnStopActiveDirectoryId | Int32 | No |  |
| OnStopOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnVMCreateActiveDirectoryId | Int32 | No |  |
| OnVMCreateOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |

## Usage

```powershell
$onHostCreateScriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$model = New-NmeHostPoolScriptedActionProfileConfigurationsCreateModel `
    -OnHostCreateEnabled $true `
    -OnHostCreateScriptedActions $onHostCreateScriptedActions `
    -OnRemoveEnabled $true `
    -OnRemoveScriptedActions $onRemoveScriptedActions `
    -OnStartEnabled $true `
    -OnStartScriptedActions $onStartScriptedActions `
    -OnStopEnabled $true `
    -OnStopScriptedActions $onStopScriptedActions `
    -OnVMCreateEnabled $true `
    -OnVMCreateScriptedActions $onVMCreateScriptedActions
```

