### Yarn vs npm: what's the difference?
Yarn was developed by Facebook in attempt to resolve some of npm’s shortcomings. Yarn isn’t technically a replacement for npm since it relies on modules from the npm registry. Think of Yarn as a new installer that still relies upon the same npm structure, and makes the same packages available. Yarn introduced a yarn.lock feature for deterministic dependency installs (just like with an npm shrinkwrap file, but in npm this wasn't automatic and required maintenance). Then with the release of npm 5, package-lock.json was added also to npm. 
Also: yarn sends package usage information to Facebook. Yarn was much faster than npm untill npm 5 eleased in '17 (and st ill a little faster after that).

### Yarn vs npm: how to add a package?
`yarn add` vs `npm install`

### Should I put yarn.lock in .gitignore, or should I push it to the shared repo?
Push it. That's the whole point. 
When other people use Yarn, the yarn.lock file will ensure that they get precisely the same dependencies as you have. 

### npm scripts trick?   
```javascript  
npm start   
npm run build // run can be omitted only with start
```