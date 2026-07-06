Dockerbox supports docker bind mount with a 9p shared folder. Remote Docker hosts treat the bind mount source as their own local path rather than the client's path. The 9p folder `/dockerbox` is shared into dockerbox to expose client paths — in our case, the FreeBSD host's filesystem. Inside dockerbox it's mounted at `/host`, so bind mount requests must specify their source as a path under `/host`.

Dockerbox provides helper commands `mount` and `umount` for client path exposing.

`dockerbox mount SRC TARGET` to mount local path into dockerbox. The provided TARGET path would be prepended with `/dockerbox`.

```sh
dockerbox mount ./app /app
# /real/path/app mounted at /dockerbox/app
# In dockerbox's view, /host/app
```

`dockerbox umount TARGET` to umount local path. The provided TARGET path would be prepended with `/dockerbox`.

```sh
dockerbox umount /app
# umount /dockerbox/app on host
```

Specify bind mount source as a path under `/host`.

```sh
docker run -v /host/app:/app -d IMAGE
```

> [!IMPORTANT]  
> Stopping dockerbox automatically unmounts all mountpoint under `/dockerbox`, but dockerbox doesn't re-mount them during restart. Please manually re-mount them. 

The shared folder is configurable. Alternatively, you can configure dockerbox to share a commonly used folder to avoid `dockerbox mount` command.

```sh
# /usr/local/etc/dockerbox/dockerbox.conf
shared_folder=/home
```

For example, `/home/user/dirA` on host would appear as `/host/user/dirA` in dockerbox. Specify `/host/user/dirA` as source path for `-v` flag.
