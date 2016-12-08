# Tools

Some noteworthy tools are:
 - [less](http://lesscss.org/) to generate CSS
 - [jade](http://jade-lang.com/) to generate HTML
 - [babel](https://babeljs.io/) to generate backwards compatible javascript

Since these tools take some sort of input (source files) to produce the output, the project is structured in a classic manner with `src` and `bin` folders. A benefit of this structure is that the `bin` folder essentially is self-contained, i.e it doesn't have external dependencies (except for javascript or css includes from the WWW).
