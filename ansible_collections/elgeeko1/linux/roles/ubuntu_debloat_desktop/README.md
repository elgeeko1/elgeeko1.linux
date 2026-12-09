# elgeeko1.linux.ubuntu_debloat_desktop

Debloats Ubuntu Desktop: removes bundled apps, GNOME problem reports, and the update notifier, and
disables the GNOME file indexer. Pair it with [`ubuntu_debloat`](../ubuntu_debloat/README.md).

## Features

- Removes gnome-initial-setup, LibreOffice, Rhythmbox, and Thunderbird.
- Disables GNOME technical problem reports and clears `/var/crash`.
- Removes the update notifier, the release upgrader, and unattended-upgrades.
- Stops and masks the GNOME file indexer, Tracker or LocalSearch, so it cannot start again. The
  Files app still searches by file name, but more slowly, and searching by file content and file
  search from the Activities overview stop working.
- Reboots when a change requires it.

## Requirements

- The [collection requirements](../../README.md#requirements).
- Collections: `community.general`

## Role variables

<!-- BEGIN_ANSIBLE_DOCS -->

| Variable | Type | Default | Description |
| -- | -- | -- | -- |
| `ubuntu_debloat_desktop_disable_file_indexer` | bool | `true` | Stop and mask the GNOME file indexer, so the Files app searches by file name only and the Activities overview finds no files; false leaves the indexer unchanged. |

<!-- END_ANSIBLE_DOCS -->

## Example playbook

```yaml
- name: Configure workstations
  hosts: workstations
  roles:
    - role: elgeeko1.linux.ubuntu_debloat_desktop
```

## License

MIT. See [LICENSE](LICENSE). Portions are BSD-3-Clause; see
[THIRD_PARTY_NOTICE.md](THIRD_PARTY_NOTICE.md).
