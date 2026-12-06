# Mise role

Installs mise and optionally its tools using the global `~/.config/mise/config.toml` configuration file.

- Failed individual tool installations are logged as warnings. They do not cause the role to fail.
- When `mise_install_config_tools` is enabled, ensure there's already a valid global `config.toml` in `mise_config_file` path

### Requirements

- Software role (used to install mise).
- Supported Linux distributions: Fedora and Debian (`target_distro`).

### Vars

- `mise_configure_bash`: Whether to configure Bash integration by adding mise activation to `.bashrc`.
- `mise_install_config_tools`: Whether to install missing tool versions declared in the global `config.toml`. Tools are installed individually; failed installations generate warnings without stopping the role.
- `mise_install_bash_completion`: Whether to generate and install the Bash completion script.
- `mise_force_regenerate_completion`: Whether to regenerate the Bash completion script even when it already exists. Otherwise, it is only generated when missing.
- `mise_shims_dir`: Directory containing mise shims, used to expose installed tool executables.
- `mise_config_file`: Path to the global mise configuration file (`config.toml`) containing tool definitions.
- `mise_bashrc_path`: Path to the Bash configuration file where mise activation is added.
- `mise_bash_completion_dir`: Directory where the mise Bash completion script is stored.
- `mise_bash_completion_file`: Full path to the generated mise Bash completion script.
- `mise_ansible_path`: PATH used by Ansible when executing mise commands. Includes mise shims and standard executable directories.
- `mise_environment`: Environment variables passed to mise commands. Also exported as an Ansible fact for subsequent roles, allowing them to access mise-managed tools through PATH.

### Example Playbook

```yaml
---
- name: Setup mise
  hosts: workstation
  become: true

  vars:
    mise_configure_bash: false
    mise_install_bash_completion: false

  roles:
    - role: mise
```
