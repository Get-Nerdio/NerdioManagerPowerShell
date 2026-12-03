# Get-NmeWorkspace

**Category:** Workspace

**Endpoint:** `GET /api/v1/workspace`

**Endpoint:** `GET /api/v1/workspace/{subscriptionId}/{resourceGroup}/{workspaceName}`

## Description

Lists all managed workspaces

Get ARM workspace

### Notes
- Workspace is considered **managed** if it has at least 1 user assigned
- User assignments can be managed on Users and Roles page

**Output Type:** `IArmWorkspace`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| ResourceGroup | String | Yes |  |
| SubscriptionId | String | Yes |  |
| WorkspaceName | String | Yes |  |

## Examples

### Example 1: GET /api/v1/workspace

```powershell
Get-NmeWorkspace
```

### Example 2: GET /api/v1/workspace/{subscriptionId}/{resourceGroup}/{workspaceName}

```powershell
Get-NmeWorkspace `
    -ResourceGroup "<ResourceGroup>" `
    -SubscriptionId "<SubscriptionId>" `
    -WorkspaceName "<WorkspaceName>"
```

