# Ansible PHP & Nginx Multi-Server Setup Guide

## Architecture Overview

```
192.168.0.1   →  Ansible Control Node
192.168.1.1   →  Ubuntu Server 
192.168.1.2   →  CentOS Server
```

---

## 🟢 STEP 1: Install Ansible (192.168.0.1)

```bash
sudo apt update
sudo apt install -y ansible
```

**Verify installation:**
```bash
ansible --version
```

---

## 🟢 STEP 2: Create User on ALL Servers

**On Ubuntu & CentOS servers** (login as root or existing sudo user)

```bash
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible
```

### Give sudo access

**Ubuntu:**
```bash
sudo usermod -aG sudo ansible
```

**CentOS:**
```bash
sudo usermod -aG wheel ansible
```

### Enable passwordless sudo (recommended)

```bash
sudo visudo
```

Add this line:
```
ansible ALL=(ALL) NOPASSWD:ALL
```

---

## 🟢 STEP 3: SSH Key Creation (Ansible Node – 192.168.0.1)

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/ansible_key
```

**Files created:**
- `~/.ssh/ansible_key` (private key)
- `~/.ssh/ansible_key.pub` (public key)

---

## 🟢 STEP 4: Copy SSH Key to All Servers

```bash
ssh-copy-id -i ~/.ssh/ansible_key.pub ansible@192.168.1.1
ssh-copy-id -i ~/.ssh/ansible_key.pub ansible@192.168.1.2
```

**Test connection:**
```bash
ssh -i ~/.ssh/ansible_key ansible@192.168.1.1
ssh -i ~/.ssh/ansible_key ansible@192.168.1.2
```

✅ **No password prompt = success**

---

## 🟢 STEP 5: Ansible Project Structure (192.168.0.1)

```
ansible-web/
├── inventory/
│   └── hosts
├── roles/
│   ├── php/
│   │   └── tasks/
│   │       └── main.yml
│   └── nginx/
│       └── tasks/
│           └── main.yml
└── site.yml
```

**Create the structure:**
```bash
mkdir -p ansible-web/{inventory,roles/{php,nginx}/tasks}
cd ansible-web
```

---

## 🟢 STEP 6: Inventory with OS Groups

**File:** `inventory/hosts`

```ini
[ubuntu]
192.168.1.1

[centos]
192.168.1.2

[web:children]
ubuntu
centos

[all:vars]
ansible_user=ansible
ansible_ssh_private_key_file=/home/ansible/.ssh/ansible_key
```

---

## 🟢 STEP 7: PHP Role (OS-aware)

**File:** `roles/php/tasks/main.yml`

```yaml
---
- name: Install PHP on Ubuntu
  apt:
    name:
      - php
      - php-fpm
    state: present
    update_cache: yes
  when: ansible_os_family == "Debian"

- name: Install PHP on CentOS
  yum:
    name:
      - php
      - php-fpm
    state: present
  when: ansible_os_family == "RedHat"

- name: Start PHP-FPM
  service:
    name: "{{ 'php8.1-fpm' if ansible_os_family == 'Debian' else 'php-fpm' }}"
    state: started
    enabled: yes
```

---

## 🟢 STEP 8: Nginx Role (OS-aware)

**File:** `roles/nginx/tasks/main.yml`

```yaml
---
- name: Install nginx on Ubuntu
  apt:
    name: nginx
    state: present
    update_cache: yes
  when: ansible_os_family == "Debian"

- name: Install nginx on CentOS
  yum:
    name: nginx
    state: present
  when: ansible_os_family == "RedHat"

- name: Start nginx
  service:
    name: nginx
    state: started
    enabled: yes

- name: Create web directory
  file:
    path: /var/www/php-site
    state: directory
    owner: nginx
    group: nginx
    mode: '0755'

- name: Create PHP info page
  copy:
    dest: /var/www/php-site/index.php
    content: |
      <?php phpinfo(); ?>
```

---

## 🟢 STEP 9: Main Playbook

**File:** `site.yml`

```yaml
---
- name: Configure PHP and Nginx on all web servers
  hosts: web
  become: yes
  roles:
    - php
    - nginx
```

---

## 🟢 STEP 10: Test Connectivity

```bash
ansible -i inventory/hosts all -m ping
```

**Expected output:**
```
192.168.1.1 | SUCCESS => {
    "ping": "pong"
}
192.168.1.2 | SUCCESS => {
    "ping": "pong"
}
```

---

## 🟢 STEP 11: Execute Playbook 🚀

```bash
ansible-playbook -i inventory/hosts site.yml
```

**Watch for:**
- Green "ok" messages
- Yellow "changed" messages
- No red "failed" messages

---

## 🟢 STEP 12: Verify

### Browser:
- http://192.168.1.1
- http://192.168.1.2

### CLI:
```bash
curl http://192.168.1.1
curl http://192.168.1.2
```

**Expected:** You should see PHP info output showing PHP version and configuration.

---

## 📝 Troubleshooting

### Connection Issues
```bash
# Check if SSH works manually
ssh -i ~/.ssh/ansible_key ansible@192.168.1.1

# Verify inventory
ansible-inventory -i inventory/hosts --list
```

### Permission Denied
```bash
# Verify ansible user has sudo rights
ssh -i ~/.ssh/ansible_key ansible@192.168.1.1 'sudo ls /root'
```

### Service Not Starting
```bash
# Check service status on target
ansible -i inventory/hosts web -m shell -a "systemctl status nginx" -b
```

---

## 🎯 Next Steps

- Configure Nginx virtual hosts for PHP
- Add SSL/TLS certificates
- Deploy actual PHP applications
- Set up monitoring and logging
- Create additional roles for databases, firewalls, etc.

---

**Documentation created for Ansible multi-server automation setup**
