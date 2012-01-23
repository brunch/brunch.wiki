(config.coffee)

```coffeescript
# Compile `vendor` files to separate file?
debug on

plugin 'sass-brunch'
plugin 'roy-brunch'
# would automatically add `jade.js` to `vendor.js`
plugin 'jade-brunch', git: 'git://github.com/brunch/jade-brunch.git'
```