## Develop

During development you should run the "develop" task - this should give everything you need to build a flat website:
* Local web server
* ES6 to JS compilation
* SASS to CSS compilation
* HTML templating
* Live reloading
* Error catching and linting

This task can be started by running the following on the command line from the project root:

```
gulp develop
```

**Or** by running this batch file:

```
develop.bat
```


## Build
When you are ready to move code up to production, you should instead run the "build" task. This gives you:
* ES6 to JS compilation
* SASS to CSS compilation
* HTML templating
* Error catching and linting
* Image minification
* JS minificiation
* CSS minification

This task can be executed by running the following on the command line from the project root:

```
gulp build
```

**Or** by running this batch file:

```
build.bat
```


## The "dist" folder

Note that both the "develop" and "build" tasks will output to the "dist" folder, overwriting existing content.

Therefore you should never edit content directly in the "dist" folder or commit to source control (unless this is part of the expected deployment process).