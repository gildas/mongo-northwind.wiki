# Kubernetes

So, from the work we did with Docker, we learnt we need:
- a network for the cluster
- some persistent storage for the data
- a container to run the database
- a container to run the website

Now, many points were not addressed when we built stuff by hand.

- By hand... well, that means, at best, we have a scribbled recipe on a piece of paper, but nothing we can really reproduce automatically if needed. We will address this a bit later here.
- The stuff involved was very basic, what if we need to store encryption keys, make sure the containers are live, or even scale up/down?
- Even if we were able to scale up (manually) how do we efficiently and reliably proxy requests to the proper container(s)?
- The structure is not extensible. How do we add monitoring? Encryption? etc.

Hang tight! This is where Kubernetes comes in. For the most part...

With Kubernetes, while it is possible to create all objects manually with `kubectl create`, people tend to use [yaml](https://yaml.org) configuration files that they simply apply to kubectl.  

## YAML, YAML, YAML

The [yaml](https://yaml.org) data format is very readable for humans while still easy to process by machines. All Kubernetes objects (services, pods, deployments, etc) are described by a yaml file.

A Kubernetes yaml always follows this type of structure:

```yaml
kind: ObjectType
apiVersion: v12345
metadata:
spec:
```

The `kind` tells which object type we are dealing with: `Deployment`, `Service`, `PersistentVolume`, `Pod`, etc.  
The `apiVersion` is the version of the description of that object.  
The `metadata` deals with the ways of identifying and using the object: its `name`, `labels` for selection, `uid`, `annotations` etc.
Finally, the `spec` describes the intrinsics of the object. A `Pod` will mention there the `containers` it runs, a `Service` which `ports` and `type`, and so on.

To get details about an object, just query it like this:

```console
kubectl get service -o yaml kubernetes
```
```yaml
kind: Service
apiVersion: v1
metadata:
  creationTimestamp: "2019-01-12T12:20:00Z"
  labels:
    component: apiserver
    provider: kubernetes
  name: kubernetes
  namespace: default
  resourceVersion: "16"
  selfLink: /api/v1/namespaces/default/services/kubernetes
  uid: 61b9900a-1664-11e9-81f8-025000000001
spec:
  clusterIP: 10.96.0.1
  ports:
  - name: https
    port: 443
    protocol: TCP
    targetPort: 6443
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
```

## Storage

Let's build the various objects we need.

First we need a persistent storage for our database. With Docker, we simply created a `volume`. With Kubernetes, we have to build a *volume claim* (`PersistentVolumeClaim`).  
Because there is not only one type of volume, like in Docker, but there are many and they vary a lot from a cloud provider to another. Which means, we don't know what it takes to create, say, a 10GB disk storage. And, we do not need to know, most of the time. That can be a Microsoft Azure Block Storage, an AWS, or Google Cloud Platform.

Let's claim some storage:

```yaml
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: mongodb
  labels:
    app: northwind
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

In the `labels`, we want data we can use to select that object later easily. The `app` we are building is a good example.
In the `specs` we will ask for a 10Gi volume.

To know if it worked, you can check:

```console
kubectl describe persistentvolumeclaim mongodb
```

You will see the status (if all went well, it is `Bound`) and a serie of `Events` that tells the creation of the object.

You also get the name of the `PersistentVolume` that was created. You can then execute a `kubectl describe` on the latter.

Another way is to get the `events` of the cluster:

```console
kubectl get events
```

Note: On Unix, you can open a shell and query for the events regularly, like a dashboard:

```console
watch -n 1 kubectl get events
```

Then, we need to write the script that will initialize the Database with some data (the [Mongo Docker Hub](https://hub.docker.com/_/mongo) explains how to do that):

we first create the init scripts:

```sh
cat > 00-download-northwind.sh <<EOM
#!/usr/bin/env bash
mkdir -p /mnt/init
for collection in categories customers employees-territories employees northwind order-details orders products regions shippers suppliers territories; do 
  echo "Downloading Collection $collection"
  curl -sSL -o /mnt/init/%{collection}.csv \
    https://raw.githubusercontent.com/tmcnab/northwind-mongo/master/${collection}.csv
done
EOM
```

```sh
cat > 01-init-northwind.sh <<EOM
#!/usr/bin/env bash
for collection in categories customers employees-territories employees northwind order-details orders products regions shippers suppliers territories; do 
  echo "Importing Collection $collection"
  mongoimport -d Northwind -c ${collection} --type csv --headerline --file /data/db/init/${collection}.csv
done
EOM
```

Then, we load them in `ConfigMap` (this object is used to store scripts, credentials, etc):

```yaml
kubectl create configmap mongodb-download \
        --from-file=00-download-northwind.sh 
kubectl create configmap mongodb-initdb \
        --from-file=01-init-northwind.sh 
```

Finally, let's deploy the Database:

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: mongodb
  labels:
    app: northwind
    tier: backend
spec:
  selector:
    matchLabels:
      app: northwind
  template:
    metadata:
      labels:
        app: northwind
    spec:
      initContainers:
        - name: downloaddb
          image: busybox
          command: [ 'sh', '-c', 'chmod +x /usr/local/bin/00-download-northwind.sh; /usr/local/bin/00-download-northwind.sh'] 
          volumeMounts:
            - name: data
              mountPath: /mnt
            - name: mongodb-download
              mountPath: /usr/local/bin

      containers:
        - name: mongodb
          image: mongo
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 27017
              protocol: TCP
              name: mongodb
          volumeMounts:
            - name: data
              mountPath: /data/db
            - name: mongodb-initdb
              mountPath: /docker-entrypoint-initdb.d
      volumes:
        - name: mongodb-download
          configMap:
            name: mongodb-download
        - name: mongodb-initdb
          configMap:
            name: mongodb-initdb
        - name: data
          persistentVolumeClaim:
            claimName: mongodb
```

Now, let's create the website deployment:

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: website
  labels:
    app: northwind
    tier: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: northwind
  template:
    metadata:
      labels:
        app: northwind
    spec:
      containers:
        - name: website
          image: gildas/mongo-northwind:0.0.1
          imagePullPolicy: IfNotPresent
          env:
            - name: DB_HOST
              value: mongodb
          ports:
            - containerPort: 3000
              protocol: TCP
```

Here, the main difference resides in `replicas: 2`: we want to run 2 pods upon the creation of the deployment.

There is also a section, `env`, to give environment variables to the containers.

Now, if you try to query the website, say its API, it will not work:

```
curl -sSL http://localhost:3000/api/v1/products
```
```
curl: (7) Failed to connect to localhost port 3000: Connection refused
```

Unlike running containers with Docker, there is no special routing done for you by Kubernetes.

We can use a quick proxy from Kubernetes for testing purposes:

```
kubectl get pods 
kubectl port-forward xxx 3000:3000
```

Don't forget to do a `kubectl logs --follow xxx` to see its internal logs, so you can see your requests in action.

If you try, you will see that it still does not work...

This is because to communicate with the outside world, pods use `Service` objects.

You need a `Service` to talk to the frontend, but the frontend also needs one to talk to the backend. The former service will be used only inside the application and the latter will act like a reverse proxy.

So, let's connect the frontend to the backend first:

```
kind: Service
apiVersion: v1
metadata:
  name: mongodb
spec:
  selector:
    app:  northwind
    tier: backend
  ports:
    - port: 27017
      protocol: TCP
```

When you query the services, you will get something like this:

```
kubectl get services
```
```
AME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)     AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP     118d
mongodb      ClusterIP   10.100.205.183   <none>        27017/TCP   117s
```

Our service was created with an IP address inside the cluster only (`ClusterIP`), so other pods can talk to it. This is the default type of service (which is why we didn't need to mention it in the YAML)

Now, let's test again the REST API of our app.