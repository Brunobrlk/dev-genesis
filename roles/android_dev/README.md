# Android role

Installs and configures android components

### Requirements

- Supported Linux distributions: Fedora and Debian (`target_distro`).
- Dependencies: **Java**-compatible version with cmdline-tools(sdkmanager, avdmanager):
    - If you use `mise` or other method that requires dynamically loading JAVA on the PATH. Use `android_environment_path`. ie:
      - `android_environment_path: "{{ ansible_env.HOME }}/.local/share/mise/shims:{{ ansible_env.PATH }}"`

### Vars

- `android_cmdline_tools_url`: Link to download cmdline-tools
- `android_studio_setup_enabled`: If `false`, android studio IDE won't be installed. If `true`, `android_studio_archive_source_dir` is required
- `android_studio_archive_source_dir`: Path to folder containing android-studio-versions (.zip)
- `android_home`: Set `ANDROID_HOME`
- `android_sdk_root`: Set `ANDROID_SDK_ROOT`
- `android_avd_home`: Set `ANDROID_AVD_HOME`
- `android_environment_path`: Set PATH so the role finds any tool with a custom path
- `android_studio_install_root`: Where android studio extracted folders will live. Desktop launchers run `studio.sh` / `studio` from here
- `android_desktop_entries_dir`: Where `.desktop` will be generated. Find your system's default if the default `~/.local/share/applications` fails
- `android_dev_dependency_packages`: List of additional dependencies the system might miss
- `android_sdk_packages`: List of SDK packages and versions such as `platform-tools`, `build-tools;36.0.0`, `platforms;android-36`, `sources;android-36`
- `android_avd_system_images`: List of avd images automatically downloaded. Use `sdkmanager --list | grep system-images`, search for or look at examples

### Example Playbook

```yaml
---
- name: Setup android
  hosts: workstation
  become: true

  vars:
    android_studio_archive_source_dir: "{{ ansible_env.HOME }}/Downloads/android-studio-versions"
    android_avd_system_images:
      - "system-images;android-36;default;x86_64"
      - "system-images;android-36;google_apis;x86_64"
      - "system-images;android-36;google_apis_ps16k;x86_64"
      - "system-images;android-36;google_apis_playstore;x86_64"

  roles:
    - role: android_dev
```
