> [!WARNING]
> Docker compose compatibility is still under testing.

Install docker compose.

```
pkg install docker-compose
```

> [!IMPORTANT]
> There is a recent update to `docker-compose` port.
> Please make sure the "**latest**" package repository is used instead of quarterly. Check with `pkg -vv`.

Use [awesome-compose/nextcloud-redis-mariadb](https://github.com/docker/awesome-compose/blob/master/nextcloud-redis-mariadb/compose.yaml) as example. Start this docker compose.

```
docker compose -H tcp://10.0.0.1:2375 up -d
```

Port forward with `socat` if you want to access it on host.

```
socat TCP4-LISTEN:8080,fork,reuseaddr TCP4:10.0.0.1:80
```

Nextcloud should be accessible at `localhost:8080`.

If building docker container is involved during `docker-compose up`, it is recommended to first export `DOCKER_HOST=tcp://10.0.0.1:2375`.

```
export DOCKER_HOST=tcp://10.0.0.1:2375
docker-compose up -d
```