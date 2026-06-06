Dockerbox supports docker bind mount with a 9p shared folder. Remote Docker hosts treat the bind mount source as their own local path rather than the client's path. The 9p folder `/dockerbox` is shared into dockerbox to expose client paths — in our case, the FreeBSD host's filesystem. Inside dockerbox it's mounted at `/host`, so bind mount requests must specify their source as a path under `/host`.

Dockerbox provides helper commands `mount` and `umount` for client path exposing.

`dockerbox mount SRC TARGET` to mount local path into dockerbox. The provided TARGET path would be prepended with `/dockerbox`.

```sh
dockerbox mount ./app /app
```

`dockerbox umount TARGET` to umount local path. The provided TARGET path would be prepended with `/dockerbox`.

```sh
dockerbox umount /app
```

Specify bind mount source as a path under `/host`.

```sh
docker run -v /host/app:/app -d IMAGE
```