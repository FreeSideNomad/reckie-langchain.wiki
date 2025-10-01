# Git Setup Guide

## Overview

This document outlines the Git setup process for the LangChain Document Management System (reckie-langchain), including:
- Local repository initialization
- Remote repository configuration
- Wiki submodule setup
- Documentation organization

## Prerequisites

- Git installed
- GitHub CLI (`gh`) installed (optional but recommended)
- SSH key configured with GitHub
- GitHub repository access: `git@github.com:FreeSideNomad/reckie-langchain.git`

## Setup Steps

### 1. Create .gitignore for Python and Docker

Create `.gitignore` file with exclusions for:
- Python artifacts (`__pycache__`, `*.pyc`, virtual environments)
- Docker artifacts (`postgres_data/`)
- Environment files (`.env`)
- IDE files (`.vscode/`, `.idea/`)
- Logs and temporary files

**File:** `.gitignore`

### 2. Initialize Local Git Repository

```bash
# Initialize git in project root
git init

# Verify initialization
git status
```

### 3. Setup Remote Repository

**Remote URL:** `git@github.com:FreeSideNomad/reckie-langchain.git`

**Option A: Using Git directly**
```bash
git remote add origin git@github.com:FreeSideNomad/reckie-langchain.git

# Verify remote
git remote -v
```

**Option B: Using GitHub CLI (gh)**
```bash
gh repo clone FreeSideNomad/reckie-langchain
# Or if repo doesn't exist yet:
# gh repo create FreeSideNomad/reckie-langchain --private --source=. --remote=origin
```

### 4. Create and Configure Wiki Submodule

**Wiki Repository URL:** `https://github.com/FreeSideNomad/reckie-langchain.wiki.git`

```bash
# Create wiki directory
mkdir -p wiki

# Add wiki as a git submodule
git submodule add https://github.com/FreeSideNomad/reckie-langchain.wiki.git wiki

# Verify submodule
git submodule status
```

### 5. Move All Documentation Files to Wiki Directory

Move all `.md` files to the wiki directory:
- vision.md
- features-summary.md
- feature-*.md
- epic-*.md
- user-story-*.md
- PLANNING_SUMMARY.md
- README.md (keep a copy in root, move detailed version to wiki)
- INDEX.md

```bash
# Move all markdown files to wiki (except git-setup.md)
mv *.md wiki/ 2>/dev/null || true
mv feature-*.md wiki/ 2>/dev/null || true
mv epic-*.md wiki/ 2>/dev/null || true
mv user-story-*.md wiki/ 2>/dev/null || true

# Move git-setup.md last (after documenting this process)
# mv git-setup.md wiki/
```

### 6. Create Local and Remote Main Branch

```bash
# Create main branch and make initial commit
git add .
git commit -m "Initial commit: Project structure and planning documentation

- Created .gitignore for Python and Docker
- Added wiki submodule
- Project planning complete (vision, features, epics, user stories)
- System prompts configured for 9 document types"

# Create main branch (if not already on main)
git branch -M main

# Push to remote
git push -u origin main
```

### 7. Commit and Push Wiki Documentation

```bash
# Change to wiki directory
cd wiki

# Add all markdown files
git add *.md

# Commit wiki documentation
git commit -m "Add complete project planning documentation

Documentation includes:
- Vision document with 23 features
- 4 detailed feature documents (F1, F2, F3, F6)
- 3 epic documents for Feature F1
- 3 user stories for Epic F1-E1
- Planning summary and index
- System prompt configurations

Status: Planning phase complete, ready for implementation"

# Push to wiki remote
git push origin master  # Wiki uses 'master' branch by default

# Return to project root
cd ..
```

### 8. Future Workflow

**Important:** All future `.md` files should be created in the `wiki/` directory.

**Creating new documentation:**
```bash
# Create new markdown file in wiki
touch wiki/new-document.md

# Work on the file...

# Commit to wiki
cd wiki
git add new-document.md
git commit -m "Add new-document"
git push origin master
cd ..

# Update submodule reference in main repo
git add wiki
git commit -m "Update wiki submodule reference"
git push origin main
```

## Directory Structure After Setup

```
langchain-demo/
├── .git/                           # Main repository
├── .gitignore                      # Python and Docker exclusions
├── docker-compose.yml              # (to be created)
├── config/
│   └── document_prompts.yaml       # System prompts
├── scripts/                        # (to be created)
├── src/                            # (to be created)
├── wiki/                           # Wiki submodule
│   ├── .git/                       # Wiki repository
│   ├── vision.md
│   ├── features-summary.md
│   ├── feature-*.md
│   ├── epic-*.md
│   ├── user-story-*.md
│   ├── PLANNING_SUMMARY.md
│   ├── README.md
│   ├── INDEX.md
│   └── git-setup.md               # This file (after move)
└── README.md                       # Lightweight root README
```

## Git Workflow Summary

### Main Repository
- **Purpose:** Code, configuration, Docker setup
- **Branch:** `main`
- **Remote:** `git@github.com:FreeSideNomad/reckie-langchain.git`
- **Contains:** Python code, Docker config, requirements.txt, etc.

### Wiki Submodule
- **Purpose:** Documentation (planning, guides, specs)
- **Branch:** `master` (GitHub wiki default)
- **Remote:** `https://github.com/FreeSideNomad/reckie-langchain.wiki.git`
- **Contains:** All `.md` documentation files

## Commands Reference

```bash
# Clone repository with submodules (for new developers)
git clone --recurse-submodules git@github.com:FreeSideNomad/reckie-langchain.git

# Update submodules (if already cloned without --recurse-submodules)
git submodule update --init --recursive

# Pull latest changes including submodules
git pull --recurse-submodules

# Check status of main repo and submodules
git status
git submodule status

# Update wiki submodule to latest
cd wiki
git pull origin master
cd ..
git add wiki
git commit -m "Update wiki submodule"
git push origin main
```

## Verification Checklist

After completing setup, verify:

- [ ] `.gitignore` created with Python and Docker exclusions
- [ ] Local git repository initialized (`git status` works)
- [ ] Remote origin configured and reachable (`git remote -v`)
- [ ] Wiki submodule added and cloned (`git submodule status`)
- [ ] All `.md` files moved to `wiki/` directory
- [ ] Main branch created and pushed to remote
- [ ] Wiki documentation committed and pushed to wiki remote
- [ ] Working directory is project root (not wiki/)
- [ ] Both repositories show clean status

## Troubleshooting

**Issue:** Submodule not cloning
```bash
# Force submodule update
git submodule update --init --force
```

**Issue:** Wiki remote authentication fails
```bash
# Check SSH key is added to GitHub
ssh -T git@github.com

# Or use HTTPS instead
git submodule set-url wiki https://github.com/FreeSideNomad/reckie-langchain.wiki.git
```

**Issue:** Can't push to wiki
```bash
# Ensure you're on the correct branch in wiki
cd wiki
git branch  # Should show 'master'
git pull origin master --rebase
git push origin master
cd ..
```

## Notes

- GitHub wikis use `master` branch by default (not `main`)
- Wiki submodule tracks a specific commit - update with `git add wiki` after pulling in wiki/
- Keep root README.md lightweight; detailed docs in wiki
- All planning and specification docs live in wiki for easy web browsing

---

**Status:** Documentation complete, ready to implement
**Next Step:** Execute commands to set up Git integration
