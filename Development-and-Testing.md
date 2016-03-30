Development should generally follow these steps:

1. Create a new unit test which fails
1. Modify `src/sputility.js`
1. Validate unit tests all succeed

Note: Please do not modify or commit files in the `dist/` folder.

All of the unit tests are in the `test/` folder. There are few ways to run them:

* From the command line using `grunt qunit`
* Locally in your browser, for example just opening `test/test_list.html`
* In SharePoint in your browser (uploading sputility.js, qunit files, and test files into SharePoint)

The majority of fields can be tested locally. However, certain types like people or content type fields cannot be fully tested locally because they dependent on SharePoint.