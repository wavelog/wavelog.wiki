# Docker-Support

We're proud to provide Docker-Support now.
You can find the latest master-Image at "Packages".

## How to install/Use?

1. Create a docker-compose-file like the one at the bottom here.
2. Adjust your exposed port (if you like) and change passwords (but remember them!)
3. Paste the docker-compose.yaml to your NAS/DockerStation/QNAP/Synology and run it.
4. Wavelog is now online at http://[docker-machine]:[exposed-port - default 8086]/
5. For first time installation follow the installer. Hostname for the DB is "wavelog-db" (unless changed). Credentials see yaml
6. Enjoy using Wavelog

### Updating
1. Stop your Stack/Container
2. Repull the image (e.g. `docker pull ghcr.io/wavelog/wavelog:latest`)
3. Start it (`docker-compose up -d`)

Did you know? Adding [Watchtower](https://containrrr.dev/watchtower/) to your stack keeps wavelog up2date 

### Tweaking config.php for qrz-access
1. Edit the config.php (located in the volume `wavelog-config`)

### On-Top-Informations
#### Debugging
1. `docker logs --follow [container-id]` (Obtain container-id via your UI or `docker ps -a`)
2. raise loglevel at `config.php` (see tweaking config.php) and tail the log (`docker exec -it [container-id] bash` - logs are located at `./application/logs`

#### Default cronjobs
Big tnx to @jk13xyz for the idea.

The following cronjobs are set by default through the Dockerfile They don't need to be manually enabled. They can be updated, but this is a hassle. I use these settings because they made the most sense to me. The spacing is done to ensure the scripts don't run concurrently and cause time-outs.

The set cronjobs and runtimes are:

##### ClubLog upload

Every day at 00:00 and 12:00

##### QRZ upload

Every day at 00:10 and 12:10

##### QRZ download

Every day at 00:20 and 12:20

##### eQSL sync

Every day at 00:30 and 12:30

##### HRDLog upload

Every day at 00:40 and 12:40

##### LotW upload

Every day at 01:00

### LotW user database update

Every day at 01:10

##### ClubLog Super Check Partial

Every Monday at 01:20

### Summits on the Air (SOTA) database update

On the 1st of every month at 02:00

##### World Wide Flora & Fauna (WWFF) databse update

On the 1st of every month at 02:10

##### Parks on the Air (POTA) database update

On the 1st of every month at 02:20

### Questions?
Check out our [discussions area](https://github.com/wavelog/wavelog/discussions)! .


### docker-compose.yaml

```
---
services:
  wavelog-db:
    image: mariadb:11.3
    container_name: wavelog-db
    environment:
      MARIADB_RANDOM_ROOT_PASSWORD: yes
      MARIADB_DATABASE: wavelog
      MARIADB_USER: wavelog
      MARIADB_PASSWORD: wavelog # <- Insert a strong password here
    volumes:
      - wavelog-dbdata:/var/lib/mysql
    restart: unless-stopped

  wavelog-main:
    container_name: wavelog-main
    image: ghcr.io/wavelog/wavelog:latest
    depends_on:
      - wavelog-db
    environment:
      CI_ENV: docker
    volumes:
      - wavelog-config:/var/www/html/application/config/docker
      - wavelog-uploads:/var/www/html/uploads
      - wavelog-userdata:/var/www/html/userdata
    ports:
      - "8086:80"
    restart: unless-stopped

volumes:
  wavelog-dbdata:
  wavelog-uploads:
  wavelog-userdata:
  wavelog-config:
```

## Reverse proxy

If you run an application in a private container network, you may need to proxy traffic to it using a reverse proxy or a DNAT rule. Since a reverse proxy is more useful if you have multiple services, here is an example nginx config to reverse proxy:

```
server {
    listen  *:80;
    server_name  wavelog.example.com;
    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # this needs to be the location how nginx can access your container - either hostname or IP address
        proxy_pass http://wavelog-container.example.com:8086;
    }

    # nginx still need to serve error pages - for example if your container is down
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
```

It is recommended to support https. See [webserver configuration](Webserver-Configurations) for a more detailed example config.