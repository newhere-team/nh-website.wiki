This page is better understood as a beginner's reference for working on this project rather than a tutorial or technical description of the project. It will cover basic principles working with angular or laravel and how they apply to this project.

Feature Domains
===
Features in this context are Cms/End-User facing functionalities serving a common purpose. These are modules, libraries, systems, services, etc. across Front- and Backend. Sometimes it might just be a concept represented as data.

### Offers
Data of real-life services related to the projects topic/goal such as their geographical address, opening hours, description, etc. but also "hidden" data regarding possible `filter` criteria such as "barrier-free" or required Age-Range. This data is created via Cms and the list of offers largely populated by external users.

### Filter and Filter-Selector  
Filter exclude `offers` from the requested list of offers. Offers meeting the filter criteria are kept, while all others are excluded. A single filter is concerned with a single criteria such as Age-Range. Multiple filter can be active at once. The End-User facing component controlling what filters to apply is called `filter-selector`.

> careful: There is another kind of filter in this project that takes a string and processes it. 

Entry Points
===
Important project directories and files excluding build and setup related. Files are only listed by their name and not full path.
* `./angular` - everything frontend, angular   
    * `/app` - more new here specific controller/views  
    * `index.*.js` - configure angular modules, services, components, etc.  
    * `routes.run.js` - switch between 'CMS' and 'front' view

* `./app` - everything backend logic, laravel 
* `./config` - backend configuration (largely set by *.env file properties)

Frontend
===
Frontend uses AngularJS (1). Important modules are: 
* `angular-material` for responsive web/mobile UI 
* `angular-ui-router` for switching between 'CMS' and 'front' view
* `leaflet` for displaying openstreetmap data 

Angular follows the MVC design pattern. `Controller` provide the `View` with data and react to events and state changes such as user interaction. The `Model` may be managed by a `Service` or by the Controller itself. Controllers are bound to a View whereas Services are not. A Controller-View bundle is a `component`.  

Services and Controllers can leverage the automatic `dependency injection` AngularJS provides to gain access to required instances. Components and Services must be registered to an Angular `module`. Two way `data binding` is accomplished using object references in Views to any Model provided by a Controller. Data exchange between Controllers should facilitate a Service. 

Backend
===

Further Reading
===
* [Understanding-Scopes](https://github.com/angular/angular.js/wiki/Understanding-Scopes) - AngularJS