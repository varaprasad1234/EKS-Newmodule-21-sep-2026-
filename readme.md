# AI Platform Stack – Project Structure & Operations Guide

## 1. Project Directory Structure

The following directory contains Terraform configurations, Kubernetes manifests, Helm values, operational scripts, and documentation for deploying and managing the AI Platform Stack on AWS EKS.

```text
AI-Platform-Stack/
│
├── acm.tf                       # AWS Certificate Manager configuration
├── alb-controller.tf            # AWS Load Balancer Controller Helm deployment
├── alb.md                       # ALB configuration and troubleshooting guide
├── clean.sh                     # Environment cleanup script
├── demo-app.tf                  # Demo application deployment
├── eks.tf                       # Amazon EKS cluster configuration
├── eks.tf_org                   # Original EKS Terraform configuration backup
│
├── external-dns-irsa.tf         # External DNS IAM role and IRSA configuration
├── external-dns.tf              # External DNS Helm deployment
├── external-dns.tf-org-sep-27   # Original External DNS configuration backup
│
├── grafana-ingress.yaml         # Grafana Kubernetes Ingress configuration
├── ingress-routes.tf            # Application ingress and routing configuration
├── irsa.tf                      # IAM Roles for Service Accounts configuration
│
├── kong-ingress.tf              # Kong ingress configuration
├── kong-manager-ingress.yaml    # Kong Manager Ingress configuration
├── kong-url-check.txt           # Kong endpoint validation reference
├── kong.tf                      # Kong Gateway Helm deployment
│
├── langfuse.tf                  # Langfuse deployment configuration
│
├── loki-values.yaml             # Loki Helm custom values
├── obserability_test.sh         # Observability validation script
├── obserability.md              # Observability documentation
├── observability.tf             # Prometheus, Grafana, Loki, Tempo and OTel
├── observability.tf_org         # Original observability configuration backup
├── otel-values.yaml             # OpenTelemetry Collector Helm values
│
├── outputs.tf                   # Terraform output definitions
├── pass.sh                      # Utility script (review before use)
├── platformguid.md              # Platform implementation guide
├── providers-k8s.tf             # Kubernetes and Helm provider configuration
├── rds.tf                       # Amazon RDS configuration
├── readme.md                    # Project overview and instructions
├── route53-alias.tf             # Route 53 DNS alias configuration
├── route53-alias.tf_org         # Original Route 53 configuration backup
├── storage.tf                   # Kubernetes storage configuration
├── variables.tf                 # Terraform input variables
├── versions.tf                  # Terraform and provider versions
├── vpc.tf                       # AWS VPC and networking configuration
│
├── terraform.tfstate            # Terraform state file (sensitive)
└── terraform.tfstate.backup     # Terraform state backup (sensitive)
```

> **Note:** Files ending in `_org` or containing original dates are backup configurations. Review them before reusing them. Do not commit Terraform state files, passwords, or credentials to GitHub.

---

## 2. Connect to the Amazon EKS Cluster

Update your local Kubernetes configuration to connect to the EKS cluster.

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name kong-platform
```

Verify cluster connectivity:

```bash
kubectl get nodes
```

Check Kubernetes system pods:

```bash
kubectl get pods -n kube-system
```

---

## 3. Retrieve Grafana Admin Password

Grafana credentials are stored in a Kubernetes Secret.

Retrieve the Grafana admin password:

```bash
kubectl get secret -n observability prometheus-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode
echo
```

Retrieve the Grafana username:

```text
admin
```

**Security:** Do not store the decoded password in GitHub repositories or public documentation.

---

## 4. Verify Kong Gateway Connectivity

After deploying Kong Gateway and configuring the AWS Load Balancer, verify that the application is reachable.

### Kong Load Balancer Endpoint

```bash
curl -k \
  https://k8s-kong-kongprox-3da0bd1df7-1210600505.us-east-1.elb.amazonaws.com \
  -H "Host: app.381491852311.realhandsonlabs.net"
```

This command:

- Connects to the Kong Gateway AWS Load Balancer.
- Uses the specified HTTP Host header.
- Tests whether Kong correctly routes traffic to the application.
- Helps validate the ingress and routing configuration.

> **Important:** The AWS Load Balancer hostname and application domain above are environment-specific. Replace them when deploying into a different AWS account or environment.

---

## 5. DNS Troubleshooting and Validation

DNS propagation and caching can affect application accessibility immediately after creating Route 53 records.

### 5.1 Understand DNS Propagation

Remember these important points:

1. **DNS propagation takes time:** Newly created DNS records may take a few minutes to become visible through recursive DNS resolvers.
2. **Negative DNS caching:** If a DNS name is queried before its record exists, the resolver may temporarily cache the negative response.
3. **Avoid checking too early:** Allow time for DNS records to become available before troubleshooting application connectivity.

### 5.2 Retrieve Route 53 Nameservers

Use the following command to retrieve the authoritative nameservers associated with your hosted zone.

```bash
aws route53 get-hosted-zone \
  --id Z082065524TDULAP5U3EQ \
  --query 'DelegationSet.NameServers' \
  --output text
```

### 5.3 Query DNS Directly

To bypass your normal recursive DNS resolver, query one of the authoritative Route 53 nameservers directly.

```bash
nslookup app.381491852311.realhandsonlabs.net <nameserver>
```

Replace `<nameserver>` with one of the nameservers returned by the previous command.

This helps determine whether the DNS record exists in the authoritative hosted zone.

### 5.4 Flush Local DNS Cache

If your local machine has cached an earlier DNS response, flush the DNS cache.

**macOS:**

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

**Linux (systemd):**

```bash
sudo resolvectl flush-caches
```

---

## 6. Key Takeaways

These are important lessons from the AWS EKS, Kong Gateway, and Route 53 deployment.

| Component | Important Takeaway |
|---|---|
| Amazon EKS | Always verify cluster connectivity before performing Kubernetes operations. |
| AWS Load Balancer Controller | Ensure the controller and its admission webhook are healthy before deploying dependent resources. |
| Kong Gateway | Validate the load balancer endpoint and Host header routing. |
| Route 53 | Allow time for DNS propagation after creating records. |
| DNS Caching | Negative caching can temporarily return NXDOMAIN even after a record is created. |
| DNS Troubleshooting | Query authoritative nameservers directly to validate DNS records. |
| Grafana | Retrieve credentials securely from Kubernetes Secrets. |
| Terraform | Keep configuration backups, but avoid committing state files and secrets to GitHub. |

### Final Observation

During this deployment, the Route 53 DNS record was created successfully. The application connectivity issue was caused by DNS propagation and resolver caching rather than an incorrect Terraform configuration.

**Lesson learned:** Before modifying Terraform or redeploying infrastructure, validate the DNS record directly against the authoritative nameservers. This helps distinguish infrastructure configuration problems from DNS resolution and caching issues.
