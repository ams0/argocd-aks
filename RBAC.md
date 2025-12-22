# ArgoCD Entra ID Integration

The goal is to setup ArgoCD with Entra ID (Azure Active Directory) integration for read-only access to the dashboard using OIDC authentication with Workload Identity.

## Overview

This configuration enables:
- **OIDC Authentication**: Users authenticate via Azure Entra ID
- **Workload Identity**: ArgoCD uses Azure Workload Identity for secure authentication
- **Role-Based Access Control (RBAC)**: Fine-grained permissions based on Entra ID group membership
- **Default Read-Only Access**: All authenticated users get read-only access by default
- **Group-Based Roles**: Specific Entra ID groups can be assigned elevated permissions

## Architecture

```
User → Entra ID (OIDC) → ArgoCD Server → RBAC Policy → Resources
```

## Prerequisites

- AKS cluster with `--enable-oidc-issuer` and `--enable-workload-identity` enabled
- Entra ID application registration configured for OIDC ([reference](https://learn.microsoft.com/en-us/azure/aks/workload-identity-deploy-cluster?))
- ArgoCD deployed in the `argocd` namespace
- Appropriate Entra ID group created for ArgoCD access

## Configuration Components

### 1. OIDC Configuration (argocd-cm)

File: [configs/argocd-cm.yaml](configs/argocd-cm.yaml)

```yaml
apiVersion: v1
data:
  oidc.config: |
    name: Azure
    issuer: https://login.microsoftonline.com/2f88d75e-5ed4-41c4-9556-e627fd1ee262/v2.0
    clientID: cf780818-c97f-4717-9a02-af4dee37ae09
    azure:
      useWorkloadIdentity: true
    requestedIDTokenClaims:
      groups:
        essential: true
        value: "ApplicationGroup"
    requestedScopes:
      - openid
      - profile
      - email
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
```

**Key Parameters:**
- `issuer`: Azure Entra ID tenant-specific issuer URL
- `clientID`: Application (client) ID from Entra ID app registration
- `useWorkloadIdentity: true`: Enables Azure Workload Identity authentication
- `requestedIDTokenClaims.groups`: Includes group membership in the ID token
- `requestedScopes`: OAuth2 scopes for user profile information

### 2. RBAC Configuration (argocd-rbac-cm)

File: [configs/argocd-rbac-cm.yaml](configs/argocd-rbac-cm.yaml)

```yaml
apiVersion: v1
data:
  policy.csv: |
    p, role:org-admin, applications, *, */*, allow
    p, role:org-admin, clusters, get, *, allow
    p, role:org-admin, repositories, get, *, allow
    p, role:org-admin, repositories, create, *, allow
    p, role:org-admin, repositories, update, *, allow
    p, role:org-admin, repositories, delete, *, allow
    g, "5df657f0-90e9-4bae-9334-04ae93f8dc6c", role:readonly
  policy.default: role:readonly
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
```

**RBAC Policy Explanation:**

#### Default Policy
```yaml
policy.default: role:readonly
```
All authenticated users are assigned the `readonly` role by default.

#### Role Definitions

**role:org-admin** - Full administrative access:
- `p, role:org-admin, applications, *, */*, allow` - All operations on all applications
- `p, role:org-admin, clusters, get, *, allow` - View all clusters
- `p, role:org-admin, repositories, get, *, allow` - View all repositories
- `p, role:org-admin, repositories, create, *, allow` - Create repositories
- `p, role:org-admin, repositories, update, *, allow` - Update repositories
- `p, role:org-admin, repositories, delete, *, allow` - Delete repositories

#### Group Mappings
```csv
g, "5df657f0-90e9-4bae-9334-04ae93f8dc6c", role:readonly
```
Maps Entra ID group (by Object ID) to the `readonly` role.

**Format**: `g, <entra-id-group-object-id>, <role-name>`

### 3. ArgoCD Extension Configuration

File: [argocd-config.json](argocd-config.json)

```json
{
  "deployWithHighAvailability": false,
  "namespaceInstall": false,
  "config-maps": {
    "argocd-rbac-cm": {
      "data": {
        "application.namespaces": "argocd,default,apim",
        "server.insecure": "true"
      }
    }
  }
}
```

**Key Settings:**
- `application.namespaces`: Namespaces where ArgoCD can manage applications
- `server.insecure: "true"`: Runs ArgoCD without TLS (TLS termination handled by Istio Gateway)

## Setup Instructions

### Step 1: Create Entra ID App Registration

1. Navigate to Azure Portal → Entra ID → App Registrations
2. Click "New registration"
3. Configure:
   - **Name**: ArgoCD OIDC
   - **Redirect URI**: `https://argo.ingress.cloudnative.computer/auth/callback`
   - **Supported account types**: Single tenant

4. After creation, note the:
   - **Application (client) ID**: Use as `clientID` in OIDC config
   - **Directory (tenant) ID**: Use in `issuer` URL

### Step 2: Configure Token Claims

1. In the app registration, go to **Token configuration**
2. Add optional claim for ID tokens:
   - Claim: `groups`
   - Check "Microsoft Graph permissions" if prompted

### Step 3: Create Entra ID Group

1. Navigate to Entra ID → Groups
2. Create a new security group:
   - **Name**: ArgoCD Users (or similar)
   - **Type**: Security
3. Note the **Object ID** - use this in the RBAC group mapping

### Step 4: Add Users to Group

1. Open the created group
2. Go to **Members** → **Add members**
3. Add users who should have ArgoCD access

### Step 5: Update OIDC Configuration

Apply the OIDC configuration to ArgoCD:

```bash
kubectl apply -f configs/argocd-cm.yaml
```

Replace the following in [configs/argocd-cm.yaml](configs/argocd-cm.yaml):
- `2f88d75e-5ed4-41c4-9556-e627fd1ee262` → Your tenant ID
- `cf780818-c97f-4717-9a02-af4dee37ae09` → Your application (client) ID

### Step 6: Update RBAC Configuration

Apply the RBAC configuration:

```bash
kubectl apply -f configs/argocd-rbac-cm.yaml
```

Update the group mapping in [configs/argocd-rbac-cm.yaml](configs/argocd-rbac-cm.yaml):
- `5df657f0-90e9-4bae-9334-04ae93f8dc6c` → Your Entra ID group Object ID

### Step 7: Restart ArgoCD Server

Restart the ArgoCD server to apply changes:

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

### Step 8: Verify Configuration

1. Open ArgoCD: `https://argo.ingress.cloudnative.computer`
2. Click "LOG IN VIA AZURE"
3. Authenticate with your Entra ID credentials
4. Verify you have read-only access

## RBAC Policy Format

ArgoCD uses Casbin for RBAC policies. The format is:

```
p, <role/user>, <resource>, <action>, <object>, <effect>
g, <user/group>, <role>
```

### Permission (p) Rules

```csv
p, role:org-admin, applications, *, */*, allow
```
- `role:org-admin`: The role or user
- `applications`: Resource type (applications, clusters, repositories, etc.)
- `*`: Action (get, create, update, delete, sync, override, or `*` for all)
- `*/*`: Object (project/name pattern, or `*/*` for all)
- `allow`: Effect (allow or deny)

### Group (g) Rules

```csv
g, "5df657f0-90e9-4bae-9334-04ae93f8dc6c", role:readonly
```
- First parameter: Entra ID group Object ID (must be in quotes)
- Second parameter: Role to assign

## Available Built-in Roles

ArgoCD provides built-in roles:

- **role:readonly**: Read-only access to all ArgoCD resources
- **role:admin**: Full access to all ArgoCD resources

## Custom Role Examples

### Developer Role (Limited Access)

```csv
p, role:developer, applications, get, */*, allow
p, role:developer, applications, sync, */*, allow
p, role:developer, repositories, get, *, allow
g, "<entra-id-group-id>", role:developer
```

### Project Admin Role (Project-Specific)

```csv
p, role:project-admin, applications, *, myproject/*, allow
p, role:project-admin, repositories, get, *, allow
g, "<entra-id-group-id>", role:project-admin
```

## Troubleshooting

### 1. Unable to Login

**Check OIDC Configuration:**
```bash
kubectl get configmap argocd-cm -n argocd -o yaml
```

**Verify redirect URI** matches: `https://argo.ingress.cloudnative.computer/auth/callback`

### 2. Groups Not Appearing

**Check ID token claims:**
- Ensure "groups" claim is added in Entra ID app registration
- Verify `requestedIDTokenClaims.groups.essential: true` in OIDC config

**Check group membership:**
```bash
# View current user's groups in ArgoCD
kubectl logs -n argocd deployment/argocd-server | grep groups
```

### 3. Incorrect Permissions

**Verify RBAC configuration:**
```bash
kubectl get configmap argocd-rbac-cm -n argocd -o yaml
```

**Test specific permission:**
```bash
# Check if a user has access
argocd account can-i sync applications '*'
```

### 4. Changes Not Applied

**Restart ArgoCD server:**
```bash
kubectl rollout restart deployment argocd-server -n argocd
kubectl rollout status deployment argocd-server -n argocd
```

### 5. View ArgoCD Logs

```bash
kubectl logs -n argocd deployment/argocd-server --tail=100
```

### 6. Common Errors

**"Failed to query provider"**
- Check client ID and tenant ID are correct
- Verify network connectivity to `login.microsoftonline.com`

**"User does not have access to this application"**
- User may not be assigned to the Entra ID application
- In Azure Portal → App Registration → Enterprise Application → Users and groups → Assign users

**"insufficient privileges"**
- Check RBAC policy.csv configuration
- Verify group mapping is correct (use Object ID, not group name)

## Security Best Practices

1. **Use Groups, Not Individual Users**: Map roles to Entra ID groups rather than individual users
2. **Principle of Least Privilege**: Start with read-only access and grant additional permissions as needed
3. **Regular Audits**: Periodically review group memberships and RBAC policies
4. **Separation of Duties**: Create different groups for different permission levels
5. **Secure Secrets**: Ensure OIDC client secrets (if used) are stored securely in Azure Key Vault

## Monitoring and Auditing

### View Login Events

```bash
kubectl logs -n argocd deployment/argocd-server | grep "auth"
```

### View RBAC Decisions

```bash
kubectl logs -n argocd deployment/argocd-server | grep "rbac"
```

### Export Current RBAC Policy

```bash
kubectl get configmap argocd-rbac-cm -n argocd -o jsonpath='{.data.policy\.csv}'
```

## Advanced Configuration

### Multiple Group Mappings

```csv
g, "group-id-1", role:readonly
g, "group-id-2", role:developer
g, "group-id-3", role:admin
```

### Application-Level Permissions

```csv
# Allow group to manage only specific applications
p, role:app-team-a, applications, *, team-a/*, allow
g, "team-a-group-id", role:app-team-a
```

### Project-Based RBAC

```csv
# Restrict access to specific projects
p, role:project-viewer, applications, get, project-name/*, allow
p, role:project-deployer, applications, sync, project-name/*, allow
g, "viewer-group-id", role:project-viewer
g, "deployer-group-id", role:project-deployer
```

## References

- [ArgoCD RBAC Documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [ArgoCD SSO Documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)
- [Azure Workload Identity](https://azure.github.io/azure-workload-identity/)
- [Casbin RBAC Model](https://casbin.org/docs/rbac)
- [Microsoft Entra ID OIDC](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc)

## Summary

This configuration provides:
- ✅ Secure authentication via Entra ID OIDC
- ✅ Azure Workload Identity integration
- ✅ Default read-only access for all authenticated users
- ✅ Group-based role assignment
- ✅ Flexible RBAC policies using Casbin
- ✅ TLS-secured access via Istio Gateway

All users who authenticate via Entra ID will have read-only access to the ArgoCD dashboard by default. Additional permissions can be granted by adding users to specific Entra ID groups mapped to elevated roles.
