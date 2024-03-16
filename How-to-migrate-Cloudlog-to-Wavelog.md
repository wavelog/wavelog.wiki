## How to migrate from Cloudlog to Wavelog

**!!! Backup everything (Files and Database) before you do any changes !!**

A migration from Cloudlog to Wavelog is easily possible if your existing Cloudlog installation is version `2.6.6` or earlier. You don't have to do any database changes! Later versions are not supported at the moment

**HINT:**  
After the migration you should clear your browser cache or do a hard reload in your browser:  
Windows: `Ctrl + F5`  
Mac:     `Cmd + Shift + R`

Don't forget the "Post-Mirgration" Steps at the end of this page.

&nbsp;
### Preparation

In order zu sucessfull migrate your existing Cloudlog Installation to Wavelog you first have to set the correct migration version. 

Edit the file `application/config/migration.php` with your favourite editor. In this example we use `nano` in the commandoline.

```
cd /var/www/html
nano -l application/config/migration.php
```

We assume that Cloudlog was installed in the folder `/var/www/html`. If your installation is installed in some other folder change this command regardingly.

Now editing the file `migration.php` make sure the value of the migration version in `Line 25` is `170`.

```
$config['migration_version'] = 170;
```

#### IMPORTANT: If your migration version is any number BELOW 170 first update your Cloudlog Installation to version 2.6.3.

Save the file with `Strg + X`, `Y` and `Enter`  
(Mac: `Ctrl + X`, `Y` and `Enter`)

After changing the migration version to `170` go back to your browser and reload Cloudlog. You can verifiy the correct version number in the Admin menu at `ADMIN -> Debug Information`.

<img width="167" alt="debug_migration" src="https://github.com/wavelog/wavelog/assets/80885850/b335325f-2379-4094-a5b1-2a5f796d300a">

You successfully downgraded your Cloudlog Installation to Version 2.6.3.

&nbsp;
### If you installed Cloudlog with `git clone`

If Cloudlog was installed with `git clone`the migration process is quiet easy. As we set als important data in `.gitignore`  your specific userdata is not affected by this.
You first have to change the remote URL where `git` is pulling the data from.

```
git remote set-url origin https://www.github.com/wavelog/wavelog
```

Fetch the new git information for the newly set URL

```
git fetch origin
```

If you now just would do a `git pull` you would get an warning that you have uncommited changes. To pull Wavelog now from github you can just "stash" the changes which differ your existing Coudlog installation.

```
git stash
```

Now we can pull Wavelog from Github.
```
git pull --rebase
```

&nbsp;  
**Optional:** If you don't want to "stash" that stuff (needs a few bytes of storage) you also can do a hard reset, which just ignores any changes and get's the files for Wavelog. But please be aware that is a very hard way. 

```
git reset --hard origin/master
```

&nbsp;

### If you installed Cloudlog with a ZIP File or have a hosted Webspace

If your Cloudlog instance is installed by a bare ZIP File or you using a hosted webspace the migration process is the same as updating your instance.

**Remember to do a Backup of the Cloudlog folder and the database!!**

1. Download the latest release of Wavelog as ZIP File and unzip it.

	https://github.com/wavelog/wavelog/releases

2. Now you download the folowing files and folders from your existing installation
	- File: `application/config/config.php`
	- File: `application/config/database.php`
	- File: `application/config/cloudlog.php`
	- Folder: `uploads/`
	- Folder: `images/eqsl_card_images/`
	- Folder: `assets/qslcard/`
	- **IF EXIST:**
		- File: `assets/js/sections/custom.js`
3. Now copy these files and folders in the newly downloaded Wavelog data. You just can replace them **except cloudlog.php**. This file you need to rename to **wavelog.php**.  
Another way would be to just log in with (S)FTP and upload the Wavelog folder and accept "Overwrite?"-Messages. But don't forget to rename the cloudlog.php file to wavelog.php.
4. If this is done you can replace the complete **Cloudlog folder** with the prepared **Wavelog folder**.
5. Now reload the webpage. You should now see Wavelog running.

&nbsp;

### Post Migration Steps

After successfully migrated your Cloudlog Installation to Wavelog you should check some things. 

* If you run into any issues regarding the frontend (really big logo, something is not displayed properly) use the command to do a hard reload in browser 

   Windows: `Strg + F5`  
   Mac: `Cmd + Shift + R`

* Check your current configuration `application/config/config.php` and compare it against the sample config `application/config/config.sample.php`. You should make sure that your current configuration contains the same stuff as the sample config.

* Make sure all folders and files have the correct ownership for the webserver

   For Example:
```
sudo chown -R www-data:www-data /var/www/html
```

Thanks for choosing Wavelog. If you run into any problems of you still have questions please use the [discussions area](https://github.com/wavelog/wavelog/discussions).