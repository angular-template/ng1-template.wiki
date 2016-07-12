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

Some editors and IDE's like JetBrains WebStorm have built-in support for .editorconfig, while others like VS Code need an [extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) to be installed.

You can find more details [here](http://editorconfig.org/). Editor and IDE support details can be found [here](http://editorconfig.org/#download).

## .firebaserc
> Should be removed (unless you're using Firebase for deployment and want to reuse the file)

As part of the template's continuous integration, the production build is deployed to Firebase hosting. This file specifies the Firebase project to deploy to.

## .gitignore
> Keep, if you plan to use Git version control for your project.

Git configuration file specifying files and folders that should be included in version control.

## .npmrc
> Can be removed or customized as needed.

Contains configuration for the NPM tool. See [here](https://docs.npmjs.com/files/npmrc) and [here](https://docs.npmjs.com/misc/config) for more details.

Out-of-the-box, there is only one configuration that specifies that strict SSL certificate checking should not be performed when installing packages from NPM. This is useful when developing behind a firewall.
If you do not have firewall restrictions, you can remove the file or customize it for your project purposes.

## .pre-commit
> Keep, if you plan to use Git version control for your project.

This is a Git hook script that is run before you commit your changes to the local repository. Out-of-the-box, it runs a ```gulp vet``` command that vets your code (includes compilation and static analysis of various areas and optionally unit tests), and allows the commit to proceed only if there are no issues.

This hook is set-up automatically when ```npm install``` is executed.

You can add or modify this file to control what is executed before each commit.

## .typingsrc
> Can be removed or customized as needed

TBD

## .travis.yml
> Should be removed (unless you are using Travis CI for continuous integration and want to reuse the file)

TBD

## bower.json
> Do not remove

TBD

## CONTRIBUTING.md
> Should be removed

TBD

## firebase.json
> Should be removed (unless you are using Firebase for deployment and want to reuse the file)

TBD

## gulp.config.js
> Should not be removed.

TBD

## gulpfile.js
> Should not be removed

TBD

## LICENSE
> Should be removed.

TBD

## package.json
> Should not be removed.

TBD

## README.md
> Should be removed.

TBD

## tsconfig.json
> Keep, if you are using Typescript for your development

TBD

## typings.json
> Should not be removed

TBD
