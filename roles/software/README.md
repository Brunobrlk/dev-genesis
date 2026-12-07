# Software role

Installs and removes software through a unified API that supports multiple package managers, distribution-specific methods, and multiplatform installation methods.

The role can also be used as an API by other roles. They can include the appropriate task to install software or dependencies without implementing installation logic themselves.

**Supported methods:**

- Debian: `debian/apt`, `debian/ppa`, `debian/deb_url`, `debian/apt_repository`, `debian/github_release_deb`
- Fedora: `fedora/dnf`, `fedora/copr`, `fedora/rpm_url`, `fedora/rpm_repository`, `fedora/github_release_rpm`
- Multiplatform: `multiplatform/package`, `multiplatform/appimage`, `multiplatform/archive_to_opt`, `multiplatform/github_release_archive`, `multiplatform/remote_script`

### Requirements

- Supported distributions: Fedora and Debian.
- `target_distro` must be set to `fedora` or `debian`.

### Vars

Software catalogs are defined by the consuming project, usually in inventory variables. The role does not maintain its own software catalog.

- `software_install`: Dictionary containing software entries grouped by distribution. Each entry uses one of the supported installation methods.
- `software_remove`: Dictionary containing software entries grouped by distribution. Each entry uses one of the supported removal methods.

Both variables default to empty dictionaries. Each distribution key is optional; a missing entry is treated as an empty list. Example:

```yaml
---
software_install:
  fedora:
    - method: fedora/dnf
      package: bat

    - name: brave
      method: fedora/rpm_repository
      package: brave-browser
      repo:
        mode: repofile_url
        filename: brave-browser.repo
        url: https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo

    - name: dbeaver
      method: fedora/github_release_rpm
      package: dbeaver-ce
      github_repo: dbeaver/dbeaver
      asset_pattern: dbeaver-ce-{version}-linux-x86_64.rpm
      gpg_check: false

    - name: yazi
      method: fedora/copr
      copr: lihaohong/yazi
      package: yazi

software_remove:
  fedora:
    - method: fedora/dnf
      package: snapd
```

### Example playbook

```yaml
---
- name: Setup software
  hosts: workstation
  become: true

  roles:
    - role: software
```

The inventory must define `target_distro` and the desired software catalogs.

### Example API usage

Other roles can use the software role's task files directly through `include_role`. Define a list of dependencies:

```yaml
roleX_dependencies:
  - name: roleX-dependencies
    method: multiplatform/package
    packages:
      - git
      - rsync
      - bash

  - name: mise
    method: fedora/copr
    copr: jdxcode/mise
    package: mise
```

Include the installation API:

```yaml
- name: Install dependencies
  ansible.builtin.include_role:
    name: software
    tasks_from: api_install_many
  vars:
    software_items: "{{ roleX_dependencies }}"
```
