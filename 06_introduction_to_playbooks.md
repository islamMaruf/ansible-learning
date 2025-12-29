## Introduction to Ansible Playbooks: Automation as Code

### Prerequisites

**What You Need to Know:**
- Ad-hoc commands basics
- Basic YAML syntax (or willingness to learn)
- Understanding of tasks and modules
- Text editor usage (vim, nano, or VS Code)

**Required Setup:**
- Ansible installed with configured inventory
- SSH keys set up
- At least one target server
- Access to playbooks directory

**Estimated Reading Time:** 35-40 minutes

---

### 1. Introduction

**Why This Matters:**

Ad-hoc commands are great for quick tasks. But what if you need to:
- Run 10 commands in a specific order?
- Repeat the same automation tomorrow?
- Document what you're doing?
- Share automation with team members?

That's where **playbooks** shine. Playbooks are Ansible's way of writing reusable, documented automation scripts.

Think of it this way:
- **Ad-hoc commands** = Verbal instructions (quick but forgotten)
- **Playbooks** = Written recipes (reusable and shareable)

**What You'll Learn:**
- What playbooks are and why they're essential
- YAML structure and syntax for beginners
- Anatomy of a playbook (name, hosts, tasks)
- Creating your first simple playbook
- Understanding indentation in YAML
- Running playbooks with ansible-playbook
- Reading playbook output
- Difference between changed, ok, and failed
- Real examples from the tutorial

**The Problem Being Solved:**

**Without Playbooks:**
```bash
ansible all -a "apt-get update" --become
ansible all -a "apt-get install nginx -y" --become
ansible all -a "systemctl start nginx" --become
ansible all -a "systemctl enable nginx" --become
# Have to remember and type each command
# No documentation
# Not reusable
```

**With Playbooks:**
```yaml
# install_nginx.yml - Documented and reusable!
---
- name: Install and start Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
```

Run once: `ansible-playbook install_nginx.yml`

---

### 2. Concept Overview

**What is a Playbook?**

A playbook is a YAML file containing:
- **Plays:** High-level objectives (like "set up web servers")
- **Tasks:** Individual steps (like "install nginx", "start nginx")
- **Hosts:** Which servers to target
- **Variables:** Customizable values
- **Modules:** Ansible tools to accomplish tasks

**Playbook Structure:**

```yaml
---                          # YAML document start marker
- name: Play name           # What this play does
  hosts: target_group       # Which servers
  become: yes               # Use sudo?
  tasks:                    # List of tasks
    - name: Task 1 name    # First task
      module_name:          # Module to use
        parameter: value    # Module parameters
    
    - name: Task 2 name    # Second task
      module_name:
        parameter: value
```

**Key Terminology:**

1. **Play:** A set of tasks executed on specific hosts
2. **Task:** Single action (install package, copy file, start service)
3. **Module:** Ansible plugin that performs the task (apt, copy, service)
4. **Handler:** Special task triggered by changes
5. **Fact:** Information gathered about target systems
6. **Inventory:** List of target hosts (covered earlier)

**Playbook vs. Ad-Hoc:**

| Feature | Ad-Hoc | Playbook |
|---------|--------|----------|
| Syntax | Command line | YAML file |
| Complexity | Single task | Multiple tasks |
| Reusability | One-time | Repeatable |
| Documentation | None | Self-documented |
| Version Control | No | Yes (Git) |
| Sharing | Difficult | Easy |
| Examples | `ansible all -m ping` | `nginx_setup.yml` |

---

### 3. YAML Basics for Ansible

**What is YAML?**

YAML (YAML Ain't Markup Language) is a human-readable data format. Think of it as JSON's easier-to-read cousin.

**Critical Rule: Indentation Matters!**

YAML uses indentation (spaces, not tabs) to show structure:

```yaml
# ✅ Correct
parent:
  child:
    grandchild: value

# ❌ Wrong (mixed indentation)
parent:
 child:
    grandchild: value
```

**Use 2 spaces per level of indentation.**

**YAML Data Types:**

**1. Strings:**
```yaml
name: My Playbook
description: This installs Nginx
```

**2. Numbers:**
```yaml
port: 80
timeout: 30
```

**3. Booleans:**
```yaml
enabled: yes    # or true
debug: no       # or false
```

**4. Lists:**
```yaml
packages:
  - nginx
  - docker
  - git
```

**5. Dictionaries:**
```yaml
server:
  hostname: web1
  ip: 192.168.1.10
  port: 80
```

**YAML Comments:**
```yaml
# This is a comment
name: My Playbook  # Inline comment
```

**YAML Document Start:**
```yaml
---
# Three dashes indicate start of YAML document
# Optional but good practice
```

**Common YAML Mistakes:**

```yaml
# ❌ Wrong - no colon
name My Playbook

# ✅ Correct
name: My Playbook

# ❌ Wrong - inconsistent indentation
tasks:
  - name: Task 1
  apt:
    name: nginx

# ✅ Correct
tasks:
  - name: Task 1
    apt:
      name: nginx

# ❌ Wrong - mixing tabs and spaces
tasks:
	- name: Task 1    # Tab used here

# ✅ Correct - always use spaces
tasks:
  - name: Task 1    # Spaces used
```

---

### 4. Your First Playbook: Show Date

From the tutorial, let's create the simplest playbook:

**Step 1: Create Playbooks Directory**

```bash
mkdir playbooks
cd playbooks
```

**Step 2: Create the Playbook File**

```bash
vim date_play.yml
```

Or use nano:
```bash
nano date_play.yml
```

**Step 3: Write the Playbook**

```yaml
---
- name: Date Playbook
  hosts: servers
  tasks:
    - name: Show date
      command: date
    
    - name: Show date again
      command: date
```

**Understanding Each Line:**

```yaml
---
# YAML document marker

- name: Date Playbook
# 'name' - describes what this play does
# 'Date Playbook' - human-readable description

  hosts: servers
# 'hosts' - which group from inventory
# 'servers' - the group we defined earlier

  tasks:
# 'tasks' - list of tasks to run
# Note the colon, then new line

    - name: Show date
    # First task starts with dash
    # Indented under 'tasks'
    
      command: date
    # 'command' - module name
    # 'date' - argument to command module

    - name: Show date again
    # Second task (another dash)
    
      command: date
    # Same module, same argument
```

**Step 4: Save the File**

In vim: `:wq`
In nano: `Ctrl+X`, then `Y`, then `Enter`

**Step 5: Run the Playbook**

```bash
ansible-playbook date_play.yml
```

**Expected Output:**

```
PLAY [Date Playbook] *******************************************

TASK [Gathering Facts] *****************************************
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Show date] ***********************************************
changed: [server1]
changed: [server2]
changed: [server3]

TASK [Show date again] *****************************************
changed: [server1]
changed: [server2]
changed: [server3]

PLAY RECAP *****************************************************
server1  : ok=3    changed=2    unreachable=0    failed=0
server2  : ok=3    changed=2    unreachable=0    failed=0
server3  : ok=3    changed=2    unreachable=0    failed=0
```

**Understanding the Output:**

**1. PLAY [Date Playbook]**
- The play has started
- Name from your playbook

**2. TASK [Gathering Facts]**
- Ansible automatically collects system information
- Always runs first (can be disabled)
- Shows `ok` - info collected successfully

**3. TASK [Show date]**
- Your first task
- Shows `changed` - command executed
- (Even though nothing actually changed)

**4. TASK [Show date again]**
- Your second task
- Also shows `changed`

**5. PLAY RECAP**
- Summary for each server
- `ok=3` - 3 tasks succeeded (gathering facts + 2 tasks)
- `changed=2` - 2 tasks made "changes"
- `unreachable=0` - All servers reachable
- `failed=0` - No failures ✅

---

### 5. Playbook Output Explained

**Task Status Types:**

**1. ok (green)**
```
TASK [Check if file exists]
ok: [server1]
```
- Task ran successfully
- No changes made
- System already in desired state
- **Idempotent behavior**

**2. changed (yellow)**
```
TASK [Install nginx]
changed: [server1]
```
- Task ran successfully
- Changes were made
- System modified

**3. failed (red)**
```
TASK [Start nginx]
fatal: [server1]: FAILED!
```
- Task failed
- Error occurred
- Playbook stops (unless ignore_errors)

**4. skipped (cyan)**
```
TASK [Only on production]
skipping: [server1]
```
- Task skipped due to condition
- Not an error

**5. unreachable (red)**
```
TASK [Ping server]
unreachable: [server1]
```
- Cannot connect to host
- SSH or network problem

**Verbose Output:**

To see more details:

```bash
ansible-playbook date_play.yml -v
```

Levels of verbosity:
- `-v` - Verbose (more info)
- `-vv` - More verbose (very detailed)
- `-vvv` - Debug level (everything)
- `-vvvv` - Connection debugging

**From the Tutorial:**

The instructor runs with verbose to show the actual date output:

```bash
ansible-playbook date_play.yml -v
```

Output includes:
```
TASK [Show date] ***********************************************
changed: [server1] => {
    "changed": true,
    "cmd": ["date"],
    "stdout": "Tue Jul 11 15:43:21 UTC 2023",
    ...
}
```

Now you can see the date! Without `-v`, this output is hidden.

---

### 6. Practical Example: Show Uptime

Let's modify the playbook to show uptime:

```yaml
---
- name: System Information Playbook
  hosts: servers
  tasks:
    - name: Show uptime
      command: uptime
    
    - name: Show date
      command: date
```

**Run it:**
```bash
ansible-playbook date_play.yml -v
```

**Output will show:**
```
TASK [Show uptime] *********************************************
changed: [server1] => {
    "stdout": "15:43:21 up 49 min, 1 user, load average: 0.00, 0.01, 0.00"
}
```

---

### 7. Playbook Anatomy Deep Dive

**Minimal Playbook:**

```yaml
---
- hosts: all
  tasks:
    - command: hostname
```

**This is valid but NOT recommended!**

**Recommended Playbook:**

```yaml
---
- name: Check hostname
  hosts: all
  tasks:
    - name: Display hostname
      command: hostname
```

**Why add names?**
- Self-documenting
- Easier to debug
- Better output readability
- Team collaboration

**Complete Playbook Template:**

```yaml
---
- name: Descriptive play name
  hosts: target_group
  become: yes            # Use sudo (optional)
  gather_facts: yes      # Collect system info (default: yes)
  vars:                  # Variables (optional)
    variable_name: value
  
  tasks:
    - name: Descriptive task name
      module_name:
        parameter1: value1
        parameter2: value2
      
    - name: Another task
      another_module:
        parameter: value
```

**Multiple Plays in One Playbook:**

```yaml
---
# Play 1: Configure web servers
- name: Setup web servers
  hosts: webservers
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

# Play 2: Configure database servers
- name: Setup database servers
  hosts: databases
  tasks:
    - name: Install MySQL
      apt:
        name: mysql-server
        state: present
```

---

### 8. Common Playbook Patterns

**Pattern 1: Update and Install**

```yaml
---
- name: Install packages
  hosts: all
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
    
    - name: Install packages
      apt:
        name:
          - nginx
          - git
          - curl
        state: present
```

**Pattern 2: Conditional Execution**

```yaml
---
- name: OS-specific tasks
  hosts: all
  tasks:
    - name: Install on Ubuntu
      apt:
        name: nginx
      when: ansible_distribution == "Ubuntu"
    
    - name: Install on CentOS
      yum:
        name: nginx
      when: ansible_distribution == "CentOS"
```

**Pattern 3: With Variables**

```yaml
---
- name: Using variables
  hosts: all
  vars:
    package_name: nginx
    service_name: nginx
  
  tasks:
    - name: Install package
      apt:
        name: "{{ package_name }}"
        state: present
    
    - name: Start service
      service:
        name: "{{ service_name }}"
        state: started
```

**Pattern 4: Loop Through Items**

```yaml
---
- name: Install multiple packages
  hosts: all
  become: yes
  tasks:
    - name: Install packages
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - nginx
        - docker.io
        - git
```

---

### 9. Running Playbooks: ansible-playbook Command

**Basic Syntax:**

```bash
ansible-playbook playbook.yml
```

**Common Options:**

```bash
# Check mode (dry run, no changes)
ansible-playbook playbook.yml --check

# With verbosity
ansible-playbook playbook.yml -v

# Limit to specific hosts
ansible-playbook playbook.yml --limit server1

# Use different inventory
ansible-playbook -i inventory.ini playbook.yml

# Extra variables
ansible-playbook playbook.yml -e "package=nginx"

# Step through tasks (confirm each)
ansible-playbook playbook.yml --step

# Start at specific task
ansible-playbook playbook.yml --start-at-task="Install Nginx"
```

**Example Combinations:**

```bash
# Dry run with verbose output
ansible-playbook playbook.yml --check -v

# Run on specific server with extra variable
ansible-playbook playbook.yml --limit server1 -e "version=1.18"

# Debug mode
ansible-playbook playbook.yml -vvvv
```

---

### 10. Troubleshooting Playbooks

**Issue 1: YAML Syntax Error**

**Problem:**
```
ERROR! Syntax Error while loading YAML.
  mapping values are not allowed in this context
```

**Cause:** Usually indentation or missing colon.

**Solution:**
- Check indentation (use spaces, not tabs)
- Verify colons after keys
- Use YAML validator online

**Issue 2: Module Not Found**

**Problem:**
```
ERROR! The module apt was not found
```

**Cause:** Module name typo or not available.

**Solution:**
```bash
# List available modules
ansible-doc -l

# Check specific module
ansible-doc apt
```

**Issue 3: Permission Denied**

**Problem:**
```
fatal: [server1]: FAILED! => {"msg": "Permission denied"}
```

**Cause:** Task requires sudo but `become: yes` not set.

**Solution:**
```yaml
---
- name: Install software
  hosts: all
  become: yes      # Add this!
  tasks:
    - name: Install nginx
      apt:
        name: nginx
```

**Issue 4: Host Not Found**

**Problem:**
```
ERROR! Specified hosts and/or --limit does not match any hosts
```

**Cause:** Host or group name doesn't exist in inventory.

**Solution:**
```bash
# Check inventory
ansible-inventory --list

# Verify group name
ansible-inventory --graph
```

---

### 11. Best Practices

**1. Always Name Your Plays and Tasks**

```yaml
# ❌ Bad
---
- hosts: all
  tasks:
    - apt: name=nginx

# ✅ Good
---
- name: Setup web server
  hosts: all
  tasks:
    - name: Install Nginx web server
      apt:
        name: nginx
        state: present
```

**2. Use Proper Indentation**

```yaml
# ✅ Consistent 2-space indentation
---
- name: Play
  hosts: all
  tasks:
    - name: Task
      module:
        param: value
```

**3. Start with YAML Marker**

```yaml
---
# Always start with three dashes
```

**4. Keep Playbooks Focused**

One playbook = one purpose
```
webserver_setup.yml      # Sets up web servers
database_setup.yml       # Sets up databases
monitoring_setup.yml     # Sets up monitoring
```

Not:
```
everything.yml           # Does everything (hard to maintain)
```

**5. Test in Check Mode First**

```bash
# Dry run first
ansible-playbook playbook.yml --check

# Then run for real
ansible-playbook playbook.yml
```

**6. Use Version Control**

```bash
git init
git add playbooks/
git commit -m "Add nginx setup playbook"
```

**7. Comment Complex Tasks**

```yaml
tasks:
  # This task requires Python 3.8+ on target
  - name: Install advanced package
    apt:
      name: python3-package
```

---

### 12. Key Takeaways

1. **Playbooks are YAML files** containing automation instructions.

2. **Structure:** Play → Hosts → Tasks → Modules

3. **YAML indentation is critical** - use 2 spaces, no tabs.

4. **Every play needs:** name (optional but recommended), hosts, tasks.

5. **Every task needs:** name (optional but recommended), module with parameters.

6. **ansible-playbook command** runs playbooks (not `ansible`).

7. **Output shows status:** ok, changed, failed, skipped, unreachable.

8. **Verbose mode (-v)** shows detailed output including command results.

9. **Check mode (--check)** is dry run mode.

10. **Playbooks are reusable** - run them repeatedly with same results (idempotent).

**Quick Playbook Template:**

```yaml
---
- name: What this playbook does
  hosts: target_servers
  become: yes              # If sudo needed
  tasks:
    - name: What this task does
      module_name:
        parameter: value
```

---

### 13. Practice Exercises

**Exercise 1: Hello World Playbook (Beginner)**

Create a playbook that displays "Hello from Ansible!" on all servers.

**Solution:**
```yaml
---
- name: Hello World
  hosts: all
  tasks:
    - name: Display message
      debug:
        msg: "Hello from Ansible!"
```

Run: `ansible-playbook hello.yml`

---

**Exercise 2: System Info Playbook (Beginner)**

Create a playbook that shows:
- Hostname
- Uptime
- Disk space

**Solution:**
```yaml
---
- name: System Information
  hosts: all
  tasks:
    - name: Show hostname
      command: hostname
    
    - name: Show uptime
      command: uptime
    
    - name: Show disk space
      command: df -h
```

Run with verbose: `ansible-playbook sysinfo.yml -v`

---

**Exercise 3: Package Installation (Intermediate)**

Create a playbook that:
1. Updates package cache
2. Installs htop
3. Installs curl

**Solution:**
```yaml
---
- name: Install system tools
  hosts: all
  become: yes
  tasks:
    - name: Update package cache
      apt:
        update_cache: yes
    
    - name: Install htop
      apt:
        name: htop
        state: present
    
    - name: Install curl
      apt:
        name: curl
        state: present
```

---

### 14. Further Reading & Next Chapter Preview

**Next Chapter: "Nginx Installation Playbook"**

Now that you understand playbooks, you'll create a real-world playbook that:
- Installs Nginx web server
- Starts the service
- Enables it on boot
- Verifies it's working

This is your first production-ready playbook!

**Related Topics:**
- Variables in playbooks
- Handlers (trigger tasks on changes)
- Roles (organize playbooks)
- Templates (dynamic configuration files)
- Ansible Galaxy (community playbooks)

**Recommended Resources:**
- YAML tutorial: yaml.org/start.html
- Ansible Playbooks guide: docs.ansible.com/playbooks
- YAML linter: yamllint.com

**Congratulations!** 🎉

You've learned to create playbooks - the foundation of Ansible automation. You can now write reusable, documented automation scripts that your entire team can use.

In the next chapter, you'll create your first real-world playbook to install and configure Nginx web server. This is where theory meets practice!

Remember: "Playbooks turn knowledge into code. Write once, run forever!"
