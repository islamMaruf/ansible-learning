## Ansible Inventory Configuration: Managing Your Server Fleet

### Prerequisites

**What You Need to Know:**
- Ansible is installed on your control node
- Basic understanding of IP addresses
- Familiarity with server concepts
- Understanding of groups/categories

**Required Setup:**
- Ansible installed (from previous chapter)
- At least one server to manage (or use localhost for practice)
- SSH access to servers (we'll cover this more in next chapter)
- Text editor (vim, nano, or VS Code)

**Estimated Reading Time:** 35-40 minutes

---

### 1. Introduction

**Why This Matters:**

You have Ansible installed. Great! But how does Ansible know which servers to manage? That's where the **inventory file** comes in.

Imagine you're a teacher with 100 students. You need a class roster to know:
- Who your students are
- How to contact them
- Which groups they belong to (Math team, Science club, etc.)

The Ansible inventory is exactly like that roster. It tells Ansible:
- Which servers exist
- How to connect to them (IP addresses)
- How they're organized (groups like "webservers", "databases")
- Special settings for each server

**What You'll Learn:**
- What is an inventory file and why it's crucial
- Location and structure of `/etc/ansible/hosts`
- How to add servers to inventory
- Creating and using server groups
- Understanding the `ansible_host` variable
- Organizing servers by environment (dev, staging, production)
- Using the `ansible-inventory` command
- Variables in inventory files
- Best practices for inventory management

**The Problem Being Solved:**

Without an inventory file, you'd have to specify server IP addresses every time you run an Ansible command. For 100 servers, that's impossible to manage. The inventory file solves this by:
- Centralizing all server information
- Grouping related servers together
- Allowing you to target groups instead of individual servers
- Storing connection parameters in one place

---

### 2. Concept Overview

**What is an Inventory File?**

An inventory file is a configuration file that lists:
1. **Hosts (servers):** Individual servers you want to manage
2. **Groups:** Collections of related hosts
3. **Variables:** Settings that apply to hosts or groups

**Basic Structure:**

```ini
# Individual server
server1 ansible_host=192.168.1.10

# Group of servers
[webservers]
web1 ansible_host=192.168.1.11
web2 ansible_host=192.168.1.12
web3 ansible_host=192.168.1.13

[databases]
db1 ansible_host=192.168.1.20
db2 ansible_host=192.168.1.21
```

**Key Concepts:**

1. **Host:** A single server (like `server1`)
2. **Host Alias:** Friendly name for a server (like `web1` instead of IP)
3. **ansible_host:** Variable that stores the actual IP address or hostname
4. **Group:** Collection of hosts within square brackets `[groupname]`
5. **Variables:** Configuration options like `ansible_user`, `ansible_port`

**Default Inventory Location:**

```
/etc/ansible/hosts
```

This is the default file Ansible reads when you don't specify a different inventory.

**Inventory Hierarchy:**

```
All Hosts (implicit group: 'all')
├── webservers (group)
│   ├── web1
│   ├── web2
│   └── web3
├── databases (group)
│   ├── db1
│   └── db2
└── ungrouped (implicit, hosts not in any group)
```

---

### 3. Understanding `/etc/ansible/hosts`

**Location and Permissions:**

```bash
# View the file
cat /etc/ansible/hosts

# Edit the file (requires sudo)
sudo vim /etc/ansible/hosts

# Or with nano
sudo nano /etc/ansible/hosts
```

**Default File Content:**

When first installed, the file contains examples and comments:

```ini
# This is the default ansible 'hosts' file.
#
# It should live in /etc/ansible/hosts
#
#   - Comments begin with the '#' character
#   - Blank lines are ignored
#   - Groups of hosts are delimited by [header] elements
#   - You can enter hostnames or ip addresses
#   - A hostname/ip can be a member of multiple groups

# Ex 1: Ungrouped hosts, specify before any group headers.

## green.example.com
## blue.example.com
## 192.168.100.1
## 192.168.100.10

# Ex 2: A collection of hosts belonging to the 'webservers' group

## [webservers]
## alpha.example.com
## beta.example.com
## 192.168.1.100
## 192.168.1.110
```

Notice: Everything is commented out with `##`. These are examples.

---

### 4. Creating Your First Inventory

**Scenario from the Tutorial:**

You have 3 servers that need to be managed:
- Server 1: `43.204.234.112` (example IP)
- Server 2: `65.0.97.245` (example IP)
- Server 3: `13.127.192.88` (example IP)

**Step 1: Open the Inventory File**

```bash
sudo vim /etc/ansible/hosts
```

**Step 2: Create a Group**

Add at the end of the file:

```ini
[servers]
```

This creates a group called "servers".

**Step 3: Add Servers to the Group**

```ini
[servers]
server1 ansible_host=43.204.234.112
server2 ansible_host=65.0.97.245
server3 ansible_host=13.127.192.88
```

**What This Means:**

- `server1`, `server2`, `server3` are **aliases** (friendly names)
- `ansible_host=<IP>` tells Ansible the actual IP address
- All three servers are in the `[servers]` group

**Step 4: Save the File**

In vim:
```
:wq
```

In nano:
```
Ctrl+X, then Y, then Enter
```

**Step 5: Verify Your Inventory**

```bash
ansible-inventory --list
```

**Expected Output:**

```json
{
    "_meta": {
        "hostvars": {
            "server1": {
                "ansible_host": "43.204.234.112"
            },
            "server2": {
                "ansible_host": "65.0.97.245"
            },
            "server3": {
                "ansible_host": "13.127.192.88"
            }
        }
    },
    "all": {
        "children": [
            "servers",
            "ungrouped"
        ]
    },
    "servers": {
        "hosts": [
            "server1",
            "server2",
            "server3"
        ]
    }
}
```

**Understanding the Output:**

- `all`: Implicit group containing all hosts
- `servers`: Your custom group
- `hostvars`: Variables for each host
- `ansible_host`: The IP addresses you configured

---

### 5. Deep Dive: Inventory Variables

**Essential Inventory Variables:**

**1. ansible_host**

Specifies the IP address or hostname:

```ini
web1 ansible_host=192.168.1.10
web2 ansible_host=webserver.example.com
```

**2. ansible_port**

Specify SSH port (default is 22):

```ini
server1 ansible_host=192.168.1.10 ansible_port=2222
```

**3. ansible_user**

Specify the user to login as:

```ini
server1 ansible_host=192.168.1.10 ansible_user=ubuntu
```

**4. ansible_ssh_private_key_file**

Path to SSH private key:

```ini
server1 ansible_host=192.168.1.10 ansible_ssh_private_key_file=/home/ubuntu/.ssh/my-key.pem
```

**5. ansible_python_interpreter**

Specify Python interpreter:

```ini
server1 ansible_host=192.168.1.10 ansible_python_interpreter=/usr/bin/python3
```

**6. ansible_connection**

Connection type (ssh, local, docker):

```ini
localhost ansible_connection=local
```

---

### 6. Advanced Inventory Patterns

**Pattern 1: Multiple Groups with Shared Variables**

From the tutorial, let's say you want:
- `server1` and `server2` in "servers" group
- `server3` in "production" group

```ini
[servers]
server1 ansible_host=43.204.234.112
server2 ansible_host=65.0.97.245

[production]
server3 ansible_host=13.127.192.88
```

Now:
- Running against `servers` group affects server1 and server2
- Running against `production` affects only server3

**Pattern 2: Group Variables**

Apply variables to all hosts in a group:

```ini
[servers]
server1 ansible_host=43.204.234.112
server2 ansible_host=65.0.97.245
server3 ansible_host=13.127.192.88

[servers:vars]
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
ansible_python_interpreter=/usr/bin/python3
ansible_user=ubuntu
```

The `[servers:vars]` section applies these variables to ALL servers in the `servers` group.

**What This Achieves:**

- All servers in `[servers]` group use the same SSH key
- All use Python 3 interpreter
- All login as user `ubuntu`

**Pattern 3: Parent-Child Group Relationships**

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20
db2 ansible_host=192.168.1.21

[production:children]
webservers
databases
```

The `[production:children]` creates a parent group that includes both webservers and databases.

Now you can target:
- `webservers` - affects only web1, web2
- `databases` - affects only db1, db2
- `production` - affects all four servers

**Pattern 4: Multi-Environment Setup**

```ini
[dev_servers]
dev1 ansible_host=192.168.1.10
dev2 ansible_host=192.168.1.11

[staging_servers]
stage1 ansible_host=192.168.1.20
stage2 ansible_host=192.168.1.21

[prod_servers]
prod1 ansible_host=192.168.1.30
prod2 ansible_host=192.168.1.31
prod3 ansible_host=192.168.1.32
prod4 ansible_host=192.168.1.33

[dev_servers:vars]
environment=development

[staging_servers:vars]
environment=staging

[prod_servers:vars]
environment=production
```

**Pattern 5: Using the 'all' Group**

Apply variables to ALL hosts:

```ini
[servers]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20

[all:vars]
ansible_ssh_private_key_file=/home/ubuntu/keys/master.pem
ansible_python_interpreter=/usr/bin/python3
ansible_user=ubuntu
```

Now all servers (regardless of group) inherit these variables.

---

### 7. Practical Examples from the Tutorial

**Example 1: Basic Three-Server Setup**

```ini
[servers]
server1 ansible_host=43.204.234.112
server2 ansible_host=65.0.97.245
server3 ansible_host=13.127.192.88

[servers:vars]
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
ansible_python_interpreter=/usr/bin/python3
ansible_user=ubuntu
```

**Why This Works:**

1. Three servers grouped together
2. All share the same SSH key (from Ansible master)
3. All use Python 3
4. All accessed via `ubuntu` user

**Example 2: Separating Development and Production**

```ini
[dev_servers]
server1 ansible_host=43.204.234.112
server2 ansible_host=65.0.97.245

[prod_servers]
server3 ansible_host=13.127.192.88

[all:vars]
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
ansible_python_interpreter=/usr/bin/python3
ansible_user=ubuntu
```

**Benefits:**

- Can target dev servers separately: `ansible dev_servers -m ping`
- Can target production separately: `ansible prod_servers -m ping`
- Both share common SSH configuration

**Example 3: The Key File Problem (From Tutorial)**

At first, the instructor tried:

```ini
[production]
server3 ansible_host=13.127.192.88
```

Without group variables. This caused:

```
server3 | UNREACHABLE!
```

**Why?** Because server3 didn't have the SSH key configuration.

**Solution:**

```ini
[production]
server3 ansible_host=13.127.192.88

[production:vars]
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
ansible_python_interpreter=/usr/bin/python3
ansible_user=ubuntu
```

OR better yet, use `[all:vars]` so all groups inherit the settings.

---

### 8. Using ansible-inventory Command

**View Complete Inventory:**

```bash
ansible-inventory --list
```

Shows all hosts, groups, and variables in JSON format.

**View Inventory as YAML:**

```bash
ansible-inventory --list -y
```

More human-readable format.

**View Specific Host:**

```bash
ansible-inventory --host server1
```

Shows all variables for server1:

```json
{
    "ansible_host": "43.204.234.112",
    "ansible_python_interpreter": "/usr/bin/python3",
    "ansible_ssh_private_key_file": "/home/ubuntu/keys/ansible-master-key-demo.pem",
    "ansible_user": "ubuntu"
}
```

**View Graph:**

```bash
ansible-inventory --graph
```

Shows hierarchy:

```
@all:
  |--@servers:
  |  |--server1
  |  |--server2
  |  |--server3
  |--@ungrouped:
```

**Check for Errors:**

```bash
ansible-inventory --list --check
```

Validates inventory syntax without executing anything.

---

### 9. Testing Your Inventory

**Test 1: Ping All Servers**

```bash
ansible all -m ping
```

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

**Test 2: Ping Specific Group**

```bash
ansible servers -m ping
```

Pings only servers in the `[servers]` group.

**Test 3: Ping Single Host**

```bash
ansible server1 -m ping
```

Pings only server1.

**Test 4: Run Command on All Servers**

```bash
ansible all -a "free -h"
```

Check RAM on all servers:

```
server1 | CHANGED | rc=0 >>
              total        used        free      shared  buff/cache   available
Mem:           965M        215M         75M        1.0M        674M        615M
Swap:            0B          0B          0B

server2 | CHANGED | rc=0 >>
              total        used        free      shared  buff/cache   available
Mem:           965M        220M         70M        1.0M        675M        610M
Swap:            0B          0B          0B
```

**Test 5: Target Multiple Groups**

```bash
ansible 'servers:production' -m ping
```

Targets hosts in either `servers` OR `production` groups.

---

### 10. Inventory Best Practices

**Best Practice 1: Use Meaningful Names**

❌ Bad:
```ini
[group1]
s1 ansible_host=192.168.1.10
s2 ansible_host=192.168.1.11
```

✅ Good:
```ini
[webservers]
web-prod-1 ansible_host=192.168.1.10
web-prod-2 ansible_host=192.168.1.11
```

**Best Practice 2: Organize by Function and Environment**

```ini
[web_production]
web-prod-1 ansible_host=192.168.1.10
web-prod-2 ansible_host=192.168.1.11

[web_staging]
web-stage-1 ansible_host=192.168.2.10

[db_production]
db-prod-1 ansible_host=192.168.1.20

[db_staging]
db-stage-1 ansible_host=192.168.2.20
```

**Best Practice 3: Use Group Variables Wisely**

```ini
[production:children]
web_production
db_production

[production:vars]
environment=production
backup_enabled=true
monitoring_enabled=true

[staging:children]
web_staging
db_staging

[staging:vars]
environment=staging
backup_enabled=false
monitoring_enabled=false
```

**Best Practice 4: Keep SSH Keys Secure**

```ini
[all:vars]
ansible_ssh_private_key_file=/home/ubuntu/.ssh/ansible-key.pem
```

Ensure the key file has proper permissions:
```bash
chmod 400 /home/ubuntu/.ssh/ansible-key.pem
```

**Best Practice 5: Document Your Inventory**

```ini
# Production Web Servers
# Updated: 2024-01-15
# Contact: ops-team@company.com
[webservers]
web1 ansible_host=192.168.1.10  # Primary web server
web2 ansible_host=192.168.1.11  # Secondary web server
```

**Best Practice 6: Use Separate Inventory Files**

Instead of one huge `/etc/ansible/hosts`, create multiple files:

```
inventories/
├── production.ini
├── staging.ini
└── development.ini
```

Use with `-i` flag:
```bash
ansible -i inventories/production.ini all -m ping
```

---

### 11. Troubleshooting Inventory Issues

**Issue 1: "No hosts matched"**

**Problem:**
```bash
$ ansible webservers -m ping
[WARNING]: No hosts matched, nothing to do
```

**Cause:** Group name typo or group doesn't exist.

**Solution:**
```bash
# Check inventory
ansible-inventory --graph

# Verify group names match
ansible-inventory --list
```

**Issue 2: "UNREACHABLE" Error**

**Problem:**
```
server1 | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh",
    "unreachable": true
}
```

**Causes:**
1. Wrong IP address
2. SSH key not configured
3. Server not accessible

**Solution:**
```bash
# Test SSH manually
ssh -i /path/to/key.pem ubuntu@<IP>

# Check inventory variables
ansible-inventory --host server1
```

**Issue 3: Variables Not Applied**

**Problem:** Group variables not being used.

**Cause:** Syntax error in inventory.

**Check:**
```ini
# Wrong - missing colon
[servers vars]

# Correct
[servers:vars]
```

**Issue 4: "Permission Denied" When Editing**

**Problem:**
```bash
$ vim /etc/ansible/hosts
E212: Can't open file for writing
```

**Solution:**
```bash
sudo vim /etc/ansible/hosts
```

**Issue 5: Inventory Not Loading**

**Problem:** Ansible doesn't see your hosts.

**Check default location:**
```bash
ansible --version | grep "config file"
```

**Verify hosts file exists:**
```bash
ls -l /etc/ansible/hosts
```

---

### 12. Mental Models & Analogies

**Analogy 1: Inventory as a Phone Book**

Think of inventory like a phone book:
- **Names:** Server aliases (web1, db1)
- **Phone numbers:** IP addresses
- **Groups:** Categories (Friends, Family, Work)
- **Notes:** Variables (ansible_user, ansible_port)

Just as you organize contacts by categories, you organize servers by groups.

**Analogy 2: Inventory as a Classroom Roster**

- **Student names:** Server names
- **Groups:** Math class, Science class
- **Contact info:** IP addresses and connection details
- **Special notes:** Who needs extra help (special variables)

**Mental Model: Hierarchical Organization**

```
Company (all)
├── Department (servers)
│   ├── Team (webservers)
│   │   └── Individual (web1, web2)
│   └── Team (databases)
│       └── Individual (db1, db2)
└── Department (production)
    └── Individual (prod1, prod2)
```

This hierarchy lets you target:
- Individuals: `ansible web1`
- Teams: `ansible webservers`
- Departments: `ansible servers`
- Company: `ansible all`

---

### 13. Key Takeaways

**Essential Concepts:**

1. **Inventory file** (`/etc/ansible/hosts`) is where you define all servers to manage.

2. **ansible_host variable** stores the actual IP address or hostname of each server.

3. **Groups** are created with `[groupname]` and organize related servers.

4. **Group variables** (`[groupname:vars]`) apply settings to all servers in a group.

5. **[all:vars]** applies variables to every server in the inventory.

6. **ansible-inventory command** lets you view and validate your inventory.

7. **Multiple groups** allow flexible targeting (servers, production, webservers, etc.).

8. **Host aliases** provide friendly names instead of remembering IP addresses.

9. **SSH key configuration** is typically done via `ansible_ssh_private_key_file` variable.

10. **Test inventory** with `ansible <group> -m ping` before running real tasks.

**Quick Reference:**

```ini
# Basic structure
[groupname]
hostname ansible_host=IP_ADDRESS

# With variables
[groupname]
host1 ansible_host=192.168.1.10
host2 ansible_host=192.168.1.11

[groupname:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/path/to/key.pem
```

---

### 14. Practice Exercises

**Exercise 1: Create Basic Inventory (Beginner)**

Create an inventory with:
- 3 servers named web1, web2, web3
- Group called "webservers"
- Use localhost with different ports (2222, 2223, 2224)

**Solution:**
```ini
[webservers]
web1 ansible_host=localhost ansible_port=2222
web2 ansible_host=localhost ansible_port=2223
web3 ansible_host=localhost ansible_port=2224
```

---

**Exercise 2: Multi-Environment Inventory (Intermediate)**

Create inventory with:
- Development group: 2 servers
- Production group: 3 servers
- Different SSH users for each environment

**Solution:**
```ini
[development]
dev1 ansible_host=192.168.1.10
dev2 ansible_host=192.168.1.11

[production]
prod1 ansible_host=192.168.1.20
prod2 ansible_host=192.168.1.21
prod3 ansible_host=192.168.1.22

[development:vars]
ansible_user=developer

[production:vars]
ansible_user=admin
```

---

**Exercise 3: Hierarchical Groups (Advanced)**

Create:
- Web servers (3 servers)
- Database servers (2 servers)
- Parent group "production" containing both

**Solution:**
```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11
web3 ansible_host=192.168.1.12

[databases]
db1 ansible_host=192.168.1.20
db2 ansible_host=192.168.1.21

[production:children]
webservers
databases
```

---

### 15. Further Reading & Next Chapter Preview

**Next Chapter: "SSH Key Management"**

Now that your inventory is configured, you need to understand:
- How SSH works with Ansible
- Generating SSH key pairs
- Copying keys to servers using SCP
- SSH key permissions (chmod 400)
- Passwordless authentication
- Troubleshooting SSH connection issues

**Related Concepts:**

- Dynamic Inventory (pulling server lists from cloud providers)
- Inventory Plugins
- YAML inventory format
- Variables precedence
- Host and group variables in separate files

**Recommended Resources:**

- Ansible Inventory Documentation: docs.ansible.com/inventory
- Inventory Best Practices Guide
- Dynamic Inventory Tutorial

**Pro Tips:**

1. Start simple, add complexity as needed
2. Test after every change (`ansible-inventory --list`)
3. Use version control for inventory files
4. Document your grouping strategy
5. Regularly review and clean up inventory

**Congratulations!** 🎉

You now understand how to configure and organize your server inventory. This is a critical skill that you'll use every day with Ansible.

In the next chapter, you'll learn how to set up SSH key authentication so Ansible can actually connect to and manage those servers. That's where the automation really begins!
