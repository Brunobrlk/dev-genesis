# Dotfiles role

Clone and installs a **Dotfiles repo**, by running the root `install.sh` script using `bash`

### Requirements

- Supported Linux distributions: Fedora and Debian (`target_distro`).
- Dependencies: Software role

### Vars

- `dotfiles_repo_version`: Branch used when cloning. Defaults to `master`
- `dotfiles_dependencies`: Dependencies for dotfiles installation. Default is `git`, `rsync`, `bash`

### Example Playbook

```yaml
---
- name: Setup dotfiles
  hosts: workstation
  become: true

  vars:
    dotfiles_repo_version: server

  roles:
    - role: dotfiles
```
