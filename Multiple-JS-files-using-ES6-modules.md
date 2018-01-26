By using Babelify, the boilerplate includes support for using ES6 modules.

/src/scripts/main.js provides the entry point for compiling together everything that will go into /dist/scripts/main.min.js

You should (in theory) only need to include this one JS file in your HTML (already included). It will include all vendor code as well.


## Importing from other files

You can use the "import" statement to load code from other files. 

To run the code in polyfills.js (not not have it accessible - ie it doesn't export anything) do:

```
import './polfills';
```

To load in code from another file and then use it, you can do the following (if a "default" export has been set). Vue will then available as a variable/function within your code.

```
import Vue from './vendor/vue';
```

If a "default" export hasn't been set in the external file then you need to specify what it is you want to export from it like this:

```
import { events } from './events';
```

Or you can export multiple things from the same external file:
```
import { rounding, random, bob } from './helpers';
```

"import" statements need to appear at the top level and should be the first lines in the file (even before 'use strict';)

## Exporting code

You can of course only export from another file, if that file has been set to export something.

Define what you want to export then call this at the end of the file:

```
function Audioplayer() {
  ...
}

export default AudioPlayer;
```

If you want to export more than one thing from the same file then use the following syntax:

```
export { firstThing, thatOtherThing };
```

## Non ES6 modules

Importing from code (particularly vendor/third-party libraries) can be problematic if it hasn't been written with ES6 module support (even Node/AMD support won't do).

Your options here are to either modify the code so that it exports what you need, or to revert to an old school approach of including that file directly into your HTML.