# New-NmeHostPoolScriptedActionProfileConfigurationsUpdateModel

Create an in-memory object for HostPoolScriptedActionProfileConfigurationsUpdate.

**Output Type:** `HostPoolScriptedActionProfileConfigurationsUpdate`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| OnHostCreateActiveDirectoryId | Int32 | No |  |
| OnHostCreateEnabled | Boolean | No |  |
| OnHostCreateOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnHostCreateScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | No | Pass as array. |
| OnRemoveActiveDirectoryId | Int32 | No |  |
| OnRemoveEnabled | Boolean | No |  |
| OnRemoveOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnRemoveScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | No | Pass as array. |
| OnStartActiveDirectoryId | Int32 | No |  |
| OnStartEnabled | Boolean | No |  |
| OnStartOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnStartScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | No | Pass as array. |
| OnStopActiveDirectoryId | Int32 | No |  |
| OnStopEnabled | Boolean | No |  |
| OnStopOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnStopScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | No | Pass as array. |
| OnVMCreateActiveDirectoryId | Int32 | No |  |
| OnVMCreateEnabled | Boolean | No |  |
| OnVMCreateOnFailure | String | No | Values: `None`, `DrainMode`, `DrainModeAndRestrictAutoscale` |
| OnVMCreateScriptedActions | [IScriptedActionOption[]](New-NmeScriptedActionOptionModel.md) | No | Pass as array. |

## Usage

```powershell
$onHostCreateScriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$model = New-NmeHostPoolScriptedActionProfileConfigurationsUpdateModel `
    -OnHostCreateActiveDirectoryId 0 `
    -OnHostCreateEnabled $true `
    -OnHostCreateOnFailure "None" `
    -OnHostCreateScriptedActions $onHostCreateScriptedActions `
    -OnRemoveActiveDirectoryId 0 `
    -OnRemoveEnabled $true `
    -OnRemoveOnFailure "None" `
    -OnRemoveScriptedActions $onRemoveScriptedActions `
    -OnStartActiveDirectoryId 0 `
    -OnStartEnabled $true `
    -OnStartOnFailure "None" `
    -OnStartScriptedActions $onStartScriptedActions `
    -OnStopActiveDirectoryId 0 `
    -OnStopEnabled $true `
    -OnStopOnFailure "None" `
    -OnStopScriptedActions $onStopScriptedActions `
    -OnVMCreateActiveDirectoryId 0 `
    -OnVMCreateEnabled $true `
    -OnVMCreateOnFailure "None" `
    -OnVMCreateScriptedActions $onVMCreateScriptedActions
```

