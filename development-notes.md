This page is going to change a lot and better understood as a beginner's reference for working on this project rather than a tutorial or technical description of the project. It will cover basic principles working with angular or laravel and how they apply to this project.

### entry points
* `./angular` - everything frontend, angular  
    * `/app` - more new here specific controller/views
* `./app` - everything backend logic, laravel 
* `./config` - backend configuration (largely set by *.env file properties)

Frontend
===
Frontend uses AngularJS (1). Important modules are: 
* `angular-material` for responsive web/mobile UI 
* `angular-ui-router` for switching between 'CMS' and 'front' view
* `leaflet` for displaying openstreetmap data 

Angular follows the MVC design pattern. `Controller` provide the `View` with data and react to events and state changes such as user interaction. The `Model` may be managed by a `Service` or by the Controller itself. Controllers are bound to a View whereas Services are not. A Controller, View bundle is a `component`. Services and Controllers can leverage the automatic `dependency injection` AngularJS provides to gain access to required instances. Components and Services must be registered to an Angular `module`.   

### entry points
* `index.*.js` - configure angular modules, services, components, etc.
* `routes.run.js` - switch between 'CMS' and 'front' view

Backend
===

Further Reading
===
* [Understanding-Scopes](https://github.com/angular/angular.js/wiki/Understanding-Scopes) - AngularJS