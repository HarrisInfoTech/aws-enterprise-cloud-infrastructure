
# Engineering Build Log

## Day 1 - December 11, 2026

### Engineering Ticket: CLOUD-001

**Objective:** Establish the development environment and
initialize the cloud infrastructure repository.

### Completed Tasks

- Created a public GitHub repository.
- Established project documentation and objectives.
- Configured Ubuntu 24.04 LTS using WSL 2.
- Installed and verified development tools.
- Configured Git identity.
- Generated an ED25519 SSH key pair.
- Configured secure GitHub authentication.
- Successfully cloned the remote repository.
- Connected Visual Studio Code to WSL.
- Initialized the project directory structure.

### Development Environment

| Tool | Version |
|---|---|
| Ubuntu | 24.04 LTS |
| WSL | 2 |
| Git | 2.43.0 |
| Python | 3.12.3 |
| Pip | 24.0 |
| AWS CLI | 2.43.7 |
| Terraform | 1.17.3 |
| Ansible Core | 2.16.3 |
| VS Code | 1.133.0 |

### Challenges and Resolutions

**Issue:** Ubuntu distribution was not initially available.

**Resolution:** Installed Ubuntu 24.04 LTS and verified
that it was running on WSL 2.

**Issue:** Required cloud engineering tools were missing.

**Resolution:** Installed AWS CLI, Terraform, Ansible
and Pip, then verified their versions.

### Security Considerations

- Configured passphrase-protected SSH authentication.
- Restricted private key permissions.
- Verified GitHub SSH host identity.
- Initialized Terraform .gitignore protection.

### Cost

AWS infrastructure cost incurred: $0.00

### Next Steps

- Configure AWS authentication.
- Establish IAM permissions.
- Configure billing alerts.
- Design the AWS network architecture.
