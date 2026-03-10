# linux-homelab-monitoring
Linux homelab project with Ubuntu VMs, SSH, Nginx, UFW, systemd, cron, and monitoring.


# Linux Homelab Monitoring

This project presents a basic Linux homelab built with two Ubuntu Server virtual machines: an application server and a monitoring server. The goal of the project is to demonstrate practical Linux administration, service management, firewall configuration, logging, and basic troubleshooting in a small lab environment.

## Project Goals

- build a two-node Linux homelab
- configure SSH access between systems
- deploy and manage an Nginx web service
- work with users, permissions, logs, and services
- configure firewall rules with UFW
- use cron for recurring tasks
- create simple health checks and troubleshooting procedures
- document the environment like a real operational project

## Lab Architecture

The environment consists of two Ubuntu Server virtual machines:

- **app-server** – hosts the Nginx web service and application files
- **monitoring-server** – used to test connectivity, service availability, and perform basic monitoring tasks

Planned network setup:

- `app-server` → `192.168.56.10`
- `monitoring-server` → `192.168.56.11`

## Technologies Used

- Ubuntu Server
- VirtualBox
- Linux CLI
- SSH
- Nginx
- systemd
- UFW
- cron
- Bash
- GitHub

## Scope of Configuration

The project includes the following areas:

- virtual machine setup
- SSH configuration
- user and permission management
- package installation and service management
- Nginx deployment and validation
- firewall rules and port verification
- log analysis in `/var/log`
- recurring jobs with cron
- basic monitoring scripts
- troubleshooting and operational runbooks

## Repository Structure

```text
linux-homelab-monitoring/
├── README.md
├── runbook.md
├── troubleshooting-checklist.md
├── architecture/
│   └── diagram.png
├── docs/
│   ├── server-setup.md
│   ├── users-and-permissions.md
│   ├── nginx.md
│   ├── systemd.md
│   ├── firewall.md
│   ├── cron.md
│   └── monitoring.md
├── scripts/
│   ├── healthcheck.sh
│   └── disk_alert.sh
└── screenshots/
    ├── ssh-login.png
    ├── nginx-status.png
    ├── systemctl-status.png
    └── ufw-status.png
