### What to keep in mind when importing assets such as img? 
Static path won't work since webpack will bundle our assets and output them in one single folder. Should add a variable that will be dynamically resolved.  

### What is the react-scripts package?
It exposes the whole build workflow.

### How can one manage my build config myself? 
run eject: `yarn eject` . 

### What happens after running eject? 
It's not just a package json file anymore, there's also a config folder with the webpack configs.

### What's the prod config really for?  
* webpack dev config: define how the build for dev will be done. In development, we want strong source mapping and a localhost server with live reloading or hot module replacement.
* webpack prod config: define how the build for prod will be done. In production, our goals shift to a focus on minified bundles, lighter weight source maps, and optimized assets to improve load time.

Question: is the buod action donw first and then the files uploaded onto the prod server? Or will the build action be run on the prod server on the fly?  

### index.html vs .js vs where are scripts included? 

### How to use sass in a create react app project? 
* Eject 
* Install as an npm **dev** dependency  
* Edit the webpack dev config: Add a new rule as `test: /\.scss$/` before the existing css block, so the project still works with both. Before is important, since order matters in webpack config. 

### Webpack: style-loader vs css-loader?  
CSS loader is just a translater which resolves imports and URLs. 
Style loader turns CSS into JS modules that inject <style> tags.
Workflow example: 
* with theLess loader: Turn file.less into plain CSS  
* with the CSS loader: Resolve all the imports and url(...)s in the CSS 
* with the style loader: Insert those styles into the page  (STYLE LOADER IS THE ONE WHO DOES THE INSERT JOB)

https://stackoverflow.com/questions/34039826/webpack-style-loader-vs-css-loader