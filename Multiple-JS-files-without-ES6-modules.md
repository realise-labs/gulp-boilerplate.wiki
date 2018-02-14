There may be scenarios where you want to use code but it hasn't been written with ES6 modules support (particularly vendor/third-party libraries like jQuery plugins). Unfortunately even Node/AMD support won't do.

Your options here are to either modify the code so that it exports what you need (and import dependencies if required), or revert to the old-school approach below.

You can include and run JavaScript code from another file, even if it isn't configured to work with ES6 modules (ie doesn't export anything).

For example:

```
import './non-es6-module';
```

will open that file and execute it's contents, however it won't make anything available in the file you are importing into.

This means you need operate in the old school way of JavaScript - if you want to access anything in that file then it will need to be attached to the global namespace/window (though if a file has been written in this way, the chances are it will be doing this anyway) and since you don't have dependency management, you may need to wait until all JS code has loaded (e.g. $(document).ready());


