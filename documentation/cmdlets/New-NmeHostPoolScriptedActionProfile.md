# New-NmeHostPoolScriptedActionProfile

**Endpoint:** `POST /api/v1/hostpool-scripted-action-profiles`

## Description

Create hostpool shared scripted action profile

**Output Type:** `IResponseWithJobAndHostPoolScriptedActionProfile`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Configurations | [IHostPoolScriptedActionProfileConfigurationsCreate](../models/New-NmeHostPoolScriptedActionProfileConfigurationsCreateModel.md) | Yes |  |
| Name | String | Yes |  |
| Description | String | No |  |

## Examples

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
New-NmeHostPoolScriptedActionProfile `
    -Configurations $configurations `
    -Name "<Name>"
```

