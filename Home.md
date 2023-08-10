## Welcome to the custom-forms wiki!

The custom-forms plugin operates via a raw JavaScript front-end and a PHP back-end with handlers from WordPress.

The file structure of the plugin is as follows:

custom-forms
* assets
    * css
        * _admin.css_
        * _main.css_
    * js
        * inputs
            * _..._
        * _form-creator.js_
        * _inputs.js_
        * _submission-rules.js_
* includes
    * _add.php_
    * _uninstall.php_
* _custom-forms.php_
* _index.php_


# assets

## css

### _admin.css_
_admin.css_ contains the styles for the modules in the admin panel of WordPress. This includes the additional styles for the edit.php of the Form post type.
This stylesheet is linked to the head in _custom-forms.php_.

### _main.css_
This contains the styles used in both admin.css and main.css.
This stylesheet is linked to the head in _custom-forms.php_.

## js

### inputs
This directory contains the object classes for all supported input types. See [Inputs](https://github.com/evstod/custom-forms/wiki/Inputs)

### _form-creator.js_
This file contains the logic associated with building and saving the form. Any event handlers in the form-creator metabox.

### _inputs.js_
This contains the Input class, which is implemented by all input classes.

### _submission-rules.js_
This file contains the logic associated with setting up the submission actions. Any event handlers in the form-creator metabox.

# includes

## _add.php_
This file contains the backend of the add/edit functionality for Forms.

## _uninstall.php_
The script to be run for cleanup when uninstalling the plugin from WordPress.

# _custom-forms.php_
Main Plugin File. Contains the plugin definition and instantiation of the Form post type and settings.

# _index.php_
A blank file to prevent web navigation to the plugin folder.