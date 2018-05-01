# Bootstrap Grid

Note only the bootstrap grid, and key responsive utilities associated with the grid have been included in the project.  If you require a full version of bootstrap this will need to be added separately. 

## Selecting a Bootstrap Version

Bootstrap 4 is enabled in the project by default, however if you need it for borwsers <IE10 you can also opt for Bootstrap 3 instead. 

To do this go to the src/styles/main.scss file and un-comment the import for vendor/_bootstrap3-grid.scss, you'll then want to remove or comment out the include for bootstrap 4 (@import 'vendor/_bootstrap4-grid.scss').

## Customising Bootstrap
The uncompiled scss (with a couple of minor modifications) of bootstrap 3 and 4 have been included.  This allows you to set customised Grid breakpoints and gutters.   You can set these in the src/styles/common/_grid.scss file. 

