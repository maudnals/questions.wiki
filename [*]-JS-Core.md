# Data flow approaches

* Long-lived view: data flow is harder to reason about
* Reactive style: regenerate entire view from data (that's what one-way data flow means) = "reactive data flow": simpler for devs but harder for framework devs

# Spread and Rest

### `spread` 
Shorthand for `Object.assign`.
Only consider own (= not inherited) enumerable properties.  

### `rest`
The rest **PARAMETER** syntax allows us to represent an indefinite number of arguments as an array.  
```javascript  
function(...args) {
   args.map()...
}
``` 
### `rest` PARAMETER vs `spread` OPERATOR

# Objects: cookbook

### Define object methods
!! Don't use arrow function for object methods. 
If we do: the object method will have the same this as its enclosing function. But the enclosing function is no function at all i.e. the global function (called just like that, standalone - so its `this`
is the global object!!) i.e.: "Window" in a browser (and an empty object {} in node).  
Instead, we want the object's this to refer to x when methods are called as such: `x.meth()`.  

```javascript
const obj1 = { name: "maud", printName: () => { console.log(this.name)}}
obj1.printName() // undefined because this=window
const obj2 = { name: "maud", printName: function(){ console.log(this.name)}}
obj2.printName() // maud because this=obj2
``` 

NB: for an ES6 class it's ok, though, but it's not great; see why below in the "ES6 classes" paragraph.

### Check for objects equality
`JSON.stringify` (won't work if functions or undefineds)

### Conditionally add a member to an object
```javascript
const a = {
   ...(someCondition? {b: 5}: {} )
}
```

### Filter out undefined values out of an object
```javascript
Object.keys(obj).reduce((acc, c) => ({...acc, ...(obj[c] === undefined ? {} : {[c]: obj[c]} ) }), {})
```

### Destructure an object and rename simultaneously?
```javascript 
const { item: prevItem } = prevProps;
```


# Objects: mutability and copy

### Object freeze

```javascript
const obj1 = {name: "banana"}
obj1.name = "orange" // ok
obj1 = {name: "orange"} // TypeError: Assignment to constant variable

const obj2 = Object.freeze({name: "banana"})
obj2.name = "orange" // ok no throw, but actually unchanged
```

### Shallow vs deep copy

#### What is a shallow vs a deep object copy
It has nothing to do with the levels of nesting - they will always be copied.
Instead, it has to do with how external objects are copied:
 
* by **REFERENCE** for **SHALLOW** copy; // that's why it's called shallow, since it's not really a copy
* by **VALUE** for **DEEP** copy.

<p align="center">
<img width="520" src="https://user-images.githubusercontent.com/9762897/65487216-b094f400-dea6-11e9-8fd0-af6e21ba60de.png">   
  	<div align="center"><sub><sup>Src: https://medium.com/@gamshan001/javascript-deep-copy-for-array-and-object-97e3d4bc401a</sup></sub></div> 
</p>

```javascript
// SHALLOW COPY

// aside: note that we can edit externalObj even though it's a `const`, since we haven't called `Object.freeze` on it.
const externalObj = {color: "red"};
const obj = {prop1: 1, prop2: externalObj};
const shallowCopy = {...obj};

externalObj.color = "blue";
// shallowCopy.prop2.color also becomes `blue`! because `externalObj` was copied by REFERENCE.
```

```javascript
// DEEP COPY

// aside: note that we can edit externalObj even though it's a `const`, since we haven't called `Object.freeze` on it.
const externalObj = {color: "red"};
const obj = {prop1: 1, prop2: externalObj};
const deepCopy = JSON.parse(JSON.stringify(obj)); // ⚠️ works ONLY if we don't need to clone functions nor `undefined` values. JSON will ignore all functions and undefined values, so they won't be in the clone!!!

externalObj.color = "blue";
// deepCopy.prop2.color remains `red`! because `externalObj` was copied by VALUE.
```

Example inspired from: https://flaviocopes.com/how-to-clone-javascript-object/ 

#### How to **shallow** copy? 
* spread operator `{...}`. Note 1: the spread operator will spread all **enumerable**, **own** properties of one object to another object. Aka the prototype chain won't be consulted. Note 2: spread's best use cases are shallow copy and merging objects. 
* Object.assign: `const copyObj = Object.assign({}, originalObj)`;

What is an enumerable (`isPropertyEnumerable`), own property (`hasOwnProperty`)? 
* enumerable: in general all properties by default, except **symbols** or properties explicitly declared as **not** enumerable. 
* own properties: all own properties except these that are inherited (coming from __proto__ or anywhere up the prototype chain).

```
const obj = {a: 1}; 
// {prop1: "hi", __proto__: {..., toString: ...}}

obj.hasOwnProperty('prop1')); // true
obj.hasOwnProperty('toString')); // false
```

--> see https://developer.mozilla.org/en-US/docs/Web/JavaScript/Enumerability_and_ownership_of_properties and ++++ https://developer.mozilla.org/en-US/docs/Web/JavaScript/Enumerability_and_ownership_of_properties#Detection_Table and https://codeburst.io/master-javascripts-object-spread-operator-3803430e99aa 

#### How to **deep** copy?
* Option 1: `JSON.parse(JSON.stringify(obj2))` !!! ONLY for enumerable properties (NO functions, also not `undefined`). See official MDN doc: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign#Deep_Clone
* Option 2: lodash (`cloneDeep`) 
* Option 3: native JS: 
```javascript
function deepClone(obj) {
  if (!obj) {
    return obj;
  }
  let clone = Array.isArray(obj) ? [] : {};
  for (const k in obj) {
    v = obj[k];
    clone[k] = (v === null) ? null : (typeof v === "object") ? deepClone(v) : v // because typeof null is object
  }
  return clone;
}
```

Src: https://stackoverflow.com/questions/4459928/how-to-deep-clone-in-javascript 

#### Why is shallow copy the default? 
Because it's more efficient memory-wise. JS is garbage-collected so memory savings are always welcome.

# JSON  
### Def 
JSON = JavaScript Object Notation  
JSON is a **text format used for serializing elements**, aka share data between clients and servers. (Serialization is the process of turning an object in memory into a stream of bytes so you can do stuff like store it on disk or send it over the network. Deserialization is the reverse process: turning a stream of bytes into an object in memory).    
 
JSON comes from JS but is widely used across other languages. Compact and readable => great alternative to XML.

JSON looks like JS object literal syntax (but it's distinct from it: some JS is **not** JSON).  

JSON exists as a string. Usage flow: 
* When transmit data across a network: use JSON since it's a string 
* When need to access this data: convert to a native JS object

### JSON methods

JS provides a global JSON object that has methods available for converting between JS and JSON.   
* `JSON.stringify()`: JS --> JSON string
```javascript 
const obj = {name: "Maud", age: 133};
const x = JSON.stringify(obj); // `{"name":"Maud","age":133}`
```
* `JSON.parse()` (= read): JSON string --> JS. Possibly throws `SyntaxError`.   
```javascript 
JSON.parse(x); // {name: "Maud", age: 133}
```

### JSON object vs JS objects
  
* Keys: any valid string, must be **quoted** // unlike JS
* Values: strings, numbers, boolean, null, objects, arrays aka can be easily nested. 
  * **No functions**: JSON is purely a data format. // unlike JS
  * No `NaN`, no `Infinity`, no `undefined` // unlike JS
* No trailing commas // unlike JS
  
NB: a single string or number is a valid JSON object.  

Sources: https://medium.com/techtrument/javascript-object-vs-json-117965ea3dea, https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON, https://medium.com/techtrument/javascript-object-vs-json-117965ea3dea

### Flavors
  
JSON string: ""  

# Objects: OOP 

### Object.create vs Object.assign  
`Object.create(proto)` // usually one argument. Creates a new object, using an existing object as the prototype of the newly created object.   

`Object.assign({}, ...)` 
`Object.assign(Object.create(proto), ...)`

### Objects tour
1. Where everything begins: object literals
2. To create similar objects: factory function (Object.assign())
3. To create similar objects that share the same prototype to save memory ("prototype delegation"):
   * A. function constructor(deprecated)
   * B. `Object.assign(Object.create(proto), {...})`. Optionally together with a factory function.
   * C. ES6 class
4. To make objects reusable: composition  
   * A. if need a shared prototype: do like 3, and optionally separate functions as traits: 
```javascript 
  function createCharacter(name, age) {
    const proto = ...
    return Object.assign(Object.create(proto), {
      name,
      age
    });
  }
  function createPaladin(name, age) {
    return Object.assign(createCharacter(name, age), {
      aura: 100,
      cast: cast, // cast is separate, as a trait
      stamina: 100,
      fight: fight
    });
  }
```

   * B. if no need for a shared prototype:
```javascript  
  const fight = function() {
    this.stamina--;
  };
  const cast = ... // same

  function createPaladin(name) {
    return Object.assign(
      {},
      {
        name: name,
        health: 100
      },
      {
        stamina: 100,
        fight: fight
      },
       ...
    );
  }
```
   * C. mixins: a function taking a superclass as input and outputing a subclass extending that superclass.
```javascript 

  class Character {
    constructor(name) {
      Object.assign(this, {
        health: 100,
        name
      });
    }
    sayHi() {
      console.log(`${this.name} says hi`);
    }
  }

  const FighterMixin = Base =>
    class extends Base {
      fight() {
        console.log(`${this.name} is fighting`);
        this.stamina--;
      }
    };

  const MageMixin = Base =>
    class extends Base {
      cast() {
        console.log(`${this.name} is casting a spell`);
        this.aura--;
      }
    };

  class Paladin extends FighterMixin(MageMixin(Character)) {
    constructor(name) {
      super();
      this.name = name;
      this.stamina = 100;
      this.aura = 100;
    }
  }
```
 

### What's the problem with classical inheritance?
 
1) It requires us to predict the future.
```javascript
class Character:
- ppty name
- ppty health

class Fighter extends Character (super(name)):
- ppty stamina
- method fight()

class Mage extends Character (super(name)):
- ppty aura
- method cast()

// OK, now we need a Paladin, who can both cast and fight.
:(
```

2) It makes us create artificial connections 

3) Gorilla-Banana Problem 
```javascript 
Person < Actor < Improvisator < Referee
```

# Booleans

### What does `true && "hi"` return? 
"hi"

### Rewrite
When output must be FALSE when ONE of them is TRUE, use &&:
```javascript 
public: willBotBeSwitchedToPrivate ? false : isBotPublic // bad
public: isBotPublic && !willBotBeSwitchedToPrivate // good  

canCreatePublicBot ? true : displayUnavailableOptions // bad
canCreatePublicBot || displayUnavailableOptions // good
```

# Variables and scope 

### `let` vs `var`?
* `var` is function scope 
* `let` and `const` are block scope (curly brackets)

### `let` vs `var` in a `for` loop?   
```javascript 
for (var i...
```
* Variables declared with `var` are NOT local to the loop, i.e. they are in the same scope the for loop is in.  
* Variables declared with `let` are LOCAL to the statement is there are actually several "i".   

### Shadowing ?
todo 

# Error types 

* ReferenceError  
Example:  
```javascript  
myFunc();   
const myFunc = () => ...;   
// ReferenceError: myFunc is not defined 
```
* TypeError 
```javascript  
const a = 4;
a = 5;  
// TypeError: Assignment to constant variable
``` 

* SyntaxError	A syntax error has occurred

And others like range

# Iterators/Loops
   
* If order matters => use good old for loop; otherwise: anything else.   
* `forEach` is only for arrays 
* `for.. of` is only for special objects  
* Would be for: see later

++++++ see https://developer.mozilla.org/en-US/docs/Web/JavaScript/Enumerability_and_ownership_of_properties#Detection_Table for differences between enumerators 
for loop

### Loop over keys  

* Array: N/A
* Objects: 
```javascript 
Object.keys(o).forEach() or .map(); // NO __proto__ ppties 
for (let k in obj) // YES __proto__ own enumerable ppties ; nothing special for a basic obj, but some more stuff for a Class-created obj and similar. 
```
Reminder:  
const p3 = Object.assign**(**Object.create(proto), {name: "maud"}**)**;  

But also only for ITERABLE objects (i.e. specials: **Strings, Maps, Sets**):  
* `for .. of`  


### Loop over values
* Array: 
```
for .. of // OK will return if `return`
for loop // OK will return if `return`
arr.forEach() // ! doesn't return 
```
* Objects:  
```
for loop
Object.values(obj).forEach()  
```

### Loop over both
   
* Array: N/A
* Objects: 
```javascript 
Object.entries(o).forEach(([k, v])) or .map();  // NO __proto__ ppties 
```

### String, Set, Map
  
forEach gives VALUES. for..of is for ENTRIES.
* for loop 
* String: `for.. of` or for loop  !! NO forEach
* Set: `forEach` or `for.. of` or for loop
* Map: `forEach` (value) or `for... of` ([key, value]) !! NO Object.entries

## foreach vs. ... vs each vs .........
todo

### When to use for vs. while?

* for loop: if I KNOW the NUMBER OF ITERATIONS and/or INCREMENTING variable (e.g. for array indexes)
* while loop: if I don't know the number of iterations

### How to do something at least once?
```javascript
do
{
    //Some code here
}
while(!done);
```
(vs
while(!done)
{
    //Some code goes here
})

# Types

### What are the two big types in JS? 
* Primitive types: passed by value // null, undefined, Boolean, Number, String, Symbol
* Reference types pointer in memory, passed by reference // array, objects

### What is a potential pitfall with using `typeof bar === "object"` to determine if bar is an object? How can this pitfall be avoided?
`null` is an object too.   
To avoid:  
 `typeof bar === "object" && bar`

# Math

### What does Math.random() return?
A number between 0 and 1 

### How to get a random number between two values?
```javascript 
min + Math.random() * (max - min); 
```

### How to compute the min/max of an array of numbers?
`Math.min(...array1));` 

# Strings   

### Methods
* substring(indexStart[, indexEnd]) i.e. like array slice (substr is legacy) 
* includes
* indexOf
* endsWith()
* lastIndexOf
* search(regex) 

### How to get all letters from a string separately?  
`.split('')` = array
Then  
`.join('')`

# Regex basics
todo

# Arrays
### List some array functions and these that mutate
map, filter, reduce  
find, findIndex  
slice: return a portion of an existing array (or the full array)  
**splice**: adds/removes elements from an array   
concat `array1.concat(array2)` 

⚠️ Mutators:  
pop (also returns the last element) , push (returns new length), shift (returns new length), unshift (also returns the first element)  
**splice**    
**sort**  
**reverse**  

### How to use splice and slice? What's the diff?     

**Slice:**  
* non mutative
* `startIndex, endIndex` with lastIndex = endIndex-1
* Example: 
```javascript 
const animals = ['ant', 'bison', 'camel', 'duck'];  
console.log(animals.slice(1, 3)); --> ["bison", "camel"];   
// Item of the startIndex is kept vs item of the last index is OUT! `end - start = newArr length`. e.g. animals.slice(0, animals.length) is like animals
```

**Splice:** 
* MUTATIVE
* `start, deleteCount, itemsToInsert` 
* SPLICE CAN BE USED FOR INSERTION, example: 
```javascript 
var myFish = ['angel', 'clown', 'mandarin', 'sturgeon'];
var removed = myFish.splice(2, 0, 'drum', 'guitar');
``` 
```javascript
splice(start, deleteCount?) 
``` 
WARNING SPLICE IS MUTATIVE. ALSO, IT RETURNS THE ELEMENT THAT HAS BEEN REMOVED!!!!   


### How to edit one element in an array? 
Need to set it manually.   
```javascript
    const newPerson = {
      ...this.state.persons[index], 
      name: e.target.value
    };
    const persons = [...this.state.persons];
    persons[index] = newPerson;

    this.setState({
      persons: persons
    });
``` 

### How to merge two arrays?
Use spread `...` (or `concat()`). Both are NOT MUTATIVE.

### How to transform arguments into an array? 
  ```javascript 
myFunc(...args) { // rest (!== spread)
    return args.sort();
}
```
(Old: var [a] = Array.from(arguments))

# Objects and arrays: shared methods

### How to safely copy an array (or an object)?  
Use spread `...` (or `slice()`).

### How to transform an array into an object?   
2 ways:  
**Spread syntax**
  ```javascript 
x = [1,2,3]
{...x} // {0: 1, 1: 2, 2: 3}
```  
**Object.assign**  
  ```javascript 
Object.assign({}, ['a', 'b', 'c']) 
```  
Spread is static vs assign is dynamic. 
Using object spread, `null` values are silently spread to nothing. 

### Take a subarray? 
Immutable: slice() 

### How to remove an item from an array?  
* Mutative:   
Use `arr.splice(itemIndex, 1)`.  
!!! Splice is mutative and retunms the removed element! So just call it, don't use its return value.   
 * Immutable approach:   
Copy the array first with `arrCopy = [...arr]`. (or `arrCopy = arr.slice()`)  

### Useful array/object methods (esp.for react)?   
* `Object.entries(obj)`  
* `Object.keys(obj)`  
* `.map((item, index) => {})`  
* `.reduce((accumulator, currentItem) => {}, startValue)` ! the reducer should return something! 

### How to access the index in a map function?
`map(x, index)`: index comes out of the box

# ES6 classes  

### How to avoid multiple `this.x` in a class constructor? 
```javascript
class Person {
    constructor(name, age) {
        Object.assign(this, { name, age });
    }
}
``` 

### What's a static method?  
It's available only on the class, not on its instances. 
```javascript
class Animal {
    feet = 4;
    constructor(name) {
        this.name = name;
    }
    static jump() {
        console.log("jump", this); // only available on Animal, not on the instances
    }
	walk() {
        console.log("walk", this); // (at runtime, this = instance)
    }
}
```    

So... what is it good for?    
It's just a namespace.   
```javascript 
Math.round() // static method.
Object.keys() // also a static method
// Using const math = new Math(); return math.round(value); would be annoying;
``` 

### Class methods
Src: https://medium.com/@charpeni/arrow-functions-in-class-properties-might-not-be-as-great-as-we-think-3b3551c440b1 and https://javascriptweblog.wordpress.com/2015/11/02/of-classes-and-arrow-functions-a-cautionary-tale/

Arrow functions in class properties seem useful because they autobind. 
No need to bind manually (by adding `this.handleClick = this.handleClick.bind(this)` in the constructor or by using an arrow function).

```javascript
class ComponentA extends Component {
  handleClick = () => {
    // ...
  }
  render() {
    // ...
  }
}
```

BUT:
Arrow functions aren’t methods, they’re anonymous function expressions.
So the only way to add them to a class is by assignment to a property. 
And ES classes handle methods and properties in entirely different ways:
* Methods get added to the class’s prototype which is where we want them — it means they’re only defined once, instead of once per instance. 
* By contrast, class property syntax is just sugar for assigning the same properties to every instance.
This is what it looks like:
```javascript
class A {
  constructor() {
    this.counter = 0;
    this.handleClick = () => {
      this.counter++;
    };
  }
  
  render() {
  }
}
```
See below the difference in prototype between p1 and p2:
<img width="363" alt="Screenshot 2020-01-06 at 07 59 55" src="https://user-images.githubusercontent.com/9762897/71804931-c779e380-305c-11ea-9b2d-ba9d3cac285d.png">


==> Pitfalls of arrow function:
* Arrow functions in class properties won’t be in the prototype --> it's less memory efficient
* We can’t call them with super (for the reason above)
* Arrow functions in class properties are much slower than bound functions, and both are much slower than usual functions.

Also note that binding is not that painful, since we only need to bind a method if we’re going to pass it around. 

### Prototype vs __proto__?  
https://hackernoon.com/understand-nodejs-javascript-object-inheritance-proto-prototype-class-9bd951700b29   

* `prototype`: property only available on Function objects. It's what is used when calling `new`, and it defines what methods and ppties the newly created object will have. 
* `__proto__`: is what is used in the prototype lookup chain. 

```javascript 
class Animal {
    grow() {
        console.log("grow");
    }
} 
const animal = new Animal();
animal.__proto__ ; // { constructor: class Animal, grow: function grow, __proto__: object }
Animal.prototype ; // { constructor: class Animal, grow: function grow, __proto__: object }
```

<img width="288" alt="Screenshot 2020-01-06 at 08 00 25" src="https://user-images.githubusercontent.com/9762897/71804413-466e1c80-305b-11ea-897a-a0974912c726.png">


### Class "inheritance"  
* methods are inherited 
* static methods are inherited  

```javascript 
class Animal {
    name = "animal";
	static eat() {
        console.log("eat");
    }
	grow() {
        console.log("grow");
    }
} 
class Mammal extends Animal {
    feed() {
        console.log("feed")
    }
}
const mammal = new Mammal();
mammal.grow(); // "grow"
Animal.eat(); // "eat"
Mammal.eat(); // "eat"
``` 
* in the derived class, `super` needs to be called before referring to `this`  
```javascript 
class Insect extends Animal {
    constructor(nbFeet) {
        this.nbFeet = nbFeet;
    }
}
// ok... silence. BUT: 
const insect = new Insect(); // Uncaught ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor 
```

### How to define ppties and methods? 
Ppties can be directly defined in the class body (instead of in the constructor).  
Methods can be defined as function syntax, or as variables arrow functions.  

### ES6 class: what's the diff between methods as f expressions and methods as f declarations?
NB: usually in ES6 classes, methods as f expressions are arrow functions.
```javascript
class Animal {
    feet = 4;
    constructor(name) {
        this.name = name;
    }
    static jump() {
        console.log("jump", this); // only available on Animal, not on the instances
    }
	walk() {
        console.log("walk", this); // (at runtime, this = instance) Will be in the prototype, so will be shared across all instances (this concept is different than static methods, attention).
    }
	swim = () => {
        console.log("swim", this); // (at runtime, this = instance => no problem like for the objects!!) ATTENTION: under the hood, this creates our arrow function in a PROPERTY. So `swim` will be moved in the constructor (such as an instance property), and WON'T BE IN THE PROTOTYPE. So the method will NOT be SHARED. So it will be havier in memory
    }
}
```

```javascript 
class C {
    constructor(name) {
        this.name = name;
    }
    f1() {
        console.log(this);
    }
    f2 = () => {
        console.log(this);
    }
}
const c = new C("c");
c.f1() // C {f2: ƒ, name: "c"}
c.f2() // C {f2: ƒ, name: "c"}
```



NB: there is no reason to use `function` for methods definition.

### Strict mode and classes?  
```javascript
var Infinity = 5; // OK in non-strict mode
```

The body of a class is executed in strict mode, i.e.: 
* code written here is subject to stricter syntax for increased performance 
* some otherwise silent errors will be thrown 
* certain keywords are reserved for future versions of ECMAScript.

# Functions

### function declaration vs function expression  
```javascript 
// Function declaration
function add(num1, num2) {
	return num1 + num2;
}

// Function expression
const add = function (num1, num2) {
	return num1 + num2;
};
``` 
Difference: the second one won't get hoisted.

### Arrow function: `this` in arrow function
`this` in arrow function is the same as the `this` in the **LEXICALLY enclosing function**, i.e. at write time.  
With normal functions and prior to arrow functions, this depended on how the function was called!  
```javascript 
function makeObj() {
            const obj = {
            name: "maud",
            sayName: () => { console.log(this); console.log(this.name);}
        };
        return obj;
    } 
const obj1 = makeObj(); 
obj1.sayName(); // Window, undefined  


const myThis = {id: "this"};   
const makeObj2 = makeObj.bind(myThis);  
const obj2 = makeObj2(); 
obj2.sayName(); // {id: "this"}, undefined  
``` 

### Arrow function gotchas 
* In objects: see object paragraph
* Event handlers  
```
function clickHandler_normal(){ console.log(this); };
const clickHandler_arrow = () => { console.log(this); };

buttonNormal.onClick = clickHandler_normal;
// on click: console logs actual button element 

buttonArrow.onClick = clickHandler_arrow;
// on click: console logs Window 
```
* Hoisting: arrow function expressions are not hoisted, i.e. they'll be undefined if they're called before being defined. 
```javascript 
const x = canvasToCanvasData(xxx); 
const canvasToCanvasData = canvas =>
...
``` 
`// canvasToCanvasData is not a function`
Because ES6 function expressions are not hoisted.  
Fix: Either transform `canvasToCanvasData` into a classical function, or move it to the top of the file. 

### What happens when writing an arrow function on one line (or at least the opening parenthesis on the same line)?
The return statement can be omitted. But an object is returned it must be wrapped in `()`.

### IIFE: why?

Why not just use a JS object to have a module? 
- We don't want to expose everything. And in order to have some public and some private stuff, we need a closure. So we need a function, that will return only the exposed stuff. 
- AND we want it to be called immediately so that the module is instantiated (that's what the function returns).

So that's why we need IIFEs.

### Closure

A closure is a stateful function.

### Closure use cases?
 
* Async IO: when I get this piece of data loaded, being able to process it in the same environment as when you made the original non-blocking call is essential.

* Function factory 
```javascript
function prefix(prefix) {
    return (str) => `${prefix}${str}`
}
const prefix_Mr = prefix("Mr"); 
prefix_Mr("Maud");
```  
* Namespacing  
```javascript 
var dwightSalary = (function() {
    var salary = 60000;
    function changeBy(amount) {
        salary += amount;
    }
    return {
        raise: function() {
            changeBy(5000);
        },
        lower: function() {
            changeBy(-5000);
        },
        currentAmount: function() {
            return salary;
        }
    }; 
})();
```

Src: https://medium.com/@dis_is_patrick/practical-uses-for-closures-c65640ae7304 


### Bind function 

    this.distanceUnit$ = this._stompService.subscribe(topics.TOPIC_ADMIN)
      .pipe(filter(this.isConfigMsg))
      .pipe(map((msg) => {
        const ppty = JSON.parse(`${msg.body}`).values.filter(v => {
          return (v.name === "distance_unit");
        })[0].value;
        return ppty;
      })); 
 
Better:

    this.distanceUnit$ = this._stompService.subscribe(topics.TOPIC_ADMIN)
      .pipe(filter(this.isConfigMsg))
      .pipe(map(this.getPptyValue.bind(this, "distance_unit")));


  private getPptyValue(pptyName, msg) {
    const ppty = JSON.parse(`${msg.body}`).values.filter(v => {
      return (v.name === pptyName);
    })[0].value;
    return ppty;
  }

### `.call` vs `.apply` vs `bind` vs ES6 arrow function?

* `call` and `apply` CALL a function. With call() you pass arguments individually and apply() as an argument array
apply(): calls a function with a given this value, and arguments provided as an array (or an array-like object).
Call is the same, but arguments are provided as comma separated.
Use call/apply when: need to provide additional arguments, or change the this value, without calling the function.
  
* `bind` CREATES a new function - that, when called, has its `this` keyword set to the provided value, with a given sequence of arguments preceding any that were provided when the new function is called.
Use bind when: need to provide additional arguments, or change the this value, without calling the function.
For example, when needing to provide a special callback for map.

Use cases:  
* To modify the value of `this`: use call or apply or bind 
* To pass a different set of params OR some params, some of which are always the same: use an ES6 function. 
* To curry: use bind() or ES6. 
Function currying: create a copy of a function, but with some preset parameters.
Here we don't care so much about bind's "this" feature, more about how a new copy is created.

```javascript 
function multiply(a, b) {
  return a*b;
}
const multiplyByTwo = multiply.bind(this, 2);
const multiplyBy2_arrow = (x) => multiply(2, x);
```

### React debate: arrow functions vs bind()

* Usual functions are defined in the prototype and will be shared across all instances. If we have a list of N components, these components will share the same method. So, if our components get clicked we still call our method N times, but it will call the same prototype. As we’re calling the same method multiple times across the prototype, the JavaScript engine can optimize it.
* On the other hand, for the arrow functions in class properties, if we’re creating N components, these N components will also create N functions. Remember what we’ve seen in the transpiled version, class properties are initialized in the constructor. Which means if we click on N components, N different functions will be called.  

Double-trouble with arrow function: 
* more memory use 
* no compiler optimization.  

Sumup: 
* The initialization of arrow functions in class properties are transpiled into the constructor.
* Arrow functions in class properties won’t be in the prototype and we can’t call them with super.
* Arrow functions in class properties are much slower than bound functions, and both are much slower than usual function.  

### Why must use bind() or arrow functions in React?

In React, event handlers need to be bound to the current class Component so that the handler can call other class methods.

### curry

Transform a function that takes multiple arguments into a sequence of functions, each with a single argument. 
Currying is related to, but not the same as, partial application.


### Class desugar 
Todo https://medium.com/@charpeni/arrow-functions-in-class-properties-might-not-be-as-great-as-we-think-3b3551c440b1  

```javascript 
class Animal {
    constructor(name) {
        this.name = name;
    }
    jump() {
        console.log(`${this.name} is jumping`);
    }
}  
// ES5 equivalent:
function Animal_f(name) {
    this.name = name;
}
Animal_f.prototype.jump = function() {
    console.log(`${this.name} is jumping`);
}

```


# Misc syntax

### How to fix a 2.000001?   
Use `toFixed(2)`.  

### What's the switch syntax like?   
  ```javascript 
switch(...) {
    case ():
      ...
      break;
  } 
```

### What is break for?
The optional break statement associated with each case label ensures that the program breaks out of switch once the matched statement is executed and continues execution at the statement following switch. If break is omitted, the program continues execution at the next statement in the switch statement.


### What to be careful about in a switch statement?
Variables are not scoped to the case.

### How to properly return?

  ```javascript 
function getFirstBlockOfColor(blocks, color) {
    let firstBlockOfColor = null;
    for (var i=0 ; i < blocks.length ; i++) {
      if (blocks[i].color === color) {
        firstBlockOfColor = blocks[i];
        return; // won't return an error but function will return nothing! The correct way is `return firstBlockOfColor; Otherwise a simple return is just void. 
      }
    }
  } 
``` 

# Side effect

# Typical side effect problem

```
_postComment() {
 this._updateUI();
 this._updateData();
}

_updateUI() {
 // Update button state
 this.buttonState = "idle-success";
 // Add comment to list
 const newComment = {
 "author": `${this.profile.firstName} ${this.profile.lastName}`,
...
        };
 // Clone array to notify change (new reference)
 this.comments = this.comments.slice();
 // Empty field
 this.$.commentInput.value = ""; 
}

 _updateData() {
 const newComment = { "author": "", "message": this.$.commentInput.value };
...
 this.$.postCommentRequest.generateRequest();
}
```

The field is emptied before sending the request!


# Async JS 

Up until recently (ES6), JavaScript itself has actually never had any direct notion of asynchrony built into it.
A JS engine doesn't run in isolation , but in a hosting environent 
The JS engine is an **on-demand execution environment**: it runs JS snippets when asked to by the event loop, provided by the hosting environment (web browser, node, ...)
So it's this surrounding environment that has always scheduled "events" (JS code executions).

Your program is generally broken up into lots of small chunks, which happen one after the other in the event loop queue. And technically, other events not related directly to your program can be interleaved within the queue as well.

Note: We mentioned "up until recently" in relation to ES6 changing the nature of where the event loop queue is managed: ES6 now specifies how the event loop works, which means technically it's within the purview of the JS engine, rather than just the hosting environment. One main reason for this change is the introduction of ES6 Promises,because they require the ability to have direct, fine-grained control over scheduling operations on the event loop queue (see the discussion of setTimeout(..0) in the "Cooperation" section).

Also: What is async? What is single-threaded? How can JS be both? Why is async good?
(Because it's non-blocking.)

JavaScript is single-threaded, so: any long-running work has to happen asynchronously for your app to remain responsive - otherwise it would block and your browser would freeze.

Async things: Waiting for user input, requesting data from a database or file system, sending data across the network and waiting for a response, or performing a repeated task at a fixed interval of time (like animation)

### Async 
= the relationship between now and later 

### Parallel  
= things are able to occur at the same instant on separate processors or cores.
E.g. multi-threaded programming would be if  we had  cooperating event loops in separate threads. Threaded programming is very tricky (must avoid nondeterminism,  due to parallel access and changes to shared memory)
E.g. single-threaded like an event loop: it breaks its work into tasks and executes them sequentially.

### Concurrency  
when two or more "processes" are executing simultaneously over the same period, regardless of whether their individual constituent operations happen in parallel or not. It's task-level parallelism, as opposed to operation-level parallelism (separate-processor threads).  
E.g. the single-threaded event loop: 
Let's imagine a site that displays a list of status updates (like a social network news feed) that progressively loads as the user scrolls down the list. To make such a feature work correctly, (at least) two separate "processes" will need to be executing simultaneously (i.e., during the same window of time, but not necessarily at the same instant).
"Process 1" and "Process 2" run concurrently (task-level parallel), but their individual events run sequentially on the event loop queue.

### Run-to-Completion 
Because of JavaScript's single-threading, once the code inside a function starts running, the entirety of its code will finish before any other code can run.
Generators are functions that don't have a run to completion behavior.

### Race condition 
Two outcomes from the same code - e.g. callbacks from two different ajax calls mute the same data but differently.
Like parallelism (threads), this also creates nondeterminism, but it's at the function (event) ordering level (rather than at the statement ordering level as it is with threads). 
So it's more deterministic than threads.

### Jobs 
a new concept layered on top of the event loop queue, that enables fine-grained control over the event loop and the asynchronous behavior of Promises. 

### Async, closures, and scopes   
https://wsvincent.com/javascript-closure-settimeout-for-loop/  
https://medium.com/coderbyte/a-tricky-javascript-interview-question-asked-by-google-and-amazon-48d212890703

A closure does not merely pass the value of a variable or even a reference to the variable. A closure captures the variable itself! when we have a closure , variables  are not "passed down".  
Instead it's more like a link is being created between the enclosed function's execution context, and the variable. This variable is hanging in the void, with just that link set to it. So: it's dynamic!!!!!  

 
#### PROBLEM

```javascript 
for (var i=0 ; i < 4 ; i++) {
	setTimeout(() => { console.log(i); }, 1000);
} 
```
// print "4" 4 times
How this runs:
// the for loop runs first. i is incremented until 4 (it doesn't stop at 3! since ++). Note that i is declared with `var`, so its scope is the same scope as the for loop ; in that case, the global scope.
// after 1000ms, the web api setTimeout pushed the four console.log function calls onto the stack. 
// each function call is called ; because setTimeOut created a closure, i is still linked to each of these function calls.  
// but i is = 4 since the loop finished running. 
// so, we get 4 times "4" 


#### FIX #1
  
replace "var" by "let". 
This time, i is block scoped. i.e. there is ONE I PER SCOPE. 
So there is still a closure, but each function execution  this time is linked to a local i that had the right value.


#### FIX #3 IIFE

```javascript 
for (var i=0 ; i<4 ; i++) {
	(function(i) {
		setTimeout(() => { console.log(i) }, 1000);
	})(i);
}
```

#### FIX #4 same, create a local scope

```javascript 
for (var i=0 ; i<4 ; i++) {
    setTimeout(function(i){ return () => console.log(i)}(i), 1000)
}
```


### Promises  
#### What are the states of a promise?  
* fulfilled: the action relating to the promise succeeded  
* rejected: the action relating to the promise failed   
* pending: not yet fulfilled or rejected  
* settled: fulfilled or rejected

#### How do you create a new promise?  
```javascript  
// Basic promise: 
const getUser = (name) => new Promise(resolve => { resolve ({name})}, reject => {});
// Async promise:
const getUser = (name) => 
    new Promise(resolve => { 
          setTimeout(() => { resolve({name})}, 1000)
      }, reject => {});
getUser("maudsss").then(u => console.log(u));
// maudsss
// doesn't need to return anything since we're not using the return value
``` 

#### How do you use it?    
```javascript 
getUser()
   .then(response => {...})
   .catch(error => {...}).  
``` 

#### What are two interesting APIs of promises?  
* Promise.all(array of promises or called thenables i.e. stuff than return promises) // once all are fulfilled.  

```javascript    
const request = chapterNumber =>
  new Promise(
    resolve => {
      setTimeout(
        () => resolve(chapters[chapterNumber]),
        400 + (500 - 400) * Math.random()
      );
    },
    reject => {}
  );

 
const promisesArray = chapters.map(chapterNumber => request(chapterNumber));
Promise.all(promisesArray).then(allResponses =>
  console.log('all responses: ', allResponses)
);  

// also not (unrelated to all but note): this will make the calls!! 

chapters.map(chapterNumber =>
  request(chapterNumber).then(response => console.log(response))
);
``` 

* Promise.race(array of promises or called thenables i.e. stuff than return promises) // once one is fulfilled

#### What about async/await?  
* We still have a getUser function that returns a promise  
* We can refer to the value this promise returns via `await value`.  

```javascript  
const getUser = () => new Promise(resolve => {
    resolve("user");
}, reject => {});   

async function printUser() {
   const user  = await getUser();
   console.log(user);
   return user;
}  
```

# node
node.js is a JavaScript runtime designed to run on the server.

# ES19/20 new features
  
* Array.prototype.{flat,flatMap} (flatMap = map() followed by flat())
* Object.fromEntries // not available yet!!
* String.prototype.{trimStart,trimEnd}
* Symbol.prototype.description
* Array.prototype.sort() is now required to be stable (ECMAScript spec)  
* Optional chaining
```javascript
const adventurer = {
  name: 'Alice',
  cat: {
    name: 'Dinah'
  }
};
const dogName = adventurer.dog?.name;
console.log(dogName);
```