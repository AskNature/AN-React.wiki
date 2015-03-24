# The Stack

| Product | Version | What it does | How we use it |
|---|---|---|---|
| **Hosting** ||||
| DigitalOcean ||||
| Amazon S3 ||||
| **Databases** ||||
| [OrientDB](http://orienttechnologies.com/orientdb/) | 2.0.0 | OrientDB is an Open Source NoSQL DBMS with the features of both Document and Graph DBMSs. | OrientDB is AskNature's primary database, and is used to store and index everything except for some user information. |
| **Platform** ||||
| [Node.js](http://node.js) | 0.12.1 | Node.js® is a platform built on Chrome's JavaScript runtime for easily building fast, scalable network applications. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient, perfect for data-intensive real-time applications that run across distributed devices. |                                                                                                                   Node provides the foundation of the AskNature application. |
| **NPM Packages** ||||
| async ||||
| bcrypt-nodejs ||||
| body-parser ||||
| cached ||||
| colors ||||
| compression ||||
| cookie ||||
| cookie-parser ||||
| director ||||
| ejs ||||
| [Express.js](http://express.js) |  | Officially, Express.js is a "Fast, unopinionated, minimalist web framework for Node.js." [This article](http://evanhahn.com/understanding-express/) provides a much more nuanced overview and is a great primer for Node & Express. | Express adds a framework on top of Node that AskNature uses for routing, request handling, and a bunch of other cool stuff. |
| express-session ||||
| flux ||||
| form-serialize ||||
| griddle-react ||||
| intl ||||
| keymirror ||||
| lodash ||||
| lusca ||||
| memcached ||||
| method-override ||||
| morgan ||||
| node-jsx ||||
| nodemailer ||||
| nodemailer-sendgrid-transport ||||
| object-assign ||||
| [Oriento](https://github.com/codemix/oriento) |  | Official node.js driver for OrientDB. Fast, lightweight, uses the binary protocol—which happens to be the fastest option available. | Oriento lets our Node application talk to the database in the most efficient way possible. |
| Passport | 0.2.1 |Passport is authentication middleware for Node.js. Extremely flexible and modular, Passport can be unobtrusively dropped in to any Express-based web application. A comprehensive set of strategies support authentication using a username and password, Facebook, Twitter, and more.|Passport provides authentication and session management for users with AskNature accounts as well as Google, Twitter, Facebook, and LinkedIn.|
| passport-facebook ||||
| passport-google-oauth ||||
| passport-linkedin-oauth2 ||||
| passport-local ||||
| react ||||
| react-avatar ||||
| react-fontawesome ||||
| react-form-data ||||
| react-infinite-extended ||||
| react-intl ||||
| react-tap-event-plugin ||||
| react-widgets ||||
| scribe-editor ||||
| serve-favicon ||||
| superagent ||||
| **Bower Components** ||||
| consolelog ||||
| html5shiv ||||
| modernizr ||||
| normalize.css ||||
| es5-shim ||||
| bootswatch-dist ||||
| pace ||||
| animate.css ||||
| components-font-awesome ||||
| **Dev Dependencies** ||||
| bower ||||
| browserify ||||
| connect-livereload ||||
| deamdify ||||
| Grunt ||||
| imagemin ||||
| include-all ||||
| jshint ||||
| Karma ||||
| karma-chai ||||
| karma-mocha ||||
| karma-phantomjs-launcher ||||
| kss ||||
| minifyify ||||
| react-bootstrap ||||
| rimraf ||||
| time-grunt ||||
| underscore.string ||||
| **External Services** ||||
| Jenkins ||||