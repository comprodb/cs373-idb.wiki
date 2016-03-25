
###Backend
Our backend relies on a python process that handles requests using Flask, and interfaces with our PostgreSQL service through SQLAlchemy.  These two python applications are connected with Flask-SQLAlchemy which handles database sessions based on individual web connections.

Flask uses decorators to specify which function will be called when different endpoints are reached based on pattern matching of the URL's path.  Additionally it can limit the endpoint to only allowing certain HTTP requests such as GET.  Currently we use Flask to return static webpages, although it also allows the ability to use templates in order to abstract components of the html, or Flask also allows you to parse components of the URL to be passed .  After setting the endpoints for the router, the app is run, on the machine's given IP address and on port 8000, to be routed to from port 80, based on Docker configurations.

SQLAlchemy is an ORM tool, that allows a mapping between Python classes and SQL Tables, with the ability to query based on the classes instead of the abstracted tables.  We set up the models using this framework, with SQLAlchemy models specified in the declarative form.  From there we used a second abstraction with Flask-SQLAlchemy, which creates sessions on a per connection basis.  The benefit of this is to allow any code to be executed without remembering to close the session at the end.  Sessions are related to transactions in that, without committing a session's events will not be seen in the database in other queries.

###Frontend

Our front-end was implemented with ReactJS and Bootstrap.  Bootstrap allows responsive web designs with various css classes, giving us a well created set of styles without recreating them ourselves.  ReactJS is an MVC framework that abstracts away the DOM with a virtual DOM that has a one-way reactive data flow.  React components are Javascript classes that take data and then have a render function to display html.  We used JSX to allow these classes to be represented in an XML-like syntax.

###APIs
We primarily used two APIs when aggregating data and media.  These were the Codeforces API, which allows one to pull data on users and problems through GET requests to various endpoints, and the Twitter API which allows one to embed Twitter search results in a Twitter timeline styled element.

###Development
To aid in development, we set up hot reloading, to allow any change in our front end to automatically reload in any connected browsers.
