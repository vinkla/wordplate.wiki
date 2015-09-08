## Upgrading to 3.0 from 2.0

Update the `wordplate/framework` version to `3.0.*` in your `composer.json` file.

Replace the contents of your `bootstrap/autoload.php` fil with new `bootstrap/autoload.php` file content.

Replace the contents of your `plate` file with new `plate` file content.

Remove the `config/pages.php` configuration file.

Update WordPlate theme registration in `public/themes/wordplate/functions.php` file:
```php
// Before (2.0).
new WordPlate\Foundation\Application(
    realpath(ABSPATH.'../../')
);

// After (3.0).
app()->register();
````
## Upgrading to 2.5 from 2.4

Add `mail.php` file to the config folder with the following content [found in the GIT repository](https://github.com/wordplate/wordplate/blob/master/config/mail.php). 