For applications without a Yocto recipe and that are complex like TimescaleDb, docker / podman can be used with the meta-virtualization layer.

(Timescale now has a bitbake layer at https://github.com/johncharris/meta-timescaledb)

For Podman, in local.conf add:
`IMAGE_INSTALL:append = " podman "`

Once the image is running, the container can be run as a daemon with:

```
podman volume create timscaledb-data
podman pull timescale/timescaledb:latest-pg14

podman run -d --name timescaledb -p 5432:5432 -e POSTGRES_PASSWORD=password -e PGDATA=/var/lib/postgresql/data/pgdata -v timescaledb-data:/var/lib/postgresql/data timescale/timescaledb:latest-pg14

podman generate systemd --new --files --name timescaledb

mv container-timescaledb.service /etc/systemd/system/
systemctl enable container-timescaledb.service
```
