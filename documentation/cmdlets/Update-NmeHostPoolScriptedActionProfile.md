# Update-NmeHostPoolScriptedActionProfile

**Endpoint:** `PATCH /api/v1/hostpool-scripted-action-profiles/{id}`

## Description

Partially update hostpool shared scripted action profile

**Output Type:** `IResponseWithJobAndHostPoolScriptedActionProfile`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Id | Int32 | Yes |  |
| Configurations | [IHostPoolScriptedActionProfileConfigurationsUpdate](../models/New-NmeHostPoolScriptedActionProfileConfigurationsUpdateModel.md) | No |  |
| Description | String | No |  |
| Name | String | No |  |

## Examples

```powershell
Update-NmeHostPoolScriptedActionProfile -Id 0
```

