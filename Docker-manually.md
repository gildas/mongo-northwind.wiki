# Tutorial

First we will build all containers by hand with Docker.

## Docker by hands

### Infrastructure Preparation

We need a private network where the database and the website can live peacefully.

```
docker network create mynet01
```

### Building a Database

Let's start a new MongoDB server on our new network:

```
docker run --name db --net mynet01 --detach mongo
```

Note: many docker options have abbreviated version. E.g., `--detach` can be replaced with `-d`

After a few seconds, the container is running...

```
docker ps
```
```
CONTAINER ID  IMAGE  COMMAND                 STATUS        PORTS      NAMES
c599273c6454  mongo  "docker-entrypoint.s…"  Up 9 seconds  27017/tcp  mymongo
```

Now, it would be nice to test the database server, just to be sure this is for real!

Of course, the traditional ways would be, "You should install the Mongo client and query the database from there".
While this seems to make sense, we can actually leverage the container world to help us with that: we can run a mongo client in a container to query the database server. There are several benefits:  
- We do not need to pollute our own laptop/desktop with extra software we might not need.
- If we need to test different versions of the same software, we just need to run different version of an image in a container.

The last point is actually almost impossible to do on your own machine while with containers, it is a "walk in the park"!

So, let's test our database server:

```
docker run --rm -it --net mynet01 mongo mongo --host db test
```

When you get the mongo shell, type in a few commands:

```
> db.getName()
test
> db.getMongo()
connection to db:27017
> db.getSession()
session { "id" : UUID("a6c08b21-af5a-43f1-b1c5-6ff993f80438") }
> ^D
```

When you quit the shell, the container is destroyed, a `docker ps --all` will show:

```
CONTAINER ID  IMAGE  COMMAND                 STATUS         PORTS      NAMES
c599273c6454  mongo  "docker-entrypoint.s…"  Up 15 minutes  27017/tcp  mymongo
```

Only the container running the Database is running.

We can follow the logs of the server with this:

```
docker log -f db
```
Note: `-f` or `--follow` shows the log continuously (like `tail -f` on Unix)

Now let's load some Northwind data into the Database:

```
curl -sSL https://raw.githubusercontent.com/tmcnab/northwind-mongo/master/categories.csv | \
docker exec -i db mongoimport -d Northwind -c categories --type csv --headerline
```

Now that is magic! we basically download a CSV containing data and sending the data stream directly to the container.
In the container, we read the standard input (`-i`) and import in the mongo database.

We can test the data was uploaded correctly:

```
docker exec db mongo localhost/Northwind --eval 'db.categories.find({CategoryName: "Produce"})'
```
```
MongoDB shell version v4.0.9
connecting to: mongodb://localhost:27017/Northwind?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("c72d013d-8c23-4abe-869c-2dc63c9cbd68") }
MongoDB server version: 4.0.9
{
  "_id" : ObjectId("5cd396c9a57c7671b1ed2f4b"),
  "CategoryID" : 7,
  "CategoryName" : "Produce",
  "Description" : "Dried fruit and bean curd", "Picture" : "..."
}
```

Now, let's end the database server.

```
docker stop db && docker rm db
```

Ok, oops, we did not want to kill it actually. But wait, where is our data that we tediously imported?!?  
Well, it is gone.

**Lesson learnt the hard way**: When a container dies, all the data stored on the OS disk. That disk is also called *ephemeral* storage as it is destroyed when the container dies.

That means, in the container world, important data needs to be stored in some long-lived storage. This is a very different concept than what we see with VMWare, Hyper-V, etc. where the OS persists as long as you do not destroy the disk. With containers the OS and the application code running on it are not deemed important as they can be reloaded identically from the Docker image.

So, let's get some persistent storage and start another database server connected to it:

```
docker volume create db_data
docker run --detach \
  --net mynet01 \
  --mount type=volume,source=db_data,destination=/data/db \
  --name db \
  mongo
```

And repeat what we did before:

```
curl -sSL https://raw.githubusercontent.com/tmcnab/northwind-mongo/master/categories.csv | \
docker exec -i db mongoimport -d Northwind -c categories --type csv --headerline
docker exec db mongo localhost/Northwind --eval 'db.categories.find({CategoryName: "Produce"})'
```

Now, let's kill the container again, and reload it:

```
docker stop db && docker rm db
docker run --detach \
  --net mynet01 \
  --mount type=volume,source=db_data,destination=/data/db \
  --name db \
  mongo
```

This time, let's just query the database:

```
docker exec db mongo localhost/Northwind --eval 'db.categories.find({CategoryName: "Produce"})'
```

Magic! There is data!

Now that it is working, we can import (safely) more Northwind stuff:

```
docker exec db mongo localhost/Northwind --eval 'db.dropDatabase()'
for collection in categories customers employees-territories employees northwind order-details orders products regions shippers suppliers territories; do 
  echo "Importing Collection $collection"
  curl -sSL https://raw.githubusercontent.com/tmcnab/northwind-mongo/master/${collection}.csv | \
  docker exec -i db mongoimport -d Northwind -c ${collection} --type csv --headerline
done
```

### Building a website

Now let's add a frontend to this Database.

As we saw before, we will start a new container:

```
docker run --detach \
--net mynet01 \
--publish 3000:3000 --env DB_HOST=db \
--name website \
gildas/mongo-northwind
```

Once the container is started, you can browse to http://localhost:3000/  
You can also query the website's REST API:

```
curl -sSL http://localhost:3000/api/v1/products
```

Don't forget to check the logs of the webserver!

```
docker logs --follow website | pino-pretty
```

## Do It Yourself! Build you Docker image

Here we will spend some time building a Docker image to bundle a shiny application we just developped. Pre-canned Docker images are great, but there will come a point in your Docker life when you need to build stuff yourself.

Since the purpose of this section is not about learning [node.js](https://nodejs.org), we will use a pre-written application.
If you use [git](https://git-scm.com), just do this:

```sh
git clone https://github.com/gildas/helloworld.git
cd helloworld
git checkout 1.0.0
```

if not, just download the project from https://github.com/gildas/helloworld/archive/1.0.0.zip and unarchive it.

In order to build a docker image, we need to describe what docker should do, welcome to Dockerfile (already included in the archive):

```dockerfile
FROM node:10-alpine
LABEL vendor="GENESYS, Inc."
LABEL maintainer="Gildas Cherruel <gildas.cherruel@genesys.com>"

ENV APP_ROOT /usr/local/src
WORKDIR ${APP_ROOT}

#set our node environment
ARG NODE_ENV=production
ENV NODE_ENV ${NODE_ENV}
ARG PORT=3000
ENV PORT ${PORT}

# Expose web port
EXPOSE ${PORT}

# Install application
COPY . ${APP_ROOT}/
ENV  PATH ${APP_ROOT}/node_modules/.bin:$PATH
RUN  yarn install

USER node

CMD [ "node", "server.js" ]
```

A few interesting points:
- `FROM` tells the image you are going to build from. Typically you do not start with an empty image. Here we want a pre-build `node.js` version 10, with the `alpine` flavor (a smaller linux OS for containers)
- Some `LABEL` fields that identify the author. Not mandatory, but considered as being a Good Citizen
- `WORKDIR` tells which folder the rest of the Dockerfile works in
- `ARG` and `ENV` declare which arguments (docker build) and environment variables (docker run) that can be modified later
- `EXPOSE` opens a given TCP port to outside of the container
- `COPY` will send the code in the current folder of your computer into the image
- `RUN yarn install` will build the application within the image. No need to have node.js installed on your computer.
- `USER` tells the container to run as a non-root user. This is paramount!
- `CMD` tells how to run the application

Now let's build the image. At the end of the build process the image needs to be given a `tag`, in other words, a label that helps identifying which specific version/tag people can use later. So, we will build 1.0.0 and add the `latest` tag to that version. That tag tells which version of the images is used/pulled by default and generally is the same as the highest version of the image.  

Run these commands from inside the archive folder (typically `helloworld`) as we want to build from the current folder (`.`):  
```sh
docker build -t helloworld:1.0.0 .
docker tag helloworld:1.0.0 helloworld:latest
docker images
```
```
REPOSITORY  TAG     IMAGE ID      CREATED        SIZE
helloworld  1.0.0   6f39bbdae330  5 minutes ago  78.1MB
helloworld  latest  6f39bbdae330  5 minutes ago  78.1MB
```

Try it out:

```sh
docker run --rm --init --publish 3000:3000 --name=helloworld helloworld
```

Since we did not provide any `tag` (helloworld:1.0.0, e.g.) docker runs the `latest` version.

Access the page: http://localhost:3000, you should get a *nice* Hello World message!

When done, simply stop the container:

```sh
docker stop helloworld
```

You might notice it can take time for the container to stop. This is because the application does not handle the OS signal SIGTERM properly. Knowing this, we want to write a better version of our application:

If you used [git](https://git-scm.com), just do this:

```sh
git checkout master
```

if not, just download the project from https://github.com/gildas/helloworld/archive/master.zip and unarchive it.

And, let's build a new version:

```sh
docker build -t helloworld:2.0.0 .
docker tag helloworld:2.0.0 helloworld:latest
docker images
```
```
REPOSITORY  TAG     IMAGE ID      CREATED         SIZE
helloworld  2.0.0   4d9efb30f67c  19 seconds ago  78.1MB
helloworld  latest  4d9efb30f67c  19 seconds ago  78.1MB
helloworld  1.0.0   6f39bbdae330  36 minutes ago  78.1MB
```

And let's test our new improved version:

```sh
docker run --rm --init --publish 3000:3000 --name=helloworld helloworld
```

Now, when we stop the container, it will stop a lot quicker and give us some console messages.


## Publish your image to a Docker Registry

The last task of our Docker journey (at least for today...) will be to make our fantastic application available to the world.

Docker images that are available outside of your machine are typically stored on a `Docker Registry`, servers that allow docker to push and pull data image.

The most common registry is https://hub.docker.com. You can create an account there very easily for free. Free... as long as all the images you push there are Open Source (i.e., available for the world to pull). If you pay, you can push private images.

Most companies also run a private Docker Registry. The technique will be the same.

To push an image to a regsitry, you just need to tag the images you want to push.

As an example, here is how I can push our fantastic *helloworld* application to my Docker Hub account (I want to push 1.0.0, 2.0.0, and latest):

```sh
docker tag helloworld:1.0.0  gildas/helloworld:1.0.0
docker tag helloworld:2.0.0  gildas/helloworld:2.0.0
docker tag helloworld:latest gildas/helloworld:latest
docker push gildas/helloworld
```

On the web page: https://hub.docker.com/gildas, we would see the images.

Another registry could be like this:

```sh
docker tag helloworld:latest docker.acme.com/gildas/helloworld:latest
docker push docker.acme.com/gildas/helloworld
```
