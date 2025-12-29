## Static Website Deployment: Complete Project with Ansible

### Prerequisites

**What You Need to Know:**
- Playbook creation and structure
- apt and service modules
- Nginx installation (previous chapter)
- Basic HTML/CSS (or willingness to use ChatGPT)

**Required Setup:**
- Nginx installed on target servers
- SSH access to target servers
- Playbooks directory created
- HTML file ready to deploy

**Estimated Reading Time:** 45-50 minutes

---

### 1. Introduction

**Why This Matters:**

This is your first complete, end-to-end DevOps project! You'll:
- Generate website content with ChatGPT
- Create deployment playbook
- Copy files to web servers
- Deploy to multiple servers simultaneously
- Verify your site is live

**The Traditional Way:**

```bash
# Create website locally
vim index.html

# SSH to server1
ssh user@server1
sudo scp index.html /var/www/html/
sudo chown www-data:www-data /var/www/html/index.html

# SSH to server2
ssh user@server2
sudo scp index.html /var/www/html/
sudo chown www-data:www-data /var/www/html/index.html

# Repeat for server3, server4, server5...
```

**Time:** 5 minutes × 10 servers = 50 minutes
**Error-prone:** Manual steps, easy to forget servers

**The Ansible Way:**

```bash
ansible-playbook deploy_website.yml
```

**Time:** 1 minute for 10 servers
**Reliable:** Same result every time, documented

**What You'll Learn:**
- Using the `copy` module to transfer files
- Understanding `/var/www/html` directory
- Creating website content with ChatGPT
- Building complete deployment playbooks
- Testing deployed websites
- Handling file permissions
- Rolling back deployments
- Creating backup strategies
- Version controlling website content

**Real-World Application:**

This exact workflow is used to deploy:
- Company websites
- Internal documentation portals
- Landing pages for campaigns
- Static site generators (Hugo, Jekyll)
- React/Vue build outputs
- API documentation sites

You're learning industry-standard practices!

---

### 2. Understanding the copy Module

**What is the copy Module?**

The `copy` module transfers files from your Ansible control machine to target servers.

**Basic Syntax:**

```yaml
- name: Copy file to server
  copy:
    src: /local/path/file.html
    dest: /remote/path/file.html
```

**Key Parameters:**

```yaml
copy:
  src: path                  # Source file on control machine
  dest: path                 # Destination on target server
  owner: user                # File owner (optional)
  group: group               # File group (optional)
  mode: '0644'               # File permissions (optional)
  backup: yes                # Backup existing file? (optional)
  force: yes/no              # Overwrite if exists? (default: yes)
```

**Example:**

```yaml
- name: Deploy index.html
  copy:
    src: /home/user/website/index.html
    dest: /var/www/html/index.html
    owner: www-data
    group: www-data
    mode: '0644'
```

**What This Does:**

1. Takes `index.html` from your computer
2. Copies it to `/var/www/html/` on target servers
3. Sets owner to `www-data` (Nginx user)
4. Sets permissions to `0644` (readable by all, writable by owner)

**copy vs. template:**

| Feature | copy | template |
|---------|------|----------|
| File type | Static | Dynamic (Jinja2) |
| Variables | No | Yes |
| Use case | HTML, images | Config files |
| Complexity | Simple | More complex |

For this chapter, we're using `copy` since our HTML is static.

---

### 3. Understanding /var/www/html

**What is /var/www/html?**

`/var/www/html` is the default web root directory for Nginx (and Apache) on Ubuntu.

**File Structure:**

```
/var/www/html/
├── index.html          # Homepage (default page)
├── about.html          # Other pages
├── contact.html
├── css/
│   └── style.css       # Stylesheets
├── js/
│   └── script.js       # JavaScript
└── images/
    └── logo.png        # Images
```

**How Nginx Serves Files:**

```
http://server_ip/           → /var/www/html/index.html
http://server_ip/about.html → /var/www/html/about.html
http://server_ip/css/style.css → /var/www/html/css/style.css
```

**Default Nginx Configuration:**

```nginx
# /etc/nginx/sites-available/default
server {
    listen 80;
    root /var/www/html;    # Web root
    index index.html;       # Default file
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**File Permissions:**

```bash
# Correct permissions
drwxr-xr-x  www-data www-data  /var/www/html
-rw-r--r--  www-data www-data  index.html

# What this means:
# Directory: 755 (rwxr-xr-x)
# Files: 644 (rw-r--r--)
# Owner: www-data (Nginx user)
# Group: www-data
```

**Why www-data?**

Nginx runs as the `www-data` user for security. Files must be readable by this user.

---

### 4. Creating Website Content with ChatGPT

**From the Tutorial:**

The instructor uses ChatGPT to generate a professional website:

> "I'm going to ChatGPT and asking: 'Create a professional website about DevOps training with HTML and CSS inline styling.'"

**ChatGPT Prompt:**

```
Create a professional single-page website about DevOps training.
Requirements:
- One HTML file with inline CSS
- Responsive design
- Sections: Header, About, Courses, Contact
- Professional color scheme
- No external dependencies
```

**Generated HTML (Example):**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevOps Training Institute</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
        }
        
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 4rem 2rem;
        }
        
        header h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }
        
        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }
        
        section {
            margin: 4rem 0;
        }
        
        h2 {
            color: #667eea;
            font-size: 2.5rem;
            margin-bottom: 2rem;
            text-align: center;
        }
        
        .courses {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .course-card {
            background: #f4f4f4;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .course-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
        }
        
        .course-card h3 {
            color: #764ba2;
            margin-bottom: 1rem;
        }
        
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
        }
        
        .btn {
            display: inline-block;
            background: #667eea;
            color: white;
            padding: 1rem 2rem;
            text-decoration: none;
            border-radius: 5px;
            margin-top: 1rem;
            transition: background 0.3s;
        }
        
        .btn:hover {
            background: #764ba2;
        }
    </style>
</head>
<body>
    <header>
        <h1>🚀 DevOps Training Institute</h1>
        <p>Master Modern DevOps Practices with Hands-On Projects</p>
        <a href="#courses" class="btn">Explore Courses</a>
    </header>
    
    <div class="container">
        <section id="about">
            <h2>About Us</h2>
            <p style="text-align: center; font-size: 1.1rem; max-width: 800px; margin: 0 auto;">
                We provide comprehensive DevOps training with real-world projects. 
                Learn Docker, Kubernetes, Ansible, Jenkins, AWS, and more from 
                industry experts. Our hands-on approach ensures you're job-ready 
                from day one.
            </p>
        </section>
        
        <section id="courses">
            <h2>Our Courses</h2>
            <div class="courses">
                <div class="course-card">
                    <h3>📦 Docker Mastery</h3>
                    <p>Learn containerization from basics to advanced orchestration. 
                    Build, ship, and run applications anywhere.</p>
                    <ul style="margin-top: 1rem;">
                        <li>Container fundamentals</li>
                        <li>Dockerfile best practices</li>
                        <li>Multi-container apps</li>
                        <li>Docker Compose</li>
                    </ul>
                </div>
                
                <div class="course-card">
                    <h3>⚙️ Ansible Automation</h3>
                    <p>Automate infrastructure management with Ansible playbooks. 
                    Configure hundreds of servers with a single command.</p>
                    <ul style="margin-top: 1rem;">
                        <li>Playbooks & roles</li>
                        <li>Dynamic inventory</li>
                        <li>Ansible Tower</li>
                        <li>Real-world projects</li>
                    </ul>
                </div>
                
                <div class="course-card">
                    <h3>☁️ AWS Cloud</h3>
                    <p>Master Amazon Web Services with hands-on labs. Deploy 
                    scalable, secure applications on the cloud.</p>
                    <ul style="margin-top: 1rem;">
                        <li>EC2, S3, RDS</li>
                        <li>VPC networking</li>
                        <li>Auto Scaling</li>
                        <li>IAM security</li>
                    </ul>
                </div>
                
                <div class="course-card">
                    <h3>🔄 CI/CD Pipeline</h3>
                    <p>Build automated deployment pipelines with Jenkins and 
                    GitLab CI. Ship code faster and safer.</p>
                    <ul style="margin-top: 1rem;">
                        <li>Jenkins pipelines</li>
                        <li>GitLab CI/CD</li>
                        <li>Automated testing</li>
                        <li>Deployment strategies</li>
                    </ul>
                </div>
                
                <div class="course-card">
                    <h3>☸️ Kubernetes</h3>
                    <p>Orchestrate containers at scale. Deploy, manage, and scale 
                    containerized applications.</p>
                    <ul style="margin-top: 1rem;">
                        <li>K8s architecture</li>
                        <li>Pods & Services</li>
                        <li>Deployments</li>
                        <li>Production patterns</li>
                    </ul>
                </div>
                
                <div class="course-card">
                    <h3>📊 Monitoring</h3>
                    <p>Monitor infrastructure with Prometheus and Grafana. 
                    Ensure uptime and performance.</p>
                    <ul style="margin-top: 1rem;">
                        <li>Prometheus setup</li>
                        <li>Grafana dashboards</li>
                        <li>Alert management</li>
                        <li>Log aggregation</li>
                    </ul>
                </div>
            </div>
        </section>
        
        <section id="contact" style="text-align: center;">
            <h2>Get Started Today</h2>
            <p style="font-size: 1.2rem; margin-bottom: 2rem;">
                Join thousands of DevOps engineers who transformed their careers
            </p>
            <a href="mailto:info@devopstraining.com" class="btn">Contact Us</a>
        </section>
    </div>
    
    <footer>
        <p>&copy; 2024 DevOps Training Institute. Deployed with Ansible 🚀</p>
    </footer>
</body>
</html>
```

**Save this as `index.html` in your playbooks directory.**

---

### 5. Building the Deployment Playbook

**Step 1: Organize Files**

```bash
cd playbooks
mkdir website_files
# Save your index.html in website_files/
```

**Directory Structure:**

```
playbooks/
├── website_files/
│   └── index.html
└── deploy_website.yml
```

**Step 2: Create the Playbook**

```bash
vim deploy_website.yml
```

**Step 3: Write the Deployment Playbook**

```yaml
---
- name: Deploy Static Website
  hosts: production
  become: yes
  tasks:
    - name: Ensure Nginx is installed
      apt:
        name: nginx
        state: present
        update_cache: yes
    
    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes
    
    - name: Deploy website files
      copy:
        src: website_files/index.html
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: '0644'
    
    - name: Verify website is accessible
      uri:
        url: http://localhost
        status_code: 200
```

**Understanding Each Task:**

**Task 1: Ensure Nginx is installed**
```yaml
- name: Ensure Nginx is installed
  apt:
    name: nginx
    state: present
    update_cache: yes
```

- Safety check: installs Nginx if not present
- Idempotent: if installed, shows `ok`
- Good practice in production playbooks

**Task 2: Ensure Nginx is running**
```yaml
- name: Ensure Nginx is running
  service:
    name: nginx
    state: started
    enabled: yes
```

- Starts Nginx if stopped
- Enables on boot
- Another safety check

**Task 3: Deploy website files**
```yaml
- name: Deploy website files
  copy:
    src: website_files/index.html
    dest: /var/www/html/index.html
    owner: www-data
    group: www-data
    mode: '0644'
```

- **src:** Relative to playbook location
- **dest:** Absolute path on target server
- **owner/group:** Nginx user permissions
- **mode:** Read for all, write for owner only

**Task 4: Verify website is accessible**
```yaml
- name: Verify website is accessible
  uri:
    url: http://localhost
    status_code: 200
```

- Tests HTTP response
- Fails if site not accessible
- Immediate feedback

---

### 6. Creating Production Inventory Group

**From the Tutorial:**

The instructor targets the `production` group:

**Edit Inventory:**

```bash
sudo vim /etc/ansible/hosts
```

**Add Production Group:**

```ini
[servers]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11
server3 ansible_host=192.168.1.12

[production]
server1 ansible_host=192.168.1.10
```

**Why Separate Groups?**

- **servers:** All servers (dev, staging, production)
- **production:** Only production servers

**Targeting Specific Group:**

```yaml
hosts: production    # Only production servers
```

This prevents accidentally deploying to development servers!

---

### 7. Running the Deployment

**Step 1: Dry Run (Check Mode)**

```bash
ansible-playbook deploy_website.yml --check
```

**Expected Output:**

```
PLAY [Deploy Static Website] ***********************************

TASK [Gathering Facts] *****************************************
ok: [server1]

TASK [Ensure Nginx is installed] *******************************
ok: [server1]

TASK [Ensure Nginx is running] *********************************
ok: [server1]

TASK [Deploy website files] ************************************
changed: [server1]

TASK [Verify website is accessible] ****************************
ok: [server1]

PLAY RECAP *****************************************************
server1  : ok=5    changed=1    unreachable=0    failed=0
```

**Step 2: Real Deployment**

```bash
ansible-playbook deploy_website.yml
```

**Output:**

```
PLAY [Deploy Static Website] ***********************************

TASK [Gathering Facts] *****************************************
ok: [server1]

TASK [Ensure Nginx is installed] *******************************
ok: [server1]

TASK [Ensure Nginx is running] *********************************
ok: [server1]

TASK [Deploy website files] ************************************
changed: [server1]

TASK [Verify website is accessible] ****************************
ok: [server1]

PLAY RECAP *****************************************************
server1  : ok=5    changed=1    unreachable=0    failed=0
```

**Success Indicators:**
- ✅ changed=1 (file copied)
- ✅ failed=0 (no errors)
- ✅ Verification task passed (200 OK)

**Step 3: Verify in Browser**

Open browser:
```
http://<server1_ip>
```

You should see your beautiful DevOps training website! 🎉

---

### 8. Deploying to Multiple Servers

**Update Inventory for Multiple Production Servers:**

```ini
[production]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11
server3 ansible_host=192.168.1.12
```

**Run the Same Playbook:**

```bash
ansible-playbook deploy_website.yml
```

**Ansible automatically deploys to all production servers simultaneously!**

**Output:**

```
PLAY [Deploy Static Website] ***********************************

TASK [Gathering Facts] *****************************************
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Ensure Nginx is installed] *******************************
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Ensure Nginx is running] *********************************
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Deploy website files] ************************************
changed: [server1]
changed: [server2]
changed: [server3]

TASK [Verify website is accessible] ****************************
ok: [server1]
ok: [server2]
ok: [server3]

PLAY RECAP *****************************************************
server1  : ok=5    changed=1    unreachable=0    failed=0
server2  : ok=5    changed=1    unreachable=0    failed=0
server3  : ok=5    changed=1    unreachable=0    failed=0
```

**All three servers deployed in parallel!**

**Time Comparison:**

**Manual:**
- Server 1: 5 minutes
- Server 2: 5 minutes
- Server 3: 5 minutes
- **Total: 15 minutes**

**Ansible:**
- All servers: 1 minute (parallel)
- **Total: 1 minute** ⚡

---

### 9. Advanced: Deploying Multiple Files

**Deploy entire website directory:**

**Directory Structure:**

```
playbooks/
├── website_files/
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   └── css/
│       └── style.css
└── deploy_website.yml
```

**Updated Playbook:**

```yaml
---
- name: Deploy Complete Website
  hosts: production
  become: yes
  tasks:
    - name: Deploy all website files
      copy:
        src: website_files/
        dest: /var/www/html/
        owner: www-data
        group: www-data
        mode: '0644'
        directory_mode: '0755'
```

**Key Differences:**

```yaml
src: website_files/       # Note trailing slash - copies contents
dest: /var/www/html/      # Destination directory
directory_mode: '0755'    # Permissions for directories
```

**What This Does:**

Copies entire `website_files/` directory contents to `/var/www/html/`:

```
website_files/index.html       → /var/www/html/index.html
website_files/about.html       → /var/www/html/about.html
website_files/css/style.css    → /var/www/html/css/style.css
```

---

### 10. Adding Backup Before Deployment

**Best Practice: Backup existing files before overwriting**

```yaml
---
- name: Deploy Website with Backup
  hosts: production
  become: yes
  tasks:
    - name: Backup existing website
      copy:
        src: /var/www/html/
        dest: /var/www/html_backup_{{ ansible_date_time.iso8601_basic_short }}/
        remote_src: yes
      
    - name: Deploy new website
      copy:
        src: website_files/
        dest: /var/www/html/
        owner: www-data
        group: www-data
        mode: '0644'
```

**Understanding Backup Task:**

```yaml
- name: Backup existing website
  copy:
    src: /var/www/html/
    # Source is on remote server
    
    dest: /var/www/html_backup_{{ ansible_date_time.iso8601_basic_short }}/
    # Destination with timestamp
    # Example: /var/www/html_backup_20240711T154321/
    
    remote_src: yes
    # Copy on remote server (not from control machine)
```

**Rollback if Needed:**

```bash
# If deployment breaks something
ansible production -m shell -a "rm -rf /var/www/html/* && cp -r /var/www/html_backup_*/* /var/www/html/" --become
```

---

### 11. Troubleshooting Deployment

**Issue 1: Permission Denied**

**Error:**
```
fatal: [server1]: FAILED! => {
    "msg": "Destination /var/www/html not writable"
}
```

**Cause:** Missing `become: yes`

**Solution:**
```yaml
- name: Deploy website
  hosts: production
  become: yes    # Add this!
```

---

**Issue 2: 403 Forbidden in Browser**

**Error in browser:**
```
403 Forbidden
nginx/1.18.0
```

**Cause:** Wrong file permissions

**Debug:**

Check file permissions:
```bash
ansible production -m shell -a "ls -la /var/www/html/" --become
```

Expected:
```
-rw-r--r-- www-data www-data index.html
```

**Fix in Playbook:**

```yaml
copy:
  src: website_files/index.html
  dest: /var/www/html/index.html
  owner: www-data     # Must match Nginx user
  group: www-data
  mode: '0644'        # Must be readable
```

---

**Issue 3: Old Content Still Showing**

**Problem:** Deployed new version but browser shows old version.

**Causes:**

1. **Browser cache** (most common)
   - Solution: Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)

2. **Nginx cache**
   - Solution: Restart Nginx
   ```bash
   ansible production -m service -a "name=nginx state=restarted" --become
   ```

3. **Wrong file deployed**
   - Verify file content:
   ```bash
   ansible production -m shell -a "head /var/www/html/index.html" --become
   ```

---

**Issue 4: Verification Task Fails**

**Error:**
```
fatal: [server1]: FAILED! => {
    "msg": "Status code was not 200"
}
```

**Debug:**

Check Nginx status:
```bash
ansible production -m shell -a "systemctl status nginx" --become
```

Check Nginx logs:
```bash
ansible production -m shell -a "tail /var/log/nginx/error.log" --become
```

Test manually:
```bash
ansible production -m shell -a "curl -I http://localhost"
```

---

### 12. Best Practices for Website Deployment

**1. Use Version Control for Website Files**

```bash
cd playbooks/website_files
git init
git add .
git commit -m "Initial website version"
git tag v1.0
```

**2. Backup Before Deployment**

Always include backup task:
```yaml
- name: Backup current site
  copy:
    src: /var/www/html/
    dest: /var/www/html_backup/
    remote_src: yes
```

**3. Use Check Mode First**

```bash
# Always dry run first
ansible-playbook deploy_website.yml --check

# Then deploy
ansible-playbook deploy_website.yml
```

**4. Verify After Deployment**

```yaml
- name: Verify deployment
  uri:
    url: http://localhost
    status_code: 200
    return_content: yes
  register: result

- name: Show homepage content
  debug:
    msg: "{{ result.content }}"
```

**5. Use Specific Inventory Groups**

```yaml
# ❌ Don't deploy to all servers
hosts: all

# ✅ Deploy only to production
hosts: production
```

**6. Include Timestamp in Backups**

```yaml
dest: /var/www/html_backup_{{ ansible_date_time.epoch }}/
```

**7. Test in Staging First**

```yaml
# First run
hosts: staging

# After testing, run
hosts: production
```

---

### 13. Key Takeaways

1. **copy module transfers files** from control machine to target servers.

2. **/var/www/html is default web root** for Nginx on Ubuntu.

3. **File permissions matter:** owner www-data, mode 0644 for files, 0755 for directories.

4. **ChatGPT can generate website content** - great for quick prototypes.

5. **Inventory groups organize servers** (production, staging, development).

6. **Always backup before deployment** for easy rollback.

7. **Verification tasks catch problems** immediately after deployment.

8. **Version control your website files** (Git) for history and rollback.

9. **Check mode (--check) tests playbooks** without making changes.

10. **Ansible deploys to multiple servers simultaneously** - massive time savings.

**Complete Deployment Pattern:**

```yaml
---
- name: Deploy website with safety checks
  hosts: production
  become: yes
  tasks:
    - name: Backup existing site
      copy:
        src: /var/www/html/
        dest: /var/www/backup/
        remote_src: yes
    
    - name: Deploy new site
      copy:
        src: website_files/
        dest: /var/www/html/
        owner: www-data
        group: www-data
        mode: '0644'
    
    - name: Verify deployment
      uri:
        url: http://localhost
        status_code: 200
```

---

### 14. Practice Exercises

**Exercise 1: Deploy Simple Page (Beginner)**

Create a playbook that deploys a single HTML page saying "Hello World!"

**Solution:**

**hello.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Hello World</title>
</head>
<body style="font-family: Arial; text-align: center; padding-top: 100px;">
    <h1>Hello World from Ansible! 🚀</h1>
    <p>Deployed automatically to all servers</p>
</body>
</html>
```

**deploy_hello.yml:**
```yaml
---
- name: Deploy Hello World
  hosts: all
  become: yes
  tasks:
    - name: Deploy hello.html
      copy:
        src: hello.html
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: '0644'
```

---

**Exercise 2: Deploy with Multiple Files (Intermediate)**

Create a website with:
- index.html (homepage)
- about.html (about page)
- style.css (in css/ directory)

**Solution:**

**Directory structure:**
```
website_files/
├── index.html
├── about.html
└── css/
    └── style.css
```

**deploy_multi.yml:**
```yaml
---
- name: Deploy Multi-page Website
  hosts: production
  become: yes
  tasks:
    - name: Deploy website files
      copy:
        src: website_files/
        dest: /var/www/html/
        owner: www-data
        group: www-data
        mode: '0644'
        directory_mode: '0755'
    
    - name: Verify homepage
      uri:
        url: http://localhost/
        status_code: 200
    
    - name: Verify about page
      uri:
        url: http://localhost/about.html
        status_code: 200
```

---

**Exercise 3: Blue-Green Deployment (Advanced)**

Deploy to `/var/www/html_new`, test it, then switch symlink.

**Solution:**

```yaml
---
- name: Blue-Green Deployment
  hosts: production
  become: yes
  tasks:
    - name: Deploy to new directory
      copy:
        src: website_files/
        dest: /var/www/html_new/
        owner: www-data
        group: www-data
        mode: '0644'
    
    - name: Test new deployment (port 8080)
      # Would need Nginx config for port 8080 pointing to html_new
      uri:
        url: http://localhost:8080
        status_code: 200
    
    - name: Switch symlink to new version
      file:
        src: /var/www/html_new
        dest: /var/www/html
        state: link
        force: yes
    
    - name: Reload Nginx
      service:
        name: nginx
        state: reloaded
```

---

### 15. Further Reading & Next Chapter Preview

**Next Chapter: "Ansible Modules Deep Dive"**

You've used apt, service, copy, and uri modules. Now let's explore:
- Complete module documentation
- When to use which module
- Module vs. command comparison
- Advanced module features
- Creating custom modules

**Related Topics:**
- Handlers (restart Nginx only if config changed)
- Templates (Jinja2 for dynamic content)
- Ansible Vault (secure sensitive data)
- Roles (organize complex projects)
- Rolling updates (deploy gradually)

**External Resources:**
- Ansible copy module docs: `ansible-doc copy`
- Nginx documentation: nginx.org/en/docs
- Static site generators: Hugo, Jekyll, Gatsby
- ChatGPT for content generation: chat.openai.com

**Community:**
- Ansible Galaxy: galaxy.ansible.com (pre-built roles)
- DevOps communities: Reddit r/ansible, DevOps Stack Exchange

**Congratulations!** 🎉🎉🎉

You've completed your first end-to-end DevOps project! You can now:
- Generate website content
- Create deployment playbooks
- Deploy to multiple servers simultaneously
- Verify deployments automatically
- Rollback if needed

This is the exact workflow used by companies to deploy real production websites. You're now doing professional DevOps work!

**From the Tutorial:**

The instructor concludes:

> "This is the kind of project you'll work on in real DevOps jobs. You've learned to generate content with ChatGPT, write deployment playbooks, and deploy to production servers. This is exactly how companies deploy websites to hundreds of servers simultaneously!"

Remember: "Ansible turns hours of manual work into minutes of automation!"

In the next chapter, you'll master all the modules you've been using, understanding them at a deep level. Get ready to become an Ansible expert! 🚀

---

**Bonus: Link to Complete Training**

The instructor mentions additional training:

> "If you want to learn more advanced DevOps topics - Docker, Kubernetes, CI/CD pipelines - check out Batch 4 training. Link in description!"

You've now completed the practical Ansible projects from the tutorial. You're ready for advanced topics!
