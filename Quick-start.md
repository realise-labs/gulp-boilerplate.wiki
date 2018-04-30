Download and extract [the boilerplate](https://github.com/realise-labs/gulp-boilerplate/archive/master.zip) to your empty project folder: 

Launch a console from the root of your project and run:

```
npm install
```

Then:

```
gulp develop
```

Edit files in /src folder - compiled files appear in /dist folder

To build a release version of the project run:

```
gulp build
```

The /release folder can then be used for deploying production-ready files from. Once you have run "build" you can run (and then commit the folder): 

```
gulp release
```