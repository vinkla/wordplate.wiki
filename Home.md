Welcome to the WordPlate wiki! This wiki will guide you through all the things you need to start building WordPress projects with WordPlate. Let's begin!

## Getting Started

Please read through these steps carefully to get you started using WordPlate.

1. [Installation](installation)
2. [Configuration](configuration)
3. [Plate CLI](plate-cli)
4. [Plugins](plugins)
5. [Pages](Pages)
6. [Custom Post Types](custom-post-types)
7. [Upgrade](upgrade)

## What is WordPlate?

WordPlate is a [WordPress](https://github.com/WordPress/WordPress) boilerplate. This project is trying to simplify the way we're setting up a new WordPress project. We follow the [don't repeat yourself](http://en.wikipedia.org/wiki/Don't_repeat_yourself) workflow.

##### Composer
WordPlate builds on top of WordPress core and utilizes WordPress as its dependency through PHP Composer.

##### Laravel & Symfony
WordPlate is not only built on top of WordPress. It also utilizes Laravel and Symfony components.

##### Open Source
Available for use under the MIT license. Want to help us make it better? We're open to pull requests!

## What's Included?

WordPress as a dependency. Move your content out of WordPress core.

[WordPress Packagist](http://wpackagist.org/). Instead of installing plugins manually, specify them in the `composer.json`, they will added to the plugins directory automatically.

A boilerplate theme filled with actions and filters to get the most out of WordPress.

[Vance Lucas's](https://github.com/vlucas) great [PHP dotenv](https://github.com/vlucas/phpdotenv) package. Which loads environment variables from `.env` to `getenv()`, `$_ENV` and `$_SERVER` automagically.

[TinyPNG](https://wordpress.org/plugins/tiny-compress-images/) - Speed up your website. Optimize your JPEG and PNG images automatically with TinyPNG.

[Lester Chan's](https://github.com/lesterchan) WP-Sweep plugin. It allows you to clean up unused, orphaned and duplicated data in your WordPress. It also optimizes your database tables.

[Joe Grainger's](https://github.com/jjgrainger) super [Custom Post Type Class](https://github.com/jjgrainger/wp-custom-post-type-class). It simplifies the way we do custom post types.

[Laravel's](http://laravel.com/) string and array [helper functions](http://laravel.com/docs/master/helpers). It gives use useful helpers that isn't included in PHP out of the box.

[Roots](https://github.com/roots) [soil](https://github.com/roots/soil) plugin, clean up WordPress markup, use relative URLs, nicer search URLs, and disable trackbacks.