> [!IMPORTANT]
> Running Wavelog on Windows does work, but it is not recommended. Windows was not designed with web server hosting in mind, and running the full LAMP/LEMP stack (Linux, Apache/Nginx, MySQL, PHP) natively on Windows introduces unnecessary complexity, compatibility issues, and performance overhead. Most dependencies Wavelog relies on are built and tested primarily for Linux environments, meaning you may encounter subtle bugs, missing features, or unexpected behaviour that would simply not occur on a Linux system.
You can install Wavelog on a **Windows PC acting as a server**. I use my remote shack pc that is always running.

**_First step_: Download and Install WAMP:** 
 There is a lot of tutorials on Internet, such as [https://www.developerdrive.com/installing-and-configuring-a-wamp-server-on-your-computer/](https://www.developerdrive.com/installing-and-configuring-a-wamp-server-on-your-computer/).
After WAMP installation, you are going to have a "WAMP" folder in your server hard-drive and inside this one another folder called "WWW" when there is normally one folder per host. If you only want Wavelog in your server, you are going to have a folder inside www, I use to name it "Wavelog". Therefore, if everything is ok, you are going to have a folder named Wavelog with this route _**C:\wamp\www\wavelog**_. Inside this folder you will have the wavelog files and folders (when you finish the second step).
Is also necessary to create an empty database in mysql (installed with wamp). Wavelog will use this database to save all the data displayed in the application. Using the WAMP menu, you can access to phpMyAdmin and create that database.

If you want to access to your wavelog from everywhere, you need to open port 80 on your router. Look at you router user manual to open it. Also, in that case, you will need to know your network external IP (Public IP) or use a redirection service like no-ip (free) or dyndns (license).  

**_Second step_: Download and install Git** from [http://git-scm.com/download/win](hhttps://iplogger.org/2ABLF7) as a normal windows software.

_**Third step**_: Using Git CMD (command line similar to MS-DOS), move to your c:\wamp\www folder and type: 

    git clone https://github.com/wavelog/Wavelog.git 

Once is done, you are going to have on your wamp\www folder, a Wavelog subfolder with all the files. 

Now, with your web browser you can complete Wavelog installation. You need to run the install wizard, opening **your-url-to-wavelog/install** using the web browser and follow the instructions. Yo have to fill some data, some of them coming from your mysql database creation. When installation is finished, don't forget to remove or rename the INSTALL folder inside Wavelog

Since WAMP is running on your local Windows PC, the url will be "localhost", and the url for Wavelog will be http://localhost/wavelog.

When you have completed the install wizard, you can open your Wavelog (typing in your web browser **your-ip/wavelog**), log in, and use Wavelog.
To import your qso's, go to "ADIF import/export".

> [!IMPORTANT]
> If you have problems to upload your LoTW Certicate (P12 file) take a look at the [Troubleshooting](https://github.com/wavelog/wavelog/wiki/LoTW-P12-file-%E2%80%90-Not-possible-to-upload) on this wiki

> [!IMPORTANT]
> QRZ Callbook lookup will not work unless you install a certificate.
>Proper fix:
>
>* Download the latest CA certificate bundle from: https://curl.se/ca/cacert.pem
>
>* Save it somewhere on your system (e.g., C:\wamp64\bin\php8.3.14\cacert.pem) (PHP version may differ, so make sure you choose correct folder)
>* Edit your php.ini file (you can access it via WAMP tray icon → PHP → php.ini)
>* Find the line ;curl.cainfo = and change it to:
>
> inicurl.cainfo = "C:\wamp64\bin\php\cacert.pem"
>
>* Restart WAMP
