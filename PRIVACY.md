# Privacy Policy

Effective December 23, 2026. This policy covers OpenLiteSpeed for Windows: the installer, the server, the tray app and the dashboard, as published at https://github.com/NeuralFoundry/openlitespeed-windows.

OpenLiteSpeed for Windows is an independent project. It is not affiliated with or endorsed by LiteSpeed Technologies.

## Summary

- The software has no telemetry, analytics, advertising or user accounts.
- The project does not run any server that receives data from your computer, and the maintainers never receive your data.
- The software connects only to the third-party services listed below. Each of them receives your IP address and the usual request details (time, requested address, user agent), and handles them under its own privacy policy.

## Automatic connections

| Purpose | Service | Data sent | When | How to turn it off |
|---|---|---|---|---|
| Update check by the tray app | GitHub, `api.github.com` | A request for the latest release of this project, with the user agent `OpenLiteSpeed-tray/<version>` | Once a day while the tray app runs | Set `check=0` under `[update]` in `conf\olstray.ini` |
| Version check inherited from upstream OpenLiteSpeed | LiteSpeed Technologies, `openlitespeed.org` | The server version, the Windows version and architecture, the build type, and the control panel name (none on Windows) | Once a day while the server runs | Block `openlitespeed.org` in the `hosts` file or with an outbound firewall rule |
| QUIC.cloud address list inherited from upstream OpenLiteSpeed | QUIC.cloud, `quic.cloud` | A download request only | Once a day while the server runs | Block `quic.cloud` in the `hosts` file or with an outbound firewall rule |

## Connections made only when you use a feature

| Feature | Service | Data sent |
|---|---|---|
| Installing an update from the tray | GitHub, `github.com` | A download request. The download is checked against a signature before it runs. |
| PHP during setup and in the dashboard | The PHP project, `windows.php.net` | A download request |
| Visual C++ runtime during setup, if it is missing | Microsoft, `aka.ms` | A download request |
| MariaDB and phpMyAdmin in the full stack edition | `archive.mariadb.org`, `files.phpmyadmin.net` | A download request |
| Node.js, Composer, Xdebug and WordPress from the dashboard | `nodejs.org`, `getcomposer.org`, `xdebug.org`, `wordpress.org` | A download request |
| Let's Encrypt certificates | Internet Security Research Group, `acme-v02.api.letsencrypt.org` | The domain names of the certificate, the certificate request and account public keys, and the administrator email from the server configuration if one is set. Let's Encrypt then connects to your domain to validate it. |
| Putting a site online | Cloudflare, via `cloudflared` downloaded from `github.com` | All traffic of the published site passes through Cloudflare, including visitor IP addresses and the content of requests and responses. With your own domain, your tunnel token is also sent to Cloudflare. |
| reCAPTCHA or hCaptcha protection, off by default | Google (`www.recaptcha.net`, `www.google.com`) or hCaptcha (`js.hcaptcha.com`, `api.hcaptcha.com`) | Visitors' browsers load the challenge from the provider. The server sends the visitor's answer token, the visitor's IP address and your secret key to the provider to check the answer. |

## Data stored on your computer

- Server logs in the `logs` folders of the installation. Access logs contain visitor IP addresses, requested addresses and user agents. They are rotated as set in the server configuration.
- The WebAdmin password is stored only as a hash.
- The MariaDB root password is generated on your computer and stored in `data\client.cnf`. Only your Windows account, administrators and SYSTEM can read it.
- The Cloudflare tunnel token is encrypted with Windows Data Protection for your Windows account.
- The Let's Encrypt account key and certificate keys are stored in `conf\cert\acme`. Only the account that runs the server, administrators and SYSTEM can read the installation folder.
- reCAPTCHA and hCaptcha secret keys are stored in the server configuration files.

None of this data leaves your computer, except as described in the tables above.

## Retention and deletion

The project keeps no copy of any of your data. Data stored on your computer stays there until you delete it. Uninstalling removes the program and its logs, but keeps the `www` folder with your sites and the `data` folder with your databases, the database password and the tunnel token. Delete those two folders to remove everything. Third-party services keep request data as described in their own policies:

- GitHub: https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement
- LiteSpeed Technologies: https://openlitespeed.org/privacy-policy/
- QUIC.cloud: https://www.quic.cloud/privacy-policy/
- Let's Encrypt: https://letsencrypt.org/privacy/
- Cloudflare: https://www.cloudflare.com/privacypolicy/
- Google: https://policies.google.com/privacy
- hCaptcha: https://www.hcaptcha.com/privacy
- Microsoft: https://www.microsoft.com/privacy/privacystatement
- PHP: https://www.php.net/privacy.php
- MariaDB Foundation: https://mariadb.org/privacy-policy/
- WordPress.org: https://wordpress.org/about/privacy/
- Node.js (OpenJS Foundation): https://openjsf.org/privacy

## Changes and contact

Changes to this policy are published in this file, and its history is kept in the repository. Questions can be asked in the [issue tracker](https://github.com/NeuralFoundry/openlitespeed-windows/issues).
