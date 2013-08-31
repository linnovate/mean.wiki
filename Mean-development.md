### Directory Structure (What goes where)

**config/**

* **config/config.js** - Put your conf settings here - db connection strings, appid etc..
* **config/routes.js** - Server side endpoints
* **config/express.js** - Express stuff (no need to touch this)
* **config/express.js** - Express stuff (no need to touch this)

**app/     Server side code (node)**

* **app/controllers** - server side logic
* **app/views** - server side views (You probably don't need to put anything else if your starting)
* **app/models** - db

**public/  Client side code (angular)**
* **public/js** - client side logic
* **public/js/services** - Angular services are use to typicall communicate with remote rest apis and other services. 
* **public/js/controllers** - [Thinkster explanation about angular controllers](http://www.thinkster.io/pick/51d269941d7225e2e7000001/angularjs-controllers)
* **public/css** - clients side looks
* **public/lib** - 3rd party libraries built typically through bower

### How to add a new page
1.  Decide about how to call it and set the route 