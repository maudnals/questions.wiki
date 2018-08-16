
Question: is the buod action donw first and then the files uploaded onto the prod server? Or will the build action be run on the prod server on the fly?  



### What to keep in mind when importing assets such as img? 
Static path won't work since webpack will bundle our assets and output them in one single folder. Should add a variable that will be dynamically resolved.  

### What is the react-scripts package?
It exposes the whole build workflow.

### How can I manage my build config myself? 
run eject: `yarn eject` . 

### What happens after running eject? 
I don't have just a package json file anymore, there's also a config folder with the webpack configs.

### What's the prod config really for?  
* webpack dev config: define how the build for dev will be done. In development, we want strong source mapping and a localhost server with live reloading or hot module replacement.
* webpack prod config: define how the build for prod will be done. In production, our goals shift to a focus on minified bundles, lighter weight source maps, and optimized assets to improve load time.

### How to use sass in a create-react-app project? 
* Eject 
* Install as an npm **dev** dependency  
* Edit the webpack dev config: Add a new rule as `test: /\.scss$/` before the existing css block, so the project still works with both. Before is important, since order matters in webpack config. 