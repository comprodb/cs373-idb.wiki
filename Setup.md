# Project Setup

ComProDB uses `flask` for the server and internal API, and `react` for the frontend. To manage the frontend dependencies and builds, we use `node`.

## Working through Docker

ComProDB comes with a [Docker](https://www.docker.com/) configuration for deployment and development purposes, which is the recommended way to run the app. After making sure Docker is installed and working locally, inside of a terminal, run `docker-compose up` inside the project root directory. This will build a DB node and the web node, connect them, and start a development server so you can edit code live. 

To visit the page running inside of your docker container, you need to get the address. You can type in the terminal:
```bash
$ docker-machine ip
```
which will return the IP you can view in your browser (at port 8000) to see the application. An example IP is: [192.168.99.100:8000](http://192.168.99.100:8000).

## Working Locally

### Installing dependencies / setup

#### Flask Setup

First, make sure `python` is install globally. You can check out how to do that on [their website](https://www.python.org). Once installed, you will need `pip`, Python's package manager system, if it did not com installed. You can get it with `sudo easy_install pip` on most platforms.

> For development purposes, we used [VirtualEnv](https://virtualenv.pypa.io) to manage our python environment. You can read the install instructions on their documentation.

Once pip and python are installed, you can use pip to install the project's dependencies, which are listened in `requirements.txt` in the root of the project, by running the following command:

```bash
$ pip install -r requirements.txt
```

Once finished, test to make sure you can start the flask server, using the command:
```bash
$ python ./app.py
```

If you don't get any errors regarding modules, you're all set.

#### React Setup

The React frontend uses `npm` via `node` to manage its dependencies and build systems. To install node, follow the instructions on [their website](https://nodejs.org/en/download/).

Once installed, in the root of the project, run:
```bash
$ npm install
```
which will install all the node dependencies (it could take a few minutes).

Once finished, you can test to see if everything is installed by building the frontend. The command to do that is:
```bash
npm run build
```
This should create `./public/bundle.js` on success.

#### Database setup

ComProDB uses Postgres as the database. You can install it using a package manager, like `brew` or `apt-get`, or using an application, such as `Postgres.app` for mac. Once running, you'll need to connect to it and create a database:
```SQL
CREATE DATABASE comprodb;
```

After database creation, you'll need to modify `./config.py` to point to your new database. It might be something like this:
```python
SQLALCHEMY_DATABASE_URI = "postgresql://rmlynch:@localhost:5432/comprodb"
```

### Developing

Once all the dependencies are installed and configured, to work on ComProDB, you need to start both the flask server and the node dev server. You can do so with this command:
```bash
$ (python app.py; npm run dev)
```
alternatively, you can run these two commands in separate terminals. 

After that, you're up and running! When you edit code, it should update live in the browser thanks to our hot-reloader. 