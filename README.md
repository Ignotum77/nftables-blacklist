# nftables-blacklist (formerly ipset-blacklist)

[![CI](https://github.com/trick77/nftables-blacklist/actions/workflows/ci.yaml/badge.svg)](https://github.com/trick77/nftables-blacklist/actions/workflows/ci.yaml)
[![Bash 4.0+](https://img.shields.io/badge/bash-4.0%2B-blue)](https://www.gnu.org/software/bash/)
[![License](https://img.shields.io/github/license/trick77/nftables-blacklist)](LICENSE)

This fork is meant for home Pc users. Hence the changes.

> ⭐ This repo survived thirteen years and a spell in the Arctic Code Vault, then a coding agent I was running flipped it private for about two minutes. GitHub responded by vaporising all 766 stars and cutting all 181 forks loose. The code is fine. My pride is not.
>
> **If you forked before 25 August 2026:** your copy still works, it is just no longer linked here. Re-fork if you want GitHub's "Sync fork" button back.
>
> **If you had starred it:** yours is gone too. A re-star is appreciated, but the script works either way.

A Bash script that automatically downloads public IP blacklists and blocks them using nftables to keep script kiddies, botnets, and other unwanted traffic off your Linux server. Supports IPv4, IPv6, and CIDR aggregation with built-in whitelisting, cron scheduling, and automatic server IP detection.

```
Downloading blacklists..............................................
Downloaded 43 of 43 blacklists
Processing IPv4 addresses...
  CIDR optimization: 104791 → 66178 entries
Processing IPv6 addresses...
Auto-detecting server IPs for whitelist...
  Whitelisted: 2001:db8:305:2100::1
  Whitelisted: 203.0.113.10
Applying IPv4 whitelist...
  Whitelist applied: 66178 → 66178 entries (0 removed)
Applying IPv6 whitelist...
  Note: IPv6 whitelist uses exact matching only
  Whitelist applied: 23927 → 23927 entries (0 removed)
Generating nftables script...
Applying nftables rules...
Blacklist update complete
  IPv4: 66178  IPv6: 23927  Total: 90105
```

> **Tip:** Use [lens.ipverse.net](https://lens.ipverse.net) to look up the ASN, owner, and network ranges of an IP — useful for picking ASNs/countries to block or for figuring out who a dropped IP belongs to.

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Quick Start (Debian/Ubuntu)](#quick-start-debianubuntu)
- [Persistence Across Reboots](#persistence-across-reboots)
- [Automatic Updates (Systemd Timer)](#automatic-updates-systemd-timer)
- [Updating the Script](#updating-the-script)
- [Check Dropped Packets](#check-dropped-packets)
- [Configuration Options](#configuration-options)
- [Customizing Blacklists](#customizing-blacklists)
- [Whitelist](#whitelist)
  - [Manual Whitelist](#manual-whitelist)
  - [External whitelist files](#external-whitelist-files)
- [Dry Run Mode](#dry-run-mode)
- [Cron Mode](#cron-mode)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)
- [Contributing](#contributing)

## Features

- Uses nftables instead of the deprecated iptables/ipset combo
- IPv4 and IPv6, including CIDR notation
- Overlapping ranges are merged automatically (e.g., two /24s become one /23)
- Atomic updates — the blacklist is swapped in one transaction
- Handles 100k+ blocked IPs without breaking a sweat
- Auto-whitelist detects your server's IPs to prevent self-blocking

## Requirements

- Debian 11+ / Ubuntu 22.04+ (or any Linux with nftables)
- nftables
- iprange - combines overlapping IP ranges and handles whitelist subtraction
- curl 7.71+, grep, sed, sort, wc (usually pre-installed)

## Quick Start (Debian/Ubuntu)

1. **Install helper tools:**
   ```bash
   sudo apt install curl iprange
   ```

2. **Download the script:**
   ```bash
   sudo curl -fsSL -o /usr/local/sbin/update-blacklist.sh \
     https://raw.githubusercontent.com/Ignotum77/nftables-blacklist/main/update-blacklist.sh
   sudo chmod +x /usr/local/sbin/update-blacklist.sh
   ```

3. **Create configuration directory and download config:**
   ```bash
   sudo mkdir -p /etc/nftables-blacklist
   if [ -f /etc/nftables-blacklist/nftables-blacklist.conf ]; then
     echo "Config already exists, skipping download"
   else
     sudo curl -fsSL -o /etc/nftables-blacklist/nftables-blacklist.conf \
          https://raw.githubusercontent.com/Ignotum77/nftables-blacklist/main/nftables-blacklist.conf
   fi
   ```

4. **Edit configuration (optional):**
   ```bash
   sudo nano /etc/nftables-blacklist/nftables-blacklist.conf
   ```

5. **Run initial update:**
   ```bash
   sudo /usr/local/sbin/update-blacklist.sh /etc/nftables-blacklist/nftables-blacklist.conf
   ```

6. **Verify it's working:**
   ```bash
   # Show the rules and their drop counters
   sudo nft list chain inet blacklist input

   # Show the first entries of each set (the full sets can be very long)
   sudo nft list set inet blacklist blacklist4 | head -n 20
   sudo nft list set inet blacklist blacklist6 | head -n 20
   ```

## Persistence Across Reboots

```bash
sudo tee /etc/systemd/system/nftables-blacklist.service <<'EOF' > /dev/null
[Unit]
Description=nftables IP blacklist
After=network-online.target nftables.service
Wants=network-online.target
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/update-blacklist.sh --cron /etc/nftables-blacklist/nftables-blacklist.conf
# Hardening
CapabilityBoundingSet=CAP_NET_ADMIN
InaccessiblePaths=/home
InaccessiblePaths=/root
LockPersonality=yes
MemoryDenyWriteExecute=yes
NoNewPrivileges=yes
PrivateDevices=yes
PrivateMounts=yes
PrivateTmp=yes
ProtectClock=yes
ProtectControlGroups=yes
ProtectHome=yes
ProtectHostname=yes
ProtectKernelLogs=yes
ProtectKernelModules=yes
ProtectKernelTunables=yes
ProtectProc=invisible
ProtectSystem=strict
ReadWritePaths=/etc/nftables-blacklist
RestrictAddressFamilies=AF_UNIX AF_NETLINK AF_INET AF_INET6
RestrictNamespaces=yes
RestrictRealtime=yes
RestrictSUIDSGID=yes
SystemCallArchitectures=native
SystemCallFilter=@system-service @network-io
SystemCallFilter=~@mount @module @raw-io @reboot @swap @clock @cpu-emulation @obsolete
SystemCallErrorNumber=EPERM
UMask=0077
[Install]
WantedBy=multi-user.target
EOF
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nftables-blacklist.service
```

## Automatic Updates (Systemd Timer)

```bash
sudo tee /etc/systemd/system/nftables-blacklist.timer <<'EOF' > /dev/null
[Unit]
Description=Update nftables IP blacklist daily
[Timer]
OnCalendar=12:00:00
RandomizedDelaySec=1h
Persistent=true
[Install]
WantedBy=timers.target
EOF
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nftables-blacklist.timer
```

Check timer status:

```bash
systemctl list-timers nftables-blacklist
```

**Tip:** Once or twice daily is enough. Updating too frequently may get you banned by blacklist providers.

## Updating the Script

The timer updates the blacklists, not the script itself. To get the latest version, download it next to the installed one, test it with a dry run, and replace the old one only if that worked:

```bash
sudo curl -fsSL -o /usr/local/sbin/update-blacklist.sh.new \
  https://raw.githubusercontent.com/Ignotum77/nftables-blacklist/main/update-blacklist.sh &&
  sudo chmod +x /usr/local/sbin/update-blacklist.sh.new &&
  sudo /usr/local/sbin/update-blacklist.sh.new --dry-run /etc/nftables-blacklist/nftables-blacklist.conf &&
  sudo mv /usr/local/sbin/update-blacklist.sh.new /usr/local/sbin/update-blacklist.sh
```

Your configuration stays as it is.

## Check Dropped Packets

```bash
sudo nft list chain inet blacklist input
```

Example output:

```
chain input {
    type filter hook input priority -200; policy accept;
    ip saddr @blacklist4 limit rate 5/minute burst 10 packets log prefix "[NFTABLES-IN-DROP_Blocklist]: "
    ip saddr @blacklist4 counter packets 1523 bytes 91380 drop comment "IPv4 blacklist"
    ip6 saddr @blacklist6 limit rate 5/minute burst 10 packets log prefix "[NFTABLES-IN-DROP_Blocklist]: "
    ip6 saddr @blacklist6 counter packets 42 bytes 3360 drop comment "IPv6 blacklist"
}
```

## Configuration Options

Edit `nftables-blacklist.conf`. `BLACKLISTS` and `WHITELIST` are covered in the sections below, these are the other settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_IPV4` | yes | Block IPv4 addresses |
| `ENABLE_IPV6` | yes | Block IPv6 addresses |
| `FORCE` | no | Automatically create the nftables table/sets if they don't exist. The shipped config sets `yes`; if you omit the setting entirely the script aborts instead of creating the table |
| `AUTO_WHITELIST` | no | Auto-detect and whitelist your server's own IPs (setting this to `yes` is recommended) |
| `BLOCK_FORWARD` | no | Also block blacklisted IPs in the forward chain — forwarded traffic (e.g. to containers) is NOT blocked unless set to `yes` |
| `NFT_CHAIN_PRIORITY` | -200 | When to check the blacklist (-200 = very early, before most other rules) |
| `CURL_CONNECT_TIMEOUT` | 10 | Seconds to wait for blacklist server connection |
| `CURL_MAX_TIME` | 30 | Maximum seconds per download attempt (a failed download is retried up to 3 times) |
| `CHUNK_SIZE` | 5000 | Number of IPs per nft command |
| `NFT_TABLE_NAME` | blacklist | Name of the nftables table |
| `NFT_SET_NAME_V4` | blacklist4 | Name of the IPv4 set |
| `NFT_SET_NAME_V6` | blacklist6 | Name of the IPv6 set |
| `NFT_CHAIN_NAME` | input | Name of the chain that drops incoming traffic |
| `IP_BLACKLIST` | /etc/nftables-blacklist/ip-blacklist.list | Plain text copy of the resulting blacklist. The directory must exist |
| `NFT_BLACKLIST_SCRIPT` | /etc/nftables-blacklist/blacklist.nft | The generated nftables script. The directory must exist |

## Customizing Blacklists

Edit the `BLACKLISTS` array in the config file:

```bash
BLACKLISTS=(
    # Your custom local list
    "file:///etc/nftables-blacklist/custom.list"

    # Public blacklists
    "https://www.spamhaus.org/drop/drop_v4.json"
    "https://lists.blocklist.de/lists/all.txt"

    # Ban an entire country (use country code like 'cn', 'ru', etc.)
    # "https://raw.githubusercontent.com/ipverse/country-ip-blocks/master/country/ru/ipv4-aggregated.txt"
)
```

## Whitelist

Sometimes an address you need appears in a public blacklist: your server's own IP, a larger prefix containing it, or a service you depend on. Whitelisted IPv4 addresses are never blocked, even if the blacklist contains a larger range around them. For IPv6, only entries that match exactly are removed.

### Manual Whitelist

Edit the `WHITELIST` array in the config file:

```bash
WHITELIST=(
    "203.0.113.10"       # Your server IP
    "203.0.113.0/24"     # Your network range
    "2001:db8::1"        # IPv6 address
)
```

For IPv4, whitelisting a range like `10.0.0.0/8` will correctly exclude all IPs in that range, even if the blacklist contains individual IPs like `10.1.2.3`.

**Note:** IPv6 whitelist only matches exact addresses (CIDR ranges not supported for IPv6 whitelist).

### External whitelist files

`WHITELIST` entries may also be `file://` URLs pointing at a flat text file (one IP/CIDR per line, `#` starts a comment, blank lines are ignored). This lets you keep large or dynamically-generated whitelists outside the bash config:

```bash
WHITELIST=(
    "203.0.113.10"
    "file:///etc/nftables-blacklist/extra.list"
)
```

If the file is missing or unreadable, the script aborts before applying any rules — silently dropping a configured whitelist would let IPs you intended to protect get blacklisted, which is exactly what this feature exists to prevent.

## Dry Run Mode

Test without actually applying rules:

```bash
update-blacklist.sh --dry-run /etc/nftables-blacklist/nftables-blacklist.conf
```

Downloads and processes everything but doesn't actually load the rules.

## Cron Mode

Use `--cron` for automated/scheduled runs (systemd timers, cron jobs):

```bash
update-blacklist.sh --cron /etc/nftables-blacklist/nftables-blacklist.conf
```

Adds structured log prefixes (`info:`, `warn:`, `error:`) to all output and suppresses interactive formatting (progress dots, blank lines). This makes the output easier to filter with tools like logcheck or parse in journalctl and log files.

## Troubleshooting

### "nftables table does not exist"

The script creates the nftables table/sets automatically when `FORCE=yes`, which the shipped config sets. If you see this error, make sure `FORCE=yes` is present in your config — an omitted `FORCE` is treated as `no`.

### Check if an IP is blocked

```bash
sudo nft get element inet blacklist blacklist4 '{ 1.2.3.4 }'
sudo nft get element inet blacklist blacklist6 '{ 2001:db8::1 }'
```

The command prints the matching entry if the IP is blocked, and an error if it isn't.

### An IP is blocked by mistake

Add it to `WHITELIST` in your config, then run the update again:

```bash
sudo /usr/local/sbin/update-blacklist.sh /etc/nftables-blacklist/nftables-blacklist.conf
```

An IPv6 address that is blocked as part of a range can't be whitelisted on its own, because the IPv6 whitelist matches exact entries only. Look for the ranges that contain it in the plain text list, searching for the start of the address:

```bash
grep '^2001:db8:' /etc/nftables-blacklist/ip-blacklist.list.v6
```

Then whitelist each of them exactly as written there. Don't copy the range from `nft get element`: nftables merges neighboring ranges, so it may not match any entry.

To unblock everything immediately, delete the table:

```bash
sudo nft delete table inet blacklist
```

This turns off the protection until the next update, which creates the table again (with `FORCE=yes`).

### Integration with existing firewall

The script uses its own nftables table (`inet blacklist`) and won't conflict with your existing firewall. The default priority (-200) means packets hit the blacklist before most other rules. Adjust `NFT_CHAIN_PRIORITY` if needed.

If your `/etc/nftables.conf` contains `flush ruleset` (the Debian default), reloading it also removes the blacklist. Run the update again afterwards.

### Forwarded traffic not blocked

By default, the blacklist only hooks into the `input` chain, which protects the host itself. Forwarded traffic (e.g. to Docker containers) bypasses it entirely. The script will warn you if it detects existing forward chains in nftables while `BLOCK_FORWARD` is not configured. To extend protection to forwarded traffic, set `BLOCK_FORWARD=yes` in your configuration. This adds a `forward` chain that reuses the same IP sets — no data is duplicated. Set `BLOCK_FORWARD=no` to dismiss the warning.

### Large IP sets (100k+ entries)

With very large sets you may see "Message too long" or "No buffer space available" errors. Bump the kernel network buffer:

```bash
sudo tee /etc/sysctl.d/99-nftables.conf <<'EOF' > /dev/null
net.core.rmem_max = 8388608
net.core.rmem_default = 8388608
EOF

# Apply now
sudo sysctl -p /etc/sysctl.d/99-nftables.conf
```

## Uninstall

To completely remove nftables-blacklist from your system:

1. **Stop and disable the systemd timer and service:**
   ```bash
   sudo systemctl disable --now nftables-blacklist-update.timer
   sudo systemctl disable --now nftables-blacklist.service
   ```

2. **Remove the nftables blacklist table** (drops all blacklist rules and sets at once):
   ```bash
   sudo nft delete table inet blacklist
   ```

3. **Remove systemd unit files:**
   ```bash
   sudo rm -f /etc/systemd/system/nftables-blacklist.service
   sudo rm -f /etc/systemd/system/nftables-blacklist.timer
   sudo rm -rf /etc/systemd/system/nftables-blacklist.service.d
   sudo systemctl daemon-reload
   ```

4. **Remove the script:**
   ```bash
   sudo rm -f /usr/local/sbin/update-blacklist.sh
   sudo rm -f /usr/local/sbin/refresh-crawler-whitelist.sh   # only if you set up the crawler recipe
   ```

5. **Remove configuration and data:**
   ```bash
   sudo rm -rI /etc/nftables-blacklist
   ```

6. **Remove sysctl tweaks** (only if you added the buffer size workaround):
   ```bash
   sudo rm -f /etc/sysctl.d/99-nftables.conf
   sudo sysctl --system
   ```

After these steps, no traces of the blacklist remain and all previously blocked traffic will flow normally again.

## Contributing

Found a bug? Pull requests with fixes are always welcome.

This project intentionally keeps a narrow focus, so install scripts, additional OS/distro support, and feature additions won't be merged. If you have something bigger in mind, you're welcome to fork and make it your own.

