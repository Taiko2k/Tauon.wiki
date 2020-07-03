## Setting up a koel server

A quick way to setup and try out koel is to use Docker.

See https://hub.docker.com/r/binhex/arch-koel/.

For example:

1. Install Docker (`sudo pacman -S docker` on arch)
2. Start or Enable docker service `sudo systemctl start docker`
3. Setup arch-koel on docker:
```
sudo docker run -d \
    -p 8050:8050 \
    -p 8060:8060 \
    --name=koel \
    -v /media/music:/media \
    -v /apps/docker/koel/config:/config \
    -v /etc/localtime:/etc/localtime:ro \
    -e PHP_MEMORY_LIMIT=2048 \
    -e FASTCGI_READ_TIMEOUT=6000 \
    -e UMASK=000 \
    -e PUID=1000 \
    -e PGID=1000 \
    binhex/arch-koel
```
Replace `/media/music` with path to your music collection

You should now be able to access locally: `http://localhost:8050`

> By default the email is `admin@example.com` and password is `admin`

If stopped you can start the container again with: `sudo docker start koel`
