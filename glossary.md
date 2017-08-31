Feature Domains
===
Features in this context are Cms/End-User facing functionalities serving a common purpose. These are modules, libraries, systems, services, etc. across Front- and Backend. Sometimes it might just be a concept represented as data.

### Ngos
Serviceprovider whose offers the website will be listing, categorizing and filtering for our End-Users. They do not have to be a non-profit organization, yet are consistently called that way in the code and menu entries displayed to the user.

### Offers
Data of real-life services related to the projects topic/goal such as their geographical address, opening hours, description, etc. but also "hidden" data regarding possible `filter` criteria such as "barrier-free" or required Age-Range. This data is created via Cms and the list of offers largely populated by external users.

### Filters and Filter-Selectors
Filter exclude `offers` from the requested list of offers. Offers meeting the filter criteria are kept, while all others are excluded. A single filter is concerned with a single criteria such as Age-Range. Multiple filter can be active at once. The End-User facing component controlling what filters to apply is called `filter-selector`.

> careful: There is another kind of filter in this project that takes a string and processes it. 

### CMS-User and User-Roles

**User**
**Roles**

***


Build Tools
======
* composer: php module management; requires php
* npm: node js module management; requires node js
* bower: javascript module management; requires node js
* gulp: task runner; requires node js

Virtualization
======

* vagrant box

    virtual machine already set up with box specific software. similar(ish) to docker. [Laravel Homestead Box](https://laravel.com/docs/master/homestead)

* docker

    provides already set up software container to interact with. can be used to build and run software without doing the software setup on the host machine.