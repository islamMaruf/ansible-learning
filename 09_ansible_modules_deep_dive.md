## Ansible Modules Deep Dive: Mastering the Core Tools

### Prerequisites

**What You Need to Know:**
- Playbook creation and execution
- Basic module usage (apt, service, copy)
- Ad-hoc command syntax
- YAML structure

**Required Setup:**
- Ansible installed with inventory
- Target servers accessible via SSH
- Previous chapters completed

**Estimated Reading Time:** 50-55 minutes

---

### 1. Introduction

**Why This Matters:**

You've been using modules throughout this tutorial. Now it's time to master them!

Modules are the building blocks of Ansible. Understanding them deeply means:
- Choosing the right module for each task
- Writing more efficient playbooks
- Avoiding common pitfalls
- Debugging problems faster
- Creating idempotent automation

**Modules vs. Commands:**

**❌ Using command/shell (bad):**
```yaml
- name: Install nginx
  command: apt-get install nginx -y
```

**Why bad?**
- Not idempotent (fails on second run)
- No change detection
- Platform-specific (breaks on CentOS)
- Less efficient
- Harder to read
- No built-in error handling

**✅ Using proper module (good):**
```yaml
- name: Install nginx
  apt:
    name: nginx
    state: present
```

**Why good?**
- Idempotent (safe to run repeatedly)
- Smart change detection
- Clear intent
- Built-in error handling
- Self-documenting
- Better performance

**What You'll Learn:**

- **apt module** - Package management on Debian/Ubuntu
- **service/systemd module** - Service management
- **copy module** - File transfer
- **template module** - Dynamic file generation
- **command vs shell** - When to use raw commands
- **file module** - File/directory management
- **lineinfile module** - Modify files without replacing
- **user module** - User account management
- **uri module** - HTTP requests and testing
- **debug module** - Display information
- **Module documentation** - How to learn any module
- **Idempotency** - The golden rule
- **Module return values** - Using output

**Real-World Application:**

Understanding modules is like understanding tools in a workshop:
- Hammer for nails (apt for packages)
- Screwdriver for screws (service for services)
- Saw for cutting (template for configs)

Use the right tool → Better results, faster work!

---

### 2. The apt Module: Package Management

**Purpose:** Manage packages on Debian/Ubuntu systems.

**Common Parameters:**

```yaml
apt:
  name: package_name               # Package to install
  state: present/absent/latest     # Desired state
  update_cache: yes/no             # Run apt-get update?
  cache_valid_time: 3600           # Seconds cache is valid
  autoremove: yes/no               # Remove unused dependencies?
  purge: yes/no                    # Remove config files too?
  force: yes/no                    # Force installation
  install_recommends: yes/no       # Install recommended packages?
  allow_unauthenticated: yes/no    # Allow unsigned packages?
```

**Use Cases:**

**1. Install single package:**
```yaml
- name: Install Nginx
  apt:
    name: nginx
    state: present
```

**2. Install multiple packages:**
```yaml
- name: Install web stack
  apt:
    name:
      - nginx
      - php-fpm
      - mysql-server
    state: present
```

**3. Install specific version:**
```yaml
- name: Install Docker 20.10
  apt:
    name: docker-ce=5:20.10.7~3-0~ubuntu-focal
    state: present
```

**4. Remove package:**
```yaml
- name: Remove Apache
  apt:
    name: apache2
    state: absent
```

**5. Remove package and config files:**
```yaml
- name: Purge Apache completely
  apt:
    name: apache2
    state: absent
    purge: yes
```

**6. Upgrade single package:**
```yaml
- name: Upgrade Nginx to latest
  apt:
    name: nginx
    state: latest
```

**7. Update cache and install:**
```yaml
- name: Install with cache update
  apt:
    name: nginx
    state: present
    update_cache: yes
    cache_valid_time: 3600
```

**8. Clean up unused packages:**
```yaml
- name: Remove unused dependencies
  apt:
    autoremove: yes
```

**Best Practices:**

1. **Use `state: present` in production** (not `latest`)
   - Prevents surprise upgrades
   - More predictable

2. **Use `cache_valid_time`** to avoid excessive updates
   ```yaml
   cache_valid_time: 3600    # 1 hour
   ```

3. **Group related packages** in one task
   ```yaml
   name:
     - nginx
     - nginx-extras
     - nginx-doc
   ```

4. **Always use `become: yes`** for package management

**Return Values:**

```yaml
- name: Install package
  apt:
    name: nginx
    state: present
  register: result

- name: Show what changed
  debug:
    var: result
```

**Output:**
```json
{
    "changed": true,
    "stdout": "Reading package lists...\nBuilding dependency tree...",
    "stderr": ""
}
```

**From the Tutorial:**

The instructor emphasizes proper module usage:

> "Don't use `command: apt-get install nginx`. Use the apt module! It's idempotent, smarter, and gives better feedback. Ansible modules are designed for exactly these tasks."

---

### 3. The service Module: Service Management

**Purpose:** Manage system services (start, stop, restart, enable).

**Common Parameters:**

```yaml
service:
  name: service_name                    # Service name
  state: started/stopped/restarted/reloaded
  enabled: yes/no                       # Start on boot?
  daemon_reload: yes/no                 # Reload systemd?
  sleep: 5                              # Wait between stop/start
```

**Use Cases:**

**1. Start service:**
```yaml
- name: Start Nginx
  service:
    name: nginx
    state: started
```

**2. Start and enable on boot:**
```yaml
- name: Start and enable Nginx
  service:
    name: nginx
    state: started
    enabled: yes
```

**3. Stop service:**
```yaml
- name: Stop Apache
  service:
    name: apache2
    state: stopped
```

**4. Restart service:**
```yaml
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

**5. Reload service (graceful):**
```yaml
- name: Reload Nginx config
  service:
    name: nginx
    state: reloaded
```

**6. Disable service:**
```yaml
- name: Disable Apache
  service:
    name: apache2
    enabled: no
```

**7. Check if service is running:**
```yaml
- name: Get service status
  service:
    name: nginx
    state: started
  register: nginx_status

- name: Display status
  debug:
    msg: "Nginx is {{ nginx_status.status.ActiveState }}"
```

**started vs. restarted:**

```yaml
state: started
# - If running → no change (ok)
# - If stopped → starts (changed)

state: restarted
# - Always restarts (changed)
# - Even if already running
```

**reloaded vs. restarted:**

```yaml
state: reloaded
# - Graceful reload
# - No dropped connections
# - For config changes

state: restarted
# - Full restart
# - Drops connections
# - For binary updates
```

**Best Practices:**

1. **Always enable critical services:**
   ```yaml
   enabled: yes    # Survives reboots
   ```

2. **Use reload for config changes:**
   ```yaml
   state: reloaded    # Less disruptive
   ```

3. **Use restart for binary updates:**
   ```yaml
   state: restarted   # Full refresh
   ```

4. **Combine with handlers** (covered later):
   ```yaml
   notify: restart nginx
   ```

**service vs. systemd Module:**

Both work, but:

```yaml
# Generic - works on sysvinit, systemd, upstart
service:
  name: nginx
  state: started

# Systemd-specific - more features
systemd:
  name: nginx
  state: started
  daemon_reload: yes
```

**Use `service` for portability, `systemd` for systemd-specific features.**

---

### 4. The copy Module: File Transfer

**Purpose:** Copy files from control machine to targets.

**Common Parameters:**

```yaml
copy:
  src: /local/path                # Source file/directory
  dest: /remote/path              # Destination
  content: "text"                 # Alternative to src
  owner: user                     # File owner
  group: group                    # File group
  mode: '0644'                    # File permissions
  backup: yes/no                  # Backup before overwrite?
  remote_src: yes/no              # Copy on remote server?
  directory_mode: '0755'          # Directory permissions
  force: yes/no                   # Overwrite if exists?
  validate: command               # Validate before copying
```

**Use Cases:**

**1. Copy single file:**
```yaml
- name: Copy index.html
  copy:
    src: files/index.html
    dest: /var/www/html/index.html
    owner: www-data
    group: www-data
    mode: '0644'
```

**2. Copy directory:**
```yaml
- name: Copy website
  copy:
    src: website/
    dest: /var/www/html/
    owner: www-data
    mode: '0644'
    directory_mode: '0755'
```

**3. Create file with content:**
```yaml
- name: Create config file
  copy:
    content: |
      server {
          listen 80;
          root /var/www/html;
      }
    dest: /etc/nginx/sites-available/default
    mode: '0644'
```

**4. Backup before overwriting:**
```yaml
- name: Copy with backup
  copy:
    src: config.conf
    dest: /etc/app/config.conf
    backup: yes
```

Creates backup like: `/etc/app/config.conf.2024-07-11@15:43:21~`

**5. Copy file on remote server:**
```yaml
- name: Copy file on remote
  copy:
    src: /tmp/source.txt
    dest: /opt/destination.txt
    remote_src: yes
```

**6. Validate before copying:**
```yaml
- name: Copy Nginx config with validation
  copy:
    src: nginx.conf
    dest: /etc/nginx/nginx.conf
    validate: nginx -t -c %s
```

`%s` is replaced with temp file path for testing.

**7. Set permissions symbolically:**
```yaml
- name: Copy script
  copy:
    src: backup.sh
    dest: /usr/local/bin/backup.sh
    mode: 'u+rwx,g+rx,o+rx'    # rwxr-xr-x
```

**src with trailing slash:**

```yaml
# WITHOUT trailing slash - copies directory itself
src: website
dest: /var/www/html/
# Result: /var/www/html/website/index.html

# WITH trailing slash - copies directory contents
src: website/
dest: /var/www/html/
# Result: /var/www/html/index.html
```

**Best Practices:**

1. **Always set owner and mode** for web files:
   ```yaml
   owner: www-data
   group: www-data
   mode: '0644'
   ```

2. **Use backup for config files:**
   ```yaml
   backup: yes
   ```

3. **Validate critical configs:**
   ```yaml
   validate: nginx -t -c %s
   ```

4. **Use template instead** for dynamic content (covered next).

---

### 5. The template Module: Dynamic Files

**Purpose:** Generate files from Jinja2 templates with variables.

**When to Use:**

- **copy module:** Static files (HTML, images)
- **template module:** Dynamic files (configs with variables)

**Common Parameters:**

```yaml
template:
  src: template.j2                # Jinja2 template file
  dest: /remote/path              # Destination
  owner: user
  group: group
  mode: '0644'
  backup: yes/no
  validate: command
```

**Use Cases:**

**1. Nginx config with variables:**

**Template (nginx.conf.j2):**
```jinja
server {
    listen {{ nginx_port }};
    server_name {{ server_name }};
    root {{ web_root }};
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Playbook:**
```yaml
- name: Deploy Nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/sites-available/default
    owner: root
    mode: '0644'
  vars:
    nginx_port: 80
    server_name: example.com
    web_root: /var/www/html
```

**2. Hosts file with loop:**

**Template (hosts.j2):**
```jinja
127.0.0.1 localhost

{% for host in web_servers %}
{{ host.ip }} {{ host.name }}
{% endfor %}
```

**Playbook:**
```yaml
- name: Generate hosts file
  template:
    src: hosts.j2
    dest: /etc/hosts
  vars:
    web_servers:
      - { ip: "192.168.1.10", name: "web1" }
      - { ip: "192.168.1.11", name: "web2" }
```

**Result:**
```
127.0.0.1 localhost

192.168.1.10 web1
192.168.1.11 web2
```

**3. Conditional content:**

**Template (config.j2):**
```jinja
[database]
host = {{ db_host }}
port = {{ db_port }}

{% if enable_ssl %}
ssl = true
ssl_cert = /etc/ssl/cert.pem
{% endif %}

{% if env == "production" %}
debug = false
{% else %}
debug = true
{% endif %}
```

**Playbook:**
```yaml
- name: Deploy config
  template:
    src: config.j2
    dest: /etc/app/config.ini
  vars:
    db_host: localhost
    db_port: 5432
    enable_ssl: yes
    env: production
```

**Jinja2 Basics:**

```jinja
{{ variable }}                  # Print variable
{% if condition %}              # Conditional
{% for item in list %}          # Loop
{{ variable | default('val') }} # Default value
{{ variable | upper }}          # Filter (uppercase)
{# comment #}                   # Comment
```

**Best Practices:**

1. **Use .j2 extension** for template files
2. **Validate templates** before deploying:
   ```yaml
   validate: nginx -t -c %s
   ```
3. **Use defaults** to prevent undefined variable errors:
   ```jinja
   {{ port | default(80) }}
   ```

---

### 6. command vs. shell vs. raw

**Three modules for running commands:**

| Module | When to Use | Features |
|--------|-------------|----------|
| command | Simple commands | No shell processing |
| shell | Complex commands | Pipes, redirection work |
| raw | No Python | Raw SSH commands |

**command Module:**

```yaml
- name: Check disk space
  command: df -h
```

**Features:**
- No shell variables ($HOME, etc.)
- No pipes (|), redirects (>), or wildcards (*)
- More secure (no shell injection)
- Faster (no shell overhead)

**When to use:**
- Simple commands: `ls`, `pwd`, `cat file.txt`
- Always returns "changed" (not idempotent)

**shell Module:**

```yaml
- name: Find large files
  shell: find /var -type f -size +100M | wc -l
```

**Features:**
- Full shell processing
- Pipes, redirects, wildcards work
- Shell variables work ($HOME, etc.)
- Less secure (shell injection risk)

**When to use:**
- Need pipes: `command | grep pattern`
- Need redirects: `command > output.txt`
- Need wildcards: `rm *.tmp`
- Need shell variables: `echo $HOME`

**raw Module:**

```yaml
- name: Run on device without Python
  raw: show version
```

**When to use:**
- Target has no Python (network devices)
- First-time setup (installing Python)
- Very rarely needed

**command vs. shell Examples:**

**❌ command module - won't work:**
```yaml
- name: This fails!
  command: ls *.txt | wc -l
```

Error: Can't find file named `*.txt`

**✅ shell module - works:**
```yaml
- name: This works!
  shell: ls *.txt | wc -l
```

**Better: Use proper modules instead:**

```yaml
# ❌ Bad - using command/shell
- name: Install nginx
  command: apt-get install nginx -y

# ✅ Good - using apt module
- name: Install nginx
  apt:
    name: nginx
    state: present
```

**When You MUST Use command/shell:**

```yaml
# No module exists for this
- name: Run custom script
  command: /opt/app/backup.sh

# Complex command only
- name: Archive old logs
  shell: find /var/log -name "*.log" -mtime +30 -exec gzip {} \;
```

**Making command/shell Idempotent:**

```yaml
- name: Create directory
  command: mkdir /opt/app
  args:
    creates: /opt/app    # Skip if directory exists
```

```yaml
- name: Extract archive
  command: tar xzf app.tar.gz -C /opt
  args:
    creates: /opt/app/binary    # Skip if already extracted
```

**From the Tutorial:**

The instructor warns against overusing command/shell:

> "Modules are always better than command or shell. Use command/shell only when no module exists for your task. Modules are idempotent, commands are not."

---

### 7. The file Module: File Management

**Purpose:** Manage files, directories, symlinks, permissions.

**Common Parameters:**

```yaml
file:
  path: /path/to/file             # File or directory path
  state: file/directory/link/absent/touch
  owner: user
  group: group
  mode: '0644'
  recurse: yes/no                 # Apply to subdirectories?
  src: /path/to/source            # For symlinks
  force: yes/no                   # Force create symlink
```

**Use Cases:**

**1. Create directory:**
```yaml
- name: Create directory
  file:
    path: /opt/app
    state: directory
    owner: appuser
    mode: '0755'
```

**2. Create directory recursively:**
```yaml
- name: Create nested directories
  file:
    path: /opt/app/data/logs
    state: directory
    mode: '0755'
    recurse: yes
```

**3. Delete file:**
```yaml
- name: Remove file
  file:
    path: /tmp/oldfile.txt
    state: absent
```

**4. Delete directory recursively:**
```yaml
- name: Remove directory
  file:
    path: /opt/old_app
    state: absent
```

**5. Create symlink:**
```yaml
- name: Link nginx config
  file:
    src: /etc/nginx/sites-available/mysite
    dest: /etc/nginx/sites-enabled/mysite
    state: link
```

**6. Change permissions:**
```yaml
- name: Fix permissions
  file:
    path: /var/www/html
    owner: www-data
    group: www-data
    mode: '0755'
    recurse: yes
```

**7. Touch file (create if missing):**
```yaml
- name: Ensure file exists
  file:
    path: /var/log/app.log
    state: touch
    owner: appuser
    mode: '0644'
```

**8. Set multiple permissions recursively:**
```yaml
- name: Fix website permissions
  file:
    path: /var/www/html
    state: directory
    recurse: yes
    owner: www-data
    group: www-data
    mode: 'u=rwX,g=rX,o=rX'
```

**Mode with Capital X:**
```
u=rwX    # X = executable only for directories
```

**file States:**

```yaml
state: file         # Ensure file exists (fail if not)
state: directory    # Ensure directory exists (create if not)
state: link         # Create symlink
state: absent       # Remove file/directory
state: touch        # Create empty file or update timestamp
```

---

### 8. The lineinfile Module: Edit Files

**Purpose:** Add, modify, or remove specific lines in files.

**When to Use:**
- Modify config files without replacing entire file
- Add lines to /etc/hosts, /etc/fstab, etc.
- Change specific settings

**Common Parameters:**

```yaml
lineinfile:
  path: /path/to/file
  line: "text to insert"
  regexp: "^pattern"              # Line matching this
  state: present/absent
  insertafter: "pattern"          # Insert after this line
  insertbefore: "pattern"         # Insert before this line
  create: yes/no                  # Create file if missing?
  backup: yes/no
  validate: command
```

**Use Cases:**

**1. Add line if not present:**
```yaml
- name: Add server to hosts file
  lineinfile:
    path: /etc/hosts
    line: "192.168.1.10 web1.local"
```

**2. Change existing line:**
```yaml
- name: Change SSH port
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?Port'
    line: 'Port 2222'
```

**3. Remove line:**
```yaml
- name: Remove old server
  lineinfile:
    path: /etc/hosts
    regexp: '^192\.168\.1\.100'
    state: absent
```

**4. Add line after specific pattern:**
```yaml
- name: Add environment variable
  lineinfile:
    path: /etc/environment
    line: 'JAVA_HOME=/usr/lib/jvm/java-11'
    insertafter: '^PATH'
```

**5. Add line at beginning:**
```yaml
- name: Add comment at top
  lineinfile:
    path: /etc/config.conf
    line: '# Modified by Ansible'
    insertbefore: BOF    # Beginning of file
```

**6. Add line at end:**
```yaml
- name: Add to file
  lineinfile:
    path: /etc/config.conf
    line: 'new_setting=value'
    insertafter: EOF    # End of file
```

**7. Validate before writing:**
```yaml
- name: Modify sshd_config
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^PermitRootLogin'
    line: 'PermitRootLogin no'
    validate: '/usr/sbin/sshd -t -f %s'
```

**regexp Explanation:**

```yaml
regexp: '^Port'
# ^ = start of line
# Matches: "Port 22"
# Doesn't match: "  Port 22" (indented)

regexp: '^#?Port'
# #? = optional #
# Matches: "Port 22" AND "#Port 22"

regexp: '.*Port.*'
# .* = any characters
# Matches any line containing "Port"
```

**Best Practices:**

1. **Always use regexp** when changing existing lines
2. **Test regexp** to avoid creating duplicate lines
3. **Use validate** for critical configs
4. **Use backup** to be safe:
   ```yaml
   backup: yes
   ```

---

### 9. Other Useful Modules

**debug Module - Display Information:**

```yaml
- name: Show variable
  debug:
    msg: "The value is {{ my_var }}"

- name: Show all facts
  debug:
    var: ansible_facts

- name: Conditional debug
  debug:
    msg: "Server has less than 2GB RAM"
  when: ansible_memtotal_mb < 2048
```

**uri Module - HTTP Requests:**

```yaml
- name: Test website
  uri:
    url: http://example.com
    status_code: 200
    return_content: yes
  register: page

- name: POST data
  uri:
    url: http://api.example.com/data
    method: POST
    body_format: json
    body:
      key: value
```

**user Module - User Management:**

```yaml
- name: Create user
  user:
    name: appuser
    shell: /bin/bash
    groups: www-data
    append: yes
    create_home: yes

- name: Remove user
  user:
    name: olduser
    state: absent
    remove: yes    # Remove home directory
```

**git Module - Git Operations:**

```yaml
- name: Clone repository
  git:
    repo: https://github.com/user/project.git
    dest: /opt/project
    version: main
    update: yes
```

**cron Module - Schedule Tasks:**

```yaml
- name: Run backup daily
  cron:
    name: "Daily backup"
    hour: "2"
    minute: "0"
    job: "/opt/backup.sh"
    user: root
```

**wait_for Module - Wait for Condition:**

```yaml
- name: Wait for port 80
  wait_for:
    port: 80
    timeout: 30

- name: Wait for file
  wait_for:
    path: /var/run/app.pid
    state: present
```

---

### 10. Module Documentation

**How to Learn Any Module:**

**1. Command line:**
```bash
# List all modules
ansible-doc -l

# Search for module
ansible-doc -l | grep apt

# View module documentation
ansible-doc apt

# View examples only
ansible-doc -s apt
```

**2. Online documentation:**
- docs.ansible.com/modules
- Search: "ansible apt module"

**3. Module help in playbook:**
```yaml
- name: Test module
  apt:
    # Use wrong parameter on purpose
  ignore_errors: yes
```

Error shows available parameters!

**Reading Module Documentation:**

```bash
ansible-doc copy
```

Shows:
- **SYNOPSIS:** What module does
- **PARAMETERS:** All available parameters
- **EXAMPLES:** Usage examples
- **RETURN VALUES:** What module returns

**From the Tutorial:**

> "If you don't know how a module works, run `ansible-doc module_name`. It shows everything - parameters, examples, return values. This is your best friend when writing playbooks!"

---

### 11. Idempotency: The Golden Rule

**What is Idempotency?**

Running the same operation multiple times produces the same result.

**Idempotent (✅):**
```bash
# Run once
ansible-playbook playbook.yml
# Result: nginx installed, started

# Run again
ansible-playbook playbook.yml
# Result: no changes (already installed and running)
```

**Not Idempotent (❌):**
```bash
# Run once
ansible-playbook playbook.yml
# Result: file created

# Run again
ansible-playbook playbook.yml
# Result: ERROR - file already exists
```

**Modules Are Idempotent:**

```yaml
# ✅ Idempotent
- name: Install nginx
  apt:
    name: nginx
    state: present

# First run → installs (changed)
# Second run → already installed (ok)
```

**Commands Are NOT Idempotent:**

```yaml
# ❌ Not idempotent
- name: Install nginx
  command: apt-get install nginx -y

# First run → installs (ok)
# Second run → ERROR or unexpected behavior
```

**Making Commands Idempotent:**

```yaml
- name: Create directory
  command: mkdir /opt/app
  args:
    creates: /opt/app    # Skip if exists

- name: Extract archive
  command: tar xzf app.tar.gz
  args:
    creates: /opt/app/binary

- name: Run only if file missing
  command: /opt/install.sh
  args:
    creates: /opt/app/installed.flag
```

**Why Idempotency Matters:**

1. **Safe to re-run** - Won't break if run twice
2. **Self-healing** - Can run periodically to ensure desired state
3. **Disaster recovery** - Run playbook to rebuild from scratch
4. **Confidence** - No fear of running playbooks

**Testing Idempotency:**

```bash
# Run playbook first time
ansible-playbook playbook.yml
# Note "changed" count

# Run playbook second time
ansible-playbook playbook.yml
# Should show "changed=0" if idempotent
```

---

### 12. Module Return Values and register

**Every module returns data:**

```yaml
- name: Install nginx
  apt:
    name: nginx
    state: present
  register: result

- name: Show result
  debug:
    var: result
```

**Common Return Values:**

```json
{
    "changed": true,
    "stdout": "output text",
    "stderr": "error text",
    "rc": 0,               // Return code
    "failed": false
}
```

**Using Return Values:**

**1. Check if changed:**
```yaml
- name: Install package
  apt:
    name: nginx
  register: install_result

- name: Restart if installed
  service:
    name: nginx
    state: restarted
  when: install_result.changed
```

**2. Use command output:**
```yaml
- name: Get disk usage
  command: df -h /
  register: disk

- name: Show disk space
  debug:
    msg: "Disk usage: {{ disk.stdout }}"
```

**3. Fail on condition:**
```yaml
- name: Check RAM
  command: free -m
  register: ram

- name: Fail if less than 2GB
  fail:
    msg: "Not enough RAM!"
  when: ram.stdout | regex_search('Mem:\s+(\d+)') | int < 2048
```

**4. Loop with registered results:**
```yaml
- name: Ping servers
  command: ping -c 1 {{ item }}
  loop:
    - google.com
    - github.com
  register: ping_results

- name: Show results
  debug:
    msg: "{{ item.item }} is {{ 'up' if item.rc == 0 else 'down' }}"
  loop: "{{ ping_results.results }}"
```

---

### 13. Key Takeaways

1. **Always prefer modules over command/shell** - They're idempotent and smarter.

2. **apt module for packages** - Use `state: present` in production, not `latest`.

3. **service module for services** - Always use `enabled: yes` for critical services.

4. **copy for static files, template for dynamic** - Templates use Jinja2 variables.

5. **command for simple commands, shell for complex** - Avoid both when modules exist.

6. **file module manages files/directories** - Permissions, ownership, symlinks.

7. **lineinfile for editing files** - Modify specific lines without replacing entire file.

8. **ansible-doc is your friend** - `ansible-doc module_name` shows everything.

9. **Idempotency is critical** - Playbooks must be safe to run repeatedly.

10. **register captures output** - Use return values for conditional logic.

**Module Selection Flow:**

```
Need to install package? → apt
Need to manage service? → service
Need to copy static file? → copy
Need to generate config? → template
Need to edit specific lines? → lineinfile
Need to manage files? → file
Need to run command? → Check if module exists first!
    - No module? → Use command/shell with creates/removes
```

**Production Playbook Example:**

```yaml
---
- name: Deploy web application
  hosts: production
  become: yes
  tasks:
    - name: Update package cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Install packages
      apt:
        name:
          - nginx
          - git
          - python3
        state: present
    
    - name: Create app directory
      file:
        path: /opt/webapp
        state: directory
        owner: www-data
        mode: '0755'
    
    - name: Deploy website
      copy:
        src: website/
        dest: /var/www/html/
        owner: www-data
        mode: '0644'
    
    - name: Deploy nginx config
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/webapp
        validate: nginx -t -c %s
    
    - name: Enable site
      file:
        src: /etc/nginx/sites-available/webapp
        dest: /etc/nginx/sites-enabled/webapp
        state: link
    
    - name: Start and enable nginx
      service:
        name: nginx
        state: started
        enabled: yes
    
    - name: Verify deployment
      uri:
        url: http://localhost
        status_code: 200
```

---

### 14. Practice Exercises

**Exercise 1: Multi-package Installation (Beginner)**

Create playbook installing: nginx, git, curl, vim, htop.

**Solution:**
```yaml
---
- name: Install dev tools
  hosts: all
  become: yes
  tasks:
    - name: Install packages
      apt:
        name:
          - nginx
          - git
          - curl
          - vim
          - htop
        state: present
        update_cache: yes
```

---

**Exercise 2: User and Directory Setup (Intermediate)**

Create user `webapp`, create `/opt/webapp` owned by that user, create log directory.

**Solution:**
```yaml
---
- name: Setup application environment
  hosts: all
  become: yes
  tasks:
    - name: Create webapp user
      user:
        name: webapp
        shell: /bin/bash
        create_home: yes
    
    - name: Create app directory
      file:
        path: /opt/webapp
        state: directory
        owner: webapp
        group: webapp
        mode: '0755'
    
    - name: Create log directory
      file:
        path: /var/log/webapp
        state: directory
        owner: webapp
        group: webapp
        mode: '0755'
```

---

**Exercise 3: Complete Application Deployment (Advanced)**

Deploy app with: package installation, config file from template, service start, verification.

**Solution:**

**config.conf.j2:**
```jinja
[app]
name = {{ app_name }}
port = {{ app_port }}
environment = {{ env }}
```

**deploy_app.yml:**
```yaml
---
- name: Deploy application
  hosts: production
  become: yes
  vars:
    app_name: "MyApp"
    app_port: 8080
    env: "production"
  
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present
    
    - name: Create app directory
      file:
        path: /opt/myapp
        state: directory
        mode: '0755'
    
    - name: Deploy app files
      copy:
        src: app/
        dest: /opt/myapp/
        mode: '0755'
    
    - name: Deploy config
      template:
        src: config.conf.j2
        dest: /opt/myapp/config.conf
        mode: '0644'
    
    - name: Start application
      command: /opt/myapp/start.sh
      args:
        creates: /var/run/myapp.pid
    
    - name: Verify app is running
      wait_for:
        port: 8080
        timeout: 30
    
    - name: Test HTTP endpoint
      uri:
        url: http://localhost:8080/health
        status_code: 200
```

---

### 15. Further Reading & Course Completion

**Congratulations!** 🎉🎉🎉

You've completed the comprehensive Ansible tutorial! You now know:

✅ Configuration management problems and solutions
✅ Ansible installation and setup
✅ Inventory configuration and server organization
✅ SSH key management for secure automation
✅ Ad-hoc commands for quick tasks
✅ Playbook creation and structure
✅ Nginx installation automation
✅ Static website deployment
✅ Deep understanding of Ansible modules

**You Can Now:**
- Automate infrastructure management
- Deploy applications to multiple servers
- Write reusable, idempotent playbooks
- Troubleshoot Ansible issues
- Choose the right module for each task
- Create production-ready automation

**Next Steps:**

**1. Advanced Ansible Topics:**
- **Handlers** - Trigger actions on changes
- **Roles** - Organize complex playbooks
- **Ansible Vault** - Encrypt sensitive data
- **Dynamic Inventory** - Cloud integration
- **Ansible Tower/AWX** - GUI and scheduling
- **Custom Modules** - Write your own modules

**2. Related DevOps Tools:**
- **Docker** - Containerization
- **Kubernetes** - Container orchestration
- **Jenkins** - CI/CD pipelines
- **Terraform** - Infrastructure as code
- **Prometheus/Grafana** - Monitoring

**3. Practice Projects:**
- Set up LAMP stack (Linux, Apache, MySQL, PHP)
- Deploy Docker containers with Ansible
- Create multi-tier application (web, app, database)
- Implement rolling updates
- Build disaster recovery automation

**Resources:**

**Official Documentation:**
- Ansible Docs: docs.ansible.com
- Module Index: docs.ansible.com/modules
- Best Practices: docs.ansible.com/playbooks_best_practices

**Community:**
- Ansible Galaxy: galaxy.ansible.com (pre-built roles)
- GitHub: github.com/ansible/ansible
- Forums: reddit.com/r/ansible
- Stack Overflow: Tag: ansible

**Training:**
- Red Hat Ansible Automation courses
- Udemy Ansible courses
- YouTube tutorials (including this one!)

**Books:**
- "Ansible for DevOps" by Jeff Geerling
- "Ansible: Up and Running" by Lorin Hochstein

**From the Tutorial:**

The instructor concludes:

> "Congratulations! You've learned Ansible from scratch to deploying real projects. This is exactly what DevOps engineers do in companies. Practice these concepts, build your own projects, and you'll be job-ready. For more advanced DevOps training - Docker, Kubernetes, CI/CD - check out our Batch 4 training. All the best!"

**Final Thoughts:**

Ansible is a powerful tool that saves countless hours of manual work. The skills you've learned are in high demand in the industry. Keep practicing, contribute to open source, and build impressive projects.

**Remember:**
- "Configuration management is not about tools, it's about consistency."
- "Idempotency is not optional, it's essential."
- "Automation is not just saving time, it's reducing errors."

**You're now part of the Ansible community!** 🚀

Go forth and automate all the things! 🤖✨

**Thank you for completing this tutorial!**

--- 

**Quiz from Tutorial:**

Test your knowledge with these questions from the video:

1. What command installs Ansible on Ubuntu? (`sudo apt install ansible`)
2. What is the default Ansible inventory file location? (`/etc/ansible/hosts`)
3. Which module is used to install packages on Ubuntu? (`apt`)
4. What does `become: yes` do? (Runs tasks with sudo)
5. What's the difference between `state: present` and `state: latest`? (present doesn't upgrade)
6. What's the default web root for Nginx? (`/var/www/html`)
7. What's the file extension for Ansible playbooks? (`.yml` or `.yaml`)
8. What command runs a playbook? (`ansible-playbook playbook.yml`)
9. What does idempotent mean? (Safe to run multiple times)
10. Why use modules instead of command? (Idempotent, smarter, better error handling)

**Perfect score?** You're ready for production! 🎯
