# My Git Project

This is my first Git and DevOps mini project.

## Tools Used

* Git
* GitHub
* Ubuntu
* Gitea
* SSH
* \# Self-Hosted Git Platform Using Gitea
* 
* \## Project Overview
* 
* This is a beginner-friendly Git and DevOps mini project. It demonstrates how to create a local Git repository on Windows and push the same project to GitHub and a self-hosted Gitea server running on Ubuntu.
* 
* \## Technologies Used
* 
* \- Git
* \- GitHub
* \- Gitea
* \- Ubuntu Linux
* \- SSH
* \- VMware
* \- Windows
* 
* \## Project Structure
* 
* ```text
* My-Git-Project/
* │
* ├── README.md
* ├── index.html
* └── notes.txt
* ```
* 
* \## Step 1 – Create Project Folder
* 
* Created a project folder named `My-Git-Project` on Windows.
* 
* \## Step 2 – Initialize Git Repository
* 
* ```bash
* git init
* ```
* 
* \## Step 3 – Check Repository Status
* 
* ```bash
* git status
* ```
* 
* \## Step 4 – Add Project Files
* 
* ```bash
* git add .
* ```
* 
* \## Step 5 – Commit Files
* 
* ```bash
* git commit -m "Initial project commit"
* ```
* 
* \## Step 6 – Rename Branch
* 
* ```bash
* git branch -M main
* ```
* 
* \## Step 7 – GitHub SSH Authentication
* 
* ```bash
* ssh -T git@github.com
* ```
* 
* \## Step 8 – Add GitHub Remote
* 
* ```bash
* git remote add origin git@github.com:YOUR-USERNAME/my-git-project.git
* ```
* 
* \## Step 9 – Push to GitHub
* 
* ```bash
* git push -u origin main
* ```
* 
* \## Step 10 – Gitea Server Configuration
* 
* Gitea was hosted on an Ubuntu virtual machine.
* 
* \- Server IP: `192.168.188.128`
* \- Web Interface Port: `3000`
* \- SSH Port: `22`
* 
* Gitea URL:
* 
* ```text
* http://192.168.188.128:3000
* ```
* 
* \## Step 11 – Check SSH Port
* 
* ```bash
* sudo ss -tlnp | grep ssh
* ```
* 
* \## Step 12 – Check Gitea SSH Configuration
* 
* ```bash
* sudo grep -E '^(SSH\_DOMAIN|SSH\_PORT|START\_SSH\_SERVER|SSH\_LISTEN\_PORT)' /etc/gitea/app.ini
* ```
* 
* \## Step 13 – Add Gitea Remote
* 
* ```bash
* git remote add gitea git@192.168.188.128:arshid/my-git-project.git
* ```
* 
* \## Step 14 – Push to Gitea
* 
* ```bash
* git push -u gitea main
* ```
* 
* \## Step 15 – Check Remote Repositories
* 
* ```bash
* git remote -v
* ```
* 
* \## Step 16 – Update Project Files
* 
* Added new content to `notes.txt`:
* 
* ```bash
* echo "Learning DevOps through practical projects." >> notes.txt
* ```
* 
* Check the file:
* 
* ```bash
* cat notes.txt
* ```
* 
* \## Step 17 – Commit Updated Files
* 
* ```bash
* git status
* git add .
* git commit -m "Update project notes"
* ```
* 
* \## Step 18 – Push Updates
* 
* Push changes to GitHub:
* 
* ```bash
* git push origin main
* ```
* 
* Push changes to Gitea:
* 
* ```bash
* git push gitea main
* ```
* 
* \## Final Result
* 
* The same project was successfully hosted on two Git platforms:
* 
* 1\. GitHub – Online Git hosting.
* 2\. Gitea – Self-hosted Git platform running on Ubuntu Linux.
* 
* \## Learning Outcomes
* 
* \- Understanding Git repository initialization.
* \- Tracking and committing project files.
* \- Working with GitHub and Gitea.
* \- Configuring SSH authentication.
* \- Managing multiple Git remotes.
* \- Pushing project updates to remote repositories.

