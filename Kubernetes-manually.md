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
watch -n 1 lubectl get events
```

Finally, let's deploy the Database:

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: mongodb
  labels:
    app: northwind
    role: backend
spec:
  selector:
    matchLabels:
      app: northwind
  template:
    metadata:
      labels:
        app: northwind
    spec:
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
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: mongodb
```