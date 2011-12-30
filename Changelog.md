# Changelog

## 0.9.0
### New simple, intelligent plugin system that:
* Can build files from many compilers (plugins) into one file while preserving their order.
* Allows you to use coffeescript-based configs instead of YAML.
* Gives developers brand new, fully async API.
* Adds CSS compiler.
* Adds support for testing brunch applications with Jasmine / Mocha.

### New directory structure for brunch applications.
* The build directory is now generated automatically. 
* All assets (index.html, images etc.) are placed in app/assets/.
* main.coffee was renamed to initialize.coffee for clarity.

### Command line
* `brunch build` and `brunch watch` now compile files in current working directory (instead of in `./brunch/` subdir).
* Added `brunch test` command.
* Added `brunch generate` command. It's basically a shortcut for model / view / router creating. Example usage: `brunch generate view user`.
* Added `brunch watch --server` flag that would run http server on build directory.

### Other improvements
* Added support for node 0.6.
* Added growl support.
* Changed reset.styl to html5boilerplate normalize.css & html5boilerplate helpers.css.
* Improvements for vendor data: support CSS in vendor/styles directory, support CoffeeScript (in addition to js) in vendor/scripts directory.
* Added firebug support to stylus compiler.
* Improved time formatting in console logs.