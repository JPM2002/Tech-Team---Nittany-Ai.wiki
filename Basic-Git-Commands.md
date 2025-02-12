## Installing Git

### Linux (Debian/Ubuntu)
```bash
sudo apt update
sudo apt install git
```

### Linux (Fedora)
```bash
sudo dnf install git
```

### macOS
```bash
brew install git  # Using Homebrew
```

Or install it via Xcode Command Line Tools:
```bash
xcode-select --install
```

### Windows
1. Download Git for Windows from [git-scm.com](https://git-scm.com/)
2. Run the installer and follow the default setup instructions

Check if Git is installed by running:
```bash
git --version
```

---

## Using Git Clone
To copy a repository to your local machine, use:
```bash
git clone <repository_url>
```
Example:
```bash
git clone https://github.com/user/repository.git
```

---

## Basic Git Workflow

### Stage Changes
To add all files to the staging area:
```bash
git add .
```
To add a specific file:
```bash
git add filename.ext
```

### Commit Changes
To commit staged changes with a message:
```bash
git commit -m "Your commit message"
```

### Push to Remote Repository
To push your commits to the remote repository:
```bash
git push origin main
```
Replace `main` with the correct branch name if needed.

---

## Additional Tips
- Use `git status` to check the status of your working directory.
- Use `git log` to see commit history.
- Use `git pull` to fetch and merge changes from the remote repository.

This guide provides a basic workflow for using Git. For more advanced features, check the official [Git documentation](https://git-scm.com/doc).
