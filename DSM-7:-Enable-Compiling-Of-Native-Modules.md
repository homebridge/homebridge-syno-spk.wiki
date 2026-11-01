Some plugins need native modules to be compiled (built from source code) when they install. DSM 7 does not include the tools for this, so you need to install the Entware toolchain and a few packages.

You will need SSH access to your NAS. See Synology's guide: [How can I sign in to DSM with root privilege via SSH?](https://kb.synology.com/en-global/DSM/tutorial/How_to_login_to_DSM_with_root_permission_via_SSH_Telnet)

## Step 1: Install Entware

SSH to your NAS, run `sudo -i` to become root, and follow the instructions here:

https://github.com/Entware/Entware/wiki/Install-on-Synology-NAS

## Step 2: Install Build Tools

After installing Entware and rebooting your NAS, SSH to your NAS again, run `sudo -i` to become root, and run this command:

```
opkg install make gcc python3 python3-dev
```

The Homebridge package finds the Entware tools in `/opt/bin` by itself. You do not need to change any settings.

## Step 3: Install Optional Bluetooth Tools

If your plugin uses Bluetooth, you may need to install these tools as well. Using Bluetooth with Homebridge plugins on a Synology NAS has not been tested and may not work properly.

```
opkg install bluez-daemon bluez-libs bluez-utils bluez-utils-extra libudev-zero
```

## Complete

Restart the Homebridge package from Package Center. You should now be able to install plugins that need to compile native modules.

If a plugin failed to install before you did these steps, install it again from the **Plugins** page in the Homebridge UI.
