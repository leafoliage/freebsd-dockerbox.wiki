Dockerbox currently doesn't support port forwarding from host to dockerbox, all docker exposed ports should be accessed at dockerbox's IP address.

```sh
docker -H 10.0.0.1:2375 run -p 8080:80 --name nginx -d nginx
fetch http://10.0.0.1:8080
```