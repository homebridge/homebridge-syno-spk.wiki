Welcome to the wiki for the **Homebridge Synology package**.

This package runs Homebridge and the Homebridge UI directly on your Synology NAS, as a normal DSM package. It does not use Docker.

## Installing

* [Install Homebridge on Synology DSM](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Synology-DSM) — the full install guide, with the list of supported models

You need **DSM 7.2 or newer**. The package uses Synology's **Node.js v22** package, and Package Center only offers Node.js v22 on DSM 7.2 and newer. DSM installs it for you when you install Homebridge, if you do not have it already. Homebridge v2.6.0 and later need Node.js 22.20.0 or newer. Some older releases of Synology's package (22.13.1 and 22.19.0) do not meet this, so update **Node.js v22** in Package Center before you update Homebridge.

## Updating

* **Homebridge, the Homebridge UI and plugins:** update them from the Homebridge UI, like on any other system.
* **Node.js:** update the **Node.js v22** package in Package Center. The `hb-service update-node` command does not work on Synology.
* **The Homebridge package itself:** if you added the Homebridge package source (`https://synology.homebridge.io`), Package Center offers new versions. If not, download the newest `.spk` file from the [releases page](https://github.com/homebridge/homebridge-syno-spk/releases/latest) and install it with **Manual Install** in Package Center.

## Optional Extras

* [DSM 7: Enable Compiling Of Native Modules](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Enable-Compiling-Of-Native-Modules)
* [DSM 7: Install git](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Install-git)
* [DSM 7: ffmpeg with libfdk_aac](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-ffmpeg-with-libfdk_aac)
* [DSM 7: Enable SSL Access](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM7:-Enable-SSL-Access)

## Troubleshooting

* [DSM 7: Error loading shared library libatomic.so](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Error-loading-shared-library-libatomic.so)

## Useful Commands

SSH to your NAS to run these. See Synology's guide: [How can I sign in to DSM with root privilege via SSH?](https://kb.synology.com/en-global/DSM/tutorial/How_to_login_to_DSM_with_root_permission_via_SSH_Telnet)

| What it does                  | Command                                      |
|-------------------------------|----------------------------------------------|
| Restart Homebridge            | `sudo hb-service restart`                    |
| Show the Homebridge log       | `sudo hb-service logs`                       |
| Install a plugin              | `sudo hb-service add homebridge-example`     |
| Remove a plugin               | `sudo hb-service remove homebridge-example`  |
| Open the Homebridge shell     | `sudo hb-shell`                              |

Your Homebridge files (`config.json`, plugins and so on) live in the `homebridge` shared folder, for example `/volume1/homebridge`.

## Getting Help

* Problems with installing or running the package: [open an issue](https://github.com/homebridge/homebridge-syno-spk/issues)
* Problems with a plugin: open an issue on that plugin's GitHub page
