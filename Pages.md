WordPlate allows you to create WordPress pages trough the configuration files. You can eveb specify which template the page should use, if it has a parent and if it should act as the home or blog page. Accepted parameters: `title`, `type`, `template` and `parent`.

```php
[
    'title' => 'Start',
    'type' => 'home',
],
[
    'title' => 'About',
    'template' => 'pages/about.php',
],
[
    'title' => 'Archive',
    'type' => 'blog',
    'parent' => 'About',
],
```
