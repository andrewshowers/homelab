# pve_vm

Creates QEMU VMs on a Proxmox VE node through its API, with
`community.proxmox`, from the controller. The play hosts are the nodes
(`playbooks/provision-vm.yml`, group `pve_managed`); no task connects to
them over SSH. Configure each new VM with its own playbook after.

- **Root disk**: imported from a cloud image in the storage's import
  directory (`import-from`) in the same call that creates the VM, then
  grown to `disk_gb` before the first boot. Discard, SSD emulation and an
  IO thread on a `virtio-scsi-single` controller. The images themselves are
  downloaded and checksum-checked by `pve_host` (`pve_host_import_images`).
- **Cloud-init**: a cloud-init drive with a static address, DNS, a user with
  passwordless sudo and SSH keys. Not root: Debian's cloud images block
  root SSH logins.
- **Hardware**: CPU type, cores, CPU weight, memory with ballooning off by
  default, serial console, QEMU guest agent, one virtio NIC with an
  optional VLAN tag.
- **Start**: every VM with `start` true (the default).

Disks and network devices are set at creation only. With `pve_vm_update`,
existing VMs get the rest (CPU, memory, cloud-init, options); a cloud-init
change applies at the guest's next boot.

## Requirements

- `community.proxmox` (`requirements.yml`) and the `proxmoxer` and
  `requests` Python packages in the controller's Ansible environment.
- An API token on the node. Role `pve_host` creates one
  (`pve_host_api_users`). On top of what `pve_lxc` uses, VMs need
  `VM.Config.Cloudinit`, `VM.Config.CDROM` (the cloud-init drive) and
  `VM.Config.HWType` (controller, display, serial).
- A VLAN-aware bridge for a VM with `vlan` (`pve_host_vlan_aware_bridges`
  checks it).
- The node's CA certificate (`/etc/pve/pve-root-ca.pem`) on the controller.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `pve_vm_api_user` | required | API user, e.g. `ansible@pve` |
| `pve_vm_api_token_id` | required | Token name, e.g. `provision` |
| `pve_vm_api_token_secret` | required | Token secret, from the vault |
| `pve_vm_ca_path` | `""`, required | The node's CA certificate on the controller |
| `pve_vm_api_host` | `ansible_host` | The node's API address |
| `pve_vm_node` | `inventory_hostname` | The node's Proxmox name |
| `pve_vm_image_storage` | `local` | Storage whose import directory holds the images |
| `pve_vm_vms` | `[]` | VMs: required `vmid`, `name`, `image` (file name), `ip` (CIDR), `gw`; any key of `pve_vm_defaults` |
| `pve_vm_defaults` | see `defaults/main.yml` | Per-VM defaults: `cores` 2, `cpu` host, `cpuunits` 100, `memory` 2048, `balloon` 0, `disk_gb` 32, `storage` local-zfs, `bridge` vmbr0, `vlan` none, `nameservers`, `searchdomains`, `ciuser` admin, `onboot` true, `startup`, `tags`, `description`, `start` true |
| `pve_vm_update` | `false` | Push settings to existing VMs (`-e pve_vm_update=true`); the module reports a change whenever it's on |
| `pve_vm_pubkeys` | required | SSH public keys for the cloud-init user |

## Check mode

The `community.proxmox` modules don't support check mode, so `--check`
skips them and prints a summary of the wanted VMs instead.
