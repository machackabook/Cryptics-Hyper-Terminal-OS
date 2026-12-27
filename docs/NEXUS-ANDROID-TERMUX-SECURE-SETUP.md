# Nexus Android / Chromebook Secure Setup

Status: implementation runbook; operator-executed; no device has been provisioned by this commit.

## 1. Keep the environments distinct

- **Termux (Android userspace):** runs on the Samsung A15 or an Android runtime on a Chromebook. Use Termux `pkg` for Termux packages.
- **Crostini (ChromeOS Linux container):** the Chromebook controller. Use Debian `apt` for Linux packages.
- **ChromeOS host:** remains outside this workflow. Do not repartition, remount, or repurpose ChromeOS/FUSE system storage as part of SSH setup.

The existing `scripts/nexus-mesh.sh` is the operator-controlled SSH/ADB helper. It does not start sshd or ADB automatically, and its SSH listener is limited to a private Wi-Fi address on port 8022.

## 2. Termux: install only the phone-side dependencies

Install Termux from its official F-Droid listing or official Termux GitHub releases. Do not install repackaged APKs from download portals. In Termux:

```bash
pkg update
pkg upgrade
pkg install openssh git
termux-info
command -v sshd
```

Termux package metadata and packages are verified by the package manager. Do not disable signature checks or paste an unverified repository URL into the APT sources.

Clone the repository directly from GitHub over HTTPS (TLS certificate verification remains enabled):

```bash
mkdir -p "$HOME/Nexus"
cd "$HOME/Nexus"
git clone --branch feature/nexus-chromebook-ssh-mesh-alpha-v1 --single-branch https://github.com/machackabook/Cryptics-Hyper-Terminal-OS.git
cd Cryptics-Hyper-Terminal-OS
git remote -v
bash scripts/nexus-mesh.sh phone-init
```

Record the Termux username printed by `phone-init`. On the Chromebook controller, create its Ed25519 key and display only the public key:

```bash
bash scripts/nexus-mesh.sh chromebook-init --ip PHONE_PRIVATE_WIFI_IP --user TERMUX_USERNAME
bash scripts/nexus-mesh.sh pubkey
```

Transfer that **public** `ssh-ed25519` line to the phone through a trusted local channel. On Termux:

```bash
bash scripts/nexus-mesh.sh phone-authorize
```

Start the listener only when both devices are on the same trusted private Wi-Fi network:

```bash
bash scripts/nexus-mesh.sh phone-start --ip PHONE_PRIVATE_WIFI_IP
```

Verify the Ed25519 host-key fingerprint shown by the phone through a separate trusted channel before accepting it on the Chromebook. Then run:

```bash
bash scripts/nexus-mesh.sh verify
```

Stop the phone listener after the session:

```bash
bash scripts/nexus-mesh.sh phone-stop
```

Do not enable password authentication, public port forwarding, legacy ADB TCP port 5555, or agent forwarding. Do not commit private keys, pairing codes, host private keys, device IPs, or personal files.

## 3. Crostini: install the Chromebook controller dependencies

In the Chromebook Linux terminal:

```bash
sudo apt-get update
sudo apt-get install --yes openssh-client git adb
```

SSHFS is optional and only if FUSE is supported by the container:

```bash
sudo apt-get install --yes sshfs
```

Then use the existing controller commands:

```bash
bash scripts/nexus-mesh.sh chromebook-init --ip PHONE_PRIVATE_WIFI_IP --user TERMUX_USERNAME
bash scripts/nexus-mesh.sh pubkey
bash scripts/nexus-mesh.sh connect
bash scripts/nexus-mesh.sh verify
bash scripts/nexus-mesh.sh pull
```

The optional SSHFS mount is read-only by mount option and exposes the `nexus_exchange` directory by convention; it is not an OS-level chroot. Prefer `pull` (SCP) if FUSE is unavailable.

Wireless ADB is a separate, optional developer operation. Pair only using the temporary code and ports displayed by Android Wireless debugging, then disable Wireless debugging after the session. Never put the pairing code in GitHub or the ledger.

## 4. NPM: separate application dependencies from SSH

The SSH mesh does **not** require Node.js or npm on Termux. Do not install an npm package just to obtain `sshd`.

The repository's web application has npm dependencies, but the reviewed feature branch currently has no `package-lock.json`. Therefore, `npm ci` is not ready until a lockfile is generated, reviewed, and committed. The repository-level `.npmrc` pins the registry endpoint to the official npm registry and requires TLS verification.

On the trusted Crostini build environment, after checking the installed Node/npm versions against the repository's Vite requirements:

```bash
npm --version
node --version
npm config get registry
npm install --package-lock-only --ignore-scripts --registry=https://registry.npmjs.org/
npm audit
npm audit signatures
```

Review the generated `package-lock.json` and the audit/signature results before committing it. Thereafter, clean installs should use:

```bash
npm ci --ignore-scripts --registry=https://registry.npmjs.org/
npm run build
```

Do not use `npx` with an unpinned package name for privileged setup. Do not disable TLS, use an arbitrary registry mirror, or run third-party install scripts with elevated privileges. A registry pin and TLS do not replace lockfile review, integrity checks, or dependency auditing.

## 5. Network and storage boundaries

- Bind the phone SSH daemon only to its private Wi-Fi address; port 8022.
- Keep ChromeOS host storage and Crostini storage boundaries intact. This runbook does not repartition, resize, or remap FUSE.
- Use the user-owned `~/Nexus` workspace and `nexus_exchange` folder for transfer.
- Remote desktop is a separate, user-approved application and permission surface. SSH success does not prove screen-control permission or remote-desktop readiness.
- No device is considered enrolled merely because its repository clone or SSH key exists.

## 6. ADAM evidence gates

Record distinct receipts for: package installation, repository commit/ref, phone host fingerprint, Chromebook known-host verification, SSH handshake, optional ADB pairing, and any remote-desktop authorization. A passing local test suite is not proof of a live device connection.

Promotion sequence: Observe → Propose → Validate → Promote. Keep a node pending until its identity, authorization, reachability, and required tests are independently evidenced.
