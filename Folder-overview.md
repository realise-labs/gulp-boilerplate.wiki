## The root folder

The root of the boilerplate should include the following folders:
* dist - This is where code is compiled to, you should **never** create or modify files here manually
* gulp-tasks - Most of the Gulp code for the boilerplate lives here, unless you need to modify the boilerplate you don't need to worry about this folder
* node_modules - Used by node for powering Gulp, etc - this is installed by "npm install" - you should "never" need to create or modify files here manually
* src - All of your development work should take place here

There are various files in this root folder as well - built.bat, gulpfile.js, package.json etc - these are used by Gulp and as with "gulp-tasks", unless you need to modify the behaviour of the Gulp setup, you shouldn't need to touch or worry about any of these files (you may wish to update README.md of course).