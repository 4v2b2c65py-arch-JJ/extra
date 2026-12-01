# parcel

Electron remote-view app packaged as `parcel.exe`, with a headless background
service mode and optional OpenSSH remote access.

## Contents

- `parcel.exe` — portable Electron app (remote view + draggable resize bar).
- `nssm.exe` — NSSM service wrapper (runs `parcel.exe` as a Windows service).

## Run the app

Double-click `parcel.exe`, or:

```
parcel.exe
```

The window loads the target from `extracted_paths.txt` (first `https://` line),
falling back to `https://github.com/4v2b2c65py-arch-JJ/WIM.CODE.git`.

## Install as a background service (NSSM)

Elevated PowerShell:

```
nssm install parcel-service "C:\path\to\parcel.exe" --service
nssm start parcel-service
```

Manage:

```
nssm status parcel-service
nssm stop parcel-service
nssm restart parcel-service
nssm remove parcel-service confirm
```

Service mode is headless (no window) and keeps the connection alive with
SHA-256 heartbeats every 15s.

Environment variables:

- `PARCEL_HEARTBEAT_MS` — heartbeat interval in ms (default `15000`).
- `QBIT_CHANNEL_URL` — qbit coms channel endpoint (POST JSON heartbeats).

## OpenSSH remote access (key-based)

Elevated PowerShell, using your own public key:

```
powershell -ExecutionPolicy Bypass -File install_sshd.ps1 -PublicKey "ssh-ed25519 AAAA... you@host"
```

Connect:

```
ssh <user>@<this-machine-ip>
```

Authentication is key-based only; open/no-auth access is not configured.