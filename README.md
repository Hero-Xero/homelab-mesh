# Intro

This is an ansible playbook for sharing a cluster key to all my devices, so i can ssh from anyone into anyone.

this is mainly for personal use, but I believe it's a good foundation into doing sth similar as mine, and to show off my ansible skills...which isn't much (for now).

---

# Some cool technical highlights

- Used `blockinfile` combined with a `template lookup` to safely append settings into `~/.ssh/config` without wiping out existing user data.
- Encrypted Secrets: All sensitive credentials (passwords) are locked in an AES256 Ansible Vault.
- ForwardAgent: Allows me to use my local keys on remote servers without storing them there (useful for github).

---

# Architecture

The project is structured to scale:
- group_vars/all/: Global variables that ensure "everyone knows everyone" part.
- hosts.yml: A clean inventory categorized by device type OS (windows, linux, etc).
- ssh_config_setup.j2: A dynamic Jinja2 template that automatically builds the nicknames for every device in the mesh.



> [!NOTE]
> This playbook probably won't work on windows (which is why i have it commented out), because it requires extra work, which i haven't done because i don't ssh that much tbh 