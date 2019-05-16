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

## Prepare the Storage

Let's build the various objects we need.

First we need a persistent storage for our database. With Docker, we simply created a `volume`. With Kubernetes, we have to build a *volume claim* (`PersistentVolumeClaim`).  
Because there is not only one type of volume, like in Docker, but there are many and they vary a lot from a cloud provider to another. Which means, we don't know what it takes to create, say, a 10GB disk storage. And, we do not need to know, most of the time. That can be a Microsoft Azure Block Storage, an AWS, or Google Cloud Platform.

Let's claim some storage:

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/00-create-persistentvolumeclaim.yaml
```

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

A pale equivalent on Windows PowerShell goes like:

```posh
while(1){ clear ; kubectl get pods ; sleep 1 }
```

## Deploying the Database

This is done by creating a `Deployment` object. This is a very powerful object as it will create number of `Pods` (replicas) automatically and make sure they run at all times.

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/01-create-deployment-backend.yaml
```

On Windows, do this:

```posh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/01-create-deployment-backend-windows.yaml
```

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: mongodb
  labels:
    app: northwind
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: northwind
      tier: backend
  template:
    metadata:
      labels:
        app: northwind
        tier: backend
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

We can check the deployment is working:

```sh
kubectl get deployments
```
```
NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
mongodb   1         1         1            1           34m
```

```sh
kubectl describe deployment mongodb
```
```yaml
Name:                   mongodb
Namespace:              default
CreationTimestamp:      Mon, 13 May 2019 09:46:35 +0900
Labels:                 app=northwind
                        tier=backend
Annotations:            deployment.kubernetes.io/revision=1
Selector:               app=northwind,tier=backend
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=northwind
           tier=backend
  Containers:
   mongodb:
    Image:        mongo
    Port:         27017/TCP
    Host Port:    0/TCP
    Environment:  <none>
    Mounts:
      /data/db from data (rw)
  Volumes:
   data:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  mongodb
    ReadOnly:   false
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  <none>
NewReplicaSet:   mongodb-bf8c5ffb9 (1/1 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  35m   deployment-controller  Scaled up replica set mongodb-bf8c5ffb9 to 1
```

## Initializing the Database

To initialize the database, we will use the same technique we used when working with docker natively.  

In a shell, we need to give an access to the database from the local machine:

```sh
kubectl port-forward \
  $(kubectl get pod -l app=northwind,tier=backend -o jsonpath="{.items[0].metadata.name}") \
  27017:27017
```
For windows users, open a PowerShell session and type this intead:

```posh
 kubectl port-forward `
   (kubectl get pod -l app=northwind,tier=backend -o jsonpath="{.items[0].metadata.name}") `
   27017:27017
```

Here, note how we get the name of the Pod that runs the database.  
- we query the pods selecting (`-l` or `--selector`) for pods labeled app=northwind and tier=backend
- then we extract from the results the name of the first match

And, let's upload data:

```sh
for collection in categories customers employees-territories employees northwind order-details orders products regions shippers suppliers territories; do 
  echo "Importing Collection $collection"
  curl -sSL https://raw.githubusercontent.com/tmcnab/northwind-mongo/master/${collection}.csv | \
  docker run --rm -i mongo mongoimport -h host.docker.internal -d Northwind -c ${collection} --type csv --headerline
done
```

On Windows, open a PowerShell session and type this instead:

```posh
"categories","customers","employees-territories","employees","northwind","order-details","orders","products","regions","shippers","suppliers","territories" | `
ForEach {
  echo "Importing Collection $_"
  Invoke-RestMethod https://raw.githubusercontent.com/tmcnab/northwind-mongo/master/$_.csv | `
  docker run --rm -i mongo mongoimport -h host.docker.internal -d Northwind -c $_ --type csv --headerline
}
```

We can now stop the `port forward`.

There are more advanced ways (that a more Kubernetes spirit), but they are more complex, especially for an introduction to Kubernetes.

## Creating a Service for the Database

In Kubernetes, Pods and the external world cannot talk to Pods directly. In other words, there is no "route" between pods.
To receive traffic, Pods need to be paired with a `Service`.

You can see a `Service` as a proxy, or reverse proxy, that tells others (outside, other pods) "Here is a hostname and a port you can connect to, I will take care of sending your traffic the proper pods".

To simplify, there are mainly 2 types of `Services`: ClusterIP and LoadBalancer. The former is used between pods and the latter for inbound traffic.

Now, let's add the internal service for our database:

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/02-create-service-backend.yaml
```

```yaml
kind: Service
apiVersion: v1
metadata:
  name: mongodb
spec:
  selector:
    app:  northwind
    tier: backend
  ports:
    - name: mongodb
      port: 27017
      protocol: TCP
```

And get the information about that service:

```sh
kubectl get services 
```
```
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)     AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP     121d
mongodb      ClusterIP   10.103.137.61   <none>        27017/TCP   7s
```

```sh
kubectl describe service mongodb
```
```yaml
Name:              mongodb
Namespace:         default
Labels:            <none>
Annotations:       <none>
Selector:          app=northwind,tier=backend
Type:              ClusterIP
IP:                10.103.137.61
Port:              <unset>  27017/TCP
TargetPort:        27017/TCP
Endpoints:         10.1.0.33:27017
Session Affinity:  None
Events:            <none>
```

Wait, we never mentioned the pods in there?!? Well, no. We "selected" them (`selector` field) by their labels. This is far more powerful than pointing at a given pod, development:  
- we do not need the exact type of the object that runs the code (yes, there are way more than pods and deployments)
- we can select versions, environments, etc. the more labels you have, the more flexible you can be.
- pods that need to talk to the Database do not need to know the backend they will use, where it is, etc only how to access its service. This is called "decoupling"

## Deploying the website

Now, let's create the website deployment:

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/03-create-deployment-frontend.yaml
```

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
      tier: frontend
  template:
    metadata:
      labels:
        app: northwind
        tier: frontend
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

There is also a `env` section to give environment variables to the containers.

## Creating a Service for the website

As before for the Database, we need to create a `Service` to access the frontend website. This service will be different as it will allow the outside world to use the application. In other words, we need a `LoadBalancer` service...

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/04-create-service-frontend.yaml
```

```yaml
kind: Service
apiVersion: v1
metadata:
  name: northwind
spec:
  type: LoadBalancer
  selector:
    app:  northwind
    tier: frontend
  ports:
    - port: 8080
      targetPort: 3000
```

**Note:** if port 80 is already used on your laptop, use another port for the service.

Let's check the services:

```sh
kubectl get services
```
```
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP      10.96.0.1       <none>        443/TCP        121d
mongodb      ClusterIP      10.103.137.61   <none>        27017/TCP      31m
northwind    LoadBalancer   10.108.117.68   localhost     8080:30572/TCP 6s
```

We can see a new LoadBalancer Service that listens on the `localhost`. We would use Kubernetes on AWS, Azure, GCP, the external IP address would be a static IP address on the Internet.

Now, when you query the REST API of the service, you get stuff:

```
curl -sSL http://localhost:8080/api/v1/products
```
```
[{"_id":"5cd8d2dg56674ef"..... ]
```

Note: You can pipe the results in [jq](https://stedolan.github.io/jq), if you have it to see pretty json.

On Windows, you can use `iwr http://localhost:8080/api/v1/products` or open that URL in your browser.

Don't forget to do a `kubectl logs --follow xxx` on all pods in the website to see its internal logs, so you can see your requests in action.

Finally, open http://localhost:8080/ on your web browser, your fantastic app in Kubernetes will start cranking out results.

## Rolling updates

The REST API worked fine, but as you could see, the webpage is not looking great.  
Well, guess what, we heard through the grapevine there is a new version of the the Northwind website... Version 0.5.0, so it seems!

We need to roll it out on our Kubernetes cluster... For the sake of this exercise, it is better to keep a shell/PowerShell with a watch on the pods, so we can see the application being updated in real-time.

First, let's check the current version of the website:

```sh
kubectl describe deployment website
```

In the data, we can see the image: `gildas/mongo-northwind:0.0.1` which means the version is 0.0.1.

Now let's update the version we want for the deployment:

```sh
kubectl set image deployment/website \
  website=gildas/mongo-northwind:0.5.0
```

As soon as we hit enter, we can see new pods being created with the new version, and the old ones being terminated when it is safe enough.

We can check the success of the rollout by executing:

```sh
kubectl rollout status deployments/website
```

If something went wrong, like bugs in the new version or you mistyped the version or the image name, you can undo the rollout (back to what you had before):

```sh
kubectl rollout undo deployments/website
```

This was a very simple upgrade. Some more complex scenario can be covered like blue/green (gradually send traffic to the new version) or red/black (only one version gets the traffic [Netflix, Istio]) deployments.
Kubernetes does not support these automatically, but they are still achievable with a few kubectl commands (E.g.: [blue/green deployments](https://www.ianlewis.org/en/bluegreen-deployments-kubernetes)).

## Auto Scaling

We currently use 2 Pods to handle the website. But what if the traffic fluctuates? We might need many more pods early morning and not that many at night, e.g.?

Fortunately, Kubernetes has an object for that: `HorizontalPodAutoscaler` or `hpa`.

It is an object that will monitor some resources of the pods that implement a given `Deployment` and will create or delete pods as conditions are met.

Let's add one for our website:

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/05-create-hpa-frontend.yaml
```
```yaml
kind: HorizontalPodAutoscaler
apiVersion: autoscaling/v2beta1
metadata:
  name: northwind
  labels:
    app: northwind
spec:
  scaleTargetRef:
    kind:       Deployment
    apiVersion: apps/v1
    name:       website
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        targetAverageUtilization: 50
```

There is also a very quick way to add an `HorizontalPodAutoscaler`:

```sh
kubectl autoscale deployment website --min=2 --max=5 --cpu-percent=50
```

But the command line, as usual, is more limited than YAML descriptions.

## Kubernetes Dashboard

While I am a huge fan of command line interfaces, well, others would prefer UI to manage their Kubernetes cluster.

This is done very simply by applying some yaml script from Kubernetes.io themselves:

```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended/kubernetes-dashboard.yaml
```

Then create a user to connect to the dashboard:

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/06-create-dashboard-admin.yaml
```
```yaml
kind: ServiceAccount
apiVersion: v1
metadata:
  name: admin-user
  namespace: kube-system
```

And give that user some rights to use the dashboard and Kubernetes:

```sh
kubectl apply -f https://raw.githubusercontent.com/gildas/mongo-northwind/master/k8s/07-create-dashboard-admin-role.yaml
```
```yaml
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kube-system
```

You will need a *Token* to authenticate with the Dashboard. To retrieve the Token of the generated admin user:

```sh
kubectl -n kube-system describe \
  secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}') | \
  awk '/^token:/{print $2}'
```

On MacOS, you can pipe the result into `pbcopy`.

### Proxy the Dashboard

The simplest method, only to use on test/dev implementations, will use a simple proxy. In a shell, run:

```sh
kubectl proxy
```

Then open the page: http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy  

### NodePort service to the Dashboard

When the Kubernetes consists of only one node, we can use a NodePort service (this works well only with a single node Kubernetes):

```sh
kubectl edit service --namespace kube-system kubernetes-dashboard
```
And change the `type:` from `ClusterIP` to `NodePort`. Get the service list:

Or, for the die-hard command line people, like me:

```sh
kubectl patch service kubernetes-dashboard \
  --type='json' \
  --patch '[{"op":"replace","path":"/spec/type","value":"NodePort"}]'
```

```sh
kubectl get service --namespace kube-system kubernetes-dashboard
```
```
NAMESPACE     NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
default       kubernetes             ClusterIP   10.96.0.1       <none>        443/TCP         123d
docker        compose-api            ClusterIP   10.104.195.32   <none>        443/TCP         123d
kube-system   kube-dns               ClusterIP   10.96.0.10      <none>        53/UDP,53/TCP   123d
kube-system   kubernetes-dashboard   NodePort    10.99.143.46    <none>        443:32720/TCP   4h
```

Note the port that was assigned (here `32720`) and Browser to http://localhost:32720.

### Cluster Service

This is a most complex method, but it is the preferred one for production and security. I encourage people to master it. Took me a while....

To make the dashboard available as a cluster service (See [Jose Luis Gomez](http://www.joseluisgomez.com/containers/kubernetes-dashboard/)), we need to, allow the dashboard to be served by the API Server:

```sh
kubectl label service --namespace kube-system kubernetes-dashboard \
  kubernetes.io/cluster-service="true" \
  kubernetes.io/name=Dashboard
```

We need to import the Kubernetes user certificate to the browser:

On Linux:  
```sh
grep 'client-certificate-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >! kubecfg.crt
grep 'client-key-data'         ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >! kubecfg.key
```

On MacOS:  
```sh
grep 'client-certificate-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -D >! kubecfg.crt
grep 'client-key-data'         ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -D >! kubecfg.key
```

Then, bundle the certificate (**DO** give a password to the exported certificate):
```sh
openssl pkcs12 -export -clcerts -inkey kubecfg.key -in kubecfg.crt -out kubecfg.p12 -name "kubernetes-client"
```

Import the pem certificate in your browser or in your certificate vault (Keychain on MacOS).

Happy browsing!

## Logging

https://kubernetes.io/docs/concepts/cluster-administration/logging/#cluster-level-logging-architectures

## Monitoring
