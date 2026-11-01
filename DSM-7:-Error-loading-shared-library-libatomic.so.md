You may see this error on a Synology NAS with a 32-bit ARM (**armv7**) processor. These are the **armada38x** and **alpine** models, for example the DS218j or DS416:

```
libatomic.so.1: cannot open shared object file: No such file or directory
```

To fix it, SSH to your NAS and run:

```
sudo hb-service install-libatomic-lib
```

Then restart the Homebridge package from Package Center.

If you need help with SSH, see Synology's guide: [How can I sign in to DSM with root privilege via SSH?](https://kb.synology.com/en-global/DSM/tutorial/How_to_login_to_DSM_with_root_permission_via_SSH_Telnet)
