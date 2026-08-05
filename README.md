# ansirole.netdata

Ansible role to install and configure the [Netdata](https://www.netdata.cloud/)
agent on **any** node: plain hostgroups or clustered nodes (e.g. Patroni).

The role installs the base agent and renders `netdata.conf` from a data-driven
dict, then applies custom alerts, collectors, charts and scripts **only** when
you provide them — so the same role serves a bare monitoring node and a
database node with engine-specific monitoring.

## Requirements

- Ubuntu (focal / jammy / noble).
- Ansible >= 2.15.

## Installation method

`netdata_install_method` selects how the agent is installed:

- `kickstart` (default) — official `get.netdata.cloud/kickstart.sh`; claims to
  Netdata Cloud inline when `netdata_claim.token` is set.
- `apt` — official Netdata APT repository with GPG fingerprint verification;
  the node is claimed in a separate step when `netdata_claim.token` is set.

The kickstart installer takes minutes and restarts the agent, so it is skipped
when the agent is already present. Set `netdata_force_reinstall: true` to run
it anyway (with `--reinstall`), e.g. to move a node to a different channel.

## Role variables

### Base

```yaml
netdata_install_method: kickstart      # or 'apt'
netdata_force_reinstall: false         # re-run kickstart --reinstall anyway

netdata_claim:                         # required to claim; omit to skip
  url: "https://app.netdata.cloud"
  token: "<token>"                     # vault-encrypt in inventory
  rooms: "<room-ids>"                  # comma separated

netdata_reclaim: false                 # force (re)claim on every run

# netdata.conf — any section/option; overriding replaces the whole dict
netdata_conf:
  global:
    run as user: netdata
  db:
    dbengine multihost disk space MB: 10240
    dbengine page cache size MB: 32
  web:
    listen backlog: 4096
    default port: 19999
    bind to: "127.0.0.1"

netdata_alert: {}                      # optional RocketChat notifications:
# netdata_alert:
#   send_rocketchat: "YES"
#   rocketchat_webhook_url: "<url>"
#   recipient_rocketchat: "<channel>"
```

### Custom file deployment (hybrid: categories + extra)

All lists are empty by default. Each item is `{ src, dest?, mode?, owner?, group? }`.
When `netdata_files_basedir` is set, it is prefixed to every non-absolute `src`.

| Variable                   | Destination                          | Auto-enable                     |
| -------------------------- | ------------------------------------ | ------------------------------- |
| `netdata_health_alerts`    | `/etc/netdata/health.d/`             | reload health                   |
| `netdata_go_collectors`    | `/etc/netdata/go.d/`                 | restart                         |
| `netdata_python_collectors`| `/etc/netdata/python.d/`             | `item.name: yes` in python.d.conf |
| `netdata_charts_d_plugins` | `/usr/libexec/netdata/charts.d/`     | `charts.d = yes`                |
| `netdata_scripts`          | `/usr/local/bin/` (0755)             | —                               |
| `netdata_extra_files`      | `item.dest` (absolute, required)     | —                               |

Extras: `netdata_pip_packages` (installs python modules for python.d
collectors, with PEP 668 `--break-system-packages` handling) and
`netdata_cron_jobs` (`{ name, job, minute?, hour?, day?, month?, weekday?, user? }`).

## Example — PostgreSQL node

```yaml
- hosts: db_postgres
  become: true
  vars:
    netdata_files_basedir: "{{ playbook_dir }}/files/netdata"
    netdata_go_collectors:
      - { src: postgres.conf }
    netdata_python_collectors:
      - { name: pandas, src: pandas.conf }
    netdata_pip_packages: ['pandas', 'sqlalchemy<2.0', 'psycopg2-binary']
    netdata_health_alerts:
      - { src: custom_alerts.conf }
    netdata_scripts:
      - { src: health-alert-switch.sh }
  roles:
    - ansirole.netdata
```

## Testing

```bash
yamllint .
ansible-lint .
molecule test        # requires podman
```

## License

MIT
