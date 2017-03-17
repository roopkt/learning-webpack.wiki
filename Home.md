Welcome to the learning-webpack wiki!

#Resource

* https://github.com/joezimjs/Webpack-Introduction-Tutorial
* https://webpack.github.io/docs/tutorials/getting-started/
* https://webpack.github.io/

# First Step
## install NODE
  If you do not have node installed in your machine. Please install node from below url 
  
https://nodejs.org/en/download/

## install webpack 
  * you can install webpack globally into the machine by running below command.
```json
webpack -g
```
   -g we use to install it globally so that from anywhere we can use webpack.

  * However, if you want to maintain different versions of webpack then it is better to install webpack locally. 


# Setup the Compilation
* Create empty asp.net web application
* add entry.js (document.write("It works.");)
* add index.html

```html 
 <html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
    </body>
 </html>
```
* I am using Powershell, I go to app location and run below command to create bundle.js file

```html
webpack entry.js bundle.js
```

# Adding Second file
* add content.js add below code
```javascript
module.exports = "It works from content.js.";
```
* update entry.js
```javascript
document.write(require("./content.js"));
```
* Recompile with below command in powershell
```javascript
webpack entry.js bundle.js
```
# Using Loaders

In order to compile css files we need css and style loaders. These loaders, we can install from npm.
* To install style and css loader run below command
```json
npm install css-loader style-loader
``` in order to install loaders locally.
* add style.css
```css
body {
    background: yellow;
}
```
* update entry.js
```javascript
require("!style-loader!css-loader!./style.css");
document.write(require("./content.js"));
```
* Recompile and update your browser to see your application with yellow background.
# Binding loaders

* update entry.js
```javascript
require("./style.css");
document.write(require("./content.js"));
```
* And run compilation with 
```javascript
webpack entry.js bundle.js --module-bind 'css=style-loader!css-loader'
```
* update your browser to see your application with yellow background.
# Adding Config File
* add new config file `webpack.config.js`
```javascript
module.exports = {
    entry: "./entry.js",
    output: {
        path: __dirname,
        filename: "bundle.js"
    },
    module: {
        loaders: [
            { test: /\.css$/, loader: "style-loader!css-loader" }
        ]
    }
};
```
* now just run ```webpack``` command to compile !
* update your browser to see your application with yellow background.

# WATCH MODE
I love this feature it is super cool !

* run this command `webpack --progress --colors --watch`
* do any changes webpack will automatically compile for you!
* update your browser to see your application with new changes.

# DEVELOPMENT SERVER

This feature I would have told very early but I think its okay !
I love this feature too !!! It helps to develop your app super fast.

* Install webpack-dev-server by running below command
`npm install webpack-dev-server -g`
* then run below command
`webpack-dev-server --progress --colors`
* now navigate to below url 
[http://localhost:8080/webpack-dev-server/bundle](http://localhost:8080/webpack-dev-server/bundle)
* The important part is it will keep watch mode on and the moment you change something it will compile and refresh your app page automatically. 
* It is very useful. I find this very helpful.


