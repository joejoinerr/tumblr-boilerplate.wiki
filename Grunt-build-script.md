The included build script is a handy little piece of code built on [Gulp](gulpjs.com) to package your external stylesheets inside a `<style>` tag in the HTML file. Inside the repo you'll find a __package.json__ with information about the project and the __gulpfile.js__ providing the automation script.

The script makes use of some handy Gulp plugins so requires some initial setup.

## Usage
Assuming you already have [Node.js](http://nodejs.org/download/) and the [Gulp CLI](https://github.com/gulpjs/gulp-cli) installed:

1. Open a terminal window and enter your project. - `$ cd /path/to/project`
2. Install the required dependencies with the Node package if you haven't already. This will create a directory called __node\_modules__ in the root of your project and install Gulp and its plugins. - `$ npm install`
3. Run the build script. - `$ gulp dist`

Running the build task will create a new __dist/__ directory and output a copy of your __index.html__ file with the build comment-surrounded stylesheet `<link>` tags replaced with inline `<style>` tags, filled with the minified contents of your external stylesheets.

Of course, you do not *have* to use the build script. You can simply write your styles inline or copy over the contents of the __main.css__ file when you're done.

There are also some other tasks available for help with compiling Libsass:

- `$ gulp build` will compile the theme with example data from Tumblr itself (tumblr-data.json)

[[&larr; Back to the index|Home]]
