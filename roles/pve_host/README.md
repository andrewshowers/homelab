# pve_host

Host settings for a Proxmox VE 9 node (Debian trixie). Each part is off
until its variable is set, so one role fits a laptop node and a server.

- **Repos**: turns off the enterprise repos (`pve-enterprise.sources`, and
  `ceph.sources` when it points at the enterprise server) with `Enabled:
  no`, and adds `pve-no-subscription` as a deb822 `proxmox.sources`.
- **Upgrade**: `apt full-upgrade`, only when asked for.
- **Packages**: a short extra list.
- **ZFS ARC ceiling**: in `/etc/modprobe.d/zfs.conf` (then
  `update-initramfs`) and live in `/sys/module/zfs/parameters`.
- **Lid**: a logind drop-in that ignores lid close, on battery, on power
  and docked, for a laptop that runs shut.
- **Kernel arguments** such as `consoleblank=60`: in `/etc/kernel/cmdline`
  on systemd-boot, or in `GRUB_CMDLINE_LINUX_DEFAULT` on GRUB (the loader
  when Secure Boot is on), found with `proxmox-boot-tool status`. Then
  `proxmox-boot-tool refresh`. An argument with the same key is replaced,
  never added twice. Takes effect at the next boot.
- **Next free VMID range** (Datacenter > Options), through `pvesh`, so
  separate nodes backing up to one PBS don't reuse guest IDs.
- **PermitRootLogin** in an sshd drop-in, checked with `sshd -t`.
- **Proxmox Backup Server storage**, through `pvesh`: created once with an
  encryption key generated on the node, then kept in line (server,
  datastore, namespace, user, fingerprint). Prune runs on the PBS side.
- **A backup job** (Datacenter > Backup), through `pvesh`, compared on
  every run.

Out of scope on purpose: `/etc/network/interfaces` and `/etc/hosts` (the
installer writes them, and a bad template can lock you out of a node),
SSH keys (role `authorized_keys`), and anything else under `/etc/pve`,
which goes through the API, never through templated files.

## Requirements

- Proxmox VE 9 on Debian trixie. The role stops on any other release: PVE 8
  uses one-line `.list` repo files.
- Run as root.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `pve_host_debian_release` | `trixie` | Release the role expects; it stops on any other |
| `pve_host_no_subscription` | `false` | Turn off the enterprise repos, add `pve-no-subscription` |
| `pve_host_upgrade` | `false` | `apt full-upgrade`; pass `-e pve_host_upgrade=true` for an upgrade run |
| `pve_host_packages` | `[]` | Extra packages |
| `pve_host_zfs_arc_max` | `0` | ARC ceiling in bytes; `0` leaves it alone |
| `pve_host_ignore_lid` | `false` | Keep running with the lid closed |
| `pve_host_kernel_args` | `[]` | Arguments to add to the kernel command line |
| `pve_host_next_id_lower` | `0` | Lowest VMID offered for new guests; `0` leaves the range alone |
| `pve_host_next_id_upper` | `0` | Highest VMID offered; set both or neither |
| `pve_host_permit_root_login` | `""` | `PermitRootLogin` value; empty leaves sshd alone |
| `pve_host_pbs_storage` | `{}` | PBS storage: `id`, `server`, `datastore`, `namespace`, `username` (an API token, `user@realm!token`), `fingerprint`, `password` (the token secret) |
| `pve_host_backup_job` | `{}` | Backup job: `id`, `schedule`, `storage`, and `options` (vzdump job options by API name) |

The token secret in `pve_host_pbs_storage.password` should come from a
vault variable. It is only used when the storage is created, and the task
that uses it has `no_log`. To change it later, use the GUI or `pvesh set`.

## Example

```yaml
- hosts: pve_managed
  roles:
    - role: pve_host
      vars:
        pve_host_no_subscription: true
        pve_host_packages: [vim, htop]
        pve_host_zfs_arc_max: 4294967296   # 4 GiB
        pve_host_ignore_lid: true
        pve_host_kernel_args: [consoleblank=60]
        pve_host_next_id_lower: 200
        pve_host_next_id_upper: 299
        pve_host_pbs_storage:
          id: pbs-node2
          server: 192.0.2.11          # an address, so backups don't need DNS
          datastore: store1
          namespace: node2
          username: "node2@pbs!node2"
          fingerprint: "aa:bb:...:ff"
          password: "{{ vault_pbs_node2_token_secret }}"
        pve_host_backup_job:
          id: backup-all
          schedule: "01:30"
          storage: pbs-node2
          options:
            all: 1
            mode: snapshot
            pbs-change-detection-mode: metadata
            repeat-missed: 1
```

## Notes

- After a run that changed the ARC or the kernel arguments, reboot and
  check `/sys/module/zfs/parameters/zfs_arc_max` and `/proc/cmdline`.
- The PBS encryption key is in `/etc/pve/priv/storage/<id>.enc` after the
  first run. Without it the backups can't be read: save a copy and test a
  restore with that copy. The GUI only offers a download when it creates
  the key itself, so copy the file from the node's shell (or print it
  with `proxmox-backup-client key paperkey <file> --output-format text`).
- Several nodes writing to one datastore: give each its own namespace and
  token, and keep guest IDs unique across nodes. PBS groups backups by
  type and ID within a namespace.
- Removing an item from `pve_host_kernel_args` leaves it on the command
  line; edit the file by hand to take it out.
- The `PermitRootLogin` line Proxmox writes into `sshd_config` stays; the
  drop-in wins because Debian includes `sshd_config.d/` first.
