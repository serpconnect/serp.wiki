The folder structure for the frontend looks something like this (excluding `node_modules`):
```
serpent/
├───src/
│   ├───img/
│   ├───js/
│   ├───less/
│   └───views/
├───scripts/
├───test/
└───bin/
```

The main folders are: 

 - `src`: source directory for all frontend components (javascript, stylesheets, page templates, images, favicon, ...)
 - `scripts`: some useful scripts for compiling the frontend assets
 - `test`: where frontend tests are located (along with test runner scripts)
 - `bin`: the output directory when compiling frontend assets. Any web server should be able to serve this directory.

## src
```
src/
├───img/
├───js/
│   ├───vendor/
├───less/
│   ├───lessfiles/
└───views/
```
Sources files are located here. A brief description of folders in this directory:
 - `img/`: images, mostly logos and stuff used by CSS.
 - `js/`: javascript code.
  - `vendor/`: Open source javascript (jQuery/sigma/...) are located here.
 - `less/`: mail less files used for page styling (compiled to css)
  - `lessfiles/`: less modules imported by files in `less/`
 - `views/`: jade template files. One jade file roughly equals one web page.

## scripts
The `scripts` folder contains two main pieces of javascript: `dev.js` and `build.js`. The `build.js` script builds the frontend, while `dev.js` script watches the `src/` and re-builds changed files (useful during development). **The main purpose of the `scripts/` dir is to store javascript used to build the frontend components.**

What is done by the `build.js` script:
 - uses `jscpy.js` to copy javascript from `src/js/` ➝ `bin/js/`
 - uses `imgcpy.js` to copy .png, .jpg, .jpeg files from `src/img/` ➝ `bin/img/`
 - uses `lessc.js` to compile less from `src/less/` ➝ `bin/css/`
 - uses `jadec.js` to render jade from `src/views/` ➝ `bin/`
 - also copies `src/favicon.ico` ➝ `bin/favicon.ico`

## test
Testing is accomplished by running a web server in the `bin/` directory, launching a headless browser which fetches resources from the web server, and finally running some javascript (test cases) in the same VM as the headless browser. Some parts here are automated (headless browser, test runner) and some are not (web server).

[Read more about testing here](testing)

## bin
Rendered and compiled HTML/JS/CSS/IMAGES, ready for drop-in deployment.