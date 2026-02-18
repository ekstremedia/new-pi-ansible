# Raspberry Pi Ansible Setup

Ansible playbook to automate post-installation setup of Raspberry Pi 4/5.

## Requirements

- Raspberry Pi 4 or 5 (aarch64)
- Raspberry Pi OS (Debian-based) or compatible
- Ansible installed
- Sudo privileges

## Install Ansible

```bash
sudo apt install ansible
```

## Running the playbook

```bash
ansible-playbook playbook.yml -K
```

The playbook auto-detects your username via `SUDO_USER`. To override:

```bash
ansible-playbook playbook.yml -K -e "user=myusername"
```

## What the playbook installs

### Packages (apt)
- git, vim, npm, zsh, curl, tmux, screen, screenfetch
- docker.io, docker-compose
- terminator
- python3-pip, python3-venv

### Shell
- Zsh with Oh-My-Zsh
- Plugins: git, k, z, zsh-autosuggestions

### Browser
- Chromium

### Development Tools
- Yarn (Node.js)
- Flutter dependencies (clang, cmake, ninja-build, pkg-config)

### Configuration
- Tmux with mouse support
- User added to docker group and sudoers

## Testing

This project uses [Molecule](https://molecule.readthedocs.io/) for testing:

```bash
pip install -r requirements.txt
molecule test
```

## Files

- `playbook.yml` - Main playbook
- `inventory.ini` - Localhost inventory
- `ansible.cfg` - Ansible configuration
