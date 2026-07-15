# EKS Basic (Terraform)

This repository provisions a basic Amazon EKS cluster and VPC for learning.

Resource names are automatically prefixed using your current AWS identity (derived from your IAM ARN), so different users can apply the same code without name collisions.

## Repository structure

```
.
├── backend.tf        # S3 remote state backend (update before first apply)
├── provider.tf       # AWS provider + region config
├── data.tf           # Data sources (caller identity for name prefixing, AZs)
├── main.tf           # VPC + EKS cluster + node group + addons
├── output.tf         # Cluster outputs
├── sample-apps/
│   ├── postgres/     # Bitnami PostgreSQL Helm workload
│   └── wordpress/    # Bitnami WordPress Helm workload
└── .terraform.lock.hcl
```

## What this creates

- VPC (CIDR `172.31.0.0/16`) with public and private subnets
- Single NAT gateway
- EKS cluster (`1.35`) with public endpoint enabled
- One managed node group (`t3.micro`, desired size `3`)
- Core EKS addons (`coredns`, `kube-proxy`, `vpc-cni`, `eks-pod-identity-agent`)

> [!NOTE]
> The Kubernetes version is set to `1.35` in `main.tf`. Confirm this version is
> available in EKS for your target region before applying — if EKS does not yet
> offer it, `terraform apply` will fail. Adjust `kubernetes_version` in `main.tf`
> to a supported version if needed.

## Prerequisites

- Terraform `>= 1.15.0` (recommended)
- AWS account and IAM permissions to create EKS, EC2, IAM, and VPC resources
- AWS credentials configured locally (for example via AWS CLI profile/env vars)
- `kubectl` and `helm` (for sample app deployment)

## Configure before first apply

1. Update Terraform backend in `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket = ""               # Update accordingly
    key    = "<name>.tfstate" # Update accordingly
    region = ""               # Update accordingly
  }
}
```

2. If you want to deploy to a different AWS region, update `region` in `provider.tf`.

The default region is `ap-southeast-1` in `provider.tf`.

## Deploy

```bash
terraform init
terraform plan
terraform apply
```

## Connect to the cluster

After apply, configure kubeconfig using the same region that is set in `provider.tf` (default `ap-southeast-1`):

```bash
aws eks update-kubeconfig \
  --region ap-southeast-1 \
  --name "$(terraform output -raw cluster_name)"
```

Quick verification:

```bash
kubectl get nodes
kubectl get ns
```

## Sample apps

Two sample Helm workloads are included under `sample-apps/`.

### PostgreSQL

```bash
cd sample-apps/postgres
bash init.sh
```

Notes:
- Uses Bitnami PostgreSQL chart `16.7.21`
- Deployed to namespace `postgres`
- Persistence is disabled in `values.yaml` (data is not durable)
- Credentials in `values.yaml` are example/plaintext values; change them before any real usage

### WordPress

```bash
cd sample-apps/wordpress
bash init.sh
```

Notes:
- Uses Bitnami WordPress chart `25.0.5`
- Deployed to namespace `wordpress`
- Persistence is disabled for both WordPress and MariaDB in `values.yaml`

## Outputs

- `cluster_name`
- `cluster_endpoint` (without `https://`)

Show outputs:

```bash
terraform output
```

## Destroy

```bash
terraform destroy
```

If you deployed sample apps, uninstall them first to speed up cleanup:

```bash
helm uninstall postgres -n postgres
helm uninstall wordpress -n wordpress
```

## Cost awareness

This deploys billable AWS resources that accrue charges even while idle:

- EKS control plane (~$0.10/hr per cluster)
- NAT gateway (hourly charge plus data processing)
- 3x `t3.micro` EC2 instances plus their EBS volumes

Run `terraform destroy` when you are done to avoid ongoing charges.

## Troubleshooting

- **`terraform apply` fails on the EKS cluster version**: The requested
  `kubernetes_version` in `main.tf` may not be available in your region. Set it
  to a supported EKS version.
- **Backend init errors**: Ensure the S3 `bucket`, `key`, and `region` in
  `backend.tf` are filled in and the bucket exists before running `terraform init`.
- **`kubectl` returns `Unauthorized` / `couldn't get current server API group`**:
  Re-run `aws eks update-kubeconfig` with the correct region and cluster name,
  and confirm your AWS credentials map to an identity with cluster access.
- **AccessDenied during apply**: Your IAM identity needs permissions to create
  EKS, EC2, IAM, and VPC resources.
- **Nodes not `Ready`**: Give the managed node group a few minutes to join, then
  check `kubectl get nodes` and the node group status in the EKS console.

## Learning-only warning

This setup is intentionally minimal for learning and experimentation.

- It is not production hardened.
- Sample chart values include insecure defaults and no persistent storage.
- Review and secure IAM, networking, secrets, storage, and ingress settings before any real workload.
