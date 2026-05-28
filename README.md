# Automated Security Patch Management Pipeline

An enterprise-ready, automated infrastructure project demonstrating centralized configuration management and patch orchestration using Ansible across Linux nodes.

## Architecture Overview
This project establishes a secure, automated pipeline where a centralized **Management Node** orchestrates system updates on remote **Target Nodes** without requiring manual intervention or interactive password entry.

* **Automation Engine:** Ansible (YAML Playbooks)
* **Target OS:** Ubuntu Server / Debian-based distributions
* **Security Protocol:** SSH Key-pair Authentication (`ed22519`), managed privilege escalation (`sudoers`)
* **Scheduling:** Localized Cron Utility

## Project Components
* `inventory`: Defines target host infrastructure and native Ansible connection variables.
* `patch_playbook.yml`: Core automation playbook utilizing the `apt` module to execute system cache refreshes and package upgrades.
* `cron job`: Configured to execute the pipeline headlessly on a recurring weekly maintenance window, logging outputs for audit compliance.

## Key Technical Skills Demonstrated
* **Infrastructure as Code (IaC):** Writing repeatable, declarative configuration models.
* **Linux Systems Administration:** Configuring advanced `sudoers` privileges (`visudo`) for hands-off automation execution.
* **Cryptographic Identity Management:** Implementing passwordless, secure SSH pipelines using public/private key pairs.
* **Troubleshooting & Debugging:** Resolving privilege escalation timeouts, environment paths, and connection barriers.# Automated Security Patch Management Pipeline

An enterprise-ready, automated infrastructure project demonstrating centralized configuration management and patch orchestration using Ansible across Linux nodes.

## Architecture Overview
This project establishes a secure, automated pipeline where a centralized **Management Node** orchestrates system updates on remote **Target Nodes** without requiring manual intervention or interactive password entry.

* **Automation Engine:** Ansible (YAML Playbooks)
* **Target OS:** Ubuntu Server / Debian-based distributions
* **Security Protocol:** SSH Key-pair Authentication (`ed22519`), managed privilege escalation (`sudoers`)
* **Scheduling:** Localized Cron Utility

## Project Components
* `inventory`: Defines target host infrastructure and native Ansible connection variables.
* `patch_playbook.yml`: Core automation playbook utilizing the `apt` module to execute system cache refreshes and package upgrades.
* `cron job`: Configured to execute the pipeline headlessly on a recurring weekly maintenance window, logging outputs for audit compliance.

## Key Technical Skills Demonstrated
* **Infrastructure as Code (IaC):** Writing repeatable, declarative configuration models.
* **Linux Systems Administration:** Configuring advanced `sudoers` privileges (`visudo`) for hands-off automation execution.
* **Cryptographic Identity Management:** Implementing passwordless, secure SSH pipelines using public/private key pairs.
* **Troubleshooting & Debugging:** Resolving privilege escalation timeouts, environment paths, and connection barriers.
3. Save and Exit
