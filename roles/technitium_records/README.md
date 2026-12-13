# technitium_records

Keeps the A records in one Technitium DNS zone in sync with a list,
through Technitium's API. The successor to `adguard_rewrites`, and the same
shape: each run prints the plan (deletes, adds, and A records in the zone
that aren't listed). A changed address is a delete plus an add. Unlisted
records are only reported unless pruning is on. Check mode shows the plan
without changing anything.

Runs on the Technitium host and calls the API on `127.0.0.1`. The zone must
exist (role `technitium` creates it).

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `technitium_records_password` | required | Password for `technitium_records_user`, from the vault |
| `technitium_records` | required | `{name, ip}` or `{dns, ip}` (`dns` wins). Other keys are ignored, so a list of services can be passed as is |
| `technitium_records_user` | `admin` | API login |
| `technitium_records_url` | `http://127.0.0.1:5380` | API address as seen from the host |
| `technitium_records_zone` | `home.arpa` | Zone; names become `<dns>.<zone>` |
| `technitium_records_ttl` | `300` | TTL for new records |
| `technitium_records_prune` | `false` | Delete unlisted A records in the zone |

## Vault variables

The admin password, for example `vault_technitium_admin_password`.

## Example

```yaml
technitium_records_password: "{{ vault_technitium_admin_password }}"
technitium_records_zone: home.arpa
technitium_records:
  - {name: jellyfin, ip: 192.0.2.31}
  - {name: Jellyseerr, dns: requests, ip: 192.0.2.32}
```

## Notes

- Only A records are managed. Other types (the zone's SOA and NS, any
  CNAME or TXT added by hand) are left alone and not reported.
- A changed TTL alone isn't corrected; delete the record to have it re-added.
