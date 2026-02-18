# Debian Workstation Ansible Setup

Ansible playbook to automate post-installation setup of Debian workstations.

## Requirements

- Debian 13 (Trixie) or compatible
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

### Database credentials

The playbook creates a MariaDB user. Override the defaults:

```bash
ansible-playbook playbook.yml -K -e "db_user=mydbuser db_password=mysecretpassword"
```

Or use Ansible Vault for sensitive data.

### PHP version

PHP 8.3 is installed by default. To use a different version:

```bash
ansible-playbook playbook.yml -K -e "php_version=8.2"
```

The playbook also configures php.ini for both Apache and CLI with optimized settings for development (increased memory limits, upload sizes, etc.).

## What the playbook installs

### Packages (apt)
- git, vim, npm, zsh, curl, tmux, screen
- docker.io, docker-compose
- qemu-kvm, libvirt, virt-manager
- python3-pip, python3-venv

### Shell
- Zsh with Oh-My-Zsh
- Plugins: git, k, z, zsh-autosuggestions

### NVIDIA
- Enables non-free/non-free-firmware repos
- Installs nvidia-driver

### LAMP Stack
- Apache2 with mod_rewrite enabled
- PHP 8.3 (configurable) with modules: bcmath, cli, curl, gd, imap, imagick, mbstring, mysql, opcache, soap, xml, zip
- MariaDB server

### Applications
- Google Chrome
- Brave Browser
- VS Code
- Spotify
- Slack
- Steam

### Development Tools
- nvm with Node.js v22
- Yarn (Node.js)
- Composer (PHP)
- Flutter dependencies (clang, cmake, ninja-build, pkg-config)

### GNOME Extensions
- Dash to Dock
- Workspaces Indicator

## Secure Boot / MOK signing (manual)

NVIDIA drivers with Secure Boot require manual MOK signing:

```bash
sudo apt install -y dkms mokutil
sudo mkdir -p /var/lib/shim-signed/mok/
sudo openssl req -nodes -new -x509 -newkey rsa:2048 -keyout /var/lib/shim-signed/mok/MOK.priv -outform DER -out /var/lib/shim-signed/mok/MOK.der -days 36500 -subj "/CN=Debian Secure Boot Key/"
sudo openssl x509 -inform der -in /var/lib/shim-signed/mok/MOK.der -out /var/lib/shim-signed/mok/MOK.pem
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der
echo mok_signing_key="/var/lib/shim-signed/mok/MOK.priv" | sudo tee -a /etc/dkms/framework.conf
echo mok_certificate="/var/lib/shim-signed/mok/MOK.der" | sudo tee -a /etc/dkms/framework.conf
sudo dpkg-reconfigure nvidia-kernel-dkms
```

After `mokutil --import`, reboot and enroll the MOK in the UEFI menu.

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
- `molecule/` - Molecule test configuration
# new-pi-ansible
