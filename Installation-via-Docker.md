# Docker-Support

We're proud to provide (an experimental) Docker-Support now.
You can find the latest master-Image at "Packages".

## How to install/Use?

1. Create a docker-compose-file like the one at the bottom here.
2. Adjust your exposed port (if you like) and change passwords (but remember them!)
3. Paste the docker-compose.yaml to your NAS/DockerStation/QNAP/Synology and run it.
4. Wavelog is now online at http://[docker-machine]:[exposed-port - default 8086]/
5. For first time installation follow the installer. Hostname for the DB is "wavelog-db" (unless changed). Credentials see yaml
6. Enjoy using Wavelog

### Updating
1.) Stop your Stack/Container
2.) Repull the image (e.g. `docker pull ghcr.io/wavelog/wavelog:latest`)
3.) Start it (`docker-compose up -d`)

### Tweaking config.php for qrz-access
1.) Edit the config.php (located in the volume `wavelog-config`)

### Questions?
It's still experimental. Please be gentle with issues about it. We appreciate it, if you give Feedback on the Container.



docker-compose.yaml

```
version: '3'
services:
  wavelog-db:
    image: mariadb:10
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