:warning: These steps have not been tested. If they work, please let me know.

---

Some plugins require Bluetooth support. To enable this on DSM 7 you will need to install the Entware toolchain and a few packages.

## Step 1: Install Entware

SSH to your NAS, `sudo su` to root and follow the instructions here:

https://github.com/Entware/Entware/wiki/Install-on-Synology-NAS

## Step 2: Install Required Tools

SSH to your NAS, `sudo su` to root and run the following command:

```
opkg update
opkg install make gcc python3 python3-dev bluez-daemon bluez-libs bluez-utils bluez-utils-extra libudev-zero
```

Then run this command to allow the Node process to access the Bluetooth adapter (you may have to repeat this step when you update Node.js):

```
setcap cap_net_raw+eip /var/packages/homebridge/target/app/bin/node
```

