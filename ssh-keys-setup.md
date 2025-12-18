# SSH Keys Setup Guide

Quick reference for setting up SSH keys for multiple GitHub accounts (work & personal).

## Generate SSH Keys

### Work Key
```bash
ssh-keygen -t ed25519 -C "work-email@company.com" -f ~/.ssh/internal/work-key -N ""
```

### Personal Key
```bash
ssh-keygen -t ed25519 -C "personal-github" -f ~/.ssh/id_ed25519_personal -N ""
```

## SSH Config Setup

Edit `~/.ssh/config`:

```ssh-config
# Linode Work GitHub
Host bits.linode.com
  HostName bits.linode.com
  User git
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/internal/work-key

# GitHub Personal Account
Host github.com-personal
  HostName github.com
  User git
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519_personal

# GitHub (default - work account)
Host github.com
  HostName github.com
  User git
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/internal/work-key
```

## Add Keys to GitHub

### Display Public Key
```bash
# Work key
cat ~/.ssh/internal/work-key.pub

# Personal key
cat ~/.ssh/id_ed25519_personal.pub
```

### Add to GitHub
1. Copy the public key output
2. Go to GitHub Settings → SSH and GPG keys
3. Click "New SSH key"
4. Paste and save

**Work**: https://bits.linode.com/settings/keys (or your work GitHub)
**Personal**: https://github.com/settings/keys

## Test Connections

```bash
# Test work GitHub
ssh -T git@bits.linode.com

# Test personal GitHub
ssh -T git@github.com-personal
```

Expected output: `Hi username! You've successfully authenticated...`

## Usage

### Clone Work Repos
```bash
# Using bits.linode.com
git clone git@bits.linode.com:org/repo.git

# Using github.com (defaults to work)
git clone git@github.com:company/repo.git
```

### Clone Personal Repos
```bash
# Use the -personal suffix
git clone git@github.com-personal:username/repo.git
```

### Update Existing Repo Remote
```bash
# Switch to personal account
git remote set-url origin git@github.com-personal:username/repo.git

# Switch to work account
git remote set-url origin git@github.com:company/repo.git
```

## Benefits

- No manual `ssh-agent` setup needed
- Keys auto-load from macOS Keychain
- Works seamlessly in all terminal sessions
- No `.zshrc` initialization required
- `AddKeysToAgent` and `UseKeychain` handle everything automatically

## Troubleshooting

### Check which key is being used
```bash
ssh -vT git@github.com 2>&1 | grep "identity file"
ssh -vT git@github.com-personal 2>&1 | grep "identity file"
```

### List loaded SSH keys
```bash
ssh-add -l
```

### Clear SSH agent (if needed)
```bash
ssh-add -D
```
