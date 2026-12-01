# Entrypoint

Bootstrap a fresh Debian or Ubuntu machine with one script. It contains no secrets.

```bash
git clone https://github.com/ARodenboog/entrypoint.git
cd entrypoint
./bootstrap <owner/private-repo> [destination]   # destination defaults to ~/personal
```

What it does:
1. Installs `git` and the GitHub CLI (`gh`), using GitHub's official apt repository.
2. Runs `gh auth login`. Enter the one-time code at https://github.com/login/device on any
   device, and choose **Generate a new SSH key** so this machine gets its own key.
3. Clones your private repo and runs its `install.sh`, if it has one. Everything else
   (dotfiles, packages, Ansible if you want it) lives in that private repo.

Running it again is safe: it skips the login if you're already authenticated, and pulls
instead of cloning.

To revoke a lost machine, delete its key at https://github.com/settings/keys.
