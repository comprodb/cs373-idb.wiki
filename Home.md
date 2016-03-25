# CompProDB

#### Group Members:
* Tres Popp
* Robert Lynch
* Joey Ewbank
* Jaime Rivera

# Everything Below Here Belongs in Pages

## Introduction

Computer Science is a rapidly expanding field with more opportunities than almost any other area. Even with this opportunity though, there is great competition. Students and graduates alike undergo barrages of applications and interviews to try to land themselves the best jobs possible. Then, once they land those jobs, they have to prove themselves and show their technical skills. The competition is fierce, and the cycle is never-ending. But for some intense programmers, this isn't enough. They thrive off of the high of competition. They strive to be the best, and they want to prove it. 

In all seriousness, competitive programming is a wonderful sport which competitors can increase their fundamental knowledge of algorithms and data structures and put them to the test in healthy competition. Not only do they strengthen their foundational knowledge, but they also have the opportunity to dive into more complex logic and skills that are invaluable for interviews. In fact, one of the most beneficial properties of competitive programming is recognition from top software companies. These companies are always looking for the best and brightest to come and support their company and develop top-notch code -- and one of the best places to find such talent is in fact Codeforces.com/.

The goal of this website is to elegantly display the accomplishments of competitors around the globe on Codeforces.com/.

## Design

### Models and Attributes

![UML Diagram](http://yuml.me/46ae1784)
Our design is based around three main pillars of information: Users, Contests, and Problems. 

#### Users
Users are uniquely identified by their **handle**. The handle is a username chosen by competitive programmers on the Codeforces website. Searching for a User by their unique handle will give you the following information about that user:
* The **name** of the user.
* The **rating** is a numerical representation of the user's skills and abilities when it comes to competitive programming. It is similar to the standard Elo rankings used for chess.
* The **rank** is a textual representation of the user's rating. Ratings range from recruit to legendary grandmaster, and are achieved along with rating. 
* The **registration date** of the user.

#### Problems
Problems are uniquely identified by the tournament they were used in as well as that problem's index. For example, the second problem of contest 477 is identified as problem 477B. Each problem is given a description on the Codeforces website. Searching for 

### Documentation

## Tools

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

## Hosting

### Carina and Docker

Hosting is done through a Docker service hosted by Rackspace.  The feature is named Carina and is currently in beta phase at the time of writing.

Carina is a tool that aids in deploying dockers to production servers with static IP addresses through the use of Docker Compose and Docker Swarm technologies.  Docker itself is a tool that containerizes applications in a virtual environment. As opposed to Virtual Machines, these dockers are based on a light-weight, fully contained environment without simulating instructions themselves.  Docker Compose then takes these Docker images that are built, containing the full environment, and links multiple images together on virtual networks.  This allows an automated process as opposed to taking individual docker instances and manually linking them together.  Docker Swarm is the final component that allows multiple docker instances to be aggregated together as to be undifferentiable from a single better performing instance.  This leads to a similar service as compared with a tool like Heroku.

To deploy the Docker service requires building a web server image, pulling and linking a database image, pushing those images to Docker Hub then allowing Carina to pull those images and run them. The docker instance runs on a Rackspace virtual server which then, through docker-compose exposes the web port to the external world. An example local deploy script using this docker compose technology is `docker-compose build && docker-compose down && docker-compose --file docker-compose-prod.yml up -d`

### Namecheap

While Rackspace provides static IP addresses, which means that the IP address won't suddenly change if the server were to restart for example, an IP address is still not an easily remembered path to a website and also is not flexible in the case that you want the path to conditionally direct to different servers or merely change the ip address you're serving on. Namecheap comes in here as a domain name registrar. A domain registrar allows you to buy a unique path that is more easily recognizable than an IP address.  This domain is guaranteed to be unique by the organization ICANN, and through routing services like Namecheap, you create DNS records that will cause your given URL to direct to an IP address of your specification.