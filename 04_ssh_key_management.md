## SSH Key Management for Ansible: Secure Passwordless Authentication

### Prerequisites

**What You Need to Know:**
- Basic SSH concepts (connecting to servers)
- Ansible inventory is configured
- Understanding of public/private key cryptography basics
- Linux file permissions basics

**Required Setup:**
- Ansible master server (with Ansible installed)
- At least one target server to manage
- SSH access to target servers
- Terminal access

**Estimated Reading Time:** 40-45 minutes

---

### 1. Introduction

**Why This Matters:**

Imagine having to type passwords for 100 servers every time you run an Ansible command. Impossible, right? This is where SSH keys save the day.

SSH keys provide:
- **Passwordless authentication:** No typing passwords
- **Security:** Stronger than passwords
- **Automation:** Essential for Ansible to work automatically
- **Convenience:** One key opens all servers

Without proper SSH key setup, Ansible cannot connect to your servers. This chapter covers everything about setting up SSH keys for Ansible automation.

**What You'll Learn:**
- What SSH keys are and how they work
- Public vs. private keys explained
- Generating SSH key pairs
- Copying keys to servers using SCP (Secure Copy)
- Understanding file permissions (chmod 400)
- Configuring Ansible to use SSH keys
- SSH key troubleshooting
- Security best practices
- The complete workflow from key generation to Ansible usage

**The Problem Being Solved:**

**Old Way (Password-Based SSH):**
```bash
# SSH with password
ssh user@server1
Password: ********  # Type password

# SSH to next server
ssh user@server2
Password: ********  # Type again

# For 100 servers? Impossible!
```

**Ansible Way (Key-Based SSH):**
```bash
# Generate key once
ssh-keygen

# Copy to servers once
ssh-copy-id user@server1

# Now Ansible connects automatically
ansible all -m ping
# No passwords needed! ✅
```

---

### 2. Concept Overview

**What are SSH Keys?**

SSH (Secure Shell) keys are like a digital lock and key system:
- **Private key:** Your secret key (like a physical key you keep)
- **Public key:** The lock you put on servers (anyone can see it)

**How It Works:**

```
┌──────────────────┐                    ┌──────────────────┐
│  Ansible Master  │                    │  Target Server   │
├──────────────────┤                    ├──────────────────┤
│                  │                    │                  │
│  Private Key 🔑  │────────SSH────────►│  Public Key 🔓   │
│  (Secret)        │                    │  (Installed)     │
│                  │   Authentication   │                  │
│  Proves identity │◄───────✓──────────│  Verifies identity│
│                  │   Access Granted   │                  │
└──────────────────┘                    └──────────────────┘
```

**Key Pair Components:**

1. **Private Key:**
   - Stored on Ansible master
   - **Never shared** with anyone
   - Like your house key
   - File: `ansible-master-key-demo.pem` (example)

2. **Public Key:**
   - Copied to all target servers
   - Safe to share
   - Like a lock you install on doors
   - File: `ansible-master-key-demo.pem.pub`

**Authentication Flow:**

```
Step 1: Ansible master says "I want to connect"
        └─► Uses private key to prove identity

Step 2: Target server checks public key
        └─► "Does your private key match my public key?"

Step 3: If match: Access granted ✅
        If no match: Access denied ❌
```

---

### 3. Core Theory: SSH in Depth

**Why SSH Keys Are Essential for Ansible**

Ansible runs over SSH. Every connection requires authentication. With 100 servers:

- **With passwords:** 100 password prompts (impossible to automate)
- **With SSH keys:** 0 password prompts (fully automated)

**SSH Connection Types:**

1. **Password Authentication:**
   ```bash
   ssh ubuntu@192.168.1.10
   # Prompts for password
   ```

2. **Key-Based Authentication:**
   ```bash
   ssh -i ~/.ssh/my-key.pem ubuntu@192.168.1.10
   # No password needed
   ```

Ansible exclusively uses key-based authentication for automation.

**Key Files and Locations:**

**On Ansible Master:**

```
/home/ubuntu/.ssh/
├── id_rsa                    # Default private key
├── id_rsa.pub                # Default public key
├── ansible-master-key.pem    # Custom private key
├── known_hosts               # Server fingerprints
└── config                    # SSH configuration
```

**On Target Servers:**

```
/home/ubuntu/.ssh/
├── authorized_keys           # Public keys allowed to connect
└── known_hosts               # Server fingerprints
```

**Critical Concept: authorized_keys**

This file on target servers contains public keys of users allowed to connect:

```bash
# On target server
cat ~/.ssh/authorized_keys

ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC... ubuntu@ansible-master
```

When you "copy SSH key to server," you're actually adding your public key to this file.

---

### 4. Step-by-Step: From Key Generation to Ansible

**The Complete Workflow from the Tutorial:**

**Scenario:** You have:
- Ansible master server (where you are)
- 3 target servers to manage
- AWS EC2 instances with `.pem` key file

**Step 1: Understanding the AWS Key**

When you create EC2 instances on AWS, you download a `.pem` file:

```
ansible-master-key-demo.pem
```

This is your **private key**. AWS keeps the public key.

**Important:** All 3 servers were created with the SAME key pair. This means:
- One private key (`ansible-master-key-demo.pem`) can access all 3 servers
- This is intentional for easy management

**Step 2: Locate Your Key File**

On your local machine (laptop):

```bash
cd ~/Downloads
ls -la

# You should see:
ansible-master-key-demo.pem
```

**Step 3: Copy Key to Ansible Master Using SCP**

**What is SCP?**

SCP (Secure Copy Protocol) copies files between machines over SSH.

**Syntax:**
```bash
scp -i <key-for-destination> <source-file> <user>@<destination>:<path>
```

**From the Tutorial:**

```bash
# Copy key from laptop to Ansible master
scp -i ~/Downloads/ansible-master-key-demo.pem \
    ~/Downloads/ansible-master-key-demo.pem \
    ubuntu@<ansible-master-ip>:/home/ubuntu/keys/
```

**Breaking it down:**

```bash
scp                                    # Secure Copy command
-i ~/Downloads/ansible-master-key-demo.pem  # Key to connect to destination
~/Downloads/ansible-master-key-demo.pem     # File to copy (source)
ubuntu@<ansible-master-ip>              # Destination server
:/home/ubuntu/keys/                    # Destination path
```

**Step 4: Fix Permissions on Key File**

SSH keys require specific permissions for security:

```bash
# On Ansible master
chmod 400 /home/ubuntu/keys/ansible-master-key-demo.pem
```

**What does chmod 400 mean?**

```
4 0 0
│ │ │
│ │ └─► Others: No permissions (0)
│ └───► Group: No permissions (0)
└─────► Owner: Read only (4)
```

**Why this matters:**

SSH refuses to use keys if they're too permissive (security measure):

```bash
# Too permissive - SSH will reject
-rw-rw-r-- 1 ubuntu ubuntu 1234 ansible-master-key-demo.pem

# Correct - SSH will accept
-r-------- 1 ubuntu ubuntu 1234 ansible-master-key-demo.pem
```

**Error if permissions are wrong:**

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for '/home/ubuntu/keys/key.pem' are too open.
```

**Step 5: Verify Key Works**

Test SSH connection manually:

```bash
ssh -i /home/ubuntu/keys/ansible-master-key-demo.pem ubuntu@<server-ip>
```

If you connect without password, success! ✅

**Step 6: Configure Ansible Inventory**

Tell Ansible where the key is:

```ini
[servers]
server1 ansible_host=43.204.234.112
server2 ansible_host=65.0.97.245
server3 ansible_host=13.127.192.88

[servers:vars]
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
ansible_user=ubuntu
ansible_python_interpreter=/usr/bin/python3
```

**Step 7: Test with Ansible**

```bash
ansible servers -m ping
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

**Success!** Ansible can now connect to all servers without passwords.

---

### 5. Practical Examples and Detailed Walkthroughs

**Example 1: Creating Directory for Keys**

From the tutorial:

```bash
# On Ansible master
mkdir keys

# Verify
ls -la
drwxrwxr-x 2 ubuntu ubuntu 4096 Jul 11 15:30 keys
```

**Why create a keys directory?**

Organization! Instead of keys scattered everywhere:

```
❌ Bad:
/home/ubuntu/key1.pem
/home/ubuntu/another-key.pem
/tmp/old-key.pem

✅ Good:
/home/ubuntu/keys/
├── ansible-master-key-demo.pem
├── production-key.pem
└── development-key.pem
```

**Example 2: The SCP Command in Detail**

Let's break down the SCP command used in the tutorial:

```bash
scp -i ansible-master-key-demo.pem \
    ansible-master-key-demo.pem \
    ubuntu@<ansible-master-ip>:~/keys/
```

**What each part does:**

1. **`scp`** - The secure copy command

2. **`-i ansible-master-key-demo.pem`**
   - Authentication key for the destination server
   - Allows you to connect to Ansible master

3. **`ansible-master-key-demo.pem`**
   - The file you want to copy
   - In this case, it's the same as authentication key

4. **`ubuntu@<ansible-master-ip>`**
   - `ubuntu` - Username on destination
   - `<ansible-master-ip>` - IP of Ansible master

5. **`:~/keys/`**
   - `:` separates destination from path
   - `~/keys/` - Destination directory (expands to `/home/ubuntu/keys/`)

**Example 3: Understanding PWD for Paths**

From the tutorial, to get the full path:

```bash
cd keys
pwd
```

**Output:**
```
/home/ubuntu/keys
```

**Why use full paths?**

Ansible inventory requires absolute paths:

```ini
# ❌ Won't work
ansible_ssh_private_key_file=keys/ansible-master-key-demo.pem

# ✅ Will work
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
```

**Example 4: Checking Key File After Copy**

```bash
cd keys
ls -la
```

**Output:**
```
total 12
drwxrwxr-x 2 ubuntu ubuntu 4096 Jul 11 15:32 .
drwxr-xr-x 6 ubuntu ubuntu 4096 Jul 11 15:30 ..
-rw------- 1 ubuntu ubuntu 1678 Jul 11 15:32 ansible-master-key-demo.pem
```

**What to verify:**
1. File exists ✅
2. Owned by you (`ubuntu ubuntu`) ✅
3. Permissions are `-rw-------` (600) - should change to 400

**Example 5: The Permission Fix**

```bash
chmod 400 ansible-master-key-demo.pem
ls -la
```

**Output:**
```
-r-------- 1 ubuntu ubuntu 1678 Jul 11 15:32 ansible-master-key-demo.pem
```

**Changed from:**
- `-rw-------` (600) - Read/write for owner
- **To:** `-r--------` (400) - Read only for owner

**Even more secure!**

---

### 6. Deep Dive: SSH Key Permissions

**Understanding Linux File Permissions:**

```
-rwxrwxrwx
│││││││││
││││││││└─► Others - Execute
│││││││└──► Others - Write
││││││└───► Others - Read
│││││└────► Group - Execute
││││└─────► Group - Write
│││└──────► Group - Read
││└───────► Owner - Execute
│└────────► Owner - Write
└─────────► Owner - Read
```

**Numeric Representation:**

```
Read (r)    = 4
Write (w)   = 2
Execute (x) = 1
```

**chmod 400 breakdown:**

```
4   0   0
│   │   │
│   │   └─► Others: 0 (no permissions)
│   └─────► Group: 0 (no permissions)
└─────────► Owner: 4 (read only)
```

**Common SSH Key Permissions:**

| Permission | Numeric | Meaning | Use Case |
|------------|---------|---------|----------|
| `-r--------` | 400 | Owner read only | Private keys (most secure) |
| `-rw-------` | 600 | Owner read/write | Private keys (alternative) |
| `-rw-r--r--` | 644 | Owner rw, others r | Public keys |
| `-rwx------` | 700 | Owner full access | .ssh directory |

**SSH Permission Requirements:**

```
~/.ssh/                             # Directory: 700
├── id_rsa                          # Private key: 400 or 600
├── id_rsa.pub                      # Public key: 644
├── authorized_keys                 # Keys allowed: 600
├── known_hosts                     # Server fingerprints: 644
└── config                          # SSH config: 644
```

**Fix all SSH permissions:**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 600 ~/.ssh/authorized_keys
chmod 644 ~/.ssh/known_hosts
chmod 644 ~/.ssh/config
```

---

### 7. Troubleshooting SSH Connection Issues

**Issue 1: Permission Denied (Publickey)**

**Problem:**
```
server1 | UNREACHABLE! => {
    "msg": "Failed to connect to the host via ssh: 
    ubuntu@43.204.234.112: Permission denied (publickey)."
}
```

**Causes:**
1. Wrong key file path
2. Wrong username
3. Key not accepted on server
4. Wrong key permissions

**Solution:**

```bash
# 1. Verify key file exists
ls -la /home/ubuntu/keys/ansible-master-key-demo.pem

# 2. Check permissions
ls -la /home/ubuntu/keys/ansible-master-key-demo.pem
# Should be: -r-------- or -rw-------

# 3. Fix permissions if needed
chmod 400 /home/ubuntu/keys/ansible-master-key-demo.pem

# 4. Test SSH manually
ssh -i /home/ubuntu/keys/ansible-master-key-demo.pem ubuntu@<server-ip>

# 5. Check inventory configuration
ansible-inventory --host server1
```

---

**Issue 2: "UNPROTECTED PRIVATE KEY FILE"**

**Problem:**
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for '/home/ubuntu/keys/key.pem' are too open.
It is required that your private key files are NOT accessible by others.
```

**Solution:**
```bash
chmod 400 /home/ubuntu/keys/ansible-master-key-demo.pem
```

---

**Issue 3: "No such file or directory"**

**Problem:**
```
ansible servers -m ping
[WARNING]: Unable to parse /etc/ansible/hosts as an inventory source
[WARNING]: Could not open key file /home/ubuntu/keys/ansible-master-key-demo.pem
```

**Causes:**
1. Wrong path in inventory
2. File doesn't exist
3. Typo in filename

**Solution:**

```bash
# Find the actual file
find ~ -name "*.pem"

# Use absolute path
pwd
/home/ubuntu/keys

# Update inventory with correct path
sudo vim /etc/ansible/hosts
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem
```

---

**Issue 4: "Connection Timed Out"**

**Problem:**
```
server1 | UNREACHABLE! => {
    "msg": "Failed to connect to the host via ssh: 
    ssh: connect to host 43.204.234.112 port 22: Connection timed out"
}
```

**Causes:**
1. Wrong IP address
2. Server is down
3. Firewall blocking SSH
4. Security group rules (in AWS)

**Solution:**

```bash
# 1. Verify IP address
ping 43.204.234.112

# 2. Check if port 22 is open
nc -zv 43.204.234.112 22

# 3. Check AWS Security Group
# Must allow inbound TCP port 22 from Ansible master IP

# 4. Test from Ansible master
telnet 43.204.234.112 22
```

---

**Issue 5: "Host key verification failed"**

**Problem:**
```
The authenticity of host '43.204.234.112 (43.204.234.112)' can't be established.
ECDSA key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no)?
```

**This appears on first connection.**

**Solution 1: Manual (Accept each server):**
```bash
ssh -i key.pem ubuntu@43.204.234.112
# Type: yes
# Repeat for each server
```

**Solution 2: Disable checking (not recommended for production):**

Edit `/etc/ansible/ansible.cfg`:
```ini
[defaults]
host_key_checking = False
```

**Solution 3: Use ansible-playbook with `--ssh-common-args`:**
```bash
ansible servers -m ping --ssh-common-args='-o StrictHostKeyChecking=no'
```

---

### 8. SSH Key Security Best Practices

**Best Practice 1: One Key Per Purpose**

```
keys/
├── production.pem        # Production servers
├── development.pem       # Development servers
├── staging.pem          # Staging servers
└── personal.pem         # Personal servers
```

**Why?** If one key is compromised, only one environment is affected.

**Best Practice 2: Protect Private Keys**

```bash
# ✅ Do:
chmod 400 private-key.pem
# Only you can read

# ❌ Don't:
chmod 777 private-key.pem
# Everyone can read, write, execute
```

**Best Practice 3: Never Share Private Keys**

```
❌ DON'T:
- Email private keys
- Commit to Git
- Store in Dropbox/Drive
- Share via Slack/Discord

✅ DO:
- Keep on secure servers only
- Use separate keys for team members
- Store in encrypted vaults
- Rotate regularly
```

**Best Practice 4: Use Passphrases (Optional)**

When generating keys, you can add a passphrase:

```bash
ssh-keygen -t rsa -b 4096
Enter passphrase: ********
```

**Trade-off:**
- **More secure:** Key unusable if stolen without passphrase
- **Less convenient:** Need to enter passphrase each time

For Ansible automation, passwordless keys are typically used.

**Best Practice 5: Key Rotation**

Regularly replace keys:

```bash
# Every 90 days (recommended)
1. Generate new key pair
2. Copy new public key to servers
3. Update Ansible inventory
4. Remove old keys from authorized_keys
```

**Best Practice 6: Backup Keys Securely**

```bash
# Encrypted backup
tar czf keys-backup.tar.gz ~/keys/
gpg --encrypt keys-backup.tar.gz

# Store encrypted file in secure location
```

---

### 9. Advanced: SCP Commands and Patterns

**Basic SCP Usage:**

```bash
# Copy file to remote
scp local-file user@remote:/path/

# Copy file from remote
scp user@remote:/path/file local-path/

# Copy directory recursively
scp -r local-directory user@remote:/path/

# Copy with specific SSH key
scp -i ~/.ssh/key.pem file user@remote:/path/
```

**From Tutorial - Copy Key to Master:**

```bash
scp -i ~/Downloads/ansible-master-key-demo.pem \
    ~/Downloads/ansible-master-key-demo.pem \
    ubuntu@<ansible-master-ip>:/home/ubuntu/keys/
```

**Explanation:**

- Source file and auth key are the same (bootstrapping)
- Destination uses full path
- Creates nested path if it exists

**SCP Options:**

```bash
scp -P 2222         # Use non-standard SSH port
scp -v              # Verbose (debugging)
scp -C              # Compress during transfer
scp -r              # Recursive (directories)
scp -p              # Preserve timestamps
scp -q              # Quiet (no progress)
```

**Example: Copy Multiple Keys:**

```bash
scp -i auth.pem key1.pem key2.pem key3.pem \
    ubuntu@ansible-master:/home/ubuntu/keys/
```

**Example: Copy from Remote:**

```bash
# Get key from remote server
scp -i auth.pem \
    ubuntu@remote:/home/ubuntu/keys/backup.pem \
    ~/local-backup/
```

---

### 10. Mental Models & Analogies

**Analogy 1: Keys and Locks**

Think of SSH keys like physical security:

- **Private Key** = Your house key
  - Keep it safe
  - Never duplicate for strangers
  - Only you should have it

- **Public Key** = Lock on your door
  - Install on all your properties
  - Everyone can see it
  - Only your key opens it

**Analogy 2: ID Card System**

SSH keys work like a high-security ID card:

1. **Enrollment:** Generate key pair (get ID card + database entry)
2. **Distribution:** Copy public key to servers (register card in building database)
3. **Authentication:** Private key proves identity (swipe card at door)
4. **Access:** Server checks public key (database verifies card)

**Mental Model: Key Ring**

```
Your Key Ring (Ansible Master)
├── 🔑 Production Key → Opens: prod1, prod2, prod3
├── 🔑 Development Key → Opens: dev1, dev2
└── 🔑 Personal Key → Opens: personal-server

Server Locks
├── prod1 🔒 ← Has Production Public Key
├── prod2 🔒 ← Has Production Public Key
├── dev1 🔒 ← Has Development Public Key
└── dev2 🔒 ← Has Development Public Key
```

---

### 11. Key Takeaways

**Essential Concepts:**

1. **SSH keys enable passwordless authentication** - critical for Ansible automation.

2. **Private keys stay on Ansible master** - never share or expose them.

3. **Public keys go on target servers** in `~/.ssh/authorized_keys`.

4. **Key permissions matter** - use `chmod 400` for private keys.

5. **SCP copies files securely** over SSH between machines.

6. **Inventory must specify key file** via `ansible_ssh_private_key_file`.

7. **One key can open many servers** - all servers created with same key pair.

8. **Test SSH manually first** before running Ansible commands.

9. **Absolute paths required** in Ansible inventory configuration.

10. **Security is paramount** - protect keys, use separate keys per environment.

**Quick Reference Commands:**

```bash
# Fix key permissions
chmod 400 private-key.pem

# Copy key with SCP
scp -i auth-key.pem file.pem user@host:/path/

# Test SSH connection
ssh -i key.pem user@host

# View inventory variables
ansible-inventory --host servername

# Test Ansible connection
ansible servers -m ping
```

---

### 12. Practice Exercises

**Exercise 1: Key Permission Practice (Beginner)**

1. Create a test file: `touch test-key.pem`
2. Set wrong permissions: `chmod 777 test-key.pem`
3. Try to use it with SSH (should fail)
4. Fix permissions: `chmod 400 test-key.pem`
5. Verify: `ls -la test-key.pem`

**Expected result:** `-r-------- 1 user user 0 date test-key.pem`

---

**Exercise 2: SCP Practice (Intermediate)**

Setup:
1. Create a test file: `echo "test" > test.txt`
2. Copy to localhost using SCP:
   ```bash
   scp test.txt localhost:/tmp/
   ```
3. Verify: `cat /tmp/test.txt`

**Challenge:** Copy a directory with multiple files.

---

**Exercise 3: SSH Configuration (Advanced)**

Create an SSH config file to simplify connections:

```bash
vim ~/.ssh/config
```

Add:
```
Host server1
    HostName 43.204.234.112
    User ubuntu
    IdentityFile ~/keys/ansible-master-key-demo.pem

Host server2
    HostName 65.0.97.245
    User ubuntu
    IdentityFile ~/keys/ansible-master-key-demo.pem
```

Now connect with: `ssh server1` (no key or user needed!)

---

### 13. Further Reading & Next Chapter Preview

**Next Chapter: "Ad-Hoc Commands"**

Now that SSH is configured and Ansible can connect, you'll learn:
- What are ad-hoc commands
- Running commands across multiple servers
- Checking server information (RAM, disk, uptime)
- Updating servers with single commands
- The difference between ad-hoc commands and playbooks
- When to use ad-hoc vs. playbooks

**Related Concepts:**

- SSH agent forwarding
- SSH tunneling
- Multi-hop SSH connections
- SSH bastion hosts
- Certificate-based SSH

**Recommended Resources:**

- SSH Mastery by Michael W. Lucas (book)
- Official OpenSSH documentation
- AWS EC2 Key Pairs documentation

**Pro Tips:**

1. Keep a master spreadsheet of which keys access which servers
2. Set calendar reminders for key rotation
3. Use descriptive key names (prod-2024-01.pem)
4. Test SSH manually before troubleshooting Ansible
5. Document your key management process

**Congratulations!** 🎉

You've mastered SSH key management for Ansible! This is a crucial skill that enables all automation. You can now securely connect to servers without passwords.

In the next chapter, you'll start running actual commands on your servers using Ansible's ad-hoc commands. That's where the real power begins to show!

Remember: "Good security practices today prevent disasters tomorrow. Protect those private keys!"
