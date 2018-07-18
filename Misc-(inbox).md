# questions

### MPA vs SPA?
Multi-page application: the backend might send HTML pages, and frontend and backend might be tightly coupled.
SPA: the frontend tends to make a request to a RESTful API and gets back JSON data. The server is just exposing RESTful endpoints.

## HTML

**What's the diff between querySelector and getElementById?**  
querySelector is faster 

## Browsers
 
**What's teh main difference between Safari and Chrome?**  
Rendering engine
WebKit vs others => not the same tech support (e.g.
Also some minor differences in implementations (stroke-dash direction) 
Also in general Safari is more buggy (scroll behaviour: fixes needed, flexbox, etc.) 
Also political because they are tied to fifferent vendors (service workers in Safari) 
+++ add history on there

## CSS
 
**CSS class: .x .y vs x.y**  
**CSS class: not**  
**How to programmatically change a class in JS?"**  
**How would you implement style changes for a 4k screen (vs dev mode)?**  
`// Developer mode
@media screen and (min-width: 1367px) and (max-width: 3839px) {
   html {
     font-size: 8px;
   }
}
// Large 4K screen
@media screen and (min-width: 3840px) {
   html {
     font-size: 16px;
   }
}`   

## What is Flutter?  

Flutter is both a SDK (software development kit) and a framework for Dart - a programming language developed by Google. Flutter itself is also developed by a Google team.

The idea behind Flutter is that you write Dart code which can be compiled to native code that runs on the target device. You use Dart + the Flutter framework to build user interfaces composed of so-called widgets. Flutter ships with a bunch of pre-configured widgets (buttons, tabs etc) and you typically use these to then also build your own, more complex widgets.

You can of course learn all about Flutter in our very detailed course on Udemy.

Besides writing Dart/ Flutter code, you'll also use the SDK portion of the technology. That basically is a set of functionalities that help you during development (IDE extensions, development server, live-updating of your app on an emulator or real device) and with deployment (compile your app code to native code).

**How would you implement a theming system with css variables?** 

**Should one always use sass?**  
My favorite combination: sass for syntax capabilities (write less code) + css variables (instead of sass variables) for runtime variables. However, this depends on browser support (IE doesn't support CSS variables)

## JS: core

**Async with babel**  

## Modules 

**ES6 modules: what's the syntax?**  
myModule.js --- `export default hi;`   
index.js --- `import hello from './myModule';` (can use `hello` or whatever I like because export is default)


## Real-time

**Message broker: what's the diff between a topic and queue, and when would you use one over the other?**  

## Data structures

**Is that a tree?**  
**Traverse a tree**  
**Write a state machine**

## Frameworks 

**React: you shouldn't mount on body tag, why?**

## Node

**What is node?**

**How to start a simple http server with node?**
`node http-server` (in the correct directory)   

## Angular  

** How to create a singleton service?  
In ng 6, use forRoot in service definition.

## Opinions  

**Why didn’t polymer get love from the community?**