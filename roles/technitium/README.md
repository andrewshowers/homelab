# technitium

Technitium DNS Server on Debian 13, without Docker, configured through its
HTTP API.

- **Runtime**: the ASP.NET Core 10 runtime from Microsoft's Debian repo, at
  a pinned version, with an apt pin so nothing else comes from that repo.
- **Server**: a versioned release from Technitium's archive, checked by
  SHA-256, unpacked to `/opt/technitium/dns` and run as `dns-server` with
  upstream's hardened systemd unit (`dns.service`). A new version is
  unpacked over the old one, as upstream's installer does.
- **Admin password**: a new install has `admin`/`admin`; the first run
  changes it to the vault password.
- **Settings**: any `/api/settings/set` parameter, compared with
  `/api/settings/get` on every run; only differing ones are sent.
- **Zones**: created if missing (Primary, or Forwarder with a forwarder and
  protocol). Existing zones are never changed or deleted.

Records go in with role `technitium_records`.

## Requirements

- Debian 13 (trixie), amd64, as root. Port 53 free (no
  `systemd-resolved` stub listener).
- `python3-debian` for `deb822_repository` (role `baseline` installs it).

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `technitium_version` | required | Release, e.g. `15.6.2` |
| `technitium_sha256` | required | SHA-256 of that release's `DnsServerPortable.tar.gz` |
| `technitium_dotnet_version` | required | `aspnetcore-runtime-10.0` package version, e.g. `10.0.16-1` |
| `technitium_admin_password` | required | Admin password (12+ characters), from the vault |
| `technitium_settings` | `{}` | Settings by API name. Plain lists are sent comma-separated; lists of rows (`qpmPrefixLimitsIPv4`: `{prefix, udpLimit, tcpLimit}`) as the rows' values joined with `\|`, in the order written |
| `technitium_zones` | `[]` | `{zone, type}`; Forwarder zones also `forwarder`, `protocol` (default `Udp`), `dnssec_validation` (default false) |
| `technitium_web_port` | `5380` | Web console and API port |
| `technitium_url` | archive URL | Where the release is downloaded |
| `technitium_dotnet_repo` / `_key_url` / `_gpg_sha256` | Microsoft's Debian 13 repo and 2025 key | .NET source |
| `technitium_app_dir` / `_config_dir` / `_log_dir` | upstream's paths | Install, config and log directories |

## Vault variables

The admin password, for example `vault_technitium_admin_password`.

## Example

```yaml
- hosts: technitium
  roles:
    - baseline
    - role: technitium
      vars:
        technitium_version: "15.6.2"
        technitium_sha256: 51f2d4ebaf156a85035e820afde5e1d428f1920a37d7f0c65203fb1766917e08
        technitium_dotnet_version: "10.0.16-1"
        technitium_admin_password: "{{ vault_technitium_admin_password }}"
        technitium_settings:
          forwarders: ["https://dns10.quad9.net/dns-query (9.9.9.10)"]
          forwarderProtocol: Https
          enableBlocking: true
          blockListUrls: [https://adguardteam.github.io/HostlistsRegistry/assets/filter_1.txt]
        technitium_zones:
          - {zone: home.arpa, type: Primary}
          - {zone: 2.0.192.in-addr.arpa, type: Forwarder, forwarder: 192.0.2.1}
```

## Notes

- To upgrade: set the new version and its SHA-256 (download the tarball
  from the archive and run `sha256sum`). Check the changelog for a new .NET
  major first.
- The API tasks talk to `127.0.0.1` on the host, so the password never
  crosses the network. They can't run in check mode on a new host.
- The web console is plain HTTP on port 5380 on every interface.
- A setting removed from `technitium_settings` keeps its last value.
