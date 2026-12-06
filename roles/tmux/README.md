# Tmux role

Installs tmux and optionally the TPM plugin manager and Catppuccin theme plugin.

### Requirements

- Supported Linux distributions: Fedora and Debian (`target_distro`).
- Dependencies: Software role

### Vars

- `tmux_config_home`: Directory where tmux configuration files are stored.
- `tmux_plugins_dir`: Directory where tmux plugins are installed.
- `tmux_tpm_enabled`: Whether to install TPM (Tmux Plugin Manager).
- `tmux_tpm_repo`: Git repository URL used to retrieve TPM.
- `tmux_tpm_dir`: Directory where TPM is cloned.
- `tmux_tpm_version`: Git branch, tag, or commit to check out for TPM.
- `tmux_catppuccin_enabled`: Whether to install the Catppuccin tmux theme plugin.
- `tmux_catppuccin_repo`: Git repository URL used to retrieve Catppuccin.
- `tmux_catppuccin_dir`: Directory where Catppuccin is cloned.
- `tmux_catppuccin_version`: Git branch, tag, or commit to check out for Catppuccin.

### Example Playbook

```yaml
---
- name: Setup tmux
  hosts: workstation
  become: true

  vars:
    tmux_catppuccin_enabled: false

  roles:
    - role: tmux
```
