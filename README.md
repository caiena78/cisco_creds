# cisco_creds

Discovers which credential set (out of a list stored in HashiCorp Vault)
works for a given Cisco network device, and detects the device's platform.

The role fetches a list of candidate username/password pairs from Vault
once per play (shared across all hosts), then tries each set against
every host in inventory over SSH until one authenticates. Once a match is
found for a host, it sets `ansible_user`, `ansible_password`, and
`ansible_network_os` on that host and stops trying further credentials.

## Requirements

- `gather_facts: false` on the play — these are network devices, not
  Python-capable hosts.
- The [`community.hashi_vault`](https://galaxy.ansible.com/community/hashi_vault)
  collection and the `hvac` Python library, available to the control node
  (or execution environment).
- Network reachability from the control node to the target devices over
  SSH.
- A HashiCorp Vault KV v2 secret containing a `creds` field: a list of
  objects with `username` and `password` keys, e.g.:

  ```json
  {
    "creds": [
      { "username": "netadmin", "password": "..." },
      { "username": "backup-account", "password": "..." }
    ]
  }
  ```

## Role Variables

### Required (unless `network_creds` is already defined)

These are read once per play and used to authenticate to Vault with
AppRole auth:

| Variable         | Description                                    |
| ----------------- | ----------------------------------------------- |
| `vault_addr`      | Vault server address                            |
| `vault_role_id`   | AppRole role_id                                 |
| `vault_secret_id` | AppRole secret_id                               |
| `vault_mount`     | KV v2 engine mount point (e.g. `secret`)        |
| `vault_path`      | Path to the secret within the mount             |

If `network_creds` (a list of `{username, password}` objects) is already
defined before the role runs, the Vault lookup is skipped and that list
is used instead.

### Defaults (see `defaults/main.yml`)

| Variable                      | Default                                             | Description                                                                 |
| ------------------------------ | ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| `cisco_creds_ssh_common_args` | legacy KEX/host-key/cipher options enabled           | Extra SSH args used only for the credential-probing connection. Many older Cisco IOS devices only offer legacy algorithms that modern OpenSSH clients disable by default. |
| `cisco_creds_network_os_map`  | `{ios: ios, iosxe: ios, nxos: nxos}`                 | Maps the platform detected from `show version` output to the `ansible_network_os` value to set. |

## Facts Set by This Role

On success, for each host:

- `ansible_user` — the working username
- `ansible_password` — the working password
- `ansible_network_os` — `ios` or `nxos`, based on detected platform
- `cisco_creds_found` — `true`

If none of the credential sets authenticate to a host, the play fails
with an error naming the host and the number of credential sets tried.

## Example Playbook

```yaml
- name: Discover working Cisco credentials and platform
  hosts: all
  gather_facts: false
  vars:
    vault_addr: "{{ lookup('env', 'VAULT_ADDR') }}"
    vault_role_id: "{{ lookup('env', 'VAULT_ROLE_ID') }}"
    vault_secret_id: "{{ lookup('env', 'VAULT_SECRET_ID') }}"
    vault_mount: "{{ lookup('env', 'VAULT_MOUNT') }}"
    vault_path: "{{ lookup('env', 'VAULT_PATH') }}"
  roles:
    - cisco_creds
```

## License

MIT
