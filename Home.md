# jquery-simple-datatimepicker Wiki

A documents for development of [jquery-simple-datatimepicker](https://github.com/mugifly/jquery-simple-datetimepicker).

* [Contributors](wiki/Contributors) - Thanks
* [Options](wiki/Options) - about options

## Distribution systems

* **For user:** (Stable version)
    * GitHub: [Relases page](https://github.com/mugifly/jquery-simple-datetimepicker/releases)
    * Bower: ``$ bower install jquery-simple-datetimepicker``
    * The jQuery Plugin Registry: http://plugins.jquery.com/simple-dtpicker/ (deprecated)
* **For developers:** (Development version)
    * Git: ``$ git clone https://github.com/mugifly/jquery-simple-datetimepicker.git``

## Version and Example page

* **Released version:** See [released tags](https://github.com/mugifly/jquery-simple-datetimepicker/releases) page. 
    * Examples: http://mugifly.github.com/jquery-simple-datetimepicker
* **Development version:** v1.13.0 in [master branch](https://github.com/mugifly/jquery-simple-datetimepicker/tree/master)
    * Examples: http://jq-simple-dtpicker-gh-master.herokuapp.com/jquery.simple-dtpicker.html (automatic deployed from master branch)

### Versioning and Branch / Tag name rule

#### Version

* Format: major.minor.revision
    * revision: such as bug fix
* Example: 1.0.0

#### Tag and Branch

* Branch: X.X.x (example: 1.0.x). However, mainstream (will released at next) development version has committed to the [master branch](https://github.com/mugifly/jquery-simple-datetimepicker/tree/master).
* Tag: X.X.X (example: 1.0.0) - It's just a released version.

## Testing

### Automated test on Travis-CI

Automated testing on Travis-CI: [![Build Status](https://travis-ci.org/mugifly/jquery-simple-datetimepicker.svg?branch=master)](https://travis-ci.org/mugifly/jquery-simple-datetimepicker) (master branch)

### Local test

To run a test in your local, you must install [Node.js](http://nodejs.org/) (that includes the **npm** command).
Then please run the following commands:

    $ sudo npm install -g grunt-cli
    $ npm install
    $ grunt test

The test scripts which based on [QUnit](https://qunitjs.com/) testing framework has included in [t/](https://github.com/mugifly/jquery-simple-datetimepicker/tree/master/t) directory.

Thank you.