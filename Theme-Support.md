# TCC_Theme_Support class

File: [classes/Theme/Support.php](https://github.com/RichardCoffee/fluidity-theme/blob/master/classes/Theme/Support.php)

This class handles all wordpress theme support tasks.

Generally, anything that requires a call to [add_theme_support()](https://codex.wordpress.org/Function_Reference/add_theme_support) is covered, along with [content_width](https://codex.wordpress.org/Content_Width) and [theme_scandir_exclusions](https://developer.wordpress.org/reference/hooks/theme_scandir_exclusions/).

## Properties

The class currently has three properties.

### [content_width](https://codex.wordpress.org/Content_Width)

Has a default value of 1600.  Can be overridden using the filter 'fluid_support_content_width', or using a child class.

### [editor_style](https://codex.wordpress.org/Editor_Style)

Points to the 'editor-style.css' file.  The default value can only be overridden using a child class.

### filter_prefix

A string that is used as a prefix for all applied filters, throughout this class.  Can only be changed using a child class.