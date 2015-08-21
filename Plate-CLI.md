Plate is the name of the command-line interface included with WordPlate. It provides a number of helpful commands for your use while developing your application. It is driven by the powerful [Symfony Console](http://symfony.com/doc/current/components/console/introduction.html) component.

## Commands

##### Listing All Available Commands

To view a list of all available Plate commands, you may use the list command:

```bash
php plate list
```

##### Generate Salts

This command will generate new WordPress salts keys to the `.env` file:

```bash
php plate salts:generate
```