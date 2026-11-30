# NetwOS Beta: first setup and your first device

This guide is for the standalone Rust beta. The screenshots use an isolated installation and example device details. They contain no real network credentials or operational data.

Download the [Windows, Linux or Docker beta package from NetwOS-preview](https://github.com/fm407/NetwOS-preview/releases/tag/v0.1.0-beta.20261130.1). The same release includes SHA256 checksums and the validation summary.

## 1. Start NetwOS

### Windows or Linux executable

Choose the package for **Windows x64** or **Linux x64**. Extract it into a dedicated writable folder. The dashboard is included in the executable. You do not need Rust, Go, Node.js or a separate web server.

On Windows, open PowerShell in that folder:

```powershell
$env:NCC_ADDR = '127.0.0.1:8090'
.\netwos.exe
```

On Linux, open a terminal in that folder:

```sh
chmod +x ./netwos
NCC_ADDR=127.0.0.1:8090 ./netwos
```

The Windows beta executable is unsigned. Verify the downloaded package against the release's `SHA256SUMS.txt` before running it.

Keep the terminal open, then visit **http://127.0.0.1:8090** on the same computer. `--help` shows the startup options. `--version` prints the platform/version without starting the app.

The first launch creates a `data` folder containing the database and encryption key. Keep that folder private and back up the complete folder together. Stop the app with Ctrl+C before making a filesystem copy.

### Docker package

Download and extract **netwos-beta-container.zip**. Install Docker Engine with Compose v2, or Docker Desktop using Linux containers. The standalone Windows/Linux executables above do not need Docker.

Open a terminal in the extracted Docker package folder and load its bundled image:

```sh
docker load -i netwos-beta-image.tar
```

Copy the supplied environment example. It already contains the matching image tag. On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

On Linux:

```sh
cp .env.example .env
```

Then start the app:

```sh
docker compose -f compose.yml up -d
```

Visit **http://127.0.0.1:8090** on the same computer. Continue with step 2 below. This runs in the background, so you can close the terminal. Its separate `beta_data` volume persists your account, encryption key and device data.

Use `docker compose -f compose.yml stop` to stop it and `docker compose -f compose.yml start` to start it again, from the same folder. Do not remove the data volume when stopping or upgrading. Run one local beta at a time on port 8090.

## 2. Sign in and replace the default password

A **new beta installation** starts with:

| Field | Value |
| --- | --- |
| Username | `admin` |
| Password | `admin` |

![New beta sign-in](docs/images/beta-setup/01-sign-in.png)

Enter those credentials and choose **Sign In**. NetwOS immediately asks you to change the default password. Enter the current password, choose a unique password of **15 to 128 characters**, repeat it, then choose **Change password and continue**.

![Required first-login password change](docs/images/beta-setup/02-change-password.png)

The dashboard stays locked until the server accepts the new password. The default password then stops working. Subsequent launches keep your chosen password; restarting does not reset the account.

An existing installation keeps its existing owner and authentication policy. The beta never replaces an existing account with `admin / admin`.

## 3. Start with the empty dashboard

![Fresh beta dashboard](docs/images/beta-setup/03-dashboard.png)

A fresh installation starts without your devices or saved integrations. Empty readings are expected until you add a device and verify its connection. Leave optional traffic services and collector-record access off during initial setup.

You can use NetwOS immediately after changing the password. **Two-factor authentication is optional.**

To enable it later, open **Settings > Account Security > Open Account Security**, then choose **Enable two-factor authentication**. Confirm your password, scan the local QR code with an authenticator app, and enter its current six-digit code. Save the recovery codes before continuing. Future sign-ins will then require your password and an authenticator or unused recovery code.

![Optional two-factor authentication in Account Security](docs/images/beta-setup/04-account-security.png)

While 2FA is off, sensitive actions ask for your current password. After enabling it, those actions ask for a fresh authenticator code. A missing code is not a device connection failure.

## 4. Add a device

Open **Devices**, then choose **Add Device**.

![Adding device inventory details](docs/images/beta-setup/05-add-device.png)

Fill in **Device Name**, choose its **Role**, and enter **Model** if known. Enter the management hostname or IP address **without** `https://` or a port, then set the displayed probe/management port. The example addresses in this guide are documentation placeholders, not addresses to copy into your own installation.

Choose **Inventory Only** to record a device without a telemetry connection. Inventory and TCP reachability alone do not provide authenticated device metrics or prove a supported firmware profile.

For telemetry, select a compatible **Device Profile** under **Connection & Credentials**. The profile lists its supported firmware and required fields. Downloading profile metadata does not add new compiled adapter behavior.

### Example: an OPNsense firewall

1. Choose **Firewall** as the role and **OPNsense Read-Only API** as the profile.
2. Set your firewall's management hostname/IP and HTTPS port, commonly 443.
3. On the firewall, create a dedicated monitoring user with the privileges needed by the profile's read resources. Generate an API key/secret for that user. Enter the **API Key** and **API Secret** in NetwOS; these are not the firewall's normal login password. OPNsense documents key generation and effective privileges in its [API guide](https://docs.opnsense.org/development/how-tos/api.html) and [local user guide](https://docs.opnsense.org/manual/how-tos/user-local.html).
4. If your firewall uses a private issuing CA, enter that public issuing certificate under **Trusted CA Certificate (PEM)**. Certificate verification stays enabled. The connection address must match the certificate.
5. Leave **Read Collector Records** and **Connect ntopng** off for this first connection. They need separately configured services, permissions and credentials.
6. Choose **Test Connection**. Continue only after NetwOS reports **Connection Verified**. The check reads the draft connection without saving it.
7. Choose **Save Device**. Saving verifies the connection again before storing the inventory and encrypted credentials together.

![Selecting a profile and entering its connection credentials](docs/images/beta-setup/06-device-connection.png)

NetwOS's adapter uses fixed read operations. Do not give a beta monitoring account broad administrator rights as a shortcut for a failed read. Use the exact supported profile/firmware shown in the editor and the permissions required for the readings you want.

### Other device types

| Device | Setup approach |
| --- | --- |
| Supported switch | Choose its role/profile and the exact login, TLS and firmware requirements displayed in the editor. |
| Supported ONU | Select its public-metrics profile and supply the exact public leaf certificate pin. This profile does not use a login. |
| SNMP device | Select a supported SNMPv3 profile and supply the displayed authentication/privacy fields and UDP port. |
| Windows or Linux computer | Save its Workstation/Server inventory entry first, then reopen its editor and use **Computer Agent** to generate its private setup bundle. Run that bundle only on the intended computer. |
| Other equipment | Use Inventory Only until a compatible verified telemetry profile is available. |

## 5. Check the result

Return to **Devices** and open the saved device. Check its reported identity, firmware, connection status and observation timestamp. Wait for the next collection cycle. Current, stale, unavailable and unsupported values have different meanings; an empty chart is not a zero measurement.

Use **Edit Device** to change the connection. Empty saved credential fields keep the existing credentials only while the target/trust binding is unchanged. A changed address, port or certificate requires explicit replacement credentials. Credentials belong in Add/Edit Device, not on read-only device detail pages.

Verify the firewall connection before enabling application/device traffic collection. ntopng is a separate optional connection; its username/password and issuing CA are distinct from the firewall API pair. Unsupported readings stay unavailable rather than being inferred.

## Troubleshooting and safe upgrades

| Symptom | What to check |
| --- | --- |
| Page does not open | Keep the app running, use the exact local port, and check its terminal for a startup or port-conflict error. |
| `admin / admin` no longer works | Use the password chosen during first setup. The bootstrap is for a new data folder only. |
| Connection test fails | Check the hostname/IP, port, matching TLS certificate, profile-supported firmware and API/user privileges. |
| Device appears but has no metrics | Confirm it has a verified telemetry profile rather than Inventory Only. Check freshness and the integration's reported error. |
| Current password/code is rejected | Use the current account password while 2FA is off; use a fresh authenticator code when 2FA is on. A code cannot be reused. |
| New release still shows the previous UI | Reload the browser tab. The in-app Refresh action refreshes readings. |

First complete local setup and change the default password. For access from another computer, provision the documented NetwOS HTTPS listener with your own hostname and matching certificate/key; the default HTTP listener is local only. Do not copy a developer's environment file or production data into a beta installation.

Before upgrading, stop NetwOS, retain the previous executable or image, and preserve a consistent copy of the **entire** data directory or Docker volume. Run one version against a data set at a time. To roll back, restore the previous executable/image together with its matching retained data copy. Keep your backup passphrases, private keys and recovery codes outside bug reports.
