### What's the special thing with plugins in webpack.config.js? 
They must be required first, and then called as new with some arguments.    
Some webpack are already included in webpack (need to import webpack in webpack config file, then). 


### How to configure `webpack.prod.config.js` ?  
* devtools: change sourcemaps  
* mode: 'production'

### Basic npm scripts for webpack? 
```javascript    
    "start": "webpack-dev-server", // launches the web server
    "build": "webpack" // gives us a dist or build folder
```

### What is a dev server? 
It's a web server running locally.  

### Where is the build output stored when using webpack-dev-server?
NOT in the dist folder (unless configured so), but in memory.

### What are the pros and cons of using memory storage for webpack dev server?
Cons:  
* Memory limitation: the output should be  small enough to fit. But not so important because e.g. a 100 MiB Webpack app probably wouldn't be very nice to use anyways.   

Pros:  
* Using memory means that the storage is fully ephemeral, such that there's no clean-up needed, and no possibility of accidentally reusing stale files from a previous run. Avoid that a version of the app with hot reload enabled to get deployed. 
* Memory is faster to write to/serve from than disk, though the difference here is probably very minuscule. May help much more if you use a remote filesystem.
* Nothing to add to .gitignore or similar, since there's no disk output. Nothing to clear from the home folder if it crashes.

### How to link HTML and bundle?
HTMLWebpackPlugin.  
It connects our HTML file with our output: webpack will inject our bundle into the HTML.

### What is code splitting and how to make it work? 
Code splitting = lazy loading = dynamically generated chunks of code that are not part of the main bundle, in order to save download time.  
Make it work:  
* webpack.config: add `chunkFilename` to `output`
* .babelrc: add `syntax-dynamic-import` in plugins, and `stage-2` in `presets`

### NPM vs. Bower vs. Browserify vs. Gulp vs. Grunt vs. Webpack?

* npm & bower: package managers and place to define scripts. The diff is that bower builds flattened dependencies trees.
* grunt & gulp: task runners to automate everything that can be automated (i.e. compile CSS/Sass, optimize images, make a bundle and minify/transpile it). Gulp requires less code and is based on Node streams, which allows it to build pipe chains (w/o reopening the same file) and makes it faster.
* webpack (webpack-dev-server) - Webpack is a build tool that puts all of your assets, including Javascript, images, fonts, and CSS, in a dependency graph.
* npm/bower + webpack can replace task runners unless the flow is very complex (take screenshot and deploy to dropbox over FTP)
* browserify allows packaging node modules for browsers. browserify vs node's require is actually AMD vs CommonJS.



### What is webpack-dev-server, how does it work, and why is it useful? 
When developing an SPA, a dev server is useful, in order to serve static content.  
webpack-dev-server is a node module that is webpack's dev server.  
It uses express behind the scenes - it automatically emits bundles in memory and fire web socket requests to the web server so that the app updates automatically in the browser.  
A great popular feature is hot module reloading (browser refreshes automatically when changes are made), but also on top of that it enables for a rich dev environment/tooling.

### What's the whole point of having a build workflow? 
* Optimization: minification etc.) 
* Productivity: benefit from autoprefixer and the like 
* Use next-gen JS features: thanks to Babel, that needs a build process   

### Where does "env" come from?


### What is webpack and why is webpack useful? 
Webpack is an open-source JavaScript module bundler, i.e. a build tool, that also offers optimization capabilities. 

* It takes the dependencies and generates a dependency graph allowing web developers to use a modular approach for their dev workflow. 
* It also takes in assets (JS, CSS, Fonts, Images, and HTML) and transforms them into a browser-adapted format.

In practice: 
Webpack lets you use require() in your source code to point to local files, like images, and decide how they're processed in your final Javascript bundle, like replacing the path with a URL pointing to a CDN. 

![](https://user-images.githubusercontent.com/9762897/44253105-c1345e80-a1fe-11e8-9357-39a6c68d4c82.png)  

### Upsides and pitfalls of webpack ? 
Upsides:
* Dead asset elimination: you only build the images and CSS into your dist/ folder that your application actually needs (e.g. dead CSS)  
* More performant runtime: code splitting, img loading, etc.   
* Control over how assets are processed
* Stable production deploys: Yyou can't accidentally deploy code with images missing, or outdated styles.
* Dev workflow: Hot page reloading, CDN cache busting because Webpack automatically changes file names to hashes of the file contents, etc. 

Pitfalls: 
* learning curve


### Describe tree shaking mechanism in webpack

Tree shaking means dead-code elimination. It relies on the static structure of ES2015 module syntax, i.e. import and export.

### Webpack gives us a dependency graph. What does that mean?

Any time one file depends on another, webpack treats this as a dependency. It means webpack can take non-code assets (images/web fonts) and also provide them as dependencies for your application.  
Webpack lets us use require() on local "static assets":  

`<img src={ require('../../assets/logo.png') } />`   

When webpack processes your application, it starts from a list of modules defined on the command line or in its config file. Starting from these entry points, webpack recursively builds a dependency graph that includes every module your application needs, then packages all of those modules into a small number of bundles - often, just one - to be loaded by the browser.

The require('logo.png') source code never actually gets executed in the browser (nor in Node.js). Webpack builds a new Javascript file, replacing require() calls with valid Javascript code, such as URLs. The bundled file is what's executed by Node or the browser.
 
### What are the key concepts in webpack?  And how does it refelect in `webpack.config.js` ?
* entry (e.g. `app.js` or `index.js`): wp build the full dependency graph from this entry point 
modules  
* output (e.g. `dist/bundle.js`): the one concatenated output. Output is an object.   
* module: refers to imports/dependencies ; module defines what webpack should do with individual files. `module: { rules: [ {test: ...} ]}`
* loaders: apply transformations on a per-file level. E.g.: babel-loader, css-loader   
* plugins: apply transformations on the concatenated files, i.e. on the bundle. E.g.: uglify  

mode: ''   
entry: ''   
output: {}   
module: {} > rules: [] > loader/use: ./{} > options: {}    
plugins: [] . 


Also (secondary): 
* `{resolve: extensions: {...}}`: if webpack encounters a file without extension, it will try these.


NB: in `webpack.config.js`, `module` is an object in which is defined how webpack should deal with different types of modules. In the webpack sense, a module can be: an ES2015 import, an AMD require, a CommonJS require(), a CSS/SaSS/less @import, an image url in a stylesheet (url(...)) or html (<img src=...>) file. Not very intuitive but it basically means a file...      

### What order matters `webpack.config.js`?  
The loaders.  
webpack parses the "use" array from bottom to top.  
Example:
```javascript  
          { 
            loader: 'style-loader' // third 
          },
          {
            loader: 'css-loader', // second
            options: ...
          },
          {
            loader: 'postcss-loader', // post-css is applied first
            options: ...
          }
``` 

### Why call the config file `webpack.config.js`? 
Because webpack will automatically look for it.  

### What loader to use for JS files? What exactly to install? 
Babel.  
`npm install --save-dev babel-loader babel-core`: babel-loader is just the webpack hook vs babel-core is babel itself.  
Additionally, one might want to install presets, to tell babel which kind of next gen JS / language features to support: 
* `babel-preset-react` (JSX)
* `babel-preset-env` automatic transpilation depending on the environment i.e. on the features we use  

### How to make babel work? 
`.babelrc` file in the root (JSON file, just `{}`) 

### How to make new JS features work in older browsers? 
Use babel polyfill 

### What if a loader config is complicated? 
```javascript   

module.exports = {
  entry: './src/index.js',
  module: {
    rules: [
      {
        test: /\.js$/,
        loader: 'babel-loader', // just loader name
        exclude: /node_modules/ 
      },
      {
        test: /\.css$/,
        use: , // here complex config
        exclude: /node_modules/ 
      }
    ]
  }
}
``` 

### What does a webpack config file look like? 
```javascript   
module.exports =  ...  
``` 

### Which module system should webpack configs use?   
CommonJS (because node!)
=> `module.exports` , `require`

### How does a typical folder structure look like for webpack config?  
`webpack.config.js`  (using webpackMerge)  

`build-utils/`   
|  
--- `webpack.common.js`  
--- `webpack.dev.js`  
--- `webpack.prod.js`  
--- `common-paths.js`
  
### Are `webpack` and `webpack-dev-server` dev dependencies or production dependencies? 
Dev dependencies - once the app is built, no need for any of these at runtime.  
`npm i --save-dev wepback webpack-dev-server`. 

### What is the webpack loader url-loader for?  
url-loader will convert any asset url (either a path required from JS, or an asset URL in css) into a base-64 string inlined into my bundle. It's very nice for small assets, for which it's more performant to have it inlined in the bundle rather than making a new network request just for this.      

### How does webpack work with images? 
```javascript 
import MountainImage from '../../assets/mountain.jpg'; 
// ... 
<img src={MountainImage}/>
```
The build workflow will copy the file to a new destination and give a link to that file and assign it to `MountainImage`.

### Style-loader vs css-loader?  
* css-loader is just a translater which resolves imports and URLs (it parses and handles the CSS) 
* style-loader turns CSS into JS modules that inject <style> tags ; extracts the css code from files and injects it at top of HTML, to reduce the # of downloads
Workflow example: 
* with theLess loader: Turn file.less into plain CSS  
* with the CSS loader: Resolve all the imports and url(...)s in the CSS 
* with the style loader: Insert those styles into the page  (STYLE LOADER IS THE ONE WHO DOES THE INSERT JOB)

https://stackoverflow.com/questions/34039826/webpack-style-loader-vs-css-loader 

### What are plugins?   
In the config of a loader, a plugin enables to define exactly the kinds of transformations that should be applied to the file.

### What is webpack-merge for?   
It's useful to merge webpack configurations (common+dev or common+prod).  
Under the hood it's a bit like `object.assign`, but with a lot of webpack-specific functionality (regarding the order, for example).  

### What is the HtmlWebpackPlugin for? 
It creates a boilerplate HTML file that includes the bundles that webpack builds. Especially useful when leveraging long-term vendor hashing (e.g. bundle name is hashed using the chunkhash template helper), so we don't need to update manually the bundle name in index.html.

### Should you install webpack locally or globally?  
Install Globally (`npm install -g webpack`):
When installed globally, webpack can be run using webpack command from the Command prompt/Terminal window.  
Install locally in the project folder (`npm install webpack --save-dev`):
When installed locally, you need to run webpack via npm script, but it's better for dependency management.

### What is needed to require an HTML file as follows in index.js: `require('./index.html');`?  
An HTML loader (in webpack.config.js)  


### What's the benefit of wrapping the config object as the return value of a function, instead of returning it directly? 
e.g.:  
```javascript 
module.exports = function(env) {
  return commonConfig;
}
```  
Thanks to the function we can pass in arguments, such as the environment, and use them to build an appropriate config object that we then return.  



 
### Node module 'path': what do the following do?      
`path.resolve`: generates an absolute path  
`path.join(__dirname, 'dist')`: returns the correct file path of currentDirectory/dist.   
`path.resolve(__dirname, "../")`: returns the correct file path of parentDirectory/dist.    
NB:  
* path is a default node module, comes with node (no need for explicit installs if node is installed)   
* `__dirname` is a special variable made available by node, so available to webpack 

### Should the output be named dist or build?  
tbd  
`dist` for dev server build   
`build` for actual prod build 

### How to configure CSS modules? 
In the config of css-loader.  

### Which loader to use for images? 
If the file size is below the specified limit (e.g. 8KB): url-loader   
If the file size is above the specified limit: file-loader (which just copies the file to the output folder as is, and replaces the reference everywhere) 

### Name some plugins you think are very important and helpful
* CommonsChunkPlugin - creates a separate file (known as a chunk), consisting of common modules shared between multiple entry points.
* DefinePlugin - allows to create global constants which can be configured at compile time. So, makes some environment variables available to the JS code, for example:
    // if (process.env.NODE_ENV === 'production') { ... }.
* HtmlWebpackPlugin - simplifies creation of HTML files to serve your webpack bundles.
* ExtractTextWebpackPlugin - Extract text from a bundle, or bundles, into a separate file.
* CompressionWebpackPlugin - Prepare compressed versions of assets to serve them with Content-Encoding.



