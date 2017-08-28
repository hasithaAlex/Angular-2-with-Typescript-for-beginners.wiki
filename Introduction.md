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

## ngFor
<pre>

@Component({
    selector: 'courses',
    template: `
    __ul *ngFor="#course of courses"__
        __li>{{course}}__/li__
    __/ul__
    `,
    providers: [CourseService]

})

export class CoursesComponent{
    courses: string[] = ["test1","test2","test3"];
}
</pre>

## Services 
<pre>
--course.service.ts
export class CourseService{
    getCourses() : string[]{
        return ["CDAP","CDAPII","SEIII","SETM","ITPM"];
    }
}
</pre>

<pre>
import { Component } from 'angular2/core';
import { CourseService } from './course.servece';
@Component({
    selector: 'courses',
    template: `
    __ul *ngFor="#course of courses"__
        __li__{{course}}__/li__
    __/ul__
    `,
    providers: [CourseService]
})

export class CoursesComponent{
    courses: string[] = [];
    constructor(courseService: CourseService){
        let courses =  courseService.getCourses();
        for (var index = 0; index < courses.length; index++) {
            this.courses.push(courses[index]);
        }
    }
}
</pre>
