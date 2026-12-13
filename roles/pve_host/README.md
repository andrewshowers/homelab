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

No vault variables.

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
```

## Notes

- After a run that changed the ARC or the kernel arguments, reboot and
  check `/sys/module/zfs/parameters/zfs_arc_max` and `/proc/cmdline`.
- Removing an item from `pve_host_kernel_args` leaves it on the command
  line; edit the file by hand to take it out.
- The `PermitRootLogin` line Proxmox writes into `sshd_config` stays; the
  drop-in wins because Debian includes `sshd_config.d/` first.
