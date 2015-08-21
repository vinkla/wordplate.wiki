- [Install Composer](#install-composer)
- [Install WordPlate](#install-wordplate)
- [Server Requirements](#server-requirements)
- [Pretty URLs](#pretty-urls)

## Install Composer

WordPlate utilizes [Composer](http://getcomposer.org) to manage its dependencies. So, before using WordPlate, you will need to make sure you have Composer installed on your machine.

## Setup WordPlate

You may also install WordPlate by issuing the Composer `create-project` command in your terminal:

```bash
composer create-project wordplate/wordplate
```

### Install WordPress

Open up your browser and visit the project URL to install WordPress.
> Please note that if you aren't running your installation from the root you'll have to update [WP_CONTENT_URL](wp-config.php) in `wp-config.php`.

### Install Elixir

Please visit the [Elixir documentation](http://laravel.com/docs/5.1/elixir#installation) for information on how to [install](http://laravel.com/docs/5.1/elixir#installation) and [running](http://laravel.com/docs/5.1/elixir#running-elixir) Elixir.

Thats it. We're done. Lets build stuff!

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