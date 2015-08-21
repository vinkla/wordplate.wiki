Library configuration can be edited in the `config` directory.

- [Setup](#setup)
- [Environment](#environment)
- [Accessing Configuration Values](#accessing-configuration-values)
- [Mail](#mail)
- [Updates](#updates)

## Setup

The first thing you should do after installing WordPlate is set your application salts to a random strings. If you installed WordPlate via Composer, this key has probably already been set for you by the `salts:generate` command.

Typically, these strings should be 32 characters long. The strings can be set in the `.env` environment file. If you have not renamed the `.env.example` file to `.env`, you may do that now. **If the application salts is not set, your user sessions and other encrypted data will not be secure!**

WordPlate needs almost no other configuration out of the box. You are free to get started developing! However, you may wish to review the `config/theme.php` file and its documentation. It contains several options such as `timezone` that you may wish to change according to your application.

> **Note:** You should never have the `theme.debug` configuration option set to `true` for a production application.

## Environment

Add the database credentials and [salts](https://api.wordpress.org/secret-key/1.1/salt) to the `.env` configuration environment file.

{% highlight text %}
DB_HOST=localhost
DB_NAME=wordpress
DB_USER=homestead
DB_PASSWORD=secret
{% endhighlight %}

## Accessing Configuration Values

You may easily access your configuration values using the helper function from anywhere in your application:

{% highlight php startinline %}
$value = config('app.timezone');
{% endhighlight %}

## Mail

Documentation coming soon…

## Updates

Documentation coming soon…