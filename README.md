# Automated Docker Deployment with Bash

A POSIX-compliant, production-grade Bash script for secure, idempotent deployment of Dockerized applications to remote Linux servers.

---

## Overview

This project provides `deploy.sh`, a single Bash script that automates the entire deployment process for Docker-based cloud applications. Designed for use with services like AWS EC2 and GitLab, it handles everything from validated user input, secure Git operations, SSH setup, cloud environment prep, container build/run, to reverse proxy configuration and deployment health checks.

---

## Features

- Interactive prompts for:
  - GitLab repository URL
  - Personal Access Token (PAT)
  - Branch selection
  - SSH username, server public IP, SSH private key path
  - Internal application port
- Secure, token-based repo cloning and updates
- Automatic remote setup: Docker, Docker Compose, and Nginx install/config
- Container orchestration: supports both Dockerfile and docker-compose.yml workflows
- Dynamic Nginx reverse proxy creation and reload
- Health checks with `curl` and container status validation
- Logging to timestamped log file for auditability
- Idempotent: handles redeployment, avoids duplicates and resource leaks

---

## Usage

1. Upload or clone this repo to your local machine.
2. Place your app code (and Dockerfile or docker-compose.yml) in your working folder.
3. Ensure `deploy.sh` is executable:
    ```
    chmod +x deploy.sh
    ```
4. Run the script:
    ```
    bash deploy.sh
    ```
5. Follow the prompts with your actual values.
    - Example inputs:
        - Repo URL: `https://gitlab.com/youruser/yourproject.git`
        - PAT: [your token]
        - Branch: main
        - SSH username: ubuntu
        - Server IP: [public AWS EC2 IP]
        - SSH key path: `~/.ssh/yourkey.pem`
        - Internal app port: 8080

---

## Requirements

- Local system: Bash, ssh, rsync, git (standard on Linux)
- Remote system: Ubuntu or Debian server with sudo permissions
- Active cloud server with open port 22 for SSH, and ports 80/443 for HTTP/HTTPS (configure security groups/firewall as needed)

---

## Security

- PAT and SSH keys are only used for script runtime; never written to logs
- All connections use encrypted SSH and HTTPS
- Validate cloud server and network access before running

---

## Troubleshooting

- If you cannot SSH into your server, verify public IP, firewall, and security group rules
- For git/pat issues, ensure your token is valid and correct repo permissions
- Ensure Docker and Nginx run as expected on remote host (check system services and logs)

---

## License

MIT License

---

*See the full project case study at [Zeteosec Portfolio](https://www.zeteosec.com/portfolio-archive/automated-docker-app-deployment-to-aws-ec2-via-posix-bash-scripting/)*

---
