# Docker role

Installs and configures **Docker Engine**, including repository configuration, package installation, systemd service management, and user permissions.

### Requirements

- Supported Linux distributions: Fedora and Debian (`target_distro`).

### Vars

- `docker_user`: User account to add to the Docker group. Defaults to the currently executing Ansible user.
- `docker_group_name`: Name of the group used to grant users permission to access the Docker daemon.
- `docker_service_name`: Name of the Docker systemd service.
- `docker_add_user_to_group`: Whether to add `docker_user` to `docker_group_name`, allowing Docker commands to run without `sudo`.
- `docker_enable_service`: Whether to enable the Docker service to start automatically at boot.
- `docker_start_service`: Whether to start the Docker service immediately during role execution.
- `docker_fedora_conflicting_packages`: Fedora packages to remove before installing Docker CE to prevent package conflicts.
- `docker_fedora_packages`: Docker CE packages to install, including the Engine, CLI, containerd, Buildx, and Compose plugin.
- `docker_fedora_repo_url`: URL of Docker's official Fedora repository configuration file.
- `docker_fedora_repo_dest`: Destination path where the Fedora repository configuration file is stored.
- `docker_fedora_gpg_key`: URL of Docker's official GPG signing key, used for package signature verification.

### Example Playbook

```yaml
---
- name: Setup Docker
  hosts: workstation
  become: true

  vars:
    docker_enable_service: false
    docker_start_service: false

  roles:
    - role: docker
```

**Note**: Adding a user to the Docker group does not automatically update existing login sessions.
The user must log out and back in for the new group membership to take effect.
