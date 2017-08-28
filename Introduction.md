## Architecture of Angular 2 

1. Component (Encapsulate the template, data and behavior of the view)
   * This is class that have properties and methords
   * components are decoupled from the DOM (to help component unit testable)      

2. Directives 
   * To modify DOM elements and/or extend their behavior. Angular has build in directives other wise you can create custom 
directives   
3. Routers
   * Responsible for navigation  
4. Services 
   * Component need to talk back end API.  
5. Decorator 
   * it's like attribute in C# or annotation in java 
Component Decorator
<pre>  
import { Component } from 'angular2/core';
@Component({
    .....
})
</pre>



## Project Architecture 
1. tsconfig.json - configuration file for typescript 
2. typing.json - another configuration file for typescript (static file checking and insistence regarding other JavaScript libraries)
3. package.json - node Package configuration  