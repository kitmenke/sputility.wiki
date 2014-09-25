First, clone the repository:
`git clone https://github.com/kitmenke/sputility.git`

To test and "build" SPUtility, you will need a couple tools. SPUtility uses [Grunt](http://gruntjs.com/) to run tests, check code syntax, and compress files for use on production.

Install node.js and npm.

Install grunt:
```
npm install -g grunt-cli
npm install grunt
cd sputility
npm install
```

If everything went ok, you can now run grunt in the sputility directory.

Executing grunt will run all of the tasks (jshint, qunit, uglify). Or, you can run them invidually, for example: grunt jshint.
