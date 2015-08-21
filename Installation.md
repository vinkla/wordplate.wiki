- [Install Composer](#install-composer)
- [Install WordPlate](#install-wordplate)
- [Server Requirements](#server-requirements)
- [Pretty URLs](#pretty-urls)

## Install Composer

WordPlate utilizes [Composer](http://getcomposer.org) to manage its dependencies. So, before using WordPlate, you will need to make sure you have Composer installed on your machine.

## Install WordPlate

### Via WordPlate Installer

First, download the WordPlate installer using Composer.

```bash
composer global require wordplate/installer:~1.0
```

Make sure to place the `~/.composer/vendor/bin` directory in your `$PATH` so the `wordplate` executable can be located by your system.

Once installed, the simple `wordplate new` command will create a fresh WordPlate installation in the directory you specify. For instance, `wordplate new blog` would create a directory named `blog` containing a fresh WordPlate installation with all dependencies installed. This method of installation is much faster than installing via Composer:

```bash
wordplate new blog
```

### Via Composer Create-Project

You may also install WordPlate by issuing the Composer `create-project` command in your terminal:

```bash
composer create-project wordplate/wordplate --prefer-dist
```

### Install WordPress

Open up your browser and visit the project URL with `/wordpress/wp-admin/install.php` to install WordPress.

Thats it. We're done. Lets build stuff!

> Please note that if you aren't running your installation from the root you'll have to update [WP_CONTENT_URL](wp-config.php) in `wp-config.php`.

## Server Requirements

The WordPlate framework has a few system requirements:

- PHP >= 5.5.9
- Mbstring PHP Extension

## Pretty URLs

### Apache

The framework ships with a `public/.htaccess` file that is used to allow URLs without `index.php`. If you use Apache to serve your WordPlate application, be sure to enable the `mod_rewrite` module.

### Nginx

On Nginx, the following directive in your site configuration will allow "pretty" URLs:

```bash
location / {
  try_files $uri $uri/ /index.php?$query_string;
}
```