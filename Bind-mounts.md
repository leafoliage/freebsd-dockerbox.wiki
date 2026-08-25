Dockerbox supports docker bind mount with a **9p** shared folder and optionally a **NFS** shared folder. Remote Docker hosts treat the bind mount source as their own local path rather than the client's path; that is, we can only specify paths in dockerbox as source. To make host files accessible to dockerbox and the containers inside, a configurable 9p folder and a configurable NFS folder is symmetrically shared into dockerbox. For example, if `/dockerbox` is configured as the 9p shared folder, dockerbox can access `/dockerbox/a/b/c` from inside.

## 9p shared folder

The configured folder would be shared with `virtio-9p`, and mounted **symmetrically** inside dockerbox.

## NFS shared folder

Optional parameter, default off. A new config line exporting the configured folder would be written into `/etc/exports`, and `mountd` would be reloaded during dockerbox start. Dockerbox uses `showmount -e` to determine whether the folder is successfully exported; if so, the folder will be mounted **symmetrically** inside dockerbox

## Helper command

Dockerbox provides helper commands `mount` and `umount` for client path exposing.

`dockerbox mount SRC TARGET` to mount local path into the 9p shared folder. The provided TARGET path would be prepended with `/dockerbox`.

```sh
dockerbox mount ./app /app
# /real/path/app mounted at /dockerbox/app
```

`dockerbox umount TARGET` to umount local path. The provided TARGET path would be prepended with `/dockerbox`.

```sh
dockerbox umount /app
# umount /dockerbox/app on host
```

Specify bind mount source as a path under `/dockerbox`.

```sh
docker run -v /dockerbox/app:/app -d IMAGE
```

> [!IMPORTANT]  
> Stopping dockerbox automatically unmounts all mountpoint under `/dockerbox`, but dockerbox doesn't re-mount them during restart. Please manually re-mount them. 

You can configure dockerbox to share a commonly used folder to avoid `dockerbox mount` command.
