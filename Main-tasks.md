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

## Image minification
The optimisation of images is done in the "src" folder and there is a workflow for this that can be triggered by running:
```
gulp image-min
```

## Release
This workflow will simply copy the contents of the "dist" folder into the "release" folder and be triggered by running:
```
gulp release
```

## The "dist" folder

Note that both the "develop" and "build" tasks will output to the "dist" folder, overwriting existing content.

Therefore you should never edit content directly in the "dist" folder or commit to source control.


## The "release" folder

This folder acts like the "dist" folder but is code is ready for deployment and not being actively developed. Unlike "dist", this folder can be committed to source control.