# 🔒 Ansible Server Hardening Collection

**Production-ready Ansible roles to secure Linux servers to enterprise standards.**

[![Ansible](https://img.shields.io/badge/Ansible-2.9+-EE0000?style=flat-square&logo=ansible&logoColor=white)]()
[![CIS Benchmark](https://img.shields.io/badge/CIS-Compliant-blue?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)]()

---

## 🚀 Overview

This collection provides a **one-command security baseline** for Ubuntu/Debian and RHEL/CentOS servers. It implements security best practices based on CIS Benchmarks and real-world hardening experience.

**Ideal for:**
- Startups needing quick, reliable server security
- DevOps teams standardizing security across fleets
- Compliance requirements (SOC2, PCI-DSS preparation)

---

## 🛡️ What Gets Hardened?

| Role | Description |
|------|-------------|
| **common** | System updates, essential packages, timezone, NTP |
| **ssh-hardening** | Disable root login, enforce key-based auth, strong ciphers |
| **firewall** | UFW (Ubuntu) or firewalld (RHEL) with minimal open ports |
| **fail2ban** | Brute-force protection for SSH and other services |
| **users** | Create sudo users, enforce password policies |
| **auto-updates** | Unattended security updates |

---

## 🏁 Quick Start

**Prerequisites:**
- Ansible 2.9+ installed on your control machine
- SSH access to target servers
- Target servers: Ubuntu 20.04/22.04 or CentOS 7/8/Rocky Linux

**1. Clone the repository**
```bash
git clone https://github.com/PrashantMurtale/ansible-server-hardening.git
cd ansible-server-hardening
```

**2. Configure your inventory**
```bash
cp inventory/hosts.example inventory/hosts
# Edit inventory/hosts with your server IPs
```

**3. Customize variables (optional)**
```bash
# Edit inventory/group_vars/all.yml to customize settings
```

**4. Run the hardening playbook**
```bash
ansible-playbook -i inventory/hosts playbooks/site.yml
```

---

## ⚙️ Configuration

All settings are customizable via `inventory/group_vars/all.yml`:

```yaml
# SSH Settings
ssh_port: 22
ssh_permit_root_login: "no"
ssh_password_authentication: "no"

# Firewall
firewall_allowed_tcp_ports:
  - 22
  - 80
  - 443

# Fail2Ban
fail2ban_bantime: 3600
fail2ban_maxretry: 5

# Users
admin_users:
  - name: deploy
    ssh_key: "ssh-rsa AAAA..."
    sudo: true
```

---

## 🔍 Security Audit

Run a security audit without making changes:

```bash
ansible-playbook -i inventory/hosts playbooks/security-audit.yml
```

This generates a report of current security posture.

---

## 📁 Project Structure

```
ansible-server-hardening/
├── ansible.cfg              # Ansible configuration
├── inventory/
│   ├── hosts.example        # Sample inventory
│   └── group_vars/
│       └── all.yml          # Global variables
├── playbooks/
│   ├── site.yml             # Main hardening playbook
│   └── security-audit.yml   # Audit-only playbook
└── roles/
    ├── common/              # Base system configuration
    ├── ssh-hardening/       # SSH security
    ├── firewall/            # UFW/firewalld setup
    ├── fail2ban/            # Intrusion prevention
    ├── users/               # User management
    └── auto-updates/        # Automatic security patches
```

---

## 🤝 Freelance Services

Need custom hardening for your specific compliance requirements?

I offer:
- **Custom Ansible Roles:** Tailored to your application stack
- **Compliance Audits:** SOC2, PCI-DSS, HIPAA preparation
- **Infrastructure Automation:** Full server provisioning + hardening

[**Contact Me**](mailto:prashantmurtale@gmail.com)

---

## 📄 License

MIT License - Use freely in your projects.
