# How to run zurg in 5 steps for [Infuse](https://firecore.com/infuse) with SFTP

1. Clone the repo with `git clone https://github.com/debridmediamanager/zurg-testing.git`
2. [Add your token](https://real-debrid.com/apitoken) to `config.yml`
3. Rename `docker-compose.infuse.yml` to `docker-compose.yml`
4. Start the containers with `docker compose up -d`
5. Check the mount with `echo "ls" | sftp -P 2222 localhost`

SFTP uses port `2222`. WebDAV uses `localhost:9999`. Point [Infuse](https://firecore.com/infuse) or another WebDAV client there. After a config change run `docker compose restart zurg`.
