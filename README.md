# IMSURGE Thor Agent

[Download the latest release](https://github.com/imsurge/thor-agent-releases/releases/latest)

The IMSURGE Thor Agent sends CSV event reports created by Instantel THOR to IMSURGE. It runs as a Windows service and continues uploading when the settings window is closed or no user is signed in. The tray application provides status, configuration, and historical replay controls.

This repository contains installer downloads, checksums, and installation guidance. Application source code is not distributed here. GitHub's automatic **Source code** archives contain this repository's documentation; use the `.exe` asset to install the agent.

## Documentation

See the [IMSURGE Thor Agent documentation](https://docs.imsurge.com/docs/integration_resources/agents/instantel-thor/) for requirements, installation, configuration, usage, and troubleshooting.

## Downloads

Open the [latest release](https://github.com/imsurge/thor-agent-releases/releases/latest) and download `IMSURGE-Thor-Agent-<version>-win-x64.exe` and its matching `.sha256` file. Verify the installer below, then follow the documentation to install or update the agent.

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

## Help

Refer to the [documentation](https://docs.imsurge.com/docs/integration_resources/agents/instantel-thor/) or contact your IMSURGE representative for assistance. Keep upload URLs, credentials, customer reports, and diagnostic logs out of public issues and screenshots.
