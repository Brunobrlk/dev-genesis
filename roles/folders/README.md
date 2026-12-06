# Folders role

Creates directories on the target host using a configurable list of paths and permissions.

### Requirements

- None

### Vars

- `folders_directories`: List of directories to create. Each item must define a `path` and can optionally specify a `mode` (defaults to `0755`). Defaults to an empty list.

### Example Playbook

```yaml
---
- name: Setup folders
  hosts: workstation
  become: true

  vars:
    folders_directories:
      - path: "{{ ansible_user_dir }}/opt"
        mode: "0755"
      - path: "{{ ansible_user_dir }}/src"
        mode: "0755"
      - path: "{{ ansible_user_dir }}/Development"
        mode: "0755"

  roles:
    - role: folders
```
