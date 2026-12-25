# StudentApp: AWS Cloud & DevOps Deployment

A student registration application deployed on AWS using a VPC-based network, an Application Load Balancer, EC2 Auto Scaling, Amazon RDS for MySQL, Amazon S3 static website hosting, and CloudWatch monitoring with SNS email notifications.

> **Portfolio project note:** This repository documents the architecture and deployment approach. Review all configuration values and adapt resource names, paths, and commands to your own environment before redeploying.

## Project highlights

- Custom VPC with public and private subnets across two Availability Zones.
- Internet Gateway for public connectivity and NAT Gateway for outbound connectivity from private application subnets.
- Amazon S3 static website hosting for the frontend.
- Route 53 DNS records for the application domain and API subdomain.
- Application Load Balancer with HTTPS listener for the API and HTTP-to-HTTPS redirect.
- EC2 Auto Scaling Group using a Launch Template and a custom AMI.
- Spring Boot backend running on Java 17, listening on port `8080`.
- Amazon RDS for MySQL 8.4 in a private network.
- AWS Systems Manager Parameter Store for the database password.
- CloudWatch Agent, log group, custom memory/disk metrics, dashboard, and alarms.
- Amazon SNS email notification for CloudWatch alarm actions.

## Architecture

See [`docs/architecture.png`](docs/architecture.png) for the visual architecture and [`docs/architecture.mmd`](docs/architecture.mmd) for the editable Mermaid source.

### Request flow

1. A user opens the frontend domain. Route 53 resolves the domain to the S3 static website endpoint.
2. The frontend sends API requests to `api.siddhanthiremath.online`.
3. The HTTPS listener on the Application Load Balancer terminates TLS using an ACM certificate.
4. The ALB forwards API traffic to the backend target group on HTTP port `8080`.
5. The backend runs on EC2 instances managed by an Auto Scaling Group in private application subnets.
6. The backend retrieves the database password from SSM Parameter Store and connects to the private RDS MySQL database.
7. CloudWatch collects infrastructure/application metrics and logs. CloudWatch alarms publish notifications to the SNS email topic.

## AWS services used

| Area | AWS service | Purpose |
|---|---|---|
| Networking | Amazon VPC | Isolated network |
| Networking | Public/private subnets | Separate internet-facing and private resources |
| Networking | Internet Gateway | Internet connectivity for public subnet resources |
| Networking | NAT Gateway | Outbound internet access for private application instances |
| DNS | Amazon Route 53 | Domain and API DNS records |
| TLS | AWS Certificate Manager | TLS certificate used by the HTTPS API listener |
| Frontend | Amazon S3 | Static website hosting |
| Load balancing | Application Load Balancer | HTTPS entry point and traffic distribution |
| Compute | Amazon EC2 | Runs the Spring Boot backend |
| Scaling | EC2 Auto Scaling | Maintains backend instance capacity |
| Database | Amazon RDS for MySQL | Managed relational database |
| Secrets | AWS Systems Manager Parameter Store | Stores database password outside source code |
| Monitoring | Amazon CloudWatch | Metrics, logs, dashboard, and alarms |
| Notifications | Amazon SNS | Email delivery for alarm notifications |

## Network design

- VPC CIDR: `10.0.0.0/16`
- Public subnet A: `10.0.0.0/24` in `eu-north-1a`
- Public subnet B: `10.0.1.0/24` in `eu-north-1b`
- Private application subnet A: `eu-north-1a`
- Private application subnet B: `eu-north-1b`
- Application Load Balancer: public subnets
- Backend Auto Scaling Group: private application subnets
- RDS MySQL: private database connectivity, not publicly accessible

The NAT Gateway provides outbound connectivity from private application instances. Security groups should allow only the required traffic: HTTPS to the ALB, ALB-to-backend traffic on `8080`, and backend-to-database traffic on `3306`.

## Application details

- Backend framework: Spring Boot `3.3.5`
- Runtime: Java `17`
- Backend port: `8080`
- Health endpoint: `/api/health`
- Users endpoint: `/api/users`
- Database engine: MySQL `8.4`

Example API endpoints:

```text
GET https://api.siddhanthiremath.online/api/health
GET https://api.siddhanthiremath.online/api/users
```

Do not include live credentials, tokens, private keys, or sensitive database details in this repository.

## Monitoring and alerting

CloudWatch dashboard: `StudentApp-Monitoring-Dashboard`

Log group: `/studentapp/backend`

Custom namespace: `StudentApp/Backend`

Configured monitoring includes:
- EC2 CPU utilization
- Backend memory utilization
- Backend disk utilization
- Application Load Balancer request count
- ALB unhealthy target count
- RDS CPU utilization
- RDS free storage
- Backend application logs

CloudWatch alarms are configured for:
- Backend EC2 high CPU
- ALB unhealthy targets
- RDS high CPU
- RDS low free storage
- High disk utilization
- High memory utilization

Alarm notifications are sent through the SNS topic `StudentApp-CPU-Alerts`. The email subscription and a test email delivery were verified.

## Repository structure

The exact source tree depends on the application repository. A typical layout is:

```text
CDEC-studentapp/
├── backend/             # Spring Boot backend source
├── frontend/            # Frontend source (if included in this repository)
├── docs/
│   ├── architecture.mmd
│   └── architecture.png
└── README.md
```

Update this tree to match the actual files before publishing.

## Deployment overview

This section is a high-level deployment record, not a one-click deployment script.

1. Create the VPC, subnets, route tables, Internet Gateway, and NAT Gateway.
2. Configure security groups with least-privilege inbound and outbound rules.
3. Create the private RDS MySQL database and store its password in SSM Parameter Store as a `SecureString`.
4. Build the Spring Boot backend using Java 17 and configure it to read the database password from an environment variable populated at instance startup.
5. Create an EC2 AMI and Launch Template for the backend.
6. Configure an Auto Scaling Group across the private application subnets.
7. Register backend instances in the ALB target group and configure health checks using `/api/health`.
8. Configure the ALB HTTPS listener with an ACM certificate and redirect HTTP requests to HTTPS.
9. Upload the built frontend assets to the S3 bucket and enable static website hosting.
10. Configure Route 53 records for the frontend domain and API subdomain.
11. Install/configure the CloudWatch Agent, log group, dashboard, alarms, and SNS email subscription.

## Security and publishing checklist

Before making the repository public:

- [ ] Remove `.env` files and local configuration containing secrets.
- [ ] Confirm database passwords are not hard-coded in source or history.
- [ ] Remove AWS access keys, session tokens, PEM/SSH private keys, and certificates/private keys.
- [ ] Remove account-specific exports, console URLs containing account IDs, and personal email addresses where unnecessary.
- [ ] Add appropriate `.gitignore` rules.
- [ ] Scan the repository and Git history for secrets.
- [ ] If a secret was ever committed, rotate it and remove it from Git history. Deleting it in a later commit is not sufficient.
- [ ] Verify the README contains no sensitive endpoints or operational details you do not want public.

Suggested `.gitignore` additions (merge with the existing file; do not overwrite blindly):

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
.aws/
.idea/
.vscode/
target/
node_modules/
dist/
*.log
```

## Important HTTPS note for S3 static websites

The native Amazon S3 **website endpoint does not provide HTTPS**. The API HTTPS endpoint through the ALB is separate and uses ACM. If the frontend domain itself must be served over HTTPS, it needs an HTTPS-capable delivery layer in front of the S3 website (for example, CloudFront, or another suitable HTTPS reverse-proxy design). CloudFront was intentionally excluded from this project scope, so verify the exact frontend-domain behavior before claiming end-to-end HTTPS for the website.

## Cost and cleanup

AWS resources can continue to incur charges after the application is no longer needed. Before deleting the environment:
1. Keep this repository and a separate local backup.
2. Save required screenshots and architecture evidence.
3. Confirm no production data is needed; take a database snapshot/export if appropriate.
4. Delete resources in dependency-aware order and verify each deletion.
5. Check the AWS Billing console after cleanup for remaining billable resources.

## Learning outcomes

This project provided hands-on experience with AWS networking, Linux administration, EC2, Auto Scaling, load balancing, RDS, S3 static hosting, DNS, TLS, Systems Manager Parameter Store, CloudWatch observability, SNS notifications, and application deployment troubleshooting.
