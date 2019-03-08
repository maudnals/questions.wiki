### ES6 modules: what's the import/export syntax for default?
file `X.js`:  
```javascript  
export default X; 
```  
// whenever import is called on that file, the export will be X.  
file `Y.js`:   
```javascript 
import a from './path/to/X'
```  
// a is the name given in Y for the default export of X. i.e., a will be X. Generally, to make it simpler/more readable:   
```javascript
import X from './path/to/X' 
``` 

Beware:  
`import { X } from './path/to/X';` // This will break since this {} syntax is for **named** exports.    

### CommonJS (node) modules vs ES6 modules: syntax diff?
CommonJS (node): `module.exports` , `require`   
ES6: `import x from '...'`, `import {x} from '...'`, `export`, `export default`.   

### Why do we need modules and history about them?
https://medium.freecodecamp.org/javascript-modules-a-beginner-s-guide-783f7d7a5fcc
