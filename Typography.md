To load a font in Fluidity, put this in the (child's) functions.php:

```TCC_Theme_Typography::load_google_font( 'font_name_goes_here', 'unique_purpose_slug' );```

As an example, to load Raleway, use this:

```TCC_Theme_Typography::load_google_font( 'Raleway', 'first' );```

This will enqueue the font in wordpress, utilizing the slug 'font_first', and thus inject the necessary html to retrieve the font in accordance to the standards laid out by ```https://fonts.google.com```