# IMSURGE Thor Agent

[Download the latest release](https://github.com/imsurge/thor-agent-releases/releases/latest)

The IMSURGE Thor Agent sends CSV event reports created by Instantel THOR to IMSURGE. It runs as a Windows service and continues uploading when the settings window is closed or no user is signed in. The tray application provides status, configuration, and historical replay controls.

This repository contains installer downloads, checksums, and installation guidance. Application source code is not distributed here. GitHub's automatic **Source code** archives contain this repository's documentation; use the `.exe` asset to install the agent.

## Before installing

You need a Windows x64 computer running Instantel THOR, administrator access, and the following settings from IMSURGE:

- Your site's complete HTTPS upload URL.
- The active THOR `AutoCallHomeService.log` path, normally `C:\THORDATA\Logs\AutoCallHomeService.log`.
- Basic Authentication credentials, if supplied for your endpoint.

The computer needs outbound HTTPS access to the supplied endpoint.

## Install and configure

1. Open the [latest release](https://github.com/imsurge/thor-agent-releases/releases/latest) and download `IMSURGE-Thor-Agent-<version>-win-x64.exe` and its matching `.sha256` file.
2. Verify the download using the instructions below.
3. Run the installer and approve the administrator prompt.
4. When **IMSURGE Thor Agent Configuration** opens, enter the upload URL, THOR log path, and any supplied credentials. Leave both authentication fields blank if authentication is not required.
5. Select **Save** to complete setup.
6. Right-click the IMSURGE icon in the Windows notification area and confirm that **Agent status** is **Running**. The icon may be under **Show hidden icons**.

The service starts automatically after installation and Windows restarts. Closing the configuration window leaves monitoring running. You can reopen configuration from the tray icon or Start menu.

On first start, monitoring begins at the current end of THOR's active log. Existing reports are not uploaded automatically. To resend older reports, open **Historical replay...**, select a device to load its events, select the events to resend, and choose **Queue selected**. **Discover devices** rebuilds the cached device list. Historical replay intentionally sends selected reports again, including previously accepted reports.

The agent reads THOR's files without modifying or deleting them. Captured reports wait in a local queue during temporary outages and resume after a restart.

## Verify the download

Place the installer and its matching `.sha256` file in the same folder. Open PowerShell in that folder and replace the example filename below with the one you downloaded:

```powershell
$installer = 'IMSURGE-Thor-Agent-<version>-win-x64.exe'
$expected = ((Get-Content "$installer.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $installer -Algorithm SHA256).Hash
if ($actual -ine $expected) {
    throw 'Checksum mismatch. Download the installer again before running it.'
}
'Checksum verified.'
```

## Upgrade

Download and verify the newer installer, then run it on the existing installation. The installer stops the existing service and tray application before updating them. Configuration and queued reports are retained. After upgrading, confirm that the service is running and that the displayed version matches the downloaded release.

## Help

Contact your IMSURGE representative for configuration or installation assistance. Include the installed version, service status, and approximate time of the problem. The version appears at the bottom of the configuration window and in the tray icon's hover text and menu.

Keep upload URLs, credentials, customer reports, and diagnostic logs out of public issues and screenshots. Ask IMSURGE for a secure way to share any requested diagnostic files.
