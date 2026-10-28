# VPS Ansible

Ansible playbook that provisions and maintains a small fleet of Linux servers running containerized apps.

One inventory file describes every machine, one playbook brings them all to that state, and a second playbook writes down what they actually look like.

Based on [Kamal Ansible Manager](https://github.com/guillaumebriday/kamal-ansible-manager) by [Guillaume Briday](https://github.com/guillaumebriday).

## Compatibility

**Operating systems:** Ubuntu 20.04+, Debian 11+
**Architectures:** amd64 / x86_64, arm64 / aarch64

## Prerequisites

```bash
brew install ansible            # macOS
sudo apt install ansible        # Debian/Ubuntu
```

## Usage

```bash
ansible-galaxy install -r requirements.yml   # once
cp inventory.example.yml inventory.yml
$EDITOR inventory.yml

ansible-playbook fleet.yml                     # everything, one host at a time
ansible-playbook fleet.yml --limit app        # one host
ansible-playbook fleet.yml --check --diff     # dry run, changes nothing
ansible-playbook report.yml                   # write FLEET.md, changes nothing
```

`fleet.yml` runs `serial: 1`, so a bad upgrade stops at the first host instead of taking the fleet with it.

`inventory.yml` and `FLEET.md` are git-ignored: they name real machines. `inventory.example.yml` is the template and doubles as the reference for every variable.

Run `report.yml` before and after a run: `FLEET.md` is the fleet at a glance, including what a run would upgrade.

**Hosts with an encrypted disk are run on their own.** They stop the play to ask for the LUKS passphrase, so nothing else should be waiting behind them:

```bash
ansible-playbook fleet.yml --limit 'all:!encrypted-app'
ansible-playbook fleet.yml --limit encrypted-app
```

## What it does

| Role | What |
|---|---|
| `system` | Timezone, journal size cap (the default is 10% of the disk) |
| `docker` | Docker CE from the official repo, buildx and compose plugins, log rotation, live-restore. Runs **before** `packages`, so live-restore is loaded before an upgrade restarts the daemon |
| `packages` | Base packages, apt upgrade, autoremove, unattended upgrades, per-host `apt_repositories` and `extra_packages` |
| `admin_user` | Login user with passwordless sudo, in the `docker` group when Docker is managed, `authorized_keys` written from the inventory, when `admin_user` is set |
| `kernel` | Reads the newest installed kernel, which `zram` and `reboot_if_needed` both need |
| `node` | Node.js from the NodeSource repo, when `node_major` is set |
| `firewall` | ufw: deny incoming, allow outgoing, rate-limit SSH, optional HTTP/HTTPS, per-host `firewall_rules` |
| `security` | SSH hardening, root login closed once a run logs in as `admin_user`, unattended-upgrades reboot policy |
| `zram` | Compressed swap in RAM (zstd, 50%), swappiness so it is actually used |
| `tmpfs` | Disables tmpfs on /tmp to avoid ENOSPC on RAM-constrained servers |
| `reboot_if_needed` | Reboots when the running kernel is not the newest installed, unlocking LUKS through dropbear when needed |

`fleet.yml` asserts, before touching anything, that each host runs the OS the inventory declares and that its disk encryption matches. A host that drifts fails the run instead of being quietly reconfigured.

## Inventory

Everything per-host lives in `inventory.yml`. See `inventory.example.yml` for the full shape.

| Variable | Default | Description |
|---|---|---|
| `os` | _(required)_ | `ubuntu-noble`, `debian-trixie`, asserted against the facts |
| `admin_user` | _(none)_ | Login user created on the host, root login is closed once a run logs in as it |
| `admin_authorized_keys` | _(required with `admin_user`)_ | Public keys of `admin_user`, written whole: a key removed here is revoked |
| `apps` | _(none)_ | Apps deployed on the host, reported in `FLEET.md` |
| `docker` | `false` | Install and configure Docker |
| `disk_encrypted` | `false` | LUKS root unlocked through dropbear on port 2222 |
| `healthcheck_urls` | `[]` | Checked after a reboot |
| `firewall_allow_web` | `false` | Allow HTTP (80) and HTTPS (443) |
| `firewall_rules` | `[]` | Extra ufw rules: `{rule, port, proto, from, comment}` |
| `extra_packages` | `[]` | Packages for that host only |
| `apt_repositories` | `[]` | apt repositories for that host only: `{name, uris, suites, components, signed_by}`, `components` defaults to `main` |
| `apt_upgrade` | `safe` | `safe` is `apt-get upgrade --with-new-pkgs`, `dist` is `apt-get dist-upgrade` and may remove packages |
| `node_major` | _(none)_ | Node.js major version from NodeSource |
| `timezone` | `Etc/UTC` | |
| `journal_max_use` | `500M` | Journal size cap |
| `zram_swappiness` | `100` | Written to `/etc/sysctl.d/99-zram.conf` |
| `security_autoupdate_reboot` | `false` | Auto-reboot for security updates |
| `security_autoupdate_reboot_time` | `"03:00"` | Reboot time if enabled |
| `security_autoupdate_time` | _(Debian's `06:00`)_ | When unattended-upgrades starts, as a systemd time such as `"03:00 Europe/Paris"`, within the hour after |
| `security_autoupdate_origins` | `[]` | apt origins unattended-upgrades installs from besides Debian's, as `origin=<Origin>` patterns, such as a repository in `apt_repositories` |

Packages installed outside the base list are declared in `extra_packages`, and a package from a third-party repository gets that repository in `apt_repositories`. Declare each repository in one place only. A host whose dotfiles run `mise bootstrap` may add its own, such as Tailscale in `/etc/apt/sources.list.d/mise-tailscale.sources`, and apt refuses two sources for the same URL signed by different keyrings.

Two limits worth knowing:

- **The firewall role only adds.** Removing a rule from `firewall_rules` does not remove it from the host, and `firewall_allow_web: false` does not close 80/443 where they are already open. Delete by hand with `ufw delete`, then the inventory and the host agree again.
- **The upgrade defaults to `apt-get upgrade --with-new-pkgs`, not `dist-upgrade`.** It installs new packages when a dependency needs them, but never removes one, so a package whose upgrade requires a removal stays behind. Set `apt_upgrade: dist` per host to converge fully, at the price of letting apt remove packages. `FLEET.md` reports both numbers, so a host where `safe` is holding something back says so.

## Admin user

A host with `admin_user` set is reached as that user instead of root: set `ansible_user` to the same name and `ansible_become: true` beside it. Kamal deploys as that user too (`ssh.user` in the app's `config/deploy.yml`), which works because it is in the `docker` group.

A fresh host only has root, with the key chosen at install. Bootstrap it once as root:

```bash
ansible-playbook fleet.yml --limit workstation -e ansible_user=root   # creates the user, root stays open
ansible-playbook fleet.yml --limit workstation                        # logs in as the user, closes root
```

Root login closes only on a run that logged in as `admin_user`, so a missing or wrong key fails the second run instead of locking the host. After it, `-e ansible_user=root` no longer connects: getting back in as root is the provider's console or rescue system.

## Encrypted disk (dropbear)

Hosts with `disk_encrypted: true` cannot reboot unattended. When `reboot_if_needed` decides a reboot is due it:

1. Prompts for the LUKS passphrase
2. Reboots
3. Waits for dropbear on port 2222
4. Runs `cryptroot-unlock`, prompting again if the passphrase was wrong
5. Waits for SSH on port 22
6. Checks `healthcheck_urls`

If the wait times out, the host is sitting at the initramfs prompt with no SSH. Finish by hand:

```bash
ssh -p 2222 root@<host>
cryptroot-unlock
```

`docs/hetzner-full-disk-encryption/` documents how such a host is installed in the first place (Hetzner installimage, LUKS, dropbear).
