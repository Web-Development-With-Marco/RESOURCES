# Task 00 — Connect Your Computer to GitHub

Before starting the web development tasks, connect your computer to GitHub so you can perform Git actions such as:

```bash
git clone
git pull
git add
git commit
git push
```

We will use **SSH authentication**.

---

## 1. Make Sure Git Is Installed

Check whether Git is installed:

```bash
git --version
```

If you see something like:

```text
git version 2.x.x
```

Git is already installed.

---

## 2. Configure Your Git Name and Email

Run:

```bash
git config --global user.name "Your Name"
```

Then:

```bash
git config --global user.email "your_email@example.com"
```

Use the email address connected to your GitHub account.

Check your configuration:

```bash
git config --global --list
```

---

## 3. Check Whether You Already Have an SSH Key

### Windows

Open **PowerShell** or **Git Bash**:

```bash
ls ~/.ssh
```

### Linux

Open Terminal:

```bash
ls ~/.ssh
```

### macOS

Open Terminal:

```bash
ls ~/.ssh
```

Look for files such as:

```text
id_ed25519
id_ed25519.pub
```

The file ending in `.pub` is your **public SSH key**.

If these files already exist, you may skip the key-generation step.

---

## 4. Create an SSH Key

The command is the same on Windows, Linux, and macOS:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Replace `your_email@example.com` with the email address connected to your GitHub account.

When you see:

```text
Enter file in which to save the key:
```

Press **Enter** to use the default location.

You may also be asked for a passphrase. You can create one or press **Enter** to continue without one.

---

## 5. Display Your Public SSH Key

### Windows — PowerShell

```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

### Windows — Git Bash

```bash
cat ~/.ssh/id_ed25519.pub
```

### Linux

```bash
cat ~/.ssh/id_ed25519.pub
```

### macOS

```bash
cat ~/.ssh/id_ed25519.pub
```

You should see something similar to:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... your_email@example.com
```

Copy the **entire line**.

> **Important:** Never share your private key file named `id_ed25519`.
>
> Only copy the file ending in `.pub`.

---

## 6. Add Your Computer to GitHub

Go to:

**GitHub → Profile Picture → Settings → SSH and GPG keys → New SSH key**

For the title, enter something that identifies your computer, for example:

```text
My Laptop
```

For **Key type**, select:

```text
Authentication Key
```

Paste the public SSH key you copied.

Then click **Add SSH key**.

---

## 7. Test Your GitHub Connection

On Windows, Linux, or macOS, run:

```bash
ssh -T git@github.com
```

The first time you connect, you may see:

```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type:

```text
yes
```

If everything is working, you should see something similar to:

```text
Hi yourusername! You've successfully authenticated, but GitHub does not provide shell access.
```

This means your computer is successfully connected to GitHub.

---

## 8. SSH Agent — Optional

This section is usually not necessary if everything is already working.

The SSH agent is useful if you added a **passphrase** to your SSH key and do not want to type it repeatedly.

If this command works:

```bash
ssh -T git@github.com
```

you can skip this section.

### Linux

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### macOS

```bash
eval "$(ssh-agent -s)"
```

If your SSH key has a passphrase:

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

If it does not have a passphrase:

```bash
ssh-add ~/.ssh/id_ed25519
```

### Windows

Open **PowerShell as Administrator**:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
```

Then open a normal PowerShell window:

```powershell
ssh-add ~/.ssh/id_ed25519
```

---

## 9. Clone a GitHub Repository

Open the repository on GitHub.

Click:

**Code → SSH**

Copy the repository address. It should look similar to:

```text
git@github.com:username/repository.git
```

Clone it:

```bash
git clone git@github.com:username/repository.git
```

Move into the project folder:

```bash
cd repository
```

---

## 10. Basic Git Workflow

After making changes, check what changed:

```bash
git status
```

Add your changes:

```bash
git add .
```

Commit your changes:

```bash
git commit -m "Complete task"
```

Push your changes to GitHub:

```bash
git push
```

---

## Workflow Summary

```text
Create GitHub Account
        ↓
Install Git
        ↓
Configure Git Name and Email
        ↓
Create SSH Key
        ↓
Copy Public SSH Key
        ↓
GitHub Settings
        ↓
SSH and GPG Keys
        ↓
Add SSH Key
        ↓
Test Connection
        ↓
ssh -T git@github.com
        ↓
Clone Repository
        ↓
Edit Files
        ↓
git status
        ↓
git add .
        ↓
git commit
        ↓
git push
```

## Important

If this command works:

```bash
ssh -T git@github.com
```

and GitHub tells you that you have successfully authenticated, then your computer is correctly connected to GitHub.

You do **not** need to configure anything else before you start cloning and working with repositories.
