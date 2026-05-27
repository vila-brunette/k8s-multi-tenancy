# Runbook — Onboarding a New Team

## Overview

This runbook walks through onboarding a new squad onto the shared EKS cluster.
The process takes approximately 15 minutes and requires platform-team access.

---

## Prerequisites

- `kubectl` configured for the target cluster
- `kustomize` installed
- Member of the `platform-sre` group
- New team's IdP group name (from Okta/Azure AD)
- New team's CI/CD service account details

---

## Step 1 — Create the tenant directory

```bash
TEAM=team-newteam
TIER=standard   # standard | large | restricted

cp -r namespaces/team-alpha namespaces/$TEAM
find namespaces/$TEAM -type f | xargs sed -i "s/team-alpha/$TEAM/g"

# Update the quota tier label and annotations
# Edit namespaces/$TEAM/namespace.yaml:
#   - tier: $TIER
#   - platform.io/team-email
#   - platform.io/slack-channel
#   - platform.io/quota-tier
#   - platform.io/onboarded  (today's date)
```

## Step 2 — Set the correct quota tier

Edit `namespaces/$TEAM/namespace.yaml` and replace the ResourceQuota values
with the appropriate tier from the table below:

| Tier | CPU Request | CPU Limit | Memory Request | Memory Limit | Pods |
|------|------------|-----------|----------------|--------------|------|
| standard | 4 | 8 | 8Gi | 16Gi | 20 |
| large | 8 | 16 | 16Gi | 32Gi | 40 |
| restricted | 2 | 4 | 4Gi | 8Gi | 10 |

## Step 3 — Add RoleBindings

Add entries to `rbac/rolebindings/tenant-rolebindings.yaml` for the new team:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: $TEAM-developers
  namespace: $TEAM
subjects:
  - kind: Group
    name: $TEAM-developers   # Must match the IdP group name exactly
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

## Step 4 — Apply via GitOps (preferred) or directly

### Via GitOps (ArgoCD)
```bash
git checkout -b onboard/$TEAM
git add namespaces/$TEAM/ rbac/rolebindings/tenant-rolebindings.yaml
git commit -m "feat: onboard $TEAM to shared cluster"
git push origin onboard/$TEAM
# Open PR → review → merge → ArgoCD syncs automatically
```

### Directly (emergency or bootstrapping)
```bash
kubectl apply -f namespaces/$TEAM/
kubectl apply -f rbac/rolebindings/tenant-rolebindings.yaml
```

## Step 5 — Create CI service account

```bash
kubectl create serviceaccount ci-deployer -n $TEAM

# If using IRSA for CI (GitHub Actions OIDC → AWS role):
kubectl annotate serviceaccount ci-deployer \
  -n $TEAM \
  eks.amazonaws.com/role-arn=arn:aws:iam::ACCOUNT_ID:role/$TEAM-ci-role
```

## Step 6 — Verify isolation

```bash
# Confirm developer cannot access other namespaces
kubectl auth can-i get pods -n team-alpha \
  --as=system:serviceaccount:$TEAM:developer
# Expected: no

# Confirm quota is active
kubectl describe resourcequota -n $TEAM

# Confirm NetworkPolicies are applied
kubectl get networkpolicy -n $TEAM

# Confirm PSA labels are set
kubectl get namespace $TEAM --show-labels | grep pod-security
```

## Step 7 — Notify the team

Send the following to the team's Slack channel (`platform.io/slack-channel`):

```
Your namespace is ready: $TEAM

Cluster context: platform-prod
Namespace: $TEAM
Quota tier: $TIER

To access:
  aws eks update-kubeconfig --name platform-prod --region us-east-1
  kubectl config set-context --current --namespace=$TEAM

Your group: $TEAM-developers (request access from IT if not already added)

Limits:
  CPU: 4 requests / 8 limits
  Memory: 8Gi requests / 16Gi limits
  Pods: 20 max

Questions: #platform-team
```

---

## Quota Exhaustion Runbook

### Symptoms
- Pods stuck in `Pending`
- `kubectl describe pod` shows `exceeded quota`
- Developer reports cannot deploy

### Investigation
```bash
kubectl describe resourcequota -n $TEAM
kubectl get pods -n $TEAM --field-selector=status.phase=Running \
  | awk 'NR>1 {print $1}' \
  | xargs -I{} kubectl get pod {} -n $TEAM \
    -o jsonpath='{.spec.containers[*].resources.requests.cpu}{"\n"}'
```

### Resolution options
1. **Temporary:** increase quota values in `namespaces/$TEAM/namespace.yaml`, apply, notify team this is temporary
2. **Permanent:** upgrade team to the next quota tier via PR
3. **Team action:** ask team to clean up unused deployments and pods

---

## Offboarding a Team

```bash
# 1. Confirm with team lead all workloads can be deleted
# 2. Back up any PVCs if needed
kubectl get pvc -n $TEAM

# 3. Delete the namespace (cascades to all resources)
kubectl delete namespace $TEAM

# 4. Remove RoleBindings from the rolebindings file
# 5. Remove tenant directory
rm -rf namespaces/$TEAM

# 6. Commit and PR
```

> ⚠️ Namespace deletion is irreversible. Always confirm with the team lead
> and check for PVCs before deleting.
