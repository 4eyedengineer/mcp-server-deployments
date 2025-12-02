# MCP Server Deployments

GitOps repository for MCP Everything Kubernetes deployments. Managed by ArgoCD.

## Repository Structure

```
mcp-server-deployments/
├── base/                    # Shared namespace resources
│   ├── kustomization.yaml   # Kustomize configuration
│   ├── namespace.yaml       # mcp-servers namespace
│   ├── resource-quota.yaml  # Namespace resource limits
│   ├── limit-range.yaml     # Per-pod resource defaults
│   └── network-policy.yaml  # Network security rules
├── servers/                 # Per-server deployments (auto-generated)
│   └── {server-id}/
│       ├── kustomization.yaml
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
└── argocd/                  # ArgoCD configuration
    ├── applicationset.yaml  # Dynamic server discovery
    └── mcp-servers-base.yaml # Base resources Application
```

## Prerequisites

### 1. Kubernetes Cluster

- Kubernetes 1.25+ with:
  - nginx-ingress controller
  - cert-manager (for TLS)
  - metrics-server (for HPA)

### 2. ArgoCD Installation

```bash
# Create ArgoCD namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD to be ready
kubectl wait --for=condition=available deployment/argocd-server -n argocd --timeout=300s

# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### 3. Repository Access

For private repositories, configure ArgoCD repository credentials:

```bash
# Using ArgoCD CLI
argocd repo add https://github.com/4eyedengineer/mcp-server-deployments.git \
  --username <github-username> \
  --password <github-pat>

# Or using Kubernetes Secret
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: mcp-deployments-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://github.com/4eyedengineer/mcp-server-deployments.git
  username: <github-username>
  password: <github-pat>
EOF
```

## Deployment

### Deploy Base Resources

```bash
# Apply the base Application
kubectl apply -f argocd/mcp-servers-base.yaml

# Verify namespace is created
kubectl get namespace mcp-servers
```

### Deploy ApplicationSet

```bash
# Apply the ApplicationSet for dynamic server discovery
kubectl apply -f argocd/applicationset.yaml

# Verify ApplicationSet is created
kubectl get applicationset -n argocd
```

### Verify Deployment

```bash
# Check ArgoCD Applications
kubectl get applications -n argocd

# Check mcp-servers namespace resources
kubectl get all -n mcp-servers

# Check resource quotas
kubectl describe resourcequota -n mcp-servers

# Check network policies
kubectl get networkpolicy -n mcp-servers
```

## GitOps Flow

1. **MCP Server Generation**: User generates MCP server via MCP Everything platform
2. **Enterprise Deployment**: Platform commits server manifests to `servers/{server-id}/`
3. **ArgoCD Detection**: ApplicationSet detects new directory
4. **Automatic Sync**: ArgoCD creates Application and deploys to cluster
5. **Health Monitoring**: ArgoCD monitors deployment health
6. **Self-Healing**: Drift is automatically corrected

```
User Request
    │
    ▼
┌────────────────────┐
│ MCP Everything     │
│ Platform           │
└─────────┬──────────┘
          │ Commit manifests
          ▼
┌────────────────────┐
│ mcp-server-        │
│ deployments repo   │
└─────────┬──────────┘
          │ Git webhook
          ▼
┌────────────────────┐
│ ArgoCD             │
│ ApplicationSet     │
└─────────┬──────────┘
          │ Auto-sync
          ▼
┌────────────────────┐
│ Kubernetes         │
│ mcp-servers ns     │
└────────────────────┘
```

## Adding a New MCP Server

The MCP Everything platform automatically generates server manifests. Manual structure:

```yaml
# servers/{server-id}/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
  - ingress.yaml
```

See [HOSTING_ARCHITECTURE.md](https://github.com/4eyedengineer/mcp-everything/blob/main/docs/HOSTING_ARCHITECTURE.md) in the main repository for manifest templates.

## Resource Limits

| Resource | Request | Limit |
|----------|---------|-------|
| CPU | 100m | 500m |
| Memory | 128Mi | 256Mi |

Namespace quota allows ~100 servers with these limits.

## Network Security

- Ingress: Only from nginx-ingress controller
- Egress: DNS + HTTPS (external APIs)
- Internal network access: Blocked

## Troubleshooting

### Application Out of Sync

```bash
# Force sync
argocd app sync mcp-{server-id}

# Check sync status
argocd app get mcp-{server-id}
```

### Deployment Not Starting

```bash
# Check events
kubectl describe deployment mcp-{server-id} -n mcp-servers

# Check pod logs
kubectl logs -l server-id={server-id} -n mcp-servers

# Check resource quota
kubectl describe resourcequota -n mcp-servers
```

### Network Issues

```bash
# Verify network policy
kubectl describe networkpolicy mcp-servers-network-policy -n mcp-servers

# Test connectivity from pod
kubectl exec -it mcp-{server-id}-xxx -n mcp-servers -- curl -v https://api.example.com
```

## Related Documentation

- [MCP Everything Architecture](https://github.com/4eyedengineer/mcp-everything/blob/main/ARCHITECTURE.md)
- [Hosting Architecture](https://github.com/4eyedengineer/mcp-everything/blob/main/docs/HOSTING_ARCHITECTURE.md)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Kustomize Documentation](https://kustomize.io/)

## License

MIT License - See LICENSE file
