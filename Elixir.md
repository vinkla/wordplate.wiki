## Install

To install Elixir please visit the **Laravel Elixir** installation page [here](http://laravel.com/docs/5.0/elixir#installation).

## BrowserSync

To use BrowserSync with Elixir you need to set up a proxy.

### Setup proxy

Run a proxy against localhost for PHP environment.

Add a new entry to your hosts-file:

```
127.0.0.1       wordplate.dev
```

Add a virtual host for wordplate.dev in `httpd-vhosts.conf` and restart Apache:

```
<Directory /Users/your-name/Sites/>
  Order Deny,Allow
  Allow from all
</Directory>


<VirtualHost *:80>
  DocumentRoot "/Users/your-name/Sites/wordplate/public"
  ServerName wordplate.dev
</VirtualHost>
```

Now you are ready!