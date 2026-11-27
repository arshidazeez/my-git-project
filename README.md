Here's the revised README with only one main `#` heading, bold subheadings, no numbered step headings, and descriptive section titles followed by the relevant commands.

Writing

# My Git Project

This is my first Git and DevOps mini project.

**Project Overview**

This beginner-friendly Git and DevOps project demonstrates how to create a local Git repository on Windows and push the same project to GitHub and a self-hosted Gitea server running on Ubuntu.

**Technologies Used**

- Git
- GitHub
- Gitea
- Ubuntu Linux
- SSH
- VMware
- Windows

**Project Structure**

text

```text
My-Git-Project/
│
├── README.md
├── index.html
└── notes.txt
```

**Create the Project Folder**

Created a project folder named `My-Git-Project` on Windows.

**Initialize the Git Repository**

bash

```bash
git init
```

**Check Repository Status**

bash

```bash
git status
```

**Add Project Files to Git**

bash

```bash
git add .
```

**Commit the Initial Project Files**

bash

```bash
git commit -m "Initial project commit"
```

**Rename the Default Branch to Main**

bash

```bash
git branch -M main
```

**Verify GitHub SSH Authentication**

bash

```bash
ssh -T git@github.com
```

**Connect the Local Repository to GitHub**

bash

```bash
git remote add origin git@github.com:YOUR-USERNAME/my-git-project.git
```

**Push the Project to GitHub**

bash

```bash
git push -u origin main
```

**Configure the Self-Hosted Gitea Server**

Gitea was hosted on an Ubuntu virtual machine.

- **Server IP:** `192.168.188.128`
- **Web Interface Port:** `3000`
- **SSH Port:** `22`

Gitea Web Interface:

text

```text
http://192.168.188.128:3000
```

**Check the SSH Service and Listening Port**

bash

```bash
sudo ss -tlnp | grep ssh
```

**Verify Gitea SSH Configuration**

bash

```bash
sudo grep -E '^(SSH_DOMAIN|SSH_PORT|START_SSH_SERVER|SSH_LISTEN_PORT)' /etc/gitea/app.ini
```

**Connect the Local Repository to Gitea**

bash

```bash
git remote add gitea git@192.168.188.128:arshid/my-git-project.git
```

**Push the Project to Gitea**

bash

```bash
git push -u gitea main
```

**Verify GitHub and Gitea Remote Connections**

bash

```bash
git remote -v
```

**Update the Project Files**

Added new content to `notes.txt`:

bash

```bash
echo "Learning DevOps through practical projects." >> notes.txt
```

Verify the updated file:

bash

```bash
cat notes.txt
```

**Check and Commit the Updated Files**

bash

```bash
git status
git add .
git commit -m "Update project notes"
```

**Push Updates to GitHub**

bash

```bash
git push origin main
```

**Push Updates to Gitea**

bash

```bash
git push gitea main
```

**Final Result**

The same project was successfully hosted on two Git platforms:

- **GitHub:** Online Git hosting platform.
- **Gitea:** Self-hosted Git platform running on Ubuntu Linux.

**Learning Outcomes**

- Understanding Git repository initialization.
- Learning how to track and commit project files.
- Working with GitHub and Gitea.
- Configuring SSH authentication.
- Managing multiple Git remotes.
- Pushing project updates to multiple remote repositories.