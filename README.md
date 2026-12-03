# Self-Hosted Git

This is my first Git and DevOps mini project.

## Project Overview

This beginner-friendly Git and DevOps project demonstrates how to create a local Git repository on Windows and push the same project to GitHub and a self-hosted Gitea server running on Ubuntu.

## Technologies Used

- Git
- GitHub
- Gitea
- Ubuntu Linux
- SSH
- VMware
- Windows

## Project Structure

```text
Self-Hosted-Git/
│
├── README.md
├── index.html
└── notes.txt
```

## Create the Project Folder

Created a project folder named `Self-Hosted-Git` on Windows.

## Initialize the Git Repository

```bash
git init
```

## Check Repository Status

```bash
git status
```

## Add Project Files to Git

```bash
git add .
```

## Commit the Initial Project Files

```bash
git commit -m "Initial project commit"
```

## Rename the Default Branch to Main

```bash
git branch -M main
```

## Verify GitHub SSH Authentication

```bash
ssh -T git@github.com
```

## Connect the Local Repository to GitHub

```bash
git remote add origin git@github.com:YOUR-USERNAME/self-hosted-git.git
```

## Push the Project to GitHub

```bash
git push -u origin main
```

## Configure the Self-Hosted Gitea Server

Gitea was hosted on an Ubuntu virtual machine.

- **Server IP:** `192.168.188.128`
- **Web Interface Port:** `3000`
- **SSH Port:** `22`

Gitea Web Interface:

```text
http://192.168.188.128:3000
```

## Check the SSH Service and Listening Port

```bash
sudo ss -tlnp | grep ssh
```

## Verify Gitea SSH Configuration

```bash
sudo grep -E '^(SSH_DOMAIN|SSH_PORT|START_SSH_SERVER|SSH_LISTEN_PORT)' /etc/gitea/app.ini
```

## Connect the Local Repository to Gitea

```bash
git remote add gitea git@192.168.188.128:arshid/self-hosted-git.git
```

## Push the Project to Gitea

```bash
git push -u gitea main
```

## Verify GitHub and Gitea Remote Connections

```bash
git remote -v
```

## Update the Project Files

Added new content to `notes.txt`:

```bash
echo "Learning DevOps through practical projects." >> notes.txt
```

Verify the updated file:

```bash
cat notes.txt
```

## Check and Commit the Updated Files

```bash
git status
git add .
git commit -m "Update project notes"
```

## Push Updates to GitHub

```bash
git push origin main
```

## Push Updates to Gitea

```bash
git push gitea main
```

## Final Result

The same project was successfully hosted on two Git platforms:

- **GitHub:** Online Git hosting platform.
- **Gitea:** Self-hosted Git platform running on Ubuntu Linux.

## Learning Outcomes

- Understanding Git repository initialization.
- Learning how to track and commit project files.
- Working with GitHub and Gitea.
- Configuring SSH authentication.
- Managing multiple Git remotes.
- Pushing project updates to multiple remote repositories.