## Ansible Ad-Hoc Commands: Quick Task Execution

### Prerequisites

**What You Need to Know:**
- Ansible installed and SSH keys configured
- Inventory file is set up
- Basic Linux commands (free, df, uptime)
- Understanding of Ansible modules concept

**Required Setup:**
- Working Ansible installation
- Configured inventory with accessible servers
- SSH keys properly configured

**Estimated Reading Time:** 30-35 minutes

---

### 1. Introduction

**Why This Matters:**

You've set up Ansible, configured inventory, and sorted out SSH keys. Now it's time to actually DO something! Ad-hoc commands are Ansible's way of running quick, one-off tasks across multiple servers.

Imagine you need to:
- Check RAM usage on all 100 servers (takes 1 command, not 100)
- Update packages on all servers (takes 2 minutes, not 2 days)
- Verify a service is running everywhere (instant, not hours)

Ad-hoc commands make these tasks trivial.

**What You'll Learn:**
- What ad-hoc commands are and when to use them
- Difference between ad-hoc commands and playbooks
- Using the `ping` module to test connectivity
- Running shell commands across servers (free, df, uptime)
- Updating servers with the `apt` module
- Understanding modules vs. shell commands
- Real-world use cases from the tutorial
- When to use ad-hoc commands vs. playbooks

**The Problem Being Solved:**

Before Ansible, checking RAM on 100 servers meant:
```bash
ssh server1 "free -h"  # 1
ssh server2 "free -h"  # 2
ssh server3 "free -h"  # 3
# ... 97 more times ...
```

With Ansible ad-hoc:
```bash
ansible all -a "free -h"  # Done! All 100 at once!
```

---

### 2. Concept Overview

**What Are Ad-Hoc Commands?**

Ad-hoc commands are one-liners that execute tasks across servers without writing a playbook.

**Syntax:**
```bash
ansible <hosts> -m <module> -a "<arguments>"
```

**Components:**
- `ansible` - The command
- `<hosts>` - Target servers (from inventory)
- `-m <module>` - Module to use (optional)
- `-a "<arguments>"` - Arguments for the module

**Examples:**

```bash
# Ping all servers
ansible all -m ping

# Check disk space
ansible all -a "df -h"

# Restart a service
ansible webservers -m service -a "name=nginx state=restarted" --become
```

**Ad-Hoc vs. Playbooks:**

| Feature | Ad-Hoc Commands | Playbooks |
|---------|----------------|-----------|
| Use case | Quick one-off tasks | Complex multi-step automation |
| Reusability | Not reusable | Stored and reused |
| Complexity | Single task | Multiple tasks |
| Documentation | Not documented | Self-documenting |
| Example | Check uptime | Deploy application |

**When to Use Ad-Hoc:**
- Quick checks (RAM, disk, uptime)
- One-time changes
- Testing connectivity
- Emergency fixes
- Information gathering

**When to Use Playbooks:**
- Repeated tasks
- Complex workflows
- Multiple related tasks
- Need documentation
- Configuration management

---

### 3. Understanding Modules vs. Shell Commands

**Two Ways to Run Commands:**

**Method 1: Shell/Command Module (Default)**

```bash
# Runs as shell command
ansible all -a "free -h"

# Equivalent to:
ansible all -m shell -a "free -h"
```

**What happens:** Ansible runs the command in the shell on remote servers.

**Method 2: Specific Modules**

```bash
# Uses Ansible's ping module
ansible all -m ping
```

**What happens:** Ansible uses a specialized Python module.

**Key Differences:**

**Shell Commands:**
```bash
ansible all -a "sudo apt-get update"
```
- ❌ Not idempotent (runs every time)
- ❌ Less portable (platform-specific)
- ❌ No built-in error handling
- ✅ Quick for simple commands
- ✅ Flexible (any command)

**Ansible Modules:**
```bash
ansible all -m apt -a "update_cache=yes" --become
```
- ✅ Idempotent (smart execution)
- ✅ Cross-platform (when applicable)
- ✅ Better error handling
- ✅ Structured output
- ❌ Need to learn module syntax

**From the Tutorial:**

The instructor mentions this is an important concept:
> "Ad-hoc commands are great for tasks you repeat rarely. Modules are better than shell commands because they provide idempotency and better control."

---

### 4. Step-by-Step: Your First Ad-Hoc Commands

**Command 1: Ping All Servers**

```bash
ansible servers -m ping
```

**What this does:**
- Tests connectivity to all servers in `[servers]` group
- Uses Ansible's `ping` module (not ICMP ping)
- Verifies Python is working on remote servers

**Expected Output:**
```
server1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
server2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
server3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

**Understanding the Output:**
- `SUCCESS` - Connection worked
- `"changed": false` - No changes made (good!)
- `"ping": "pong"` - Response from server

**First Time Connection:**

On first connection, you might see:
```
The authenticity of host can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` for each server (one time only).

---

**Command 2: Check RAM Usage**

From the tutorial:

```bash
ansible servers -a "free -h"
```

**What this does:**
- Runs `free -h` command on all servers
- Shows memory (RAM) usage
- `-h` flag shows human-readable format (MB, GB)

**Expected Output:**
```
server1 | CHANGED | rc=0 >>
              total        used        free      shared  buff/cache   available
Mem:           965M        215M         75M        1.0M        674M        615M
Swap:            0B          0B          0B

server2 | CHANGED | rc=0 >>
              total        used        free      shared  buff/cache   available
Mem:           965M        220M         70M        1.0M        675M        610M
Swap:            0B          0B          0B

server3 | CHANGED | rc=0 >>
              total        used        free      shared  buff/cache   available
Mem:           965M        218M         72M        1.0M        674M        612M
Swap:            0B          0B          0B
```

**Understanding the Output:**
- `CHANGED` - Command executed (always shows for shell commands)
- `rc=0` - Return code 0 (success)
- Output shows memory stats for each server

**What You Can See:**
- Total RAM: 965 MB
- Used: ~215-220 MB
- Free: ~70-75 MB
- Available: ~610-615 MB

All servers have similar configurations!

---

**Command 3: Update All Servers**

From the tutorial, the BIG one:

```bash
ansible servers -a "sudo apt-get update"
```

**What this does:**
- Runs package manager update on ALL servers
- Updates package lists (not the packages themselves)
- Equivalent to SSH'ing into each and running update

**Expected Output:**
```
server1 | CHANGED | rc=0 >>
Hit:1 http://archive.ubuntu.com/ubuntu focal InRelease
Get:2 http://archive.ubuntu.com/ubuntu focal-updates InRelease [114 kB]
Get:3 http://archive.ubuntu.com/ubuntu focal-security InRelease [114 kB]
Fetched 228 kB in 2s (114 kB/s)
Reading package lists... Done

server2 | CHANGED | rc=0 >>
[Similar output...]

server3 | CHANGED | rc=0 >>
[Similar output...]
```

**From the Tutorial:**

> "This is the magic moment! All three servers updated in 3 seconds. Manoj (the system admin) would have spent hours doing this manually. We did it in seconds!"

The instructor's excitement is genuine - this is the "wow" moment where Ansible's power becomes obvious.

---

**Command 4: Check Uptime**

```bash
ansible servers -a "uptime"
```

**What this does:**
- Shows how long each server has been running
- Displays load averages
- Useful for checking if servers were recently rebooted

**Expected Output:**
```
server1 | CHANGED | rc=0 >>
 15:43:21 up 49 min,  1 user,  load average: 0.00, 0.01, 0.00

server2 | CHANGED | rc=0 >>
 15:43:21 up 49 min,  1 user,  load average: 0.00, 0.00, 0.00

server3 | CHANGED | rc=0 >>
 15:43:22 up 49 min,  1 user,  load average: 0.00, 0.00, 0.00
```

**Reading the Output:**
- `15:43:21` - Current time
- `up 49 min` - Server running for 49 minutes
- `1 user` - One user logged in (the Ansible connection)
- `load average: 0.00, 0.01, 0.00` - System load (1m, 5m, 15m averages)

All servers booted around the same time (makes sense - they were created together in AWS).

---

**Command 5: Check Disk Space**

```bash
ansible servers -a "df -h"
```

**What this does:**
- Shows disk usage on all servers
- `-h` for human-readable (GB, MB)

**Expected Output:**
```
server1 | CHANGED | rc=0 >>
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       7.7G  1.8G  5.9G  24% /
/dev/xvda15     105M  5.2M  100M   5% /boot/efi
tmpfs           483M     0  483M   0% /run/user/1000

[Similar for server2 and server3...]
```

---

### 5. Practical Scenarios from the Tutorial

**Scenario 1: The Time Savings Calculation**

**Manual approach** (100 servers):
- Connect to server: 30 seconds
- Run command: 10 seconds
- Total per server: 40 seconds
- × 100 servers = 4,000 seconds = **67 minutes**

**Ansible approach** (100 servers):
```bash
ansible all -a "uptime"
```
- Time: **3 seconds** (parallel execution)

**Time saved:** 66 minutes and 57 seconds!

And that's for ONE command. Imagine updating, checking logs, restarting services...

**Scenario 2: Emergency Security Patch**

It's 2 AM. Critical OpenSSL vulnerability discovered.

**Without Ansible:**
- Wake up entire team
- Divide 500 servers among team
- Each person SSH's into assigned servers
- Hours of work
- High chance of missing servers

**With Ansible:**
```bash
ansible all -a "sudo apt-get update && sudo apt-get upgrade openssl -y"
```
- One person
- One command
- 5 minutes
- Zero missed servers
- Go back to sleep 😴

**Scenario 3: Information Gathering**

New manager asks: "What's the RAM usage across our fleet?"

**Without Ansible:**
- Excel spreadsheet
- SSH into each server
- Copy RAM info
- Paste into Excel
- Hours of work

**With Ansible:**
```bash
ansible all -a "free -h" > ram-report.txt
```
- Done in seconds
- Send to manager
- Look like a superhero 🦸

---

### 6. Common Use Cases

**Use Case 1: Check Service Status**

```bash
# Check if Nginx is running
ansible webservers -a "systemctl status nginx"

# Check all services
ansible all -a "systemctl list-units --type=service --state=running"
```

**Use Case 2: File Operations**

```bash
# Check if file exists
ansible all -a "ls -la /etc/nginx/nginx.conf"

# View file contents
ansible all -a "cat /etc/hosts"

# Find large files
ansible all -a "find /var/log -size +100M"
```

**Use Case 3: Network Diagnostics**

```bash
# Check network interfaces
ansible all -a "ip addr show"

# Test connectivity to external site
ansible all -a "ping -c 3 google.com"

# Check open ports
ansible all -a "netstat -tuln"
```

**Use Case 4: User Management**

```bash
# List users
ansible all -a "cat /etc/passwd"

# Check who's logged in
ansible all -a "who"

# View login history
ansible all -a "last -10"
```

**Use Case 5: Process Monitoring**

```bash
# Show running processes
ansible all -a "ps aux"

# Check specific process
ansible all -a "ps aux | grep nginx"

# Show top processes
ansible all -a "top -b -n 1 | head -20"
```

---

### 7. Advanced Ad-Hoc Patterns

**Pattern 1: Target Specific Servers**

```bash
# Single server
ansible server1 -m ping

# Multiple servers
ansible server1:server2 -m ping

# All except one
ansible all:!server3 -m ping

# Intersection of groups
ansible webservers:&production -m ping
```

**Pattern 2: Using Different Modules**

```bash
# Copy module
ansible all -m copy -a "src=/local/file dest=/remote/file"

# File module  
ansible all -m file -a "path=/tmp/test state=touch"

# User module
ansible all -m user -a "name=johndoe state=present" --become

# Package module
ansible all -m apt -a "name=nginx state=present" --become
```

**Pattern 3: Privilege Escalation**

```bash
# Become root (sudo)
ansible all -a "apt-get update" --become

# Become specific user
ansible all -a "whoami" --become-user=www-data

# With password prompt
ansible all -a "apt-get update" --become --ask-become-pass
```

**Pattern 4: Parallel Execution Control**

```bash
# Default (5 servers at a time)
ansible all -m ping

# Increase parallelism (20 at a time)
ansible all -m ping -f 20

# Serial (one at a time)
ansible all -m ping -f 1
```

**Pattern 5: Output Formatting**

```bash
# One line per host
ansible all -m ping -o

# Tree format
ansible all -m ping --tree /tmp/ansible-output
```

---

### 8. Troubleshooting Ad-Hoc Commands

**Issue 1: "No hosts matched"**

**Problem:**
```bash
$ ansible webservers -m ping
[WARNING]: No hosts matched, nothing to do
```

**Solution:**
```bash
# Check inventory
ansible-inventory --graph

# Verify group exists
ansible-inventory --list | grep webservers
```

---

**Issue 2: "Permission denied"**

**Problem:**
```bash
$ ansible all -a "apt-get update"
[...] permission denied
```

**Solution:**
```bash
# Add --become flag
ansible all -a "apt-get update" --become
```

---

**Issue 3: Command Fails on Some Servers**

**Problem:**
Some servers succeed, others fail.

**Solution:**
```bash
# Continue on error
ansible all -a "some-command" --ignore-errors

# Or check which servers failed
ansible all -m ping
# Then target only failed ones
```

---

**Issue 4: Output Too Verbose**

**Problem:**
Too much output flooding screen.

**Solution:**
```bash
# Redirect to file
ansible all -a "command" > output.txt

# Or use -o for one-line output
ansible all -m ping -o
```

---

### 9. Best Practices

**Best Practice 1: Test Before Production**

```bash
# Test on one server first
ansible server1 -a "command"

# Then on all
ansible all -a "command"
```

**Best Practice 2: Use Specific Modules**

```bash
# ❌ Don't
ansible all -a "sudo apt-get install nginx"

# ✅ Do
ansible all -m apt -a "name=nginx state=present" --become
```

Why? Modules are idempotent, safer, and provide better error handling.

**Best Practice 3: Limit Scope When Possible**

```bash
# ❌ Don't run on all if only need webservers
ansible all -a "systemctl restart nginx"

# ✅ Do
ansible webservers -a "systemctl restart nginx" --become
```

**Best Practice 4: Document Your Commands**

Keep a command log:
```bash
# commands.log
2024-01-15 10:30 - Updated all servers: ansible all -a "sudo apt-get update"
2024-01-15 11:00 - Checked RAM: ansible all -a "free -h"
```

**Best Practice 5: Use Check Mode for Safety**

```bash
# Dry run (won't actually execute)
ansible all -m apt -a "name=nginx state=present" --check
```

---

### 10. Key Takeaways

1. **Ad-hoc commands** are one-liners for quick tasks across multiple servers.

2. **Syntax:** `ansible <hosts> -m <module> -a "<arguments>"`

3. **Use ad-hoc for:** Quick checks, one-time changes, testing, information gathering.

4. **Use playbooks for:** Complex tasks, repeated operations, documented procedures.

5. **Default module** is shell/command when `-m` is omitted.

6. **Modules are better** than shell commands (idempotent, safer, portable).

7. **Parallel execution** - Ansible runs on multiple servers simultaneously.

8. **Time savings are massive** - seconds vs. hours for multi-server tasks.

9. **--become flag** needed for commands requiring sudo/root.

10. **Test connectivity** with `ansible <hosts> -m ping` before other commands.

**Quick Command Reference:**

```bash
# Test connectivity
ansible all -m ping

# Run shell command
ansible all -a "command"

# Use specific module
ansible all -m module_name -a "arguments"

# With sudo
ansible all -a "command" --become

# Target specific group
ansible webservers -a "command"

# Multiple groups
ansible 'web:db' -a "command"
```

---

### 11. Practice Exercises

**Exercise 1: Basic Commands (Beginner)**

Run these commands and observe output:
```bash
ansible all -m ping
ansible all -a "hostname"
ansible all -a "whoami"
ansible all -a "pwd"
```

**Exercise 2: System Information (Beginner)**

Gather system info:
```bash
ansible all -a "uname -a"
ansible all -a "cat /etc/os-release"
ansible all -a "uptime"
```

**Exercise 3: Package Management (Intermediate)**

```bash
# Update package lists
ansible all -a "sudo apt-get update" --become

# Install a package
ansible all -m apt -a "name=htop state=present" --become

# Verify installation
ansible all -a "which htop"
```

**Exercise 4: Compare Speed (Advanced)**

Time the difference:

**Manual:**
```bash
time for i in server1 server2 server3; do
  ansible $i -a "uptime"
done
```

**Parallel:**
```bash
time ansible all -a "uptime"
```

Compare execution times!

---

### 12. Further Reading & Next Chapter Preview

**Next Chapter: "Introduction to Playbooks"**

Ad-hoc commands are great for quick tasks, but what about complex automation? That's where playbooks come in:

- What are playbooks
- YAML structure and syntax  
- Creating your first playbook
- Tasks, plays, and structure
- Running playbooks
- The power of reusable automation

**Congratulations!** 🎉

You can now execute commands across multiple servers instantly. You've experienced the time-saving power of Ansible firsthand. In the next chapter, you'll learn to create playbooks for even more powerful automation!

Remember: "Ad-hoc commands are Ansible's Swiss Army knife - quick, versatile, and always ready!"
