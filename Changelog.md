# Changelog

## 0.9.0

* New directory structure for brunch applications. Now build directory is generated automatically. You need to put index.html & all assets (images etc.) into app/assets/.
* New simple & intellectual plugin system that:

* can build many files from many compilers (plugins) to one file preserving their order
* allows you to use coffeescript-based configs instead of YAML
* gives developers brand new, fully async API
* Changed brunch command line syntax
* Added brunch generate command. It's basically a shortcut for model / view / router creating. Example usage: brunch generate view user.
* Added CSS compiler
* Added growl support
* Added testing of brunch applications with Jasmine / Mocha
* Added support for node 0.6
* Changed reset.styl to html5boilerplate normalize.css & html5boilerplate helpers.css
* Improvements for vendor data: support CSS in vendor/styles directory, support CoffeeScript (as an addition to js) in vendor/scripts directory
* Improved time formatting in console logs
* Added firebug support to stylus compiler
* Renamed main.coffee to initialize.coffee
* brunch build and brunch watch now compile files in current working directory (was in brunch subdir).

