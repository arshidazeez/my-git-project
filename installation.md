\# Installation Guide – Self-Hosted Git Using Gitea



\## 1. Project Overview



This project demonstrates how to set up a self-hosted Git platform using Gitea on an Ubuntu Linux virtual machine.



The project uses Git for version control and Gitea for hosting repositories on a privately managed server.



\## 2. Technologies Used



\- VMware Workstation

\- Ubuntu Linux

\- Git

\- Gitea v1.23.4

\- SQLite3

\- OpenSSH

\- Windows



\## 3. Ubuntu Virtual Machine Setup



An Ubuntu Linux virtual machine was created using VMware Workstation.



The Ubuntu VM acts as the server for hosting Gitea.



Check the system architecture:



```bash

uname -m

```



Expected output:



```text

x86\_64

```



\## 4. Configure Network



Find the Ubuntu server IP address:



```bash

hostname -I

```



Server configuration:



\- Server IP: `192.168.188.128`

\- Gitea Web Port: `3000`

\- SSH Port: `22`



\## 5. Install Git and OpenSSH



Update the Ubuntu package repository:



```bash

sudo apt update

```



Install Git and OpenSSH Server:



```bash

sudo apt install git openssh-server -y

```



Start and enable SSH:



```bash

sudo systemctl enable --now ssh

```



Check SSH service status:



```bash

sudo systemctl status ssh

```



Verify the SSH listening port:



```bash

sudo ss -tlnp | grep ssh

```



\## 6. Install Gitea



This project uses Gitea v1.23.4 for Linux AMD64.



Download Gitea:



```bash

wget -O gitea https://dl.gitea.com/gitea/1.23.4/gitea-1.23.4-linux-amd64

```



Make the binary executable:



```bash

chmod +x gitea

```



Move Gitea to the system binary directory:



```bash

sudo mv gitea /usr/local/bin/gitea

```



\## 7. Configure Gitea



Gitea is configured to use SQLite3 as its database.



Open the Gitea web interface:



```text

http://192.168.188.128:3000

```



Select SQLite3 as the database type and configure the server settings.



Create an administrator account and complete the initial installation.



\## 8. Configure SSH Authentication



Generate an SSH key on the Windows client:



```bash

ssh-keygen -t ed25519

```



Display the public key:



```bash

cat \~/.ssh/id\_ed25519.pub

```



Copy the public key.



In Gitea:



1\. Log in to your Gitea account.

2\. Open Settings.

3\. Select SSH / GPG Keys.

4\. Click Add Key.

5\. Paste the public key.

6\. Save the key.



This allows SSH-based authentication for Git operations.



\## 9. Verify Gitea Configuration



Check the Gitea SSH configuration:



```bash

sudo grep -E '^(SSH\_DOMAIN|SSH\_PORT|START\_SSH\_SERVER|SSH\_LISTEN\_PORT)' /etc/gitea/app.ini

```



Expected server details:



```text

SSH\_DOMAIN = 192.168.188.128

SSH\_PORT = 22

```



\## 10. Access Gitea



Open a browser on the Windows machine and visit:



```text

http://192.168.188.128:3000

```



Log in using the Gitea administrator account.



The Gitea server is now accessible from the Windows client.



\## 11. Create a Gitea Repository



1\. Log in to Gitea.

2\. Click the + icon.

3\. Select New Repository.

4\. Enter the repository name.

5\. Select the repository visibility.

6\. Create the repository.



\## 12. Connect the Windows Project to Gitea



Open Git Bash inside the local project folder.



Add the Gitea remote:



```bash

git remote add gitea git@192.168.188.128:YOUR-GITEA-USERNAME/self-hosted-git.git

```



Verify the remote:



```bash

git remote -v

```



Push the project to Gitea:



```bash

git push -u gitea main

```



\## 13. Final Result



The project is hosted on a self-managed Gitea server running on Ubuntu Linux.



The same local project can also be pushed to GitHub.



This demonstrates how Git repositories can be managed using both an online Git hosting platform and a self-hosted Git platform.

