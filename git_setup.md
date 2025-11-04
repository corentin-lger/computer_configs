# Git and GitHub setup on new machine

### General config settings

```bash
git config --global user.name "[your_github_username]"
git config --global user.email "[your_github_email]"
```

### Generate SSH Key for GitHub

```bash
ssh-keygen -t ed25519 -C "[your_github_email]"
# or, for older systems that don't support ed25519
# ssh-keygen -t rsa -b 4096 -C "[your_github_email]"
```

### Add SSH Key to SSH Agent

```bash
eval "$(ssh-agent -s)"
# not sure about one below
# ssh-add ~/.ssh/id_ed25519
```

### Add SSH Key to GitHub

```bash
cat ~/.ssh/id_ed25519.pub
```

Go to GitHub > Settings > SSH and GPG keys > New SSH key, and paste the key there.

### Test the SSH Connection

```bash
ssh -T git@github.com
```

Expected output: "Hi [your_github_username]! You've successfully authenticated, but GitHub does not provide shell access."