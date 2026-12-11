
# Project Requirements

## Business Requirements

Nexus Technologies requires a secure, scalable and
reliable AWS environment to support its web application.

## Functional Requirements

- Deploy a custom AWS Virtual Private Cloud.
- Deploy infrastructure across two Availability Zones.
- Implement public and private subnets.
- Provision Linux EC2 instances.
- Configure application load balancing.
- Implement EC2 Auto Scaling.
- Automate infrastructure provisioning with Terraform.
- Automate server configuration with Ansible.
- Implement monitoring and alerting.

## Security Requirements

- Implement least privilege IAM permissions.
- Restrict direct access to private instances.
- Protect credentials and sensitive configuration.
- Implement security groups and network segmentation.
- Prevent sensitive information from entering GitHub.

## Operational Requirements

- Infrastructure must be reproducible.
- Infrastructure changes must be version controlled.
- Deployment procedures must be documented.
- Infrastructure failures must be tested.
- Resources must support automated cleanup.

## Cost Requirements

- Initial monthly spending target: $25.
- Configure AWS billing alerts.
- Estimate costs before deploying resources.
- Remove unused billable resources.

## Acceptance Criteria

- Infrastructure deploys successfully using Terraform.
- Network connectivity is validated.
- Web application is accessible through a load balancer.
- Private instances are not directly internet accessible.
- Instance failure recovery is demonstrated.
- Deployment and cleanup procedures are documented.
