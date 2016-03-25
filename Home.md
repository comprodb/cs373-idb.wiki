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



## Hosting

### Carina and Docker

Hosting is done through a Docker service hosted by Rackspace.  The feature is named Carina and is currently in beta phase at the time of writing.

Carina is a tool that aids in deploying dockers to production servers with static IP addresses through the use of Docker Compose and Docker Swarm technologies.  Docker itself is a tool that containerizes applications in a virtual environment. As opposed to Virtual Machines, these dockers are based on a light-weight, fully contained environment without simulating instructions themselves.  Docker Compose then takes these Docker images that are built, containing the full environment, and links multiple images together on virtual networks.  This allows an automated process as opposed to taking individual docker instances and manually linking them together.  Docker Swarm is the final component that allows multiple docker instances to be aggregated together as to be undifferentiable from a single better performing instance.  This leads to a similar service as compared with a tool like Heroku.

To deploy the Docker service requires building a web server image, pulling and linking a database image, pushing those images to Docker Hub then allowing Carina to pull those images and run them. The docker instance runs on a Rackspace virtual server which then, through docker-compose exposes the web port to the external world. An example local deploy script using this docker compose technology is `docker-compose build && docker-compose down && docker-compose --file docker-compose-prod.yml up -d`

### Namecheap

While Rackspace provides static IP addresses, which means that the IP address won't suddenly change if the server were to restart for example, an IP address is still not an easily remembered path to a website and also is not flexible in the case that you want the path to conditionally direct to different servers or merely change the ip address you're serving on. Namecheap comes in here as a domain name registrar. A domain registrar allows you to buy a unique path that is more easily recognizable than an IP address.  This domain is guaranteed to be unique by the organization ICANN, and through routing services like Namecheap, you create DNS records that will cause your given URL to direct to an IP address of your specification.