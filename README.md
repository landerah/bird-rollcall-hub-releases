# Bird Rollcall Hub

The server component of Bird Rollcall. It runs a real CouchDB database and a
secure tunnel on **one** machine at the observatory, so every assistant's app
can sync to it. **For the warden only.**

> Just here to use the app? You want
> **[Bird Rollcall](https://github.com/landerah/bird-rollcall-releases)** (the
> client), not the Hub.

## Download

### ➡ [Download the latest version](https://github.com/landerah/bird-rollcall-hub-releases/releases/latest)

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | `Bird Rollcall Hub-<version>-setup.exe` |
| macOS (Apple Silicon) | `Bird Rollcall Hub-<version>-arm64.dmg` |

## Install

### Windows
1. Download and run the `…-setup.exe`. It installs for all users and asks for
   **administrator** permission — it needs it to add the Windows Firewall rules
   the hub uses to serve the local network.
2. At the **"Windows protected your PC"** screen, click **More info → Run
   anyway**. This is expected — the installer isn't code-signed.

### macOS
1. Download and open the `…-arm64.dmg`, then drag **Bird Rollcall Hub** into
   your **Applications** folder.
2. On first launch, macOS may say the developer *"cannot be verified."*
   **Right-click (or Control-click) the app → Open → Open.** You only need to do
   this once.

## After installing

- The Hub runs in the **menu bar / system tray** — there's no main window — and
  starts automatically when the machine boots.
- From its tray menu you can check CouchDB and tunnel status, run a backup on
  demand, and see when the last backup ran.
- **Updates install themselves.** Once the Hub is running it checks this
  repository for new releases and updates quietly in the background.

Only **one** machine at the observatory should run the Hub.

---

Built by Dylan Reilly-Hynes, Drillbit Dev.
