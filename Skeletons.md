# Brunch skeletons
Skeleton is an application template that you can initialize with `brunch new <skeleton-address>`. `<skeleton-address>` can be git or GitHub URL, like `https://github.com/paulmillr/brunch-with-chaplin` or GitHub short-cut, like `gh:paulmillr/brunch-with-chaplin`.

Add your skeleton to [brunch.io skeletons](http://www.brunch.io/skeletons.html) listing on the website by submitting a PR to [`brunch/brunch.github.io`](https://github.com/brunch/brunch.github.io) (update Jade templates from `brunch` branch).

Feel free to also add your own skeletons here. Preferably skeletons should have their own name (brunch with eggs and bacon, brunch with hipsters etc.) instead of list of used technologies.

Take a look at http://brunch.io/skeletons.html for this list ordered by stars on GitHub.

**Categories:**

* [Backbone.js-based](#backbone) (with framework)
* [Plain backbone.js-based](#backbone-plain)
* [EmberJS-based](#ember)
* [SpineJS-based](#spine)
* [AngularJS-based](#angular)
* [KnockoutJS-based](#knockout)
* [ThreeJS-based](#three)
* [React-based](#react)
* [Mobile-based](#html5-mobile)
* [Bare](#bare) (no libs / frameworks)

<table>
  <tr>
    <th>Title</th>
    <th>URL (<code>brunch new [url]</code>)</th>
    <th>Languages</th>
    <th>Description & additions</th>
  </tr>
  <tr>
    <th id="backbone" colspan="4">Backbone.js-based (with framework)<a name="backbone"></a></th>
  </tr>
  <tr>
    <td>★ <a href="https://github.com/paulmillr/brunch-with-chaplin">Brunch with Chaplin</a></td>
    <td><code>gh:paulmillr/brunch-with-chaplin</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>Chaplin, Backbone, HTML5 Boilerplate, jQuery. Perfect for big applications</td>
  </tr>
  <tr>
    <td>★ <a href="https://github.com/paulmillr/brunch-with-chaplin">Brunch with Chaplin JS</a></td>
    <td><code>gh:paulmillr/brunch-with-chaplin-js</code></td>
    <td>JavaScript, Stylus, Handlebars</td>
    <td>Chaplin, Backbone, HTML5 Boilerplate, jQuery. Perfect for big applications. Same as Brunch with Chaplin, but in plain js</td>
  </tr>
  <tr>
    <td><a href="https://github.com/stefanvermaas/brunch-with-sass">Brunch with SASS</a></td>
    <td><code>gh:stefanvermaas/brunch-with-sass</code></td>
    <td>CoffeeScript, <a href="https://sass-lang.org">Sass</a>, Handlebars</td>
    <td>Brunch with SASS provides a working Brunch with Chaplin skeleton with SASS enabled instead of Stylus</td>
  </tr>
  <tr>
    <td><a href="https://github.com/bc-luke/sassy-brunch">Sassy Brunch</a></td>
    <td><code>gh:bc-luke/sassy-brunch</code></td>
    <td>CoffeeScript, <a href="https://sass-lang.org">Sass</a>, Handlebars</td>
    <td>Just like Brunch with Chaplin, but replaces Stylus with Sass</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jupl/chapless-brunch">Chapless Brunch</a></td>
    <td><code>gh:jupl/chapless-brunch</code></td>
    <td>CoffeeScript, LESS, eco</td>
    <td>Backbone, Chaplin, jQuery, Lo-Dash, LESS Hat. Jake tasks included. Support for Exoskeleton and Rivets.js is included. There's also a <a href="https://github.com/jupl/chapless-brunch/tree/cordova">variant with Cordova.</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/Nami-Doc/sticky-brunch">Sticky Brunch</a></td>
    <td><code>gh:Nami-Doc/sticky-brunch</code></td>
    <td>LiveScript, Stylus, Jade</td>
    <td>Includes <a href="http://nytimes.github.com/backbone.stickit/">Stickit</a> for MVVM-like behavior. No CSS framework included.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/coderek/spa-bootstrap">SPA Bootstrap</a></td>
    <td><code>gh:coderek/spa-bootstrap</code></td>
    <td>CoffeeScript, SCSS, Handlebars</td>
    <td>Backbone, Marionette, jQuery, Lo-Dash, Bourbon, Express. Nicely Configured for Single Page Routing.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/vip32/brunch-with-chaplin-and-bootstrap">Brunch with Chaplin and Bootstrap</a></td>
    <td><code>gh:vip32/brunch-with-chaplin-and-bootstrap</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>HTML5 Boilerplate, Bootstrap, jQuery</td>
  </tr>
  <tr>
    <td><a href="https://github.com/DallanQ/brunch-with-chaplin-and-initializr">Brunch with Chaplin and Initializr</a></td>
    <td><code>gh:DallanQ/brunch-with-chaplin-and-initializr</code></td>
    <td>CoffeeScript, Stylus, LESS, Handlebars</td>
    <td>HTML5 Boilerplate, Bootstrap, jQuery, Modernizr — includes individual bootstrap style files and javascript plugins so you can omit or modify them</td>
  </tr>
  <tr>
    <td><a href="https://github.com/SimbCo/brunch-with-marionette">Brunch with MarionetteJS</a></td>
    <td><code>gh:SimbCo/brunch-with-marionette</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>Based on the template we have been using for our MarionetteJS projects. Includes Twitter Bootstrap.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/vip32/brunch-with-marionette">Brunch with MarionetteJS</a></td>
    <td><code>gh:vip32/brunch-with-marionette</code></td>
    <td>CoffeeScript, Stylus, Handlebars, Bootstrap 3</td>
    <td>Copy of SimbCo/brunch-with-marionette which has specific implementation of routes/views</td>
  </tr>
 
  <tr>  
    <td><a href="https://github.com/monokrome/brunch-with-grits">Brunch with Grits</a></td>
    <td>Backbone, <a href="https://github.com/marionettejs/backbone.marionette">Marionette</a></td>
    <td>CoffeeScript, Stylus</td>
    <td>Brunch with CoffeeScript, Stylus, Backbone, Marrionette, and jQuery.</td>
  </tr>
  <tr>  
    <td><a href="https://github.com/pkmishra/Dhancha">Brunch with Coffee & Dust</a></td>
    <td><codegh:pkmishra/Dhancha</td>
    <td>CoffeeScript, LESS, Dust.js</td>
    <td>Twitter Bootstrap and Aura based skeleton.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/felipesabino/brunch-with-sass-and-jade">Brunch With Sass and Jade</a></td>
    <td><code>gh:felipesabino/brunch-with-sass-and-jade</code></td>
    <td>CoffeeScript, <a href="https://sass-lang.org">Sass</a>, <a href="http://jade-lang.com">Jade</a></td>
    <td>Brunch with Chaplin, Sass, Jade, jQuery and Underscore</td>
  </tr>
  <tr>
    <td><a href="https://github.com/sandy98/brunch-with-puppets">Brunch with Puppets</a></td>
    <td><code>gh:sandy98/brunch-with-puppets</code></td>
    <td>CoffeeScript, Stylus</td>
    <td>MarionetteJS - Twitter Bootstrap based skeleton with expanded, login prepared menu and some other goodies</td>
  </tr>
  <tr>
    <td><a href="https://github.com/timebox-designs/pineapple-in-a-can">Pineapple in a Can</a></td>
    <td><code>gh:timebox-designs/pineapple-in-a-can</code></td>
    <td>JavaScript, Stylus</td>
    <td>Backbone, bootstrap, font awesome, handlebars, jQuery, marionette, swag and underscore. Chock full of yummy goodness!</td>
  </tr>
  <tr>
    <td><a href="https://github.com/timebox-designs/canned-coral">Canned Coral</a></td>
    <td><code>gh:timebox-designs/canned-coral</code></td>
    <td>JavaScript, Stylus</td>
    <td>A copy of Pineapple in a Can with a reverse proxy.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/oddpixel/brunch-steak-eggs">Brunch with Steak and Eggs</a></td>
    <td><code>gh:oddpixel/brunch-steak-eggs</code></td>
    <td>JavaScript, LESS, Handlebars</td>
    <td>Bootstrap, Backbone, Marionette, Handlebars, jQuery, LESS</td>
  </tr>
  <tr>
    <td><a href="https://github.com/denar90/marionette-es6-brunch">Brunch Barclays Premier League table</a></td>
    <td><code>gh:denar90/marionette-es6-brunch</code></td>
    <td>JavaScript, Stylus, Handlebars</td>
    <td>Bootstrap, Backbone, Marionette, Handlebars, jQuery, ES2015, ES6</td>
  </tr>
  <tr>
    <th id="backbone-plain" colspan="4">Plain backbone.js-based<a name="backbone-plain"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/elving/brunch-with-hipsters">Brunch with Hipsters</a></td>
    <td><code>gh:elving/brunch-with-hipsters</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>Swag, Lodash, Font Awesome, Normalize.css, HTML5 Boilerplate CSS Helpers, Brunch Auto-Reload, coffeelint-brunch and imageoptmizer-brunch. Works with Bower, includes generators and testing with Karma-Runner.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Anaphase/brunch-banana-pancakes">Brunch with Banana Pancakes</a></td>
    <td><code>gh:Anaphase/brunch-banana-pancakes</code></td>
    <td>JavaScript, Sass, LESS, Handlebars</td>
    <td>Twitter Bootstrap, Mediator. Essentially the same as <a href="https://github.com/nezoomie/brunch-eggs-and-bacon">Brunch with Eggs and Bacon</a>, but constantly updated to the latest library versions.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/eliellis/brunch-bacon-pancakes/">Brunch with Bacon Pancakes</a></td>
    <td><code>gh:eliellis/brunch-bacon-pancakes</code></td>
    <td>JavaScript, Sass, LESS, Handlebars</td>
    <td>Created with <a href="https://github.com/Anaphase/brunch-banana-pancakes">Brunch with Banana Pancakes</a> as a base, Brunch with Bacon Pancakes includes Twitter Bootstrap 3.0</td>
  </tr>
  <tr>
    <td><a href="https://github.com/nezoomie/brunch-eggs-and-bacon">Brunch with eggs and bacon</a></td>
    <td><code>gh:nezoomie/brunch-eggs-and-bacon</code></td>
    <td>JavaScript, Sass, LESS, Handlebars</td>
    <td>Twitter Bootstrap, Mediator</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jokull/brunch-template">@jokull's skeleton</a></td>
    <td><code>gh:jokull/brunch-template</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>Zepto, Stylus responsive grid, Modernizr, Facebook login, slideshow</td>
  </tr>
  <tr>
    <td><a href="https://github.com/damassi/Backbone.Create">Brunch for CreateJS Canvas</a></td>
    <td><code>gh:damassi/Backbone.Create</code></td>
    <td>JavaScript, Sass, Handlebars</td>
    <td>A Backbone.js-based framework for CreateJS canvas projects.  Also included is TweenMax for super fast animation.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/damassi/Coffeescript-App-Skeleton">CoffeeScript App Skeleton</a></td>
    <td><code>gh:damassi/Coffeescript-App-Skeleton</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>HTML5 Boilerplate, jQuery, Mediator, advanced structure</td>
  </tr>
  <tr>
    <td><a href="https://github.com/damassi/Javascript-App-Skeleton">JavaScript App Skeleton</a></td>
    <td><code>gh:damassi/Javascript-App-Skeleton</code></td>
    <td>JavaScript, SASS, Handlebars</td>
    <td>LiveReload, Backbone.Mediator, Mocha, Advanced Structure</td>
  </tr>
  <tr>
    <td><a href="https://github.com/pheuter/brunch-socket-soup">Brunch with SocketSoup</a></td>
    <td><code>gh:pheuter/brunch-socket-soup</code></td>
    <td>Coffeescript, Stylus, Handlebars </td>
    <td>HTML5 Boilerplate, Twitter Bootstrap, Express, Socket.io</td>
  </tr>
  <tr>
    <td><a href="https://github.com/meleyal/brunch-crumbs">Brunch Crumbs</a></td>
    <td><code>gh:meleyal/brunch-crumbs</code></td>
    <td>CoffeeScript, jQuery, Sass, Eco</td>
    <td>Minimal structure based on H5BP, CoffeeScript, jQuery, SCSS, Eco</td>
  </tr>
  <tr>
    <td><a href="https://github.com/brunch/simple-coffee-skeleton">Brunch with Coffee</a></td>
    <td><code>gh:brunch/simple-coffee-skeleton</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>HTML5 Boilerplate, jQuery. It was the default skeleton in brunch 1.1. Unsupported but still working.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/brunch/simple-js-skeleton">Brunch with JS</a></td>
    <td><code>gh:brunch/simple-js-skeleton</code></td>
    <td>JavaScript, Stylus, Handlebars</td>
    <td>HTML5 Boilerplate, jQuery. Unsupported but still working.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/tUrG0n/brunch-chrunb">Brunch chrunb</a></td>
    <td><code>gh:tUrG0n/brunch-chrunb</code></td>
    <td>CoffeeScript, Stylus, Jade</td>
    <td>Twitter Bootstrap, jQuery</td>
  </tr>
  <tr>
    <td><a href="https://github.com/KyleAMathews/simple-brunch">Simple Brunch</a></td>
    <td><code>gh:KyleAMathews/simple-brunch</code></td>
    <td>CoffeeScript, <a href="https://sass-lang.org">Sass</a>/<a href="http://compass-style.org">Compass</a>, Eco</td>
    <td>Includes some nice typography defaults and <a href="http://susy.oddbird.net/">Susy</a>, a responsive grid system.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/smazurov/brunch-marcos">Brunch Marcos</a></td>
    <td><code>gh:smazurov/brunch-marcos</code></td>
    <td>JavaScript, <a href="http://learnboost.github.com/stylus/">Stylus</a>/<a href="http://handlebarsjs.com">Handlebars</a></td>
    <td><a href="http://layoutmanager.org/">LayoutManager</a>, <b>Tests</b>, Sensible structure to write large maintainable apps.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/talentriot/brunch-foundation">Brunch Foundation</a></td>
    <td><code>gh:talentriot/brunch-foundation</code></td>
    <td>JavaScript, SASS/<a href="http://handlebarsjs.com">Handlebars</a></td>
    <td>Foundation CSS framework, <a href="http://layoutmanager.org/">LayoutManager</a>, <b>Tests</b>, Sensible structure to write large maintainable apps. Intended for mobile-first</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jerfowler/ExpressBrunchJade">Express Brunch with Jade</a></td>
    <td><code>gh:jerfowler/ExpressBrunchJade</code></td>
    <td>CoffeeScript, Stylus, Jade</td>
    <td>Custom server.coffee that watches your Express server files and restarts on hot code changes. Uses Jade for client and server side templates. Includes express framework generators and Mocha/Chai/Sinon for testacular testing. Everything hipsters has, and more...</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jerfowler/ExpressBrunchJade">Express Brunch with Jade &amp; Sass</a></td>
    <td><code>gh:thomporter/ExpressBrunchJadeSass</code></td>
    <td>CoffeeScript, Sass, Jade</td>
    <td>Clone of ExpressBrunchJade with Sass instead of Stylus and updated to Bootstrap 3.0.3 and FontAwesome 4.0.3</td>
  </tr>
  <tr>
    <td><a href="https://github.com/eriwen/brunch-jade-bootstrap-and-coffee">Brunch with Bootstrap, Sass, and Coffee</a></td>
    <td><code>gh:eriwen/brunch-jade-bootstrap-and-coffee</code></td>
    <td>CoffeeScript, Sass, Jade</td>
    <td>Twitter Bootstrap, Bootstrap-Sass, Mediator, jQuery</td>
  </tr>
  <tr>
    <td><a href="https://github.com/davidfregoli/brunch-with-underscore-js-less">Brunch with Underscore, LESS and JS</a></td>
    <td><code>gh:davidfregoli/brunch-with-underscore-js-less</code></td>
    <td>Underscore templates, LESS styles, plain JS</td>
    <td>Minimal Brunch Skeleton with Underscore templates, LESS styles and vanilla JS</td>
  </tr>
  <tr>
    <td><a href="https://github.com/askalyuk/brunch-fruits">Brunch with Fruits</a></td>
    <td><code>gh:askalyuk/brunch-fruits</code></td>
    <td>JavaScript, Handlebars, LESS/SASS</td>
    <td>Bootstrap, Mocha/Chai. It has example of deployed full-stack application.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/EnosFeedler/brunch-dutch-baby">Brunch Dutch Baby</a></td>
    <td><code>gh:EnosFeedler/brunch-dutch-baby</code></td>
    <td>Coffeescript, Stylus, Jade</td>
    <td>Backbone.js, Bootstrap 3, Karma Test Runner</td>
  </tr>
  <tr>
    <td><a href="https://github.com/sjlu/brunch-time">Brunch Time</a></td>
    <td><code>gh:sjlu/brunch-time</code></td>
    <td>Javascript, LESS, Handlebars</td>
    <td>Bower, Backbone.js, Normalize.css, lesshat</td>
  </tr>
  <tr>
    <td><a href="https://github.com/morriswchris/brunch-with-backbacon"</a>Brunch with Back Bacon</td>
    <td><code>gh:morriswchris/brunch-with-backbacon</code></td>
    <td>Underscore templates (JST precompilation), LESS styles, backbone, bootstrap, font awesome, plain JS</td>
    <td>Minimal Brunch Skeleton with Underscore templates, JST pre-compilation, bootstrap, font-awesome, LESS styles, backbone, and vanilla JS</td>
  </tr>
  <tr>
    <th id="ember" colspan="4">EmberJS-based<a name="ember"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/ksnyde/brunch-with-ember-sideloaded">Brunch with Ember Sideloaded</a></td>
    <td><code>gh:ksnyde/brunch-with-ember-sideloaded</code></td>
    <td>Javascript, LESS, Handlebars</td>
    <td>Bootstrap 3, MomentJS, SimpleAuthentication, Swag, FontAwesome, testing with Karma/Qunit</td>
  </tr>
  <tr>
    <td><a href="https://github.com/icholy/ember-brunch">Brunch with Ember</a></td>
    <td><code>gh:icholy/ember-brunch</code></td>
    <td>JavaScript, CSS, Handlebars</td>
    <td>Twitter Bootstrap, jQuery</td>
  </tr>
  <tr>
    <td><a href="https://github.com/gcollazo/brunch-with-ember-reloaded">Brunch with Ember Reloaded</a></td>
    <td><code>gh:gcollazo/brunch-with-ember-reloaded</code></td>
    <td>CoffeeScript, Stylus, Handlebars</td>
    <td>HTML5 Boilerplate, jQuery and Auto Reload</td>
  </tr>
  <tr>
    <td><a href="https://github.com/huafu/brunch-with-ember-and-bootstrap">Brunch with Ember and Bootstrap</a></td>
    <td><code>gh:huafu/brunch-with-ember-and-bootstrap</code></td>
    <td>CoffeeScript, Ember, Ember data, Stylus and Handlebars</td>
    <td>HTML5 Boilerplate, Twitter Bootstrap (Stylus version), jQuery, Keyword, Ember Bootstrap and Auto Reload</td>
  </tr>
  <tr>
    <td><a href="https://github.com/tricinel/brunch-ember-sassy">Sassy Brunch with Ember and CoffeeSoup</a></td>
    <td><code>gh:tricinel/brunch-ember-sassy</code></td>
    <td>CoffeeScript, Sass, Handlebars</td>
    <td>HTML5 Boilerplate, Twitter Bootstrap (Compass), jQuery</td>
  </tr>
  <tr>
    <td>★ <a href="https://github.com/wordofchristian/brunch-with-hampsters">Brunch with Hampsters</a></td>
    <td><code>gh:wordofchristian/brunch-with-hampsters</code></td>
    <td>CoffeeScript, Stylus, <a href="http://emblemjs.com/">Emblem.js</a></td>
    <td>Also useful for rapid prototyping. Includes html5 boilerplate, Modernizer, and Twitter Bootstrap.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/edgycircle/cinder-plate">Cinder Plate</a></td>
    <td><code>gh:edgycircle/cinder-plate</code></td>
    <td>CoffeeScript, SASS, Handlebars</td>
    <td>CoffeeScript, SASS, Handlebars template pre-compilation, production and development builds with appropriate Ember.js version (debug or production).</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jupl/cinder-brunch">Cinder Brunch</a></td>
    <td><code>gh:jupl/cinder-brunch</code></td>
    <td>JavaScript, Handlebars, Stylus</td>
    <td>Pre-compiled Handlebars, proper builds for dev/prod, plus lots of goodies for development and testing. There's also a <a href="https://github.com/jupl/cinder-brunch/tree/cordova">variant with Cordova.</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/abronte/brunch-on-fire">Brunch on fire</a></td>
    <td><code>gh:abronte/brunch-on-fire</code></td>
    <td>CoffeeScript, SASS, Handlebars</td>
    <td>Straightforward ember bundle. Includes jQuery and tests are setup using mocha + chai.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/mutewinter/tapas-with-ember">Tapas with Ember</a></td>
    <td><code>gh:mutewinter/tapas-with-ember</code></td>
    <td>CoffeeScript, Stylus, Handlebars, Ember Data, Ember Model</td>
    <td>A skeleton for rapid Ember development. Including automated Ember installation scripts, environment-specific JS builds, generators, and Ember.vim support.
    </td>
  </tr>
  <tr>
    <td><a href="https://github.com/denya133/brunch-with-ember-and-express">Brunch with Ember and Express</a></td>
    <td><code>gh:denya133/brunch-with-ember-and-express</code></td>
    <td>CoffeeScript, Stylus, Handlebars, Ember, Ember Data, Express, Twitter Bootstrap (Stylus version), jQuery, Keyword, Ember Bootstrap and Auto Reload</td>
    <td>A skeleton for automate Ember and Express development in one HTML5 Boilerplate. Including automated Ember installation scripts, environment-specific JS builds, generators, and etc. 
    </td>
  </tr>
  <tr>
    <td><a href="https://github.com/kellyjandrews/smoldering-brunch">Smoldering Brunch</a></td>
    <td><code>gh:kellyjandrews/smoldering-brunch</code></td>
    <td>Javascript, Handlebars, Ember, Ember Data, EmberFire, Twitter Bootstrap, jQuery</td>
    <td>A skeleton for smoking fast applications utilizing real-time data API <a href="https://www.firebase.com/">Firebase</a>. 
    </td>
  </tr>
  <tr>
  <tr>
    <td><a href="https://github.com/StrangeLooperStudio/brunch-to-the-future">Brunch to the Future</a></td>
    <td><code>gh:StrangeLooperStudio/brunch-to-the-future</code></td>
    <td>NPM: Es6 Modules, Javascript, JsHint, Handlebars, Less, Auto-reload.  Bower packages: Ember, Bootstrap, Modernizr</td>
    <td>Basic Ember skeleton with Es6 Module support, using Bower for package management. <a href="http://strangelooper.com/articles/brunch-to-the-future/">Tutorial here</a>.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/eflexsystems/brunch-with-expresso">Brunch With Expresso</a></td>
    <td><code>gh:eflexsystems/brunch-with-expresso</code></td>
    <td>jQuery, Ember.js, Lodash, Moment.js, Bootstrap, Emblem, Swag, Font-Awesome, Stylus, Express, Socket.io, Mocha, Chai, Sinon</td>
    <td>An Ember skeleton with an Express.js backend. Also features a fork of the emblem-brunch plugin which allows the pod development style as described <a href="http://emberjs.com/blog/2013/12/17/whats-coming-in-ember-in-2014.html#toc_pod-directory-structure">here</a>.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Pumpapa/brunch-with-riak-ember">Brunch With Riak and Ember</a></td>
    <td><code>gh:Pumpapa/brunch-with-riak-ember</code></td>
    <td>Riak, Webmachine, riak-erlang-client, jQuery, Ember.js, Lodash, Moment.js, Bootstrap, Emblem, Font-Awesome, Stylus, Express</td>
    <td>This is template with Ember front-end, a WebMachine Rest server which accesses Riak (persistence) through the riak-erlang-client.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/zipfworks/zippy-brunch">Zippy Brunch</a></td>
    <td><code>gh:zipfworks/zippy-brunch</code></td>
    <td>Coffescript, Less, Emblem</td>
    <td>Zippy Brunch manages dependencies with Bower and includes Bootsrap 3's LESS code (so that you can edit variables.less.) Zippy Brunch contains a tiny Reddit client that demonstrates using Ember Model to talk to an API and testing an Ember app with Mocha, Sinon, and Chai.</td>
  </tr>
  <tr>
    <th id="spine" colspan="4">SpineJS-based<a name="spine"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/omarfouad/brunch-spine-sass">Brunch with Spine and Sass</a></td>
    <td><code>gh:omarfouad/brunch-spine-sass</code></td>
    <td>CoffeeScript, SASS, jQuery and Spine</td>
    <td>Alternative to the Hem workflow with support for SASS files</td>
  </tr>
  <tr>
    <td><a href="https://github.com/damiencaselli/spine-on-brunch">Spine on Brunch</a></td>
    <td><code>gh:damiencaselli/spine-on-brunch</code></td>
    <td>CoffeeScript, CSS, Handlebars</td>
    <td>HTML5 Boilerplate, jQuery</td>
  </tr>
  <tr>
    <td>★ <a href="https://github.com/markmarijnissen/spine-livescript-brunch-skeleton">Spine.js with Bootstrap OR jQuery Mobile</a></td>
    <td><code>gh:markmarijnissen/spine-livescript-brunch-skeleton</code></td>
    <td>LiveScript, Less, Jade</td>
    <td>jQuery<br/>
    optionally add Twitter Bootstrap (LESS code!) or jQuery Mobile using generators. Also includes an Android Eclipse project using PhoneGap!</td>
  </tr>
  <tr>
    <td><a href="https://github.com/cbosco/coffee-purist-brunch">Coffee purist brunch</a></td>
    <td><code>gh:cbosco/coffee-purist-brunch</code></td>
    <td>CoffeeScript, LESS, eco templates</td>
    <td>jQuery, Mocha. Tests run with no need to build into public/ directory or duplicate test/vendor libraries. For those who want to bundle libs specifically made for CoffeeScript.</td>
  </tr>
  <tr>
    <th id="angular" colspan="4">AngularJS-based<a name="angular"></a></th>
  </tr>
  <tr>
    <td>★ <a href="https://github.com/scotch/angular-brunch-seed">Brunch with AngularJS</a></td>
    <td><code>gh:scotch/angular-brunch-seed</code></td>
    <td>Coffeescript, Less, Jade</td>
    <td>Twitter Bootstrap with themes, <a href="https://github.com/vojtajina/testacular">Testacular</a> for unit tests</td>
  </tr>
<tr>
<td>★ <a href="https://github.com/konsumer/brunch-daydrunk">Day-drunk Brunch</a></td>
<td><code>gh:konsumer/brunch-daydrunk</code></td>
<td>Javascript, LESS</td>
<td>Modular quick-start for AngularJS v1.2.16, express 4.4.1, Bootstrap 3, passport auth &amp; more</td>
</tr>
<tr>
<td>★ <a href="https://github.com/konsumer/brunch-onthego">Brunch On-the-go</a></td>
<td><code>gh:konsumer/brunch-onthego</code></td>
<td>Javascript, SASS</td>
<td>Cordova ionic quickstart for super-slick, native-feeling, hybrid apps</td>
</tr>
  <tr>
    <td><a href="https://github.com/clkao/angular-brunch-seed-livescript">Brunch with AngularJS in LiveScript</a></td>
    <td><code>gh:clkao/angular-brunch-seed-livescript</code></td>
    <td>LiveScript, Sass, Jade</td>
    <td>Twitter Bootstrap in Sass, LiveScript</td>
  </tr>
  <tr>
    <td><a href="https://github.com/thomdixon/brunch-chicken-and-waffles">Brunch with chicken and waffles</a></td>
    <td><code>gh:thomdixon/brunch-chicken-and-waffles</code></td>
    <td>CoffeeScript</td>
    <td>Angular, AngularUI, and Bootstrap 3</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Nami-Doc/brunch-with-ketchup">Brunch With Ketchup</td>
    <td><code>gh:Nami-Doc/brunch-with-ketchup</code></td>
    <td>LiveScript, Stylus, Jade</td>
    <td>Meant for large applications. Includes express-resource.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/scoarescoare/angular-brunch-true-north">Brunch Facing True North</a></td>
    <td><code>gh:scoarescoare/angular-brunch-true-north</code></td>
    <td>Coffeescript, Compass, Sass, Jade, Initializr</td>
    <td>Built on the amazing <a href="https://github.com/scotch/angular-brunch-seed">Brunch with Angular skeleton</a> with a few tweaks including: Compass, Bootstrap SASS, HTML5BP</td>
  </tr>
  <tr>
    <td><a href="https://github.com/ocombe/angular-brunch-seed-no-fuss">Angular & Brunch - No fuss</a></td>
    <td><code>gh:ocombe/angular-brunch-seed-no-fuss</code></td>
    <td>Angular, SASS-Bootstrap 3 & Bourbon, </td>
    <td>Brunch with an Angular seed featuring SASS-Bootstrap 3. No ruby (using Node-SASS & Bourbon), no Jade, no Coffeescript. Unit tests with karma & e2e tests with protractor.</td>
  </tr>
<tr>
    <td><a href="https://github.com/exlee/brunch-on-asteroids">Brunch On Asteroids</a></td>
    <td><code>gh:exlee/brunch-on-asteroids</code></td>
    <td>Jade, Sass, CoffeeScript/LiveScript</td>
    <td>Brunch with Twitter Bootstrap 2.3 extended by Bootswatch themes, Angular.JS, optional LiveScript or CoffeeScript and some extra libraries preconfigured and included such as D3.js, AngularUI, jQuery UI.</t>
  </tr>
  <tr>
    <td><a href="https://github.com/Anaphase/cinnamon-toast-brunch">Cinnamon Toast Brunch</a></td>
    <td><code>gh:Anaphase/cinnamon-toast-brunch</code></td>
    <td>CoffeeScript, Stylus, & SIML</td>
    <td>Never write a semicolon again! Cinnamon Toast Brunch focuses on concise and clean code.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/aheuermann/Ultimate-Omelette-Brunch">Ultimate Omelette Brunch</a></td>
    <td><code>gh:aheuermann/Ultimate-Omelette-Brunch</code></td>
    <td>CoffeeScript, Less, Jade</td>
    <td>CoffeeScript, Less, Jade, Bootstrap (<a href="http://bootswatch.com/flatly/">Flatly Theme</a>), <a href="http://angular-ui.github.io/bootstrap/">Angular UI-Bootstrap</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/clonn/angular-express">Brunch with Angular-Express</a></td>
    <td><code>gh:clonn/angular-express</code></td>
    <td>Coffeescript, Stylus, Angular, Express</td>
    <td>HTML5 Boilerplate, Angular.js, Express</td>
  </tr>
  <tr>
    <td><a href="https://github.com/tdumitrescu/fast-and-pointed-brunch">Fast and Pointed Brunch</a></td>
    <td><code>gh:tdumitrescu/fast-and-pointed-brunch</code></td>
    <td>Express, AngularJS, Coffeescript, Less, Jade</td>
    <td>Clean client-server architecture: AngularJS frontend with an Express backend serving only JSON APIs</td>
  </tr>
  <tr>
    <td><a href="https://github.com/codevinsky/brunch-with-edge-benedict">Brunch with Edge Benedict</a></td>
    <td><code>gh:codevinsky/brunch-with-edge-benedict</code></td>
    <td>Coffeescript, Less, Jade</td>
    <td>Always kept up-to-date with the newest libraries: AngularJS 1.2.0-rc.3, Bootstrap 3, jQuery 2.0.3, Sling UI 0.2.3</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jupl/aang-brunch">Aang Brunch</a></td>
    <td><code>gh:jupl/aang-brunch</code></td>
    <td>JavaScript, HTML, Stylus, ngmin</td>
    <td>Pre-loaded templates in cache, ngmin preminification, plus lots of goodies for development and testing. There's also a <a href="https://github.com/jupl/aang-brunch/tree/cordova">variant with Cordova.</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/Anonyfox/node-webkit-hipster-seed">Node-Webkit Hipster Seed</a></td>
    <td><code>gh:Anonyfox/node-webkit-hipster-seed</code></td>
    <td>Node-Webkit, Grunt building, brunch-angular-seed (Jade, Less, Coffeescript, Angular, Bootstrap)</td>
    <td>Ready to Use Skeleton to build Desktop Applications with all the Web goodies of today.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jakubburkiewicz/brunch-scab">"SCAB" Brunch</a></td>
    <td><code>gh:jakubburkiewicz/brunch-scab</code></td>
    <td>SASS, CoffeeScript, Angular, Bootstrap</td>
    <td>Additional elements: ngMin + UglifyJS and Clean CSS</td>
  </tr>
  <tr>
    <td><a href="https://github.com/smokku/brunch-with-dragons">Brunch with Dragons</a></td>
    <td><code>gh:smokku/brunch-with-dragons</code></td>
    <td>LESS, Jade, Bootstrap, FontAwesome, AngularJS, AngularUI, Bower, Brunch, Karma, Mocha, Chai, Sinon, Protractor, LiveScript</td>
    <td>Frontend (API based) application with streamlined workflow explained by many examples.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/borisschapira/brunch-with-a-sassy-zigzag">Brunch with a Sassy Zigzag</a></td>
    <td><code>gh:borisschapira/brunch-with-a-sassy-zigzag</code></td>
    <td>AngularJS (route, directive, filter, template compilation), JSHint, Sass, Karma + Jasmine</td>
    <td>An angular setup with Sass</td>
  </tr>
  <tr>
    <td><a href="https://github.com/row1/brunch-materialistic-arrogantular/">Brunch Materialistic and Arrogantular</a></td>
    <td><code>gh:row1/brunch-materialistic-arrogantular</code></td>
    <td>AngularJS, Angular Material, SASS, UI-Router</td>
    <td>AngularJS skeleton using Google Material Design and following John Papa's AngularJS style guide.</td>
  </tr>
  <tr>
    <th id="knockout" colspan="4">Knockout-based<a name="knockout"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/julienaubert/brunch_knockout/">Brunch Knockout</a></td>
    <td><code>gh:julienaubert/brunch_knockout</code></td>
    <td><a href="http://knockoutjs.com/">Knockout</a>, JavaScript</td>
    <td>Code with knockout, autoreload in browser, Karma to autowatch your app-files and re-run tests with code-coverage. HTML5-Boilerplate. Up-to-date with latest brunch (as of 26th Feb 2014)</td>
  </tr>
  <tr>
    <th id="knockout" colspan="4">React-based<a name="react"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/ryansobol/brunch-with-react">Brunch with React</a></td>
    <td><code>gh:ryansobol/brunch-with-react</code></td>
    <td>React, Babel</td>
    <td>Skeleton for creating a new brunch project with React.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/kursion/brunch-skeleton-lacr">Brunch Skeleton LARC</a></td>
    <td><code>gh:kursion/brunch-skeleton-larc</code></td>
    <td><strong>L</strong>ESS, Font-<strong>A</strong>wesome, <strong>C</strong>offeeScript and <strong>R</strong>eactJS</td>
    <td>A skeleton for fast development with CoffeeScript and ReactJS mainly.</td>
  </tr>
  <tr>
    <th id="three" colspan="4">ThreeJS-based<a name="three"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/Jeremboo/brunch-threejs-es6">Brunch ThreeJS ES6</a></td>
    <td><code>gh:Jeremboo/brunch-threejs-es6</code></td>
    <td>ThreeJS, WAGNER, ES6, JavaScript</td>
    <td>Brunch skeleton for beginning a three.js project in ES6.</td>
  </tr>
  <tr>
    <th id="html5-mobile" colspan="4">Mobile-based<a name="html5-mobile"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/connorblack/brunch-with-moby">Brunch with Moby</a></td>
    <td><code>gh:connorblack/brunch-with-moby</code></td>
    <td><a href="http://phonegap.com/">PhoneGap (Cordova)</a>, <a href="http://lungo.tapquo.com/">Lungo.js</a></td>
    <td>Simple skeleton optimized for PhoneGap and integrated with Lungo.js for sexy prototyping. Easily create native-like mobile apps!</td>
  </tr>
  <tr>
    <th id="bare" colspan="4">Bare (no libs / frameworks)<a name="bare"></a></th>
  </tr>
  <tr>
    <td><a href="https://github.com/makenew/deck-bespoke.js">Bespoke Brunch</a></td>
    <td><code>gh:makenew/deck-bespoke.js</code></td>
    <td>Bespoke.js, JavaScript (Babel, Standard, UglifyJS), Sass (Sass Lint), Smarter boilerplate.</td>
    <td>Make your next talk in Bespoke.js. Instant-feedback dev pipeline. GitHub pages deploy.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/noahdecoco/brunch-in-snazzy-underpants">Brunch-in-Snazzy-Underpants</a></td>
    <td><code>gh:noahdecoco/brunch-in-snazzy-underpants</code></td>
    <td>—</td>
    <td>Based on dead-simple, this skeleton has 'just a bit' more than the bare minimum to comfortably start a single page site. Includes Bootstrap, Stylus, jQuery, Coffee and GSAP for easy animations.</td>
  </tr>

  <tr>
    <td><a href="https://github.com/brunch/dead-simple">Dead-simple brunch</a></td>
    <td><code>gh:brunch/dead-simple</code></td>
    <td>—</td>
    <td>Dead-simple brunch skeleton. No opinions, just empty dirs and minimal configs.</td>
  </tr>
 <tr>
    <td><a href="https://github.com/dobromir-hristov/brunch-with-whey-protein">Brunch with Whey Protein</a></td>
    <td><code>gh:dobromir-hristov/brunch-with-whey-protein</code></td>
    <td>SASS, Foundation</td>
    <td>This skeleton is based on the Foundation framework. It a basic website kick starter. Includes Foundation, SASS, jQuery, Bourbon.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/AmilKey/brunch-with-express-socketio">Brunch with Express, Socket.IO, Jade </a></td>
    <td><code>gh:AmilKey/brunch-with-express-socketio</code></td>
    <td>CoffeeScript, Stylus, Express, Jade, Socket.IO, Scaffolt, Twitter Bootstrap (Stylus version), jQuery, Keyword and Auto Reload</td>
    <td>Simple skeleton without any frameworks on Express+Socket.IO+Jade+CoffeScript and scaffolt for express</td>
  </tr>
  <tr>
    <td><a href="https://github.com/johdirr/brunch-express-skeleton">Brunch Express</a></td>
    <td><code>gh:johdirr/brunch-express-skeleton</code></td>
    <td>JavaScript, Less, Handlebars, Express</td>
    <td>Super simple Brunch skeleton build on a Express server.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/gkz/brunch-bare-livescript">Brunch with bare livescript</a></td>
    <td><code>gh:gkz/brunch-bare-livescript</code></td>
    <td>LiveScript, Less</td>
    <td>Extremely simple skeleton without any frameworks</td>
  </tr>
  <tr>
    <td><a href="https://github.com/monokrome/brunch-with-brunch">Brunch with brunch</a></td>
    <td><code>gh:monokrome/brunch-with-brunch</code></td>
    <td>—</td>
    <td>As minimal as possible for building your own toolchain on top of.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/monokrome/brunch-for-libs">Brunch for libs</a></td>
    <td><code>gh:monokrome/brunch-for-libs</code></td>
    <td>—</td>
    <td>A super minimal brunch configuration for building Javascript libraries on top of.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/jupl/cordova-brunch">Cordova Brunch</a></td>
    <td><code>gh:jupl/cordova-brunch</code></td>
    <td>—</td>
    <td>Bare skeleton that includes support for building apps using Apache Cordova.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/sandy98/brunch-with-wisp">Brunch with Wisp</a></td>
    <td><code>gh:sandy98/brunch-with-wisp</code></td>
    <td><a href="https://github.com/Gozala/wisp">Wisp</a></td>
    <td>Tiny skeleton meant to be a proof of concept for the use of Wisp, the Clojure-like Lisp dialect with Brunch.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GulinSS/brunch-bower-site">Brunch with CoffeeScript, Jade, Less, Bower</a></td>
    <td><code>gh:GulinSS/brunch-bower-site</code></td>
    <td>CoffeeScript, Jade, Less, Bower</td>
    <td>Minimal skeleton for modern Client-Side development based on stack.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/TessaHarmon/brunch-jade-stylus">Brunch with Jade and Stylus</a></td>
    <td><code>gh:TessaHarmon/brunch-jade-stylus</code></td>
    <td>Jade, Stylus</td>
    <td>Minimal skeleton based on brunch-with-brunch for jade/stylus lovers.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/KATT/brunch-jade-stylus-coffee">Brunch with Jade, Stylus and CoffeeScript</a></td>
    <td><code>gh:KATT/brunch-jade-stylus-coffee</code></td>
    <td>Jade, Stylus, CoffeeScript</td>
    <td>Bare-bones skeleton based on <a href="https://github.com/TessaHarmon/brunch-jade-stylus">brunch-jade-stylus</a> with CoffeeScript added.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/uxnow/brunch-with-mocha">Brunch with mocha</a></td>
    <td><code>gh:uxnow/brunch-with-mocha</code></td>
    <td>Mocha, Chai, Sinon, CoffeeScript</td>
    <td>simplify package development for browser, with mocha, chai, sinon, coffeescript and more.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/elishacook/brunch-angular-black">Brunch angular black</a></td>
    <td><code>gh:elishacook/brunch-angular-black</code></td>
    <td>AngularJS (route, template compilation), Stylus, JSHint, Karma + Jasmine</td>
    <td>A simple angular setup for large projects</td>
  </tr>
  <tr>
    <td><a href="https://github.com/adrianleb/brunch-on-a-diet">Brunch on a diet</a></td>
    <td><code>gh:adrianleb/brunch-on-a-diet</code></td>
    <td>Coffeescript, Stylus and less opinionated compiled js</td>
    <td>Bare-bone skeleton for any size project with default coffeescript wrapper on compiled js.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/oddpixel/brunch-steak">Brunch with Steak</a></td>
    <td><code>gh:oddpixel/brunch-steak</code></td>
    <td>JavaScript, LESS</td>
    <td>Bootstrap 3, jQuery, LESS</td>
  </tr>
  <tr>
    <td><a href="https://github.com/djKianoosh/brunch-skirt-steak">Brunch with Skirt Steak</a></td>
    <td><code>gh:djKianoosh/brunch-skirt-steak</code></td>
    <td>JavaScript, LESS, Bootstrap 3, Lodash</td>
    <td>Bootstrap 3, jQuery, LESS, Lodash</td>
  </tr>
  <tr>
    <td><a href="https://github.com/oddpixel/brunch-buttered-koken">Brunch with Buttered Koken</a></td>
    <td><code>gh:oddpixel/brunch-buttered-koken</code></td>
    <td>JavaScript, LESS</td>
    <td>A skeleton for <a href="http://koken.me/">Koken</a> plugin development.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/kazelsama/brunch-material-angular">Brunch Material Angular</a></td>
    <td><code>gh:kazelsama/brunch-material-angular</code></td>
    <td>Angular, Compass, SCSS, jQuery</td>
    <td>A small skeleton for webapps, build with Material Angular.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/dommmel/brunch-with-sass-typogrid">Brunch with Sass Typogrid</a></td>
    <td><code>gh:dommmel/brunch-with-sass-typogrid</code></td>
    <td>SASS</td>
    <td>HTML Skeleton with sassy typography and responsive grid using susy, modular-scale, breakpoint.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/bassjobsen/brunch-bootstrap4">Brunch with Bootstrap 4</a></td>
    <td><code>gh:bassjobsen/brunch-bootstrap4</code></td>
    <td>Bootstrap 4</td>
    <td>HTML Skeleton with Bootstrap 4.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/bassjobsen/brunch-foundation6">Brunch with Foundation 6</a></td>
    <td><code>gh:bassjobsen/brunch-foundation6</code></td>
    <td>Foundation 6</td>
    <td>HTML Skeleton with Foundation 6.</td>
  </tr>
  <tr>
    <td><a href="https://gothamjs.io/">Gotham</a></td>
    <td><code>gh:gotham/framework</code></td>
    <td>Gotham, Coffeescript, Eco templates</td>
    <td>A simple coffeescript framework built on the top of brunch.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/junior-ales/kickstart-brunch">Kickstart Brunch</a></td>
    <td><code>gh:junior-ales/kickstart-brunch</code></td>
    <td>JavaScript, SASS, Eslint, Jasmine</td>
    <td>A simple framework with a directory structure with bare minimum to kickstart your JS project with some best practices in place.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/makenew/tasty-brunch">Tasty Brunch</a></td>
    <td><code>gh:makenew/tasty-brunch</code></td>
    <td>JavaScript (Babel, Standard, UglifyJS), Sass (Sass Lint), Dev extras.</td>
    <td>Minimal &amp; unopinionated. Tasty dev pipeline. Extra-tasty boilerplate.</td>
  </tr>
</table>