This section discusses the files in the root folder, what is their purpose, whether you need them and how to customize them.

## .bowerrc
> Can be removed or customized as needed.

Contains configuration for the Bower tool. Click [here](https://bower.io/docs/config/) for the full documentation.

The template specifies two settings:
* It switches off strict SSL checking for certificates when installing packages. This is useful when running the template from behind a firewall.
    Keep this setting if you run into certificate errors when installing Bower packages.
* A post-install hook that adds script tags for newly-installed packages in the index.html file.
    This is a nice-to-have, as the script tags are inserted as part of the Gulp build.

## .editorconfig
> Can be removed or customized as needed.

Provides common editor settings for various text file formats like .js, .ts, .html, etc. Useful for enforcing coding styles across the development team, although it makes sense only if used with editors that understand this file.

Some editors and IDE's like JetBrains WebStorm have built-in support for .editorconfig, while others like VS Code need an extension to be installed.

You can find more details [here](http://editorconfig.org/). Editor and IDE support details can be found [here](http://editorconfig.org/#download).
