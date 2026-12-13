# pve_lxc

Creates LXC containers on a Proxmox VE node through its API, with
`community.proxmox`, from the controller. The play hosts are the nodes
(`playbooks/provision-lxc.yml`, group `pve_managed`); no task connects to
them over SSH. Configure each new container with its own playbook after.

- **Templates**: downloaded from the Proxmox appliance list (`pveam`) by
  file name.
- **Containers**: unprivileged, one static `eth0` on a bridge, root disk on
  a storage, DNS settings, start on boot and startup order, tags, and root's
  SSH keys at creation. With `pve_lxc_update`, existing containers get
  what the module can change in place (cores, memory, swap, network, DNS,
  onboot, startup, tags); the template and root disk size are
  creation-only.
- **Start**: every container with `start` true (the default).

## Requirements

- `community.proxmox` (`requirements.yml`) and the `proxmoxer` and
  `requests` Python packages in the controller's Ansible environment
  (`pipx inject ansible proxmoxer requests`).
- An API token on the node with what creating and running containers needs.
  Role `pve_host` creates one (`pve_host_api_users`); privileges used:
  `Datastore.AllocateSpace`, `Datastore.AllocateTemplate`,
  `Datastore.Audit`, `SDN.Use`, `Sys.Audit`, `VM.Allocate`, `VM.Audit`,
  `VM.Config.CPU`, `VM.Config.Disk`, `VM.Config.Memory`,
  `VM.Config.Network`, `VM.Config.Options`, `VM.PowerMgmt`, on `/vms`, the
  template and disk storages, `/sdn/zones/localnetwork` and `/nodes/<node>`.
- The node's CA certificate (`/etc/pve/pve-root-ca.pem`) on the controller.
  The role always checks the API's certificate.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `pve_lxc_api_user` | required | API user, e.g. `ansible@pve` |
| `pve_lxc_api_token_id` | required | Token name, e.g. `provision` |
| `pve_lxc_api_token_secret` | required | Token secret, from the vault |
| `pve_lxc_ca_path` | `""`, required | The node's CA certificate on the controller |
| `pve_lxc_api_host` | `ansible_host` | The node's API address |
| `pve_lxc_node` | `inventory_hostname` | The node's Proxmox name |
| `pve_lxc_templates` | `[]` | Template file names to download |
| `pve_lxc_template_storage` | `local` | Storage for templates |
| `pve_lxc_containers` | `[]` | Containers: required `vmid`, `hostname`, `template`, `ip` (CIDR), `gw`; any key of `pve_lxc_defaults` |
| `pve_lxc_defaults` | see `defaults/main.yml` | Per-container defaults: `cores` 1, `memory` 512, `swap` 512, `disk_gb` 8, `storage` local-zfs, `bridge` vmbr0, `nameserver`, `searchdomain`, `onboot` true, `startup`, `features` [nesting=1], `tags`, `description`, `start` true |
| `pve_lxc_update` | `false` | Push settings to existing containers (`-e pve_lxc_update=true`); the module reports a change whenever it's on |
| `pve_lxc_pubkeys` | `[]` | SSH public keys for root, at creation only |

## Vault variables

The token secret, for example `vault_pve2_api_token_secret`.

## Example

```yaml
# host_vars/pve2.yml
pve_lxc_api_user: ansible@pve
pve_lxc_api_token_id: provision
pve_lxc_api_token_secret: "{{ vault_pve2_api_token_secret }}"
pve_lxc_ca_path: "{{ inventory_dir }}/pki/pve2-root-ca.pem"
pve_lxc_pubkeys: "{{ authorized_keys_keys }}"
pve_lxc_templates: [debian-13-standard_13.6-1_amd64.tar.zst]
pve_lxc_containers:
  - vmid: 254
    hostname: dns1
    template: debian-13-standard_13.6-1_amd64.tar.zst
    ip: 192.0.2.54/24
    gw: 192.0.2.1
    nameserver: 192.0.2.1
    cores: 2
    memory: 1024
    startup: order=1
    tags: [dns]
```

## Notes

- `community.proxmox` doesn't support check mode: with `--check` its tasks
  are skipped. The role prints the wanted containers, so a check run still
  shows what it would create.
- No IPv6 address is configured; run role `disable_ipv6` in the container
  if the lab has no IPv6 route.
- Removing a container from the list leaves it on the node.
