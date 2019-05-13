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
docker run --name mymongo --net mynet01 --detach mongo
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

**TODO**

```
docker build -t myimage:0.0.1 .
```

```
docker tag myimage:0.0.1 myimage:latest
```
