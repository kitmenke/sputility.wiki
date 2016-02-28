SPUtility.js uses [Grunt](http://gruntjs.com/) to run tests, check code syntax, and compress/minify/uglify files for use in production.

[Install node.js and npm](https://docs.npmjs.com/getting-started/installing-node).

Install grunt:
```
npm install -g grunt-cli
npm install grunt
```
Install git and clone SPUtility.js:
```
git clone https://github.com/kitmenke/sputility.git
```
Install SPUtility.js dependencies:
```
cd sputility
npm install
```

If everything went ok, you should be able to run `grunt` in the sputility directory.

Executing grunt will run all of the tasks (jshint, qunit, uglify). Or, you can run them individually, for example: `grunt jshint` will run just the unit tests.