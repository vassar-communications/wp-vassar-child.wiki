The following is a list of configuration variables recognized and employed by the wp-vassar-parent theme.

Note that these would go in the _config.php file stored in the **child** theme. The idea is that you should never have anything site-specific in wp-vassar-parent; you should be able to swap in a newer version of the parent theme without losing any configuration specific to a particular project.

## Sitewide
* `SITE__CUSTOM_HEADER_HOME` - _string_. Replaces the site title on the homepage with custom markup.
* `SITE__HIDE_TAGLINE` - _boolean_. Hides the site tagline if true.
* `SITE__ALLOW_COMMENTS` - _boolean_. Shuts off all comments on the site, even if comments haven't been specifically switched off on individual posts.
* `SITE__NO_NAV` - _boolean_. Removes nav markup entirely from the template.
* `SITE__TYPEKIT_ID` - _string_. The ID for an Adobe Fonts kit. It should look something like `afi7ukw`. Calling it "Typekit" for the same reason that everybody on campus still refers to Gordon Commons as "ACDC". 
* `SITE__HEADERIMG_WIDTH` - _integer_. If a header image is specified in the child theme's customize panel, this sets the ideal width for that image.
* `SITE__HEADERIMG_HEIGHT` - _integer_. If a header image is specified in the child theme's customize panel, this sets the ideal height for that image.
* `SITE__REDIRECT_ARCHIVES_TO_HOME` - _boolean_. If true, all archives redirect to the homepage.


## Blog-specific
* `BLOG__USE_MINIPOST` - _boolean_. If true, applies a class of `minimal-post-on-frontpage` to the home, archive, or search result pages. (History: On Offices, the blog feature is being used for announcements. Since it's a list of announcements, we want a more compact layout for each post similar to the standard Vassar news page.)
* `BLOG__POST_FORMATS` - _array_. Defines a list of post formats (`array( 'image', 'quote', 'audio', 'video' )`). This **must** be a PHP array declaration; it can't just be a list. Currently, wp-parent has templates for the four listed above, stored in the /template-parts/ directory. The markup for each is identical to a regular blogpost, with any design variations hopefully achievable via CSS. If you absolutely have to have custom markup, however, you can set up an override in your child theme; create a folder named "template-parts", and add a file named `format-XXXX`, where `XXXX` is one of the four items above.
* `BLOG__PREVNEXT_REVERSE_ORDER` - _boolean_. Reverses the previous/next post navigation. If true, items that are previous will be listed as "next", and vice versa. Added this after Daria noticed that the order on Front Lines didn't match Stories.
* `BLOG__READMORE_TEXT` - _string_. Customizes the "Read more" text for truncated posts. Defaults to "Read more" if not specified.
* `BLOG__SOMETHING_ELSE_FOR_HP_PAGINATION` - _string_. If you're on the homepage, and there are enough posts to display pagination, the link will say "Older posts" by default. You might want that to say "More posts"; use this variable.


## Post-specific
* `POST__SHOW_MOD_DATE` - _boolean_. Shows or hides the post's modification date.
* `POST__SHOW_SUMMARY` - _boolean_. If true, the post will display the excerpt, not the full post, when on the home or archive pages.
* `POST__SHOW_AUTHOR` - _boolean_. Shows or hides the post's author.
* `POST__SHOW_CATEGORIES` - _boolean_. Shows or hides categories.
* `POST__SHOW_TAGS` - _boolean_. Shows or hides tags.
* `POST__CAT_DELIMITER` - _string_. Typically a single character that should be used instead of a comma when delimiting a list of post categories. If unspecified, a comma will be used. Can also be set to blank.
* `POST__TAG_DELIMITER` - _string_. Typically a single character that should be used instead of a comma when delimiting a list of post tags. If unspecified, a comma will be used. Can also be set to blank.
* `POST__CATEGORIES__LABEL` - _string_. Label for the categories meta.
* `POST__TAGS__LABEL` - _string_. Label for the tags meta.
* `POST__DATE__LABEL` - _string_. Label for the post date meta.
* `POST__THUMB_URL_INLINE` - _boolean_. If true, inserts the URL for the post's featured image as a data attribute in the post's `article` tag. This can be useful if you want to use the featured image as a CSS background or grab it with JS.
* `POST__HIDE_FEATURED_IMG` - _boolean_. Hides the post's featured image. You might use this if you're displaying the featured image some other way, like a CSS background image or something.
* `POST__THUMB_URL_CSSVAR` - _boolean_. Sets up a CSS variable, `--article-featured-img`, scoped to the ID of a specific blogpost.
* `POST__EXCERPT_LENGTH` - _integer_. Sets the number of words (*not* characters) that can appear in a post excerpt.
* `POST__SHOW_READMORE_AFTER_EXCERPT` - _boolean_. Displays a "Read more" link after a post where the excerpt is shown instead of the full post. (Does not apply to posts with a "more" boundary in the post itself.)
* `POST__READMORE_AFTER_EXCERPT_TEXT` - _string_. Alternate text to use instead of "Read more".