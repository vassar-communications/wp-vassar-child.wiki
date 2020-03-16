WordPress comes with a [number of built-in Javascript libraries](https://developer.wordpress.org/reference/functions/wp_enqueue_script/#default-scripts-and-js-libraries-included-and-registered-by-wordpress). These libraries are already registered; to add them to your theme, enqueue them in your child theme's `functions.php` file as follows:

```
function local_scripts() {
	wp_enqueue_style( 'jquery-masonry' );
}
```

The vassar-parent theme adds a few more to that.

* flickity (if you enqueue this, you also need to include the following: `wp_enqueue_style( 'flickity-style' );`
* waypoints
* pivot
* wordify



## Wordify

Wordify is a simple jQuery plugin that wraps each word of a particular element in `span` tags.

Usage: `$('.site-title').wordify();`
