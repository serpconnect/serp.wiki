# Project structure
The folder structure for the frontend looks something like this (excluding `node_modules`):
```
serpent/
├───bin/
├───scripts/
├───src/
│   ├───img/
│   ├───js/
│   ├───less/
│   └───views/
└───test/
```

The main folders are: 

`src/`: source directory for all frontend components (javascript, stylesheets, page templates, images, favicon, ...)

`test`: where frontend tests are located (along with test runner scripts)

`scripts`: some useful scripts for compiling the frontend assets

`bin`: the output directory when compiling frontend assets. Any web server should be able to serve this directory.