<div id="something">xx</div>
The mean.io docs are designed to give you the tools to be up and running quickly while still providing a good understanding of the technologies used, the design philosophy and usage information. The documentation project is ongoing and never ending so feel free to let us know you feel needs to be added or if there is anything that is not clear. Enjoy!

The label Server indicates server side code

The label Client indicates client side code

## Installation
Installation is a two 2 minute process and will give you all the components you need to get started.


 ` > sudo npm install -g meanio@latest  // Get the mean cmdline`
  `> mean init myApp                    // create your first app`
  `> cd myApp && npm install            // Install dependencies`
  `> grunt                              // Launch mean`
  
Congratulations! You are now a MEAN developer

## PreRequisites
MEAN is an acronym for MongoDB, Express, AngularJs and NodeJs. Our install process does a lot, but you still need some basic environement setup to use MEAN.

Node.js
Download and Install Node.js

MongoDB
Download and Install MongoDB - Make sure it's running on the default port (27017).

NPM
Node.js package manager, should already be installed as part of Node.js.

Bower
Web package manager, installing Bower is simple when you have npm: npm i -g bower

See the technologies section below for more details about the technologies mentioned above

## Technologies
MongoDB


MongoDB is a document database that provides high performance,
high availability, and easy scalability.

Document Database

Documents (objects) map nicely to programming language data types.
Embedded documents and arrays reduce need for joins.
Dynamic schema makes polymorphism easier.
High Performance

Embedding makes reads and writes fast.
Indexes can include keys from embedded documents and arrays.
Optional streaming writes (no acknowledgments).
High Availability

Replicated servers with automatic master failover.
Easy Scalability

Automatic sharding distributes collection data across machines.
Eventually-consistent reads can be distributed over replicated servers.
Express

Web Applications

Express is a minimal and flexible node.js web application framework, providing a robust set of features for building single and multi-page, and hybrid web applications.

API

With a myriad of HTTP utility methods and Connect middleware at your disposal, creating a robust user-friendly API is quick and easy.

Performance

Express provides a thin layer of features fundamental to any web application, without obscuring features that you know and love in node.js.


Angular.js

AngularJS lets you write client-side web applications as if you had a smarter browser.
It lets you use good old HTML (or HAML, Jade and friends!) as your template language and lets you extend HTML’s syntax to express your application’s components clearly and succinctly.
It automatically synchronizes data from your UI (view) with your JavaScript objects (model) through 2-way data binding.
To help you structure your application better and make it easy to test, AngularJS teaches the browser how to do dependency injection and inversion of control.
Oh yeah and it also helps with server-side communication, taming async callbacks with promises and deferreds; and makes client-side navigation and deeplinking with hashbang urls or HTML5 pushState a piece of cake.
The best of all: it makes development fun!

Web site:http://angularjs.org
Tutorial:http://docs.angularjs.org/tutorial

Node.js

Node.js is a platform built on Chrome's JavaScript runtime for easily building fast, scalable network applications.
Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient, perfect for data-intensive real-time applications that run across distributed devices.
Web site: http://nodejs.org
A good place to start learning: http://www.nodebeginner.org/

Twitter Bootstrap

Designed for everyone, everywhere.

Bootstrap makes front-end web development faster and easier. It's made for folks of all skill levels, devices of all shapes, and projects of all sizes.

Preprocessors

In addition to vanilla CSS, Bootstrap includes support for the two most popular CSS preprocessors, Less and Sass.

One framework, every device.

Bootstrap easily and efficiently scales your project with one code base, from phones to tablets to desktops.

OComprehensive docs

With Bootstrap, you get extensive and beautiful documentation with hundreds of live examples, code snippets, and more.