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
- **VLAN-aware bridges**: a read-only check. The role stops if a listed
  bridge isn't VLAN-aware; it never writes `/etc/network/interfaces`.
- **Disk images** for VMs created with `import-from` (role `pve_vm`):
  downloaded into the `local` storage's import directory and checked
  against a pinned checksum.
- **Proxmox Backup Server storage**, through `pvesh`: created once with an
  encryption key generated on the node, then kept in line (server,
  datastore, namespace, user, fingerprint). Prune runs on the PBS side.
- **A backup job** (Datacenter > Backup), through `pvesh`, compared on
  every run.
- **Discord notifications**: a webhook target (the webhook's id/token kept
  as a Proxmox secret) and a matcher for chosen severities, plus an option
  to turn off the built-in `mail-to-root` target.
- **API users for automation**, through `pvesh`: a role with exactly the
  listed privileges, ACLs for the user and its privilege-separated token,
  and the token itself. The token secret goes to a root-only file on the
  node, never to Ansible's output.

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
| `pve_host_discord_webhook` | `""` | Full Discord webhook URL (a secret); empty skips notifications |
| `pve_host_discord_set_secret` | `false` | Set the stored id/token again (after rotating the webhook) |
| `pve_host_discord_name` | `discord` | Target name |
| `pve_host_discord_matcher_name` | `discord-alerts` | Matcher name (targets and matchers share one namespace) |
| `pve_host_discord_severities` | `[warning, error, unknown]` | Severities sent to Discord |
| `pve_host_discord_body` | short title + severity | Message body (Proxmox Handlebars, so wrapped in `{% raw %}`). Discord rejects messages over 2000 characters |
| `pve_host_disable_mail_to_root` | `false` | Turn off the built-in `mail-to-root` target |
| `pve_host_api_users` | `[]` | API users: `user` (`name@pve`), `token`, `role` (own name, not `PVE*`), `privs`, `acls` (`path`, optional `propagate`, default true) |
| `pve_host_api_token_dir` | `/root` | Where a new token's secret is written, as `<user>!<token>.token` (mode 0600, JSON, secret under `value`) |
| `pve_host_vlan_aware_bridges` | `[]` | Bridges that must be VLAN-aware (checked, never changed) |
| `pve_host_import_images` | `[]` | Images to download: `url`, `checksum` (`sha512:<hex>`); saved under the URL's file name |
| `pve_host_import_dir` | `/var/lib/vz/import` | Import directory of the `local` storage |
| `pve_host_backup_job` | `{}` | Backup job: `id`, `schedule`, `storage`, and `options` (vzdump job options by API name) |

The token secret in `pve_host_pbs_storage.password` and the webhook URL in
`pve_host_discord_webhook` should come from vault variables. The webhook's
id/token is only written at creation (or with
`pve_host_discord_set_secret`), since Proxmox doesn't return secrets to
compare against. The PBS token secret is only used when the storage is
created; to change it later, use the GUI or `pvesh set`. Tasks that pass
either secret have `no_log`.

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

- After a run that changed the ARC or the kernel arguments, or an upgrade
  that installed a new kernel, reboot and check
  `/sys/module/zfs/parameters/zfs_arc_max` and `/proc/cmdline`.
- Tested on a GRUB node (Secure Boot on). The systemd-boot path
  (`/etc/kernel/cmdline`) follows the Proxmox docs but hasn't run on a
  real node yet: check its first run with `--check --diff`.
- The PBS token secret and the webhook id/token are passed to `pvesh` as
  arguments, so for the second the call runs they are visible in the
  node's process list. `no_log` keeps them out of Ansible's output only.
- Removing a key from `pve_host_backup_job.options` or the storage fields
  leaves the old value on the node; the role only sets what is listed.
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
- A new API token's secret exists only in the `.token` file the role
  writes. Copy the `value` into the vault on the controller, then delete
  the file. To replace a token, delete it in the GUI and run the role again.
  Privileges are compared on every run (the role is set to exactly the
  list); removed users and ACL paths stay until removed by hand.
- The `PermitRootLogin` line Proxmox writes into `sshd_config` stays; the
  drop-in wins because Debian includes `sshd_config.d/` first.
