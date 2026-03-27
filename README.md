# ludus_pwndrop_role

Ansible role that installs and configures [pwndrop](https://github.com/kgretzky/pwndrop) on a [Ludus](https://docs.ludus.cloud) range VM.

pwndrop is a self-deployable file hosting service for red team operations — it supports HTTP/HTTPS file sharing, custom URLs, file facades, and an admin panel.

## Requirements

- Debian 11/12 or Ubuntu 20.04/22.04 target
- Internet access on the target VM (to pull the GitHub release binary)

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `pwndrop_version` | `1.0.1` | Release version to install |
| `pwndrop_install_dir` | `/opt/pwndrop` | Installation directory |
| `pwndrop_data_dir` | `{{ pwndrop_install_dir }}/data` | File storage directory |
| `pwndrop_admin_dir` | `{{ pwndrop_install_dir }}/admin` | Admin panel directory |
| `pwndrop_listen_ip` | `{{ ansible_default_ipv4.address }}` | External IP (used for DNS NS) |
| `pwndrop_http_port` | `80` | HTTP port |
| `pwndrop_https_port` | `443` | HTTPS port |
| `pwndrop_secret_path` | `/pwndrop` | Admin panel URL path |
| `pwndrop_admin_username` | `""` | Pre-seed admin username (optional) |
| `pwndrop_admin_password` | `""` | Pre-seed admin password (optional) |
| `pwndrop_redirect_url` | `""` | Redirect unauthenticated visitors here |
| `pwndrop_no_autocert` | `true` | Disable Let's Encrypt (recommended for lab use) |
| `pwndrop_no_dns` | `true` | Disable built-in DNS nameserver |
| `pwndrop_user` | `pwndrop` | System user to run the service |
| `pwndrop_group` | `pwndrop` | System group for the service |

## Ludus Configuration

Add the role to your `ludus-config.yml` under the relevant VM:

```yaml
ludus:
  - vm_name: "{{ range_id }}-pwndrop"
    hostname: pwndrop
    template: debian-12-x64-server-template
    vlan: 10
    ip_last_octet: 5
    ram_gb: 2
    cpus: 2
    linux: true
    roles:
      - ludus_pwndrop_role
    role_vars:
      pwndrop_admin_username: "admin"
      pwndrop_admin_password: "changeme123"
      pwndrop_secret_path: "/files"
      pwndrop_no_autocert: true
      pwndrop_no_dns: true
```

Add the role to your Ludus range:

```bash
ludus ansible roles add /path/to/ludus_pwndrop_role
```

Then deploy:

```bash
ludus range deploy -t user-defined-roles --limit <vm-name>
```

## Access

Once deployed, the admin panel is available at:

```
http://<vm-ip>:<http_port><secret_path>
```

For example with defaults: `http://10.10.10.5/pwndrop`

## License

BSD 2-Clause
