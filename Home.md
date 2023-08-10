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
    * _utilities.php_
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

