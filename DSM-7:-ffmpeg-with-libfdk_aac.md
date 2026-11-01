The ffmpeg program that comes with DSM 7 does not have the libfdk_aac audio codec. Some camera plugins need this codec for audio.

You can use the ffmpeg provided by the [SynoCommunity](https://synocommunity.com) package source instead.

**Before you start:** many camera plugins, such as [Homebridge Camera FFmpeg](https://github.com/homebridge-plugins/homebridge-camera-ffmpeg), download their own copy of ffmpeg that already has libfdk_aac. You only need this page if your plugin uses the ffmpeg installed on your NAS.

## Step 1: Add the SynoCommunity Package Source

Follow the SynoCommunity guide: https://docs.synocommunity.com/user-guide/installation/

## Step 2: Install the Newest FFmpeg Package

Search Package Center for `ffmpeg`. SynoCommunity has several ffmpeg packages, for example **FFmpeg 4**, **FFmpeg 7** and **FFmpeg 8**. They all have the libfdk_aac codec.

Install the newest one. If more than one is installed, the Homebridge package uses the newest.

> [!NOTE]
> Homebridge package 4.1.2 and older only look for **FFmpeg 4**. On those versions, install FFmpeg 4, or update the Homebridge package first.

https://synocommunity.com/package/ffmpeg8

## Complete

Restart the Homebridge package from Package Center. Plugins will now use the SynoCommunity ffmpeg, which has the libfdk_aac codec.
