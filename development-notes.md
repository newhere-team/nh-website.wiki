This page is better understood as a beginner's reference for working on this project rather than a tutorial or technical description of the project. It will cover basic principles working with angular or laravel and how they apply to this project.

Entry Points
===
Important project directories and files excluding build and setup related. Files are only listed by their name and not full path.
* `./angular` - everything frontend, angular   
    * `/app` - more new here specific controller/views  
    * `index.*.js` - configure angular modules, services, components, etc.  
    * `[cms|main].module.js` - library dependencies for the cms or main
    * `[cms|main].routes.js` - url to view switches for cms or main

* `./app` - everything backend logic, laravel 
* `./config` - backend configuration (largely set by *.env file properties)

Frontend
===
Frontend uses AngularJS (1). Important modules are: 
* `angular-material` for responsive web/mobile UI 
* `angular-ui-router` for switching between 'CMS' and 'front' view
* `leaflet` for displaying openstreetmap data 
* `restangular` for http requests

Angular follows the MVC design pattern. `Controller` provide the `View` with data and react to events and state changes such as user interaction. The `Model` may be managed by a `Service` or by the Controller itself. Controllers are bound to a View whereas Services are not. A Controller-View bundle is a `component`.  

Services and Controllers can leverage the automatic `dependency injection` AngularJS provides to gain access to required instances. Components and Services must be registered to an Angular `module`. Two way `data binding` is accomplished using object references in Views to any Model provided by a Controller. Data exchange between Controllers should facilitate a Service. 

Backend
===
* `laravel-translatable` for responsive web/mobile UI 

Further Reading
===
* [Understanding-Scopes](https://github.com/angular/angular.js/wiki/Understanding-Scopes) - AngularJS
* [RESTAngular](https://github.com/mgonto/restangular#quick-configuration-for-lazy-readers) - AngularJS