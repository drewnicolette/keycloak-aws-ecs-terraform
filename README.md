# Keycloak on AWS (Terraform + ECS Fargate)

This deploys Keycloak behind an HTTPS ALB in us-east-1, running on ECS Fargate with RDS Postgres and Route53 DNS. A custom Docker image is built from `keycloak/Dockerfile` and pushed to ECR.

## Prerequisites
- AWS CLI v2 configured (`aws configure`) with access to us-east-1
- Terraform >= 1.6
- Docker with Buildx (to build linux/amd64 image from macOS)
- A Route53 hosted zone for the parent domain you control (set via `parent_domain`)

## Configuration
Edit `infra/terraform.tfvars` as needed:
- `project` (default: keycloak)
- `environment` (default: development)
- `region` (default: us-east-1)
- `parent_domain` (e.g., 891377131917.realhandsonlabs.net)
- `vpc_cidr` (default: 10.1.0.0/16)
- `db_name`, `db_username`, `db_password`
- `keycloak_admin_username`, `keycloak_admin_password`

The Keycloak task uses these env vars and Secrets Manager entries. Hostname is `${project}.${workspace}.${parent_domain}`.

Remote state backend is S3 + DynamoDB (bucket/table expected to exist; already bootstrapped in this repo’s workflow).

## Build and push Keycloak image
```
# ECR repo (one-time)
aws ecr describe-repositories --repository-names keycloak --region us-east-1 || \
  aws ecr create-repository --repository-name keycloak --image-scanning-configuration scanOnPush=true --region us-east-1

# ECR login
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin $(aws sts get-caller-identity --query 'Account' --output text).dkr.ecr.us-east-1.amazonaws.com

# Build and push image (amd64)
cd keycloak
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
docker buildx build --platform linux/amd64 -t $ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/keycloak:latest --push .
```

## Deploy
```
cd infra
terraform init -upgrade
terraform workspace select development || terraform workspace new development
terraform apply -auto-approve
```
Outputs include the ALB DNS and delegated subdomain. DNS may take a few minutes to propagate.

- Keycloak URL: https://keycloak.<workspace>.<parent_domain>
- Admin console: https://keycloak.<workspace>.<parent_domain>/admin

## Tear down
```
cd infra
terraform destroy -auto-approve
```
Notes:
- RDS deletion protection is disabled to allow destroy
- If Secrets Manager complains about an existing name scheduled for deletion, restore it first:
```
aws secretsmanager restore-secret \
  --secret-id keycloak-<workspace>-keycloak-admin-8f412c8df6212c366640563fd0d298bb \
  --region us-east-1
```
Then re-run `terraform destroy`.

## Re-deploy
Repeat the Deploy section. If you changed the image, rebuild and push it beforehand.

## Troubleshooting
- 502 from ALB: wait for targets to become healthy; ensure Keycloak is listening on HTTP:8080 (this repo enables KC_HTTP_ENABLED and disables HTTPS in the container, with ALB handling TLS).
- Image pull errors: verify ECR image exists and task definition references `.../keycloak:latest`.
- DNS: verify Route53 NS delegation from `parent_domain` to the created subdomain.