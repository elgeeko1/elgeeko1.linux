# elgeeko1.workstation.desktop

Configures GNOME desktop preferences for a user.

## Features

- Shows an editable path in the Files toolbar instead of the folder buttons.
- Masks `systemd-networkd-wait-online`, so boot does not wait for the network.
- Sets whether GNOME disables the touchpad while typing. The touchpad stays enabled by default.

## Requirements

- The [collection requirements](../../README.md#requirements).

## Role variables

<!-- BEGIN_ANSIBLE_DOCS -->

| Variable | Type | Default | Description |
| -- | -- | -- | -- |
| `desktop_touchpad_disable_while_typing` | bool | `false` | Disable the touchpad while typing on the keyboard; false keeps the touchpad enabled while typing. |

<!-- END_ANSIBLE_DOCS -->

## Example playbook

```yaml
- name: Configure workstations
  hosts: workstations
  roles:
    - role: elgeeko1.workstation.desktop
```

## License

MIT. See [LICENSE](LICENSE).
