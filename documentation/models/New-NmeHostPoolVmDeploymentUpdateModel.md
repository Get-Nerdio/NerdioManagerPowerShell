# New-NmeHostPoolVmDeploymentUpdateModel

Create an in-memory object for HostPoolVmDeploymentUpdate.

**Output Type:** `HostPoolVmDeploymentUpdate`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| AlwaysPromptForPassword | Boolean | No |  |
| ApplicationSecurityGroupIds | Object | No |  |
| BootDiagEnabled | Boolean | No |  |
| BootDiagStorageAccountsIds | Object | No |  |
| CapacityReservationGroupsIds | Object | No |  |
| ComplianceEnforcement | String | No | Values: `None`, `CompliancePoliciesOnly`, `AllIntunePolicies` |
| ComplianceTimeout | Int32 | No |  |
| ConfidentialDiskEncryption | Boolean | No |  |
| DedicatedHostGroupId | String | No |  |
| DedicatedHostId | String | No |  |
| DiskEncryptionSetsIds | Object | No |  |
| EnableAppvClientService | Boolean | No |  |
| EnableHevc | Boolean | No |  |
| EnableTimezoneRedirection | Boolean | No |  |
| EnableVMDeallocation | Boolean | No |  |
| EncryptionAtHost | Boolean | No |  |
| EntraDeviceTimeoutInMinutes | Int32 | No |  |
| EntraIdGroups | Object | No |  |
| ForceVMRestart | Boolean | No |  |
| InstallCertificates | Boolean | No |  |
| InstallGpuDrivers | Boolean | No |  |
| IntegrityMonitoring | Boolean | No |  |
| IsAcceleratedNetworkingEnabled | Boolean | No |  |
| IsShadowUsersEnabled | Boolean | No |  |
| PatchOrchestration | String | No | Values: `Default`, `Manual`, `AutomaticByOS`, `AutomaticByPlatform` |
| PreferredDiskControllerType | String | No | Values: `SCSI`, `NVMe` |
| ProximityPlacementGroupIds | Object | No |  |
| RdpShortpath | String | No | Values: `DoNothing`, `ForceEnable`, `ForceDisable` |
| RunAppPolicies | Boolean | No |  |
| ScriptedActions | [IHostPoolScriptedActions](New-NmeHostPoolScriptedActionsModel.md) | No |  |
| SecureBootEnabled | Boolean | No |  |
| SecurityType | String | No | Values: `None`, `TrustedLaunch`, `Confidential` |
| ShadowUserAssignments | [IHostPoolAssignment[]](New-NmeHostPoolAssignmentModel.md) | No | Pass as array. |
| UseAvailabilityZones | Boolean | No |  |
| UseDedicatedHosts | Boolean | No |  |
| UserAssignedIdentityIds | Object | No |  |
| VMTimezone | String | No |  |
| VTpmEnabled | Boolean | No |  |
| WatermarkingEnabled | Boolean | No |  |
| WatermarkingHeightFactor | Int32 | No |  |
| WatermarkingOpacity | Int32 | No |  |
| WatermarkingScale | Int32 | No |  |
| WatermarkingWidthFactor | Int32 | No |  |

## Usage

```powershell
$onCreateScriptedActions = New-NmeScriptedActionOptionModel `
    -GroupParams @{} `
    -Id 0 `
    -Params @{} `
    -Type "Action"
$scriptedActions = New-NmeHostPoolScriptedActionsModel `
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
$shadowUserAssignments = New-NmeHostPoolAssignmentModel `
    -ObjectId "<ObjectId>" `
    -ObjectType "User"
$model = New-NmeHostPoolVmDeploymentUpdateModel `
    -AlwaysPromptForPassword $true `
    -ApplicationSecurityGroupIds "<ApplicationSecurityGroupIds>" `
    -BootDiagEnabled $true `
    -BootDiagStorageAccountsIds "<BootDiagStorageAccountsIds>" `
    -CapacityReservationGroupsIds "<CapacityReservationGroupsIds>" `
    -ComplianceEnforcement "None" `
    -ComplianceTimeout 0 `
    -ConfidentialDiskEncryption $true `
    -DedicatedHostGroupId "<DedicatedHostGroupId>" `
    -DedicatedHostId "<DedicatedHostId>" `
    -DiskEncryptionSetsIds "<DiskEncryptionSetsIds>" `
    -EnableAppvClientService $true `
    -EnableHevc $true `
    -EnableTimezoneRedirection $true `
    -EnableVMDeallocation $true `
    -EncryptionAtHost $true `
    -EntraDeviceTimeoutInMinutes 0 `
    -EntraIdGroups "<EntraIdGroups>" `
    -ForceVMRestart $true `
    -InstallCertificates $true `
    -InstallGpuDrivers $true `
    -IntegrityMonitoring $true `
    -IsAcceleratedNetworkingEnabled $true `
    -IsShadowUsersEnabled $true `
    -PatchOrchestration "Default" `
    -PreferredDiskControllerType "SCSI" `
    -ProximityPlacementGroupIds "<ProximityPlacementGroupIds>" `
    -RdpShortpath "DoNothing" `
    -RunAppPolicies $true `
    -ScriptedActions $scriptedActions `
    -SecureBootEnabled $true `
    -SecurityType "None" `
    -ShadowUserAssignments $shadowUserAssignments `
    -UseAvailabilityZones $true `
    -UseDedicatedHosts $true `
    -UserAssignedIdentityIds "<UserAssignedIdentityIds>" `
    -VMTimezone "<VMTimezone>" `
    -VTpmEnabled $true `
    -WatermarkingEnabled $true `
    -WatermarkingHeightFactor 0 `
    -WatermarkingOpacity 0 `
    -WatermarkingScale 0 `
    -WatermarkingWidthFactor 0
```

