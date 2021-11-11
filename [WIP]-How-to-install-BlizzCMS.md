# Welcome to BlizzCMS

If you are reading this guide, it is because you are interested in **using / testing Blizzcms**.

For that, you have to keep in mind a few things. Depending on the version of the operating system you are going to use, some things may change a little bit.

# CMS requirements are simple.

# For Windows

**Do not use WAMP as a web server**. Use [XAMPP](https://www.apachefriends.org/download.html).

(But be careful not to download the one that comes with PHP version 8, because it is not compatible with the CMS.)

Remember that the CMS uses 3 apache modules.

- [x] mod_headers
- [x] mod_rewrite
- [x] mod_expires

These can be enabled in the apache configuration file. **(httpd.conf)**

![httpd conf](https://user-images.githubusercontent.com/2810187/141210928-509351aa-ece5-4a98-adda-459b336240ed.png)

**Simply, you must verify that the modules are without the # in front of it.**

For example (mod_rewrite)

![mod_rewrite](https://user-images.githubusercontent.com/2810187/141211412-3d438a04-3e7c-4184-938b-a616a6d04584.png)

It is also likely, that you should enter in the php configuration file **(php.ini)**

![xampp](https://user-images.githubusercontent.com/2810187/141209892-5b503aa3-9cdb-4c0e-b68a-cdba58f315af.png)

You must remove the ; (semicolon) from the above extensions.

**(Remember to have the web server turned off while making modifications to the files.)**

- [x] extension=curl
- [x] extension=gd2
- [x] extension=gmp
- [x] extension=mbstring
- [x] extension=mysqli
- [x] extension=openssl
- [x] extension=soap

![php_extension](https://user-images.githubusercontent.com/2810187/141210427-60a7d16f-460f-4e1f-a081-12fa209e878f.png)

## Linux

In the case of linux, you will have to execute some commands from the terminal.

- First you need to install apache2, and php.

```
sudo apt install apache2 libapache2-mod-php7.3 php7.3 php7.3-{curl,gd,gmp,mbstring,mysqli,openssl,soap} -y
```

> **(You can use version 7.3 or 7.4, but do not use php version 8 because it is not compatible.)**

If the installation was successful, your website, by default, is located in `/var/www/html`

You can rename the directory if you want, but by default, apache looks for that folder named `html`.

Now we must start enabling the apache modules.

- [x] mod_headers
- [x] mod_rewrite
- [x] mod_expires

```
a2enmod headers
```

```
a2enmod rewrite
```

```
a2enmod expires
```

Then it will ask us to restart the service.

(We have 2 ways to do it)

```
service apache2 restart
```

Or

```
/etc/init.d/apache2 restart
```

On linux, by default, `files` have permissions `644`, and `directories` `755`. Normally, people use the `chmod` command to assign permissions `777`, on all cms files, but that could also be solved, changing the owner and group to the user: www-data, which is created during the installation of apache2.

In this step, you can use git, to clone the repository or download the .zip. I prefer to actually clone it. But you must have git installed previously.

- I move to the /var/www/ directory

```
cd /var/www/
```

- I delete the default html folder.

```
rm -rf html
```

- And then, I clone the master branch of the project, and in doing so, I assign the html name to the folder.

```
git clone https://github.com/WoW-CMS/BlizzCMS.git --branch master --single-branch html
```

- Once cloned, I change the owner and the group.

```
chown www-data:www-data -R html
```

In it, you will have to enable the modules mentioned in [README.md](https://github.com/WoW-CMS/BlizzCMS/blob/master/README.md)