Visit [Custom Post Type Class](https://github.com/jjgrainger/wp-custom-post-type-class) repository to read about adding custom post types. Custom post types can be added within the `public/themes/wordplate/includes/post-types` directory.

The boilerplate doesn't include a way to create custom fields. Instead use [Advanced Custom Fields](http://www.advancedcustomfields.com/). It is specified by default in our `composer.json` file since it is an awesome library.

## Example
In this example we show you how to setup a custom post type in WordPlate. 

```php
$books = new CPT('book');

$books->register_taxonomy('genre');

$books->columns([
    'cb' => '<input type="checkbox" />',
    'title' => __('Title'),
    'genres' => __('Genres'),
    'price' => __('Price'),
    'rating' => __('Rating'),
    'date' => __('Date'),
]);

$books->populate_column('price', function ($column, $post) {
    echo function_exists('get_field') ? '£'.get_field('price') : 'N/A';
});

$books->populate_column('rating', function ($column, $post) {
    echo function_exists('get_field') ? get_field('rating').'/5' : 'N/A';
});

$books->sortable([
    'price' => ['price', true],
    'rating' => ['rating', true],
]);

$books->menu_icon('dashicons-book-alt');
```
