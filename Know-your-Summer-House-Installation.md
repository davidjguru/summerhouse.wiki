## Summer House by Folders
* `summerhouse/.ddev/` contains all the config files for DDEV deploy system.
* `summerhouse/.settings/` contains some internal files with setting values for the Drupal installation.
* `summerhouse/backend_drupal/` contains all the codebase for the Drupal backend.
* `summerhouse/frontend_react/` contains all the codebase and resources for building up the frontend based in ReactJS. 
* `summerhouse/mkdocs/` contain all the codebase for generating the Static site with documentation.
* `summerhouse/scripts/` contains diverse scripting resources organized by subfolders: 
    * `summerhouse/scripts/utilities/` bash scripts for basic tasks, like delete project or install Docker and DDEV.
    * `summerhouse/scripts/composer/` have all the composer-related scripts for Composer commands.

## Summer House by Containers
* Drupal: web container for Drupal backend deploy.
* React Frontend: web container for a React.JS frontend.
* Portainer: web container with graphical interface for managing containers.
* PhpMyAdmin: web container with graphical interface for managing database.
* MkDocs: web container with a static site filled with Summer House documentation. 

You can get information about the Summer House internal containers network by typing: 
```
summerhouse$ ddev describe
```

## Summer House by Pieces