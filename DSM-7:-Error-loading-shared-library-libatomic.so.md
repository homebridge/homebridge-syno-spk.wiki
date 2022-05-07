You may encounter this error when running on an **armv7** based Synology NAS:

```
libatomic.so.1: cannot open shared object file: No such file or directory
```

To resolve this issue, SSH to your NAS, and run:

```
sudo hb-service install-libatomic-lib
```

Then restart the Homebridge via Package Center.