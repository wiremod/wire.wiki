# 🧭 Setting up GitHub Backups
This guide explains how to create and maintain automatic GitHub backups for your projects.
It covers both Linux and Windows systems, with automation examples and setup steps for GitHub Desktop and command-line users.

## 🛠️ 1. Create a Private Backup Repository
1) Go to your [GitHub homepage](https://github.com/)
2) Click New Repository → + New → Repository.
3) Choose:
- Repository name: gmod-backup (or any descriptive name)
- Visibility: Private (so only you can access it)
4) Click **Create Repository**.

## 📁 2. Initialize Your Local Backup Folder
If you want to use Terminal/PowerShell, jump to here

Option A - Using GitHub Desktop
```bash
# Open gmod data folder
cd ./

# Clone your private backup repository
git clone https://github.com/YOUR_USERNAME/project-backup.git

# Navigate into the folder
cd project-backup

# Copy or link your project files here
cp -r /path/to/your/project/* .

# Create a .gitignore to exclude unwanted files
nano .gitignore
```

Option B - Using Terminal/PowerShell
