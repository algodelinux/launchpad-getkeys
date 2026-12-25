# launchpad-getkeys

[![Tests](https://github.com/algodelinux/launchpad-getkeys/actions/workflows/tests.yml/badge.svg)](https://github.com/algodelinux/launchpad-getkeys/actions/workflows/tests.yml)

`launchpad-getkeys` is a Debian/Ubuntu utility that detects missing OpenPGP keys during `apt-get update`, downloads them and configures APT to use them.

This is a rewritten version of [Saurabh Kumar's launchpad-getkeys](https://github.com/sa1/launchpad-getkeys), maintained by Esteban M. Navas Martín.

Keys are stored as binary keyrings in `/usr/share/keyrings` and referenced with `Signed-By` in deb822 `.sources` files. Matching one-line entries in `.list` files and `/etc/apt/sources.list` are converted to deb822 automatically.

## Requirements

- Debian or Ubuntu
- Root privileges
- Bash, APT/dpkg, GnuPG (`gpg` and `gpgv`), `wget`, `curl`, `file`, GNU coreutils, and standard system utilities
- `lsb_release` for the Tailscale known-source download
- `ping` only when `SERVER` and `PORT` are set in the configuration file

## Installation

```bash
sudo install -m 0755 usr/sbin/launchpad-getkeys /usr/sbin/launchpad-getkeys
sudo install -m 0644 etc/default/launchpad-getkeys /etc/default/launchpad-getkeys
```

The second command is for a new installation only; preserve an existing `/etc/default/launchpad-getkeys` configuration.

## Usage

```bash
sudo launchpad-getkeys
sudo launchpad-getkeys -k keyserver.ubuntu.com:80
sudo launchpad-getkeys -p http://proxy.example:3128
sudo launchpad-getkeys -r
sudo launchpad-getkeys -c
sudo launchpad-getkeys -m
sudo launchpad-getkeys -P
```

| Option | Behavior |
| --- | --- |
| No options | Runs `apt-get update`, parses `NO_PUBKEY` errors and imports all missing keys. |
| `-k SERVER:PORT` | Uses an alternative HKP keyserver instead of `keyserver.ubuntu.com:80`. |
| `-p PROXY:PORT` | Uses an HTTP proxy for keyserver downloads. Include the scheme, for example `http://proxy.example:3128`. |
| `-r` | Removes expired keys from binary keyrings. ASCII-armored files are kept for manual review. |
| `-c` | Proactively finds keys used by repositories without `Signed-By`, migrates them and converts the matching entries to deb822. |
| `-m` | Migrates referenced keyrings from `/etc/apt/trusted.gpg.d`, performs the `-c` conversion and then purges safe duplicates. `.asc` files are dearmored to `.gpg`. |
| `-P` | Purges safe duplicates and unreferenced keyrings from `/etc/apt/trusted.gpg.d`, then exits without running `apt-get update`. |
| `-h` | Shows help. |

After importing keys, verify the result:

```bash
sudo apt-get update
```

Processing details are written to `/var/log/launchpad-getkeys.log`.

## Configuration

The optional configuration file is `/etc/default/launchpad-getkeys`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERVER` | Unset | Proxy host used together with `PORT`. The proxy is enabled only if the host answers `ping`. |
| `PORT` | Unset | Proxy port used together with `SERVER`. |
| `REMOVE_EXPIRED_KEYS` | `no` | Set to `yes` to remove expired keys without passing `-r`. |
| `OLDKEYFILE` | `/etc/apt/trusted.gpg` | Legacy APT keyring processed during expired-key removal. |
| `KEYPATHS` | `/usr/share/keyrings /etc/apt/keyrings /etc/apt/trusted.gpg.d` | Directories processed during expired-key removal. |
| `PURGE_FORCE` | `no` | Set to `yes` to allow `-P` to remove unreferenced keys when some repositories cannot be verified because of network failures. Referenced keys and keys verified as being in use are still protected. |

## Safety behavior

- Downloaded keys are appended to the repository keyring; an existing keyring is not overwritten by a known-source download.
- A downloaded key must be exportable under the requested key ID before it is accepted.
- Existing valid `Signed-By` paths are preserved, and a newly downloaded keyring is added even when the old paths still exist.
- Only matching one-line entries are commented and converted. Other repository entries remain unchanged, and rewritten files retain their permissions.
- A `.list` file is removed after conversion only when it has no active entries and contains the `launchpad-getkeys` conversion marker.
- A migrated original is deleted only when the destination contains every source fingerprint, the destination is referenced and the original is no longer referenced.
- Unreadable keyrings are kept for manual review.
- Purging protects referenced keyrings and keyrings verified as necessary for repositories without `Signed-By`, including duplicates.
- Keyrings owned by installed packages and newly downloaded repository keyrings from the current run are protected from unreferenced-keyring cleanup.

**Warning:** this program runs as root and can modify APT source files and delete keyrings. Back up `/etc/apt` and review the selected options before using `-r`, `-c`, `-m` or `-P`.

## Tests

```bash
bash -n usr/sbin/launchpad-getkeys tests/launchpad-getkeys-test.sh
tests/launchpad-getkeys-test.sh
```

The GitHub Actions workflow in `.github/workflows/tests.yml` runs these checks for pull requests, pushes to `master` and manual workflow dispatches.

The test suite uses temporary directories and disposable GPG keys. It does not require root, access the network or modify the host APT configuration.

## License

GPLv3 or later. See `COPYING` and `copyright`.
