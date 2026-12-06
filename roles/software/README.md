# Software role

Installs and removes software using an unified api for multiple methods present on different distros as well as multiplatform
It can also work as an api for other roles. By just importing the right task, other roles can install software/dependencies easily

- Debian: `debian/apt`, `debian/ppa`, `debian/deb_url`, `debian/apt_repository`, `debian/github_release_deb`
- Fedora: `fedora/dnf`, `fedora/copr`, `fedora/rpm_url`, `fedora/rpm_repository`, `fedora/github_release_rpm`
- Multiplatform: `multiplatform/appimage`, `multiplatform/archive_to_opt`, `multiplatform/github_release_archive`, `multiplatform/remote_script`

### Requirements

- Supported Linux distributions: Fedora and Debian (`target_distro`).

### Vars

Inside the project root, The role looks for a `vars/software/<target_distro>/` folder containing `install.yml` and `remove.yml` files:

```text
vars/software/
├── debian
│   ├── install.yml
│   └── remove.yml
└── fedora
    ├── install.yml
    └── remove.yml
```

Each file contains a software list under `software_install` using the available methods, to either install and remove them.
If `target_distro=fedora`, then `fedora/install.yml` and `fedora/remove.yml` will be picked.

Just list them and the role will install using the specified method:

```yaml
---
software_install:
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
```

### Example Playbook

```yaml
---
- name: Setup software
  hosts: workstation
  become: true

  roles:
    - role: software
```

### Example API

Vars:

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

Task:

```yaml
- name: Install dependencies
  ansible.builtin.include_role:
    name: software
    tasks_from: api_install_many
  vars:
    software_items: "{{ roleX_dependencies }}"
```
