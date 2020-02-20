WordPress comes with a [number of built-in Javascript libraries](https://developer.wordpress.org/reference/functions/wp_enqueue_script/#default-scripts-and-js-libraries-included-and-registered-by-wordpress). These libraries are already registered; to add them to your theme, enqueue them in your child theme's `functions.php` file as follows:

```
function local_scripts() {
	wp_enqueue_script( 'vassar-navigation', get_template_directory_uri() . '/js/navigation.js', array(), '20151215', true );
	wp_enqueue_script( 'vassar-skip-link-focus-fix', get_template_directory_uri() . '/js/skip-link-focus-fix.js', array(), '20151215', true );
	wp_enqueue_style( 'flickity-style' );
}
```

The vassar-parent theme comes with 