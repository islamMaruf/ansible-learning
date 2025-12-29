## Nginx Installation Playbook: Your First Production Automation

### Prerequisites

**What You Need to Know:**
- Playbook basics (previous chapter)
- YAML syntax fundamentals
- Understanding of modules vs. ad-hoc commands
- Basic Linux package management

**Required Setup:**
- Ansible installed with inventory configured
- At least one Ubuntu target server with SSH access
- `become` privileges (sudo) on target servers
- Playbooks directory created

**Estimated Reading Time:** 40-45 minutes

---

### 1. Introduction

**Why This Matters:**

You've learned playbook syntax. Now it's time to build something real!

In this chapter, you'll create a production-ready playbook that installs and configures Nginx web server. This single playbook will:
- Install Nginx on multiple servers simultaneously
- Start the Nginx service
- Enable Nginx to start on boot
- Verify everything is working

**The Old Way:**
```bash
# SSH to each server individually
ssh user@server1
sudo apt-get update
sudo apt-get install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
# Repeat for server2, server3, server4...
```

**Time:** 5 minutes × 10 servers = 50 minutes

**The Ansible Way:**
```bash
ansible-playbook nginx_install.yml
```

**Time:** 2 minutes for 10 servers simultaneously ⚡

**What You'll Learn:**
- Creating production playbooks
- Using the `apt` module properly
- Using the `service` module
- Understanding `become: yes` for sudo
- Understanding `state: present` vs `state: latest`
- Enabling services on boot with `enabled: yes`
- Verifying Nginx installation
- Testing web servers
- Handling common installation errors
- Making playbooks idempotent

**Real-World Application:**

This exact pattern applies to:
- Installing Docker on dev servers
- Setting up monitoring agents
- Deploying database servers
- Installing security tools
- Setting up log collectors

Master this, and you've mastered 80% of Ansible automation patterns!

---

### 2. Understanding the apt Module

**What is the apt Module?**

The `apt` module manages packages on Debian/Ubuntu systems. It's like running `apt-get` commands, but:
- **Idempotent:** Running multiple times won't break anything
- **Declarative:** You declare desired state, Ansible makes it happen
- **Intelligent:** Checks if already installed before reinstalling

**Module vs. Command:**

**❌ Bad - Using command module:**
```yaml
tasks:
  - name: Install nginx
    command: apt-get install nginx -y
```

**Why bad?**
- Not idempotent (may fail if already installed)
- No change detection
- Requires shell escaping
- Harder to read
- No intelligent handling

**✅ Good - Using apt module:**
```yaml
tasks:
  - name: Install nginx
    apt:
      name: nginx
      state: present
```

**Why good?**
- Idempotent (safe to run repeatedly)
- Ansible knows if package is installed
- Clean YAML syntax
- Better error messages
- Shows 'ok' if already installed, 'changed' if newly installed

**apt Module Parameters:**

```yaml
apt:
  name: package_name          # Package to install
  state: present/absent/latest  # Desired state
  update_cache: yes/no        # Run apt-get update first?
  cache_valid_time: 3600      # Cache valid for 1 hour
  force: yes/no               # Force install
```

**State Options:**

1. **present:** Install if not already installed
```yaml
apt:
  name: nginx
  state: present
```

2. **absent:** Remove if installed
```yaml
apt:
  name: nginx
  state: absent
```

3. **latest:** Install latest version (or upgrade if older)
```yaml
apt:
  name: nginx
  state: latest
```

**From the Tutorial:**

The instructor emphasizes using `state: present` (not `latest`) for stability:

> "Use `present` in production. It installs if missing, but doesn't upgrade if already there. This prevents unexpected updates breaking your application."

---

### 3. Understanding the service Module

**What is the service Module?**

The `service` module manages system services (start, stop, enable, disable). Think of it as `systemctl` commands in playbook form.

**service Module Parameters:**

```yaml
service:
  name: service_name        # Service name (e.g., nginx)
  state: started/stopped/restarted/reloaded
  enabled: yes/no           # Start on boot?
```

**State Options:**

1. **started:** Ensure service is running
```yaml
service:
  name: nginx
  state: started
```

If already running → `ok`
If stopped → starts it → `changed`

2. **stopped:** Ensure service is stopped
```yaml
service:
  name: nginx
  state: stopped
```

3. **restarted:** Always restart
```yaml
service:
  name: nginx
  state: restarted
```

Always shows `changed` (even if already running)

4. **reloaded:** Reload configuration
```yaml
service:
  name: nginx
  state: reloaded
```

Graceful reload without dropping connections.

**enabled Parameter:**

```yaml
service:
  name: nginx
  enabled: yes    # Start automatically on boot
```

```yaml
service:
  name: nginx
  enabled: no     # Don't start on boot
```

**Common Pattern:**

```yaml
service:
  name: nginx
  state: started    # Start now
  enabled: yes      # And start on every reboot
```

This ensures:
- Service is running right now
- Service starts automatically after server reboot

---

### 4. The become Directive

**What is become?**

`become` tells Ansible to run commands with elevated privileges (sudo).

**Without become:**
```yaml
---
- name: Install nginx
  hosts: all
  tasks:
    - name: Install nginx
      apt:
        name: nginx
```

**Error:**
```
fatal: [server1]: FAILED! => {
    "msg": "Failed to update apt cache: E: Could not open lock file..."
}
```

**Why?** Installing packages requires root privileges.

**With become:**
```yaml
---
- name: Install nginx
  hosts: all
  become: yes       # Run all tasks with sudo
  tasks:
    - name: Install nginx
      apt:
        name: nginx
```

**Success!** ✅

**become Levels:**

**1. Play Level (all tasks):**
```yaml
- name: Setup web server
  hosts: all
  become: yes      # All tasks use sudo
  tasks:
    - name: Install nginx
      apt:
        name: nginx
    
    - name: Start nginx
      service:
        name: nginx
        state: started
```

**2. Task Level (specific task):**
```yaml
- name: Setup web server
  hosts: all
  tasks:
    - name: Install nginx
      apt:
        name: nginx
      become: yes    # Only this task uses sudo
    
    - name: Check home directory
      command: ls ~
      # No sudo needed
```

**Best Practice:**

Use play-level `become: yes` when most tasks need sudo.
Use task-level when mixing privileged and unprivileged tasks.

**From the Tutorial:**

The instructor demonstrates the error first, then adds `become: yes`:

> "See this permission error? That's because apt needs sudo. Just add `become: yes` after hosts, and Ansible will run everything with sudo privileges."

---

### 5. Building the Nginx Installation Playbook

**Step 1: Plan the Playbook**

What do we need to do?
1. Install Nginx package
2. Start Nginx service
3. Enable Nginx to start on boot

**Step 2: Create the File**

```bash
cd playbooks
vim nginx_install.yml
```

**Step 3: Write the Playbook**

```yaml
---
- name: Install and start Nginx
  hosts: servers
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
    
    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

**Let's Break Down Each Section:**

```yaml
---
# YAML document start
```

```yaml
- name: Install and start Nginx
# Descriptive play name
# Appears in output when running playbook
```

```yaml
  hosts: servers
# Target the 'servers' group from inventory
# Could also be 'all', 'webservers', etc.
```

```yaml
  become: yes
# Run all tasks with sudo
# Required for apt and service modules
```

```yaml
  tasks:
# List of tasks follows
```

```yaml
    - name: Install Nginx
    # First task: install the package
    # '-' indicates list item (first task)
    
      apt:
      # Using apt module
      
        name: nginx
        # Package name
        
        state: present
        # Install if not present
        # Don't upgrade if already installed
```

```yaml
    - name: Start and enable Nginx
    # Second task: manage the service
    
      service:
      # Using service module
      
        name: nginx
        # Service name (matches package name)
        
        state: started
        # Ensure service is running
        
        enabled: yes
        # Start on boot
```

**Step 4: Save and Exit**

In vim: `:wq`
In nano: `Ctrl+X`, `Y`, `Enter`

---

### 6. Running the Playbook

**First Run - Installation:**

```bash
ansible-playbook nginx_install.yml
```

**Expected Output:**

```
PLAY [Install and start Nginx] *********************************

TASK [Gathering Facts] *****************************************
ok: [server1]
ok: [server2]

TASK [Install Nginx] *******************************************
changed: [server1]
changed: [server2]

TASK [Start and enable Nginx] **********************************
changed: [server1]
changed: [server2]

PLAY RECAP *****************************************************
server1  : ok=3    changed=2    unreachable=0    failed=0
server2  : ok=3    changed=2    unreachable=0    failed=0
```

**Understanding the Output:**

1. **TASK [Install Nginx] - changed**
   - Nginx was not installed
   - Ansible installed it
   - Status: `changed` (something was modified)

2. **TASK [Start and enable Nginx] - changed**
   - Nginx service was not running
   - Ansible started it and enabled it on boot
   - Status: `changed`

**Second Run - Idempotency Test:**

Run the exact same command again:

```bash
ansible-playbook nginx_install.yml
```

**Expected Output:**

```
PLAY [Install and start Nginx] *********************************

TASK [Gathering Facts] *****************************************
ok: [server1]
ok: [server2]

TASK [Install Nginx] *******************************************
ok: [server1]
ok: [server2]

TASK [Start and enable Nginx] **********************************
ok: [server1]
ok: [server2]

PLAY RECAP *****************************************************
server1  : ok=3    changed=0    unreachable=0    failed=0
server2  : ok=3    changed=0    unreachable=0    failed=0
```

**Notice the Difference:**

- All tasks show `ok` instead of `changed`
- `changed=0` in the recap
- **This is idempotency!**

Ansible checked:
- Is Nginx installed? Yes → skip installation
- Is Nginx running? Yes → skip starting
- Is Nginx enabled on boot? Yes → skip enabling

**Result:** Safe to run repeatedly without breaking anything!

---

### 7. Verifying Nginx Installation

**Method 1: Check Service Status**

```bash
ansible servers -m command -a "systemctl status nginx" --become
```

**Expected Output:**
```
server1 | CHANGED | rc=0 >>
● nginx.service - A high performance web server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled)
   Active: active (running) since...
```

**Method 2: Test HTTP Response**

```bash
ansible servers -m shell -a "curl -I http://localhost"
```

**Expected Output:**
```
server1 | CHANGED | rc=0 >>
HTTP/1.1 200 OK
Server: nginx/1.18.0
```

**Method 3: Browser Test**

Open browser and visit each server's IP:
```
http://<server1_ip>
http://<server2_ip>
```

You should see:
```
Welcome to nginx!
```

**From the Tutorial:**

The instructor tests by visiting the server IP in the browser:

> "Now open browser, type your server IP, and you should see 'Welcome to nginx!' page. If you see this, congratulations - your playbook worked!"

---

### 8. Advanced: Adding Update Cache

**Problem:**

If your package cache is outdated, installation might fail or install old version.

**Solution:**

Add `update_cache: yes` to ensure fresh package lists.

**Enhanced Playbook:**

```yaml
---
- name: Install and start Nginx
  hosts: servers
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Install Nginx
      apt:
        name: nginx
        state: present
    
    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

**What's New:**

```yaml
- name: Update apt cache
  apt:
    update_cache: yes
    # Equivalent to 'apt-get update'
    
    cache_valid_time: 3600
    # Only update if cache older than 1 hour (3600 seconds)
    # Saves time on repeated runs
```

**cache_valid_time Explained:**

```yaml
cache_valid_time: 3600    # 1 hour
cache_valid_time: 86400   # 24 hours
cache_valid_time: 0       # Always update
```

**Without cache_valid_time:**
- Updates every playbook run
- Slower

**With cache_valid_time:**
- Updates only if cache expired
- Faster on repeated runs

---

### 9. Alternative: Combined Task

**You can combine update_cache with installation:**

```yaml
---
- name: Install and start Nginx
  hosts: servers
  become: yes
  tasks:
    - name: Install Nginx with cache update
      apt:
        name: nginx
        state: present
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

**Both approaches work!**

**Separate tasks (recommended for complex playbooks):**
- Clearer what's happening
- Better task names in output
- Easier to troubleshoot

**Combined task (good for simple playbooks):**
- Fewer lines
- Faster execution (one less task)

---

### 10. Troubleshooting Guide

**Issue 1: Permission Denied**

**Error:**
```
fatal: [server1]: FAILED! => {
    "msg": "Failed to lock apt database..."
}
```

**Cause:** Missing `become: yes`

**Solution:**
```yaml
- name: Install and start Nginx
  hosts: servers
  become: yes    # Add this!
```

---

**Issue 2: Package Not Found**

**Error:**
```
fatal: [server1]: FAILED! => {
    "msg": "No package matching 'nginx' is available"
}
```

**Cause:** Package cache outdated or package name wrong.

**Solutions:**

1. Update cache first:
```yaml
- name: Update apt cache
  apt:
    update_cache: yes
```

2. Check package name:
```bash
ansible server1 -m shell -a "apt-cache search nginx" --become
```

---

**Issue 3: Service Failed to Start**

**Error:**
```
fatal: [server1]: FAILED! => {
    "msg": "Unable to start service nginx..."
}
```

**Cause:** Port 80 already in use or configuration error.

**Debug:**

Check what's using port 80:
```bash
ansible server1 -m shell -a "netstat -tulpn | grep :80" --become
```

Check Nginx logs:
```bash
ansible server1 -m shell -a "tail /var/log/nginx/error.log" --become
```

Check Nginx config:
```bash
ansible server1 -m command -a "nginx -t" --become
```

---

**Issue 4: Playbook Syntax Error**

**Error:**
```
ERROR! Syntax Error while loading YAML.
```

**Common Causes:**

1. **Wrong indentation:**
```yaml
# ❌ Wrong
tasks:
- name: Install nginx
apt:
  name: nginx

# ✅ Correct
tasks:
  - name: Install nginx
    apt:
      name: nginx
```

2. **Missing colon:**
```yaml
# ❌ Wrong
apt
  name: nginx

# ✅ Correct
apt:
  name: nginx
```

3. **Mixed spaces and tabs:**
Always use spaces (2 spaces per indent level).

**Validation:**

Before running, validate syntax:
```bash
ansible-playbook nginx_install.yml --syntax-check
```

---

### 11. Best Practices for Production

**1. Always Use become When Needed**

```yaml
# ✅ Good
- name: Install packages
  hosts: all
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
```

**2. Use state: present (Not latest)**

```yaml
# ✅ Good for production
apt:
  name: nginx
  state: present    # Install but don't auto-upgrade

# ⚠️ Risky for production
apt:
  name: nginx
  state: latest     # Might upgrade and break things
```

**3. Always Enable Services**

```yaml
# ✅ Good - service starts on reboot
service:
  name: nginx
  state: started
  enabled: yes

# ❌ Bad - service won't start after reboot
service:
  name: nginx
  state: started
```

**4. Use cache_valid_time**

```yaml
# ✅ Good - only updates cache when needed
apt:
  name: nginx
  state: present
  update_cache: yes
  cache_valid_time: 3600

# ❌ Slower - updates cache every run
apt:
  name: nginx
  state: present
  update_cache: yes
```

**5. Name Every Task Clearly**

```yaml
# ✅ Good
- name: Install Nginx web server
  apt:
    name: nginx

# ❌ Bad
- apt: name=nginx
```

**6. Test in Check Mode First**

```bash
# Dry run
ansible-playbook nginx_install.yml --check

# Real run
ansible-playbook nginx_install.yml
```

**7. Version Control Your Playbooks**

```bash
git add nginx_install.yml
git commit -m "Add nginx installation playbook"
```

---

### 12. Key Takeaways

1. **apt module installs packages** idempotently (safe to run repeatedly).

2. **service module manages services** (start, stop, enable, disable).

3. **become: yes is required** for tasks needing sudo (apt, service).

4. **state: present** installs if missing but doesn't upgrade if present.

5. **state: started** ensures service is running now.

6. **enabled: yes** ensures service starts on boot.

7. **Idempotency means safe to re-run** - Ansible checks current state first.

8. **update_cache: yes** refreshes package lists before installing.

9. **cache_valid_time** prevents unnecessary cache updates on repeated runs.

10. **Always test playbooks** with `--check` before running on production.

**Complete Production Playbook Template:**

```yaml
---
- name: Install and configure [SERVICE]
  hosts: [TARGET]
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Install [PACKAGE]
      apt:
        name: [PACKAGE]
        state: present
    
    - name: Start and enable [SERVICE]
      service:
        name: [SERVICE]
        state: started
        enabled: yes
```

---

### 13. Practice Exercises

**Exercise 1: Install Docker (Beginner)**

Create a playbook that installs Docker on all servers.

**Hints:**
- Package name: `docker.io`
- Service name: `docker`
- Don't forget `become: yes`

**Solution:**
```yaml
---
- name: Install Docker
  hosts: all
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Install Docker
      apt:
        name: docker.io
        state: present
    
    - name: Start and enable Docker
      service:
        name: docker
        state: started
        enabled: yes
```

---

**Exercise 2: Install Multiple Packages (Intermediate)**

Create a playbook that installs:
- nginx
- git
- curl
- htop

**Solution:**
```yaml
---
- name: Install development tools
  hosts: all
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Install packages
      apt:
        name:
          - nginx
          - git
          - curl
          - htop
        state: present
    
    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

---

**Exercise 3: Nginx with Custom Port (Advanced)**

Install Nginx and verify it's listening on port 80.

**Solution:**
```yaml
---
- name: Install and verify Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
    
    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
    
    - name: Verify Nginx is listening
      wait_for:
        port: 80
        timeout: 10
    
    - name: Test HTTP response
      uri:
        url: http://localhost
        status_code: 200
```

---

### 14. Further Reading & Next Chapter Preview

**Next Chapter: "Static Website Deployment"**

Now that you can install Nginx, let's deploy a real website!

You'll learn:
- Using the `copy` module to transfer files
- Deploying HTML files to `/var/www/html`
- Creating a complete website deployment playbook
- Generating website content with ChatGPT
- Testing your deployed site

This is where everything comes together into a real project!

**Related Topics:**
- Handlers (restart service only if config changed)
- Templates (dynamic configuration files)
- Variables (customize per environment)
- Roles (organize complex playbooks)
- Ansible Vault (secure secrets)

**Documentation:**
- apt module: `ansible-doc apt`
- service module: `ansible-doc service`
- Ansible best practices: docs.ansible.com/playbooks_best_practices.html

**Community Playbooks:**
- Ansible Galaxy: galaxy.ansible.com
- Browse nginx roles: galaxy.ansible.com/roles?type=role&tags=nginx

**Congratulations!** 🎉

You've created a production-ready playbook! This exact pattern (install package → start service → enable on boot) is used thousands of times daily in real infrastructure.

You now have the foundation to automate any software installation. In the next chapter, you'll take it further by deploying actual website content!

Remember: "Infrastructure as code means writing once, deploying everywhere!"
