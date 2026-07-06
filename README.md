# Here's a clean setup guide you can save as **`documentation.md`** for future Mac setups.

# Mac Setup for Git + GitHub SSH Authentication

This guide sets up Git, SSH authentication, and clones a private GitHub repository on a new macOS machine.

---

## 1. Install Xcode Command Line Tools

```bash
xcode-select --install
```

Wait for the installation to finish.

Verify the installation:

```bash
git --version
```

```bash
xcode-select -p
```

Expected output:

```text
/Library/Developer/CommandLineTools
```

---

# 2. Check Existing SSH Keys

```bash
ls -la ~/.ssh
```

If you already have:

```text
id_ed25519
id_ed25519.pub
```

you can skip to **Step 6**.

---

# 3. Generate a New SSH Key

Replace the email with your GitHub email.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Example:

```bash
ssh-keygen -t ed25519 -C "john@example.com"
```

When prompted:

```
Enter file in which to save the key:
```

Press **Enter**.

When prompted for a passphrase:

```
Enter passphrase:
```

Either:

* Press **Enter** twice (no passphrase)
* Or enter a secure passphrase.

---

# 4. Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
```

Expected output:

```text
Agent pid 1234
```

---

# 5. Add SSH Key to the Agent

For modern macOS:

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

If that command isn't supported:

```bash
ssh-add ~/.ssh/id_ed25519
```

---

# 6. Copy the Public Key

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

The output looks like:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... your_email@example.com
```

Copy the **entire line**, including:

* `ssh-ed25519`
* the long key
* the email at the end

---

# 7. Add the SSH Key to GitHub

1. Log in to GitHub.
2. Go to **Settings**.
3. Open **SSH and GPG keys**.
4. Click **New SSH key**.
5. Enter a title (for example, `Mac mini` or `MacBook Pro`).
6. Paste the copied public key into the **Key** field.
7. Click **Add SSH key**.

---

# 8. Test the SSH Connection

```bash
ssh -T git@github.com
```

Expected output:

```text
Hi <your-github-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

# 9. Clone the Repository

Example:

```bash
git clone git@github.com:programs.git
```

---

# Useful Git Commands

Clone repository:

```bash
git clone git@github.com:<owner>/<repository>.git
```

Check remote:

```bash
git remote -v
```

Check Git version:

```bash
git --version
```

Check current branch:

```bash
git branch
```

Pull latest changes:

```bash
git pull
```

Push changes:

```bash
git push
```

Check repository status:

```bash
git status
```

---

# Troubleshooting

### Git not installed

```bash
xcode-select --install
```

---

### SSH authentication fails

Test:

```bash
ssh -T git@github.com
```

If authentication fails:

* Verify the SSH key is added to GitHub.
* Ensure the SSH agent is running.
* Re-add the key:

```bash
ssh-add ~/.ssh/id_ed25519
```

---

### Permission denied (publickey)

This usually means:

* SSH key is not added to GitHub.
* Wrong GitHub account is being used.
* SSH key isn't loaded into the SSH agent.

---

### Repository not found

Possible reasons:

* Incorrect repository URL.
* Repository is private.
* Your GitHub account doesn't have access.

---

# Verify Everything

```bash
git --version
```

```bash
xcode-select -p
```

```bash
ls ~/.ssh
```

```bash
ssh -T git@github.com
```

```bash
git clone git@github.com:<owner>/<repository>.git
```

If all of these commands succeed, your Mac is fully configured for Git and GitHub SSH authentication.
