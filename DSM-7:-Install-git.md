Some plugins need `git` to install successfully. You can install `git` from the [SynoCommunity](https://synocommunity.com) package source.

You likely need to install `git` if you see this error:

```
npm error code ENOENT
npm error syscall spawn git
npm error path git
npm error errno -2
npm error enoent An unknown git error occurred
npm error enoent This is related to npm not being able to find a file.
npm error enoent
```

## Step 1: Add the SynoCommunity Package Source

Follow the SynoCommunity guide: https://docs.synocommunity.com/user-guide/installation/

## Step 2: Install the Git Package

Search Package Center for `git` and install the **Git** package from SynoCommunity.

https://synocommunity.com/package/git

## Complete

Restart the Homebridge package from Package Center, then try to install the plugin again.

If you have already installed Entware (see [DSM 7: Enable Compiling Of Native Modules](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Enable-Compiling-Of-Native-Modules)), you can use that instead of SynoCommunity. SSH to your NAS, run `sudo -i` to become root, and run `opkg install git git-http`.
