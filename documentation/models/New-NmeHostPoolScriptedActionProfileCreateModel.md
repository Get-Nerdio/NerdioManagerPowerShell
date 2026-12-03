# New-NmeHostPoolScriptedActionProfileCreateModel

Create an in-memory object for HostPoolScriptedActionProfileCreate.

**Output Type:** `HostPoolScriptedActionProfileCreate`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Configurations | [IHostPoolScriptedActionProfileConfigurationsCreate](New-NmeHostPoolScriptedActionProfileConfigurationsCreateModel.md) | Yes |  |
| Name | String | Yes |  |
| Description | String | No |  |

## Usage

```powershell
$onHostCreateScriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$configurations = New-NmeHostPoolScriptedActionProfileConfigurationsCreateModel `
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
$model = New-NmeHostPoolScriptedActionProfileCreateModel `
    -Configurations $configurations `
    -Name "<Name>"
```

