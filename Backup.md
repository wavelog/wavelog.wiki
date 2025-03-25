## Instance-Backup:

To Backup your whole instance, we recommend two things:
1.) Database Backup
2.) Filesystem Backup.

Here is an **example** how you can do that, if you're on a linux-Machine like Debian/Ubuntu:

`apt install borgbackup backupninja`

Create two files at `/etc/backup.d`:
First one: `10-db.mysql`:
```
### backupninja mysql config file ###

databases   = all
backupdir   = /var/backups/mysql
hotcopy     = no
sqldump     = yes
compress    = yes
configfile = /etc/mysql/debian.cnf
sqldumpoptions= --skip-lock-tables
dbusername = [root_at_db]
dbpassword = [root_pass]
dbhost = 127.0.0.1
```
Second one: `90.borg`:
```
## for more options see
## - example.borg
## - http://borgbackup.readthedocs.io/en/stable

[source]
include = /var/spool/cron/crontabs
include = /var/backups
include = /var/www

## for more info see : borg prune -h
prune = yes
keep = "15d"

[dest]
directory = /backup/my_wavelog
host = localhost
port = 22
user = root
archive = {now:%Y-%m-%dT%H:%M:%S}
compression = lz4
encryption = none
passphrase =
```

After you've done that, your system creates a full-backup of database, wavelog and it's (e)QSL-Cards and so on every night at 01:00. 

The backup will be stored at `/backup/my_wavelog`. you can access it via `borg mount /backup/my_wavelog /mnt` easily. 

After mounting you've the last 15days in subfolders in `/mnt`. Don't forget to umount (`borg umount /mnt`) after restoring it.

For more informations about the toolchain have a look at backupninja and borgbackup.

This is only one way / one example for a backupsolution.