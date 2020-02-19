> **Note**: This function is experimental. Your feedback on its performance is welcome.

> **Note**: This feature is currently only supported with the BASS backend

This feature allows you to import music from a koel server to a playlist in Tauon Music Box.

### How to enable:

1. Make sure you have a koel server running that is accessible.
2. Edit the config file with your account details by going `MENU` > `Function` > `Open Config File`. Fill the following three fields:

   ```
   [koel_account]
   koel-username = ""
   koel-password = ""
   koel-server-url = ""
   ```

3. Save and close the config file, then back in Tauon, click `Reload config file`

4. Click `Function` > `Import KOEL music` to import your collection to a new playlist.

 - This playlist will ***not*** auto synchronize. To update, simply delete the playlist and import again.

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

You should now be able to access locally: `http://0.0.0.0:8050`

> By default the email is `admin@example.com` and password is `admin`

If stopped you can start the container again with: `sudo docker start koel`