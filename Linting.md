The Gulp tasks will run [code linting](https://en.wikipedia.org/wiki/Lint_%28software%29) against your HTML, CSS and JS.

These are checks for non-critical issues but which may produce errors later on, and are intended to improve quality and consistency of code.

The linters should result in warnings rather than errors so shouldn't break up your build. They can be ignored but this isn't recommended.

Should you wish to turn linting off completely, this can be done editing "/config.json" and changing the "linting" value to false.

The JS and CSS rules are inspired by [http://airbnb.io/projects/styleguides/](http://airbnb.io/projects/styleguides/)