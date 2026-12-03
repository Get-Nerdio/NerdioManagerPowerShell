# New-NmeHostPoolScriptedActionProfileUpdateModel

Create an in-memory object for HostPoolScriptedActionProfileUpdate.

**Output Type:** `HostPoolScriptedActionProfileUpdate`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Configurations | [IHostPoolScriptedActionProfileConfigurationsUpdate](New-NmeHostPoolScriptedActionProfileConfigurationsUpdateModel.md) | No |  |
| Description | String | No |  |
| Name | String | No |  |

## Usage

```powershell
$onHostCreateScriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$configurations = New-NmeHostPoolScriptedActionProfileConfigurationsUpdateModel `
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
$model = New-NmeHostPoolScriptedActionProfileUpdateModel `
    -Configurations $configurations `
    -Description "<Description>" `
    -Name "<Name>"
```

