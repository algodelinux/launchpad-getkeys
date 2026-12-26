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

- Purging preserves protected duplicates and keys that cannot be verified before any deletion.
- `Signed-By` fingerprints and valid paths are preserved while missing path references are removed.
- Migration uses a temporary destination, checks export errors and verifies every fingerprint before replacing a keyring.
- A migrated original is removed only after the destination contains all its fingerprints and references point to the destination.

**Warning:** this program runs as root and can modify APT source files and delete keyrings. Back up `/etc/apt` and review the selected options before using `-r`, `-c`, `-m` or `-P`.

## Tests

```bash
bash -n usr/sbin/launchpad-getkeys tests/launchpad-getkeys-regression.sh
tests/launchpad-getkeys-regression.sh
```

The GitHub Actions workflow in `.github/workflows/tests.yml` runs these checks for pull requests, pushes to `master` and manual workflow dispatches.

The test suite uses temporary directories and disposable GPG keys. It does not require root, access the network or modify the host APT configuration.

## License

GPLv3 or later. See `COPYING` and `copyright`.
