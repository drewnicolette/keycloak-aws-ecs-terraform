# Terraform Infrastructure Overview

This directory provisions a complete Keycloak stack on AWS in us-east-1 using Terraform. Below is a detailed explanation of each file and the resources it manages, along with design notes.

## File-by-file

### main.tf
- Declares the AWS provider and sets its region to `var.region`.

### state.tf
- Locks provider version (`hashicorp/aws` ~> 5.82.2).
- Configures the Terraform backend to use an S3 bucket and DynamoDB table for state and locking:
  - `bucket`: `keycloak-terraform-state-891377131917-us-east-1`
  - `key`: `state/terraform.tfstate`
  - `region`: `us-east-1`
  - `dynamodb_table`: `keycloak-terraform-state`
- Note: The bucket/table are created once outside Terraform in this repo's workflow.

### variables.tf and terraform.tfvars
- Declares and assigns values for all input variables:
  - `project`, `environment`, `region`, `parent_domain`, `vpc_cidr`
  - Database: `db_name`, `db_username`, `db_password`
  - Keycloak admin: `keycloak_admin_username`, `keycloak_admin_password`
- These are interpolated throughout the config for naming, tags, and resource settings.

### data.tf
- Data sources used across the config:
  - `aws_availability_zones.available`: list of AZ names in region.
  - `aws_iam_policy_document.assume_role_policy`: trust policy document for task role.
  - `aws_ecs_task_definition.keycloak`: looks up the active task definition family to wire into ECS Service updates.
  - `aws_caller_identity.current`: account ID used in various ARNs and ECR image path.
  - `aws_route53_zone.parent_zone`: the parent Route53 hosted zone (`var.parent_domain`).

### vpc.tf
- Core networking:
  - `aws_vpc.keycloak`: Dedicated VPC with DNS support and hostnames enabled.
  - Public subnets: one per AZ (mapPublicIpOnLaunch=true) for ALB.
  - Private subnets: one per AZ for ECS tasks and RDS.
  - `aws_internet_gateway.public_igw`: Internet gateway for the VPC.
  - Route tables and associations for public/private subnets.
  - DB subnet groups for both public and private subnets (RDS uses the private group).
- VPC endpoints for private egress from ECS (no public IPs on tasks):
  - `ecr.api`, `ecr.dkr`, `logs`, `secretsmanager` as Interface endpoints (ENIs in private subnets).
  - `s3` as a Gateway endpoint (attached to the private route table).
- Security group for VPC endpoints to allow ECS SG ingress on 80/443.

### secrets.tf
- Two Secrets Manager secrets to avoid plain credentials in task definitions:
  - `db_credentials`: stores DB username/password (from `terraform.tfvars`).
  - `keycloak_admin`: stores Keycloak admin username/password.
- Immediate deletion enabled for clean teardown (`recovery_window_in_days = 0`).
- Secret versions create/update the JSON payloads.
- Design note: Terraform will create/own these secrets. If you tear down often, using `recovery_window_in_days = 0` avoids stuck deletions.

### data-source.tf (RDS + SG)
- `aws_security_group.rds_sg`: Allows PostgreSQL (5432) from the ECS tasks SG and egress all.
- `aws_db_instance.postgres`:
  - Engine Postgres 17.2, `db.t4g.micro`, 20GB.
  - In private DB subnet group; not publicly accessible.
  - Credentials read at runtime from Secrets Manager via ECS task env/secrets.
  - `final_snapshot_identifier` set; `copy_tags_to_snapshot = true`.
  - `deletion_protection = false` to allow `terraform destroy`.

### iam.tf
- `aws_iam_role.ecsTaskExecutionRole`: Task execution role with trust policy for `ecs-tasks.amazonaws.com`.
- Managed policy attachments:
  - `AmazonECSTaskExecutionRolePolicy` and legacy `AmazonEC2ContainerServiceforEC2Role` for ECS execution.
- Custom policies:
  - `ecr_pullthroughcache_policy`: allows access to the ECR pull-through repository.
  - `secrets_manager_policy`: allows reading the two Secrets Manager secrets.
- App Autoscaling role + inline policy for ECS desired count scaling.

### ecs.tf
- ECR pull-through cache rule for `quay.io` to optionally cache upstream images.
- `aws_cloudwatch_log_group.keycloak_log_group`: central log group for container logs.
- `aws_ecs_cluster.keycloak_ecs_cluster`: ECS cluster.
- `aws_ecs_task_definition.keycloak_ecs_task`:
  - Fargate, 1 vCPU/2GB.
  - Image: `ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/keycloak:latest` (built from `keycloak/Dockerfile`).
  - Ports: 8080 (app), 9000 (management/health).
  - Env vars configure Keycloak:
    - DB connection (KC_DB, KC_DB_URL, DB_DATABASE)
    - Hostname and proxy mode (KC_HOSTNAME, KC_PROXY=edge)
    - HTTP enabled on 8080, HTTPS disabled in container (ALB terminates TLS)
    - Health/metrics flags
  - Secrets pulled from Secrets Manager for DB and admin credentials.
  - CloudWatch Logs driver configured to the log group.
  - Container healthCheck uses port 9000 endpoint.
- `aws_ecs_service.keycloak_ecs_service`:
  - Fargate service, desired_count=2, private subnets, no public IP.
  - Attached to the ALB target group on container port 8080.
  - Deployment circuit breaker enabled with rollback.
- Application autoscaling:
  - Target: min=2, max=12 on ECS service desired count.
  - Policies: CPU (60%), Memory (70%), and ALB RequestCountPerTarget (300).
- Security group for VPC endpoints (referenced by vpc.tf endpoints).

### alb.tf
- `aws_security_group.alb_sg`: Ingress on 80/443 to the ALB, egress all.
- `aws_lb.public_alb`: Internet-facing Application Load Balancer in public subnets.
- `aws_lb_target_group.ecs_target_group`: Target type `ip`, HTTP:8080 to ECS tasks.
  - Health check on `/` expecting 302; interval 30s.
- Listeners:
  - 443 HTTPS with ACM certificate; default action forward to target group.
  - 80 HTTP redirect to 443 (301).
- ACM certificate issuance and DNS validation records.
- Route53 A-alias record pointing the subdomain to the ALB.

### route53.tf
- `aws_route53_zone.subdomain_zone`: Hosted zone for `${var.project}.${workspace}.${var.parent_domain}`.
- `aws_route53_record.subdomain_delegation`: NS record in the parent zone to delegate the subdomain to the hosted zone.
- Design note: Recreating the hosted zone changes NS servers; delegation must update and public DNS needs time to propagate (5–15+ minutes). Negative DNS caches (NXDOMAIN) can linger briefly.

### outputs.tf
- Exposes:
  - `alb_dns`: ALB DNS name
  - `workspace`: active workspace name
  - `account_id`
  - `hosted_zone`: subdomain name
  - `name_servers`: NS records for delegation

## Runtime flow (high-level)
1. Networking: VPC, public/private subnets, IGW, route tables.
2. VPC Endpoints: ECR (api/dkr), Logs, Secrets Manager, S3 gateway → allow private egress.
3. Security Groups: ALB, ECS tasks, RDS, endpoint SG.
4. Secrets: DB/admin credentials created in Secrets Manager.
5. RDS: Postgres instance in private subnets.
6. ALB: Deployed in public subnets with HTTPS, points to target group on 8080.
7. ECS: Cluster, Task Definition (Keycloak), Service in private subnets behind ALB.
8. Autoscaling: Target tracking policies applied to the service.
9. DNS/ACM: Subdomain hosted zone, NS delegation, ACM cert validated by DNS, ALB A-alias created.

## Workspaces and naming
- Many resource names include `terraform.workspace` (e.g., `keycloak-development-*`). This allows parallel environments by switching workspaces.

## Design notes and considerations
- Private subnets: ECS tasks run without public IPs; access AWS services via VPC endpoints. ALB is public and reaches tasks over the VPC.
- TLS termination: ALB handles HTTPS; container serves HTTP:8080 (KC_HTTP_ENABLED=true, KC_HTTPS_PORT=0).
- Secrets lifecycle: `recovery_window_in_days = 0` enables clean destroy. If a secret name is stuck in scheduled deletion, use `aws secretsmanager restore-secret` or force-delete before re-apply.
- RDS teardown: `deletion_protection = false` allows destroy; final snapshot is taken (`final_snapshot_identifier`).
- Health checks: Target group expects HTTP 302 at `/` while Keycloak initializes; container health endpoint on 9000 is logged but not used by ALB.

## Common operations
- Apply: `terraform apply -auto-approve`
- Destroy: `terraform destroy -auto-approve`
- Select workspace: `terraform workspace select development || terraform workspace new development`

## Troubleshooting tips
- DNS propagation: after zone recreation, NS servers change. Update delegation and allow 5–15+ minutes; clear browser/OS DNS cache if you saw NXDOMAIN.
- ALB 502: wait for targets to become healthy; confirm container serves HTTP:8080.
- Image pulls: ensure ECR image `.../keycloak:latest` exists and IAM policy allows pulls.
- Secrets conflicts: restore or delete scheduled-for-deletion secrets to free the name before `apply`.