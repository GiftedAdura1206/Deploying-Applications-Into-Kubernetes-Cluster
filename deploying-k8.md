## Deploying Applications Into Kubernetes Cluster
In this project, we will build upon our knowledge of Kubernetes architecture, and begin to deploy applications on a K8s cluster. Kubernetes has a lot of moving parts; it operates with several layers of abstraction between our application and host machines where it runs. So many terms, and capabilities that is not realistic to learn it all at once. Hence, we will be introduced to as many concepts as possible, but gradually.

### Deploying a random Pod

Lets deploy a basic Nginx container to run inside a Pod.
- Create a Pod yaml manifest on your master node

        sudo cat <<EOF | sudo tee ./nginx-pod.yaml
        apiVersion: v1
        kind: Pod
        metadata:
        name: nginx-pod
        spec:
        containers:
        - image: nginx:latest
            name: nginx-pod
            ports:
            - containerPort: 80
            protocol: TCP
        EOF

- Apply the manifest with the help of `kubectl`
        
        kubectl apply -f nginx-pod.yaml

Get an output of the pods running in the cluster

![alt text](<images/image 1.png>)

        kubectl get pods

![alt text](<images/image 2.png>)

- To see other fields introduced by kubernetes after you have deployed the resource, simply run below command, and examine the output. You will see other fields that kubernetes updates from time to time to represent the state of the resource within the cluster. `-o` simply means the output format.

        kubectl get pod nginx-pod -o yaml 

or

        kubectl describe pod nginx-pod

### Accessing the app from the browser

We have a Pod with Nginx container, so we need to access it from the browser. But all you have is a running Pod that has its own IP address which cannot be accessed through the browser. To achieve this, we need another Kubernetes object called `Service` to accept our request and pass it on to the Pod.

A Service is a Kubernetes resource that receives client requests and forwards them to the target Pods using their IP addresses. Running the command below will display a Pod’s IP, but that address is not directly accessible from outside the cluster.

    kubectl get pod nginx-pod  -o wide 

![alt text](<images/image 3.png>)

- Let us try to access the Pod through its IP address from within the K8s cluster.

        curlimages/curl

-   Run kubectl to connect inside the container

        kubectl run curl-test --image=nicolaka/netshoot --rm -it

-   Run curl and point to the IP address of the Nginx Pod (Use the IP address of your own Pod)

        curl -v 10.244.0.23:80

![alt text](<images/image 4.png>)

If your solution is intended for internal use only, avoiding public internet exposure may seem acceptable, but directly targeting a Pod’s IP is unreliable because Pods are ephemeral and their IPs change when they die. Kubernetes solves this with a `Service`, which abstracts Pod IPs behind a stable, human-readable DNS name, acting as a load balancer and reverse proxy that routes requests to healthy Pods. By referencing the Service name instead of Pod IPs, clients remain resilient as Pods are replaced.

Let us create a service to access the `Nginx Pod`

-   Create a Service `yaml` manifest file

        sudo cat <<EOF | sudo tee ./nginx-service.yaml
        apiVersion: v1
        kind: Service
        metadata:
        name: nginx-service
        spec:
        selector:
            app: nginx-pod 
        ports:
            - protocol: TCP
            port: 80
            targetPort: 80
        EOF

-   Create a `nginx-service` resource by applying your manifest

        kubectl apply -f nginx-service.yaml

![alt text](<images/image 5.png>)

-   Check the created service

        kubectl get service

![alt text](<images/image 6.png>)

The TYPE column in the output shows that there are different service types.

-   ClusterIP
-   NodePort
-   LoadBalancer &
-   Headless Service

Since we did not specify any type, it is obvious that the default type is ClusterIP

Now that we have a service created, how can we access the app? Since there is no public IP address, we can leverage `kubectl`'s port-forward functionality.

        kubectl  port-forward svc/nginx-service 8089:80

8089 is an arbitrary port number on your laptop or client PC, and we want to tunnel traffic through it to the port number of the `nginx-service` 80.

![alt text](<images/image 7.png>)

This won’t work yet because the Service has no way to identify which Pod(s) it should route traffic to. In a cluster with many Pods, you must explicitly scope the Service to the intended targets. Do this by adding distinguishing labels to the Pod manifest (e.g., `app: nginx, tier: frontend`) and configuring the Service’s selector field to match those labels. Once the labels and selector align, the Service can reliably discover and forward requests only to the correct Pod(s).

-   Update the Pod manifest with the below and apply the manifest:

        apiVersion: v1
        kind: Pod
        metadata:
        name: nginx-pod
        labels:
            app: nginx-pod  
        spec:
        containers:
        - image: nginx:latest
            name: nginx-pod
            ports:
            - containerPort: 80
            protocol: TCP

![alt text](<images/image 8.png>)

Notice that under the metadata section, we have now introduced labels with a key field called app and its value nginx-pod. This matches exactly the selector key in the service manifest.

The key/value pairs can be anything you specify. These are not Kubernetes specific keywords. As long as it matches the selector, the service object will be able to route traffic to the Pod.

-   Apply the manifest with:

        kubectl apply -f nginx-pod.yaml

-   Run kubectl port-forward command again

        kubectl  port-forward svc/nginx-service 8089:80

Output:

        kubectl  port-forward svc/nginx-service 8089:80
        Forwarding from 10.101.243.33:8089 -> 80
        Forwarding from [::1]:8089 -> 80

Then go to your web browser and enter `localhost:8089` - You should now be able to see the nginx page in the browser.

![alt text](<images/image 9.png>)

To understand this, run:

        kubectl get service nginx-service -o wide

![alt text](<images/image 10.png>)

As previously noted, the service is of type ClusterIP. In the output above, it is assigned the internal IP address `10.101.71.130`, which functions as an internal load balancer within the cluster. This IP receives incoming requests and routes them to the IP address of any Pod matching the specified selector label—in this case, `app=nginx-pod`. If multiple Pods share this label, the service automatically distributes traffic among them using a round-robin load-balancing strategy.

        kubectl get pod nginx-pod --show-labels

![alt text](<images/image 11.png>)

### Expose a Service on a server's public IP address & static port

In some cases, it may be necessary to access an application directly using the public IP address of the server, or in Kubernetes terminology, the node, on which the Pod is running. This is where the NodePort service type becomes useful, as it exposes the application on a static port of the node’s IP address, enabling external access. By default, NodePorts use ports in the 30000–32767 range, meaning the exposed port often differs from the application’s internal port (for example, port 80 might be mapped to 30080).

Update the nginx-service `yaml` to use a NodePort Service.

        apiVersion: v1
        kind: Service
        metadata:
           name: nginx-service
        spec:
           type: NodePort
         selector:
           app: nginx-pod
        ports:
          - protocol: TCP
            port: 80
            nodePort: 30080

What has changed is:

- Specified the type of service (Nodeport)
- Specified the NodePort number to use.

To access the service, you must:

- Allow the inbound traffic in your EC2's Security Group to the NodePort range 30000-32767
- Get the public IP address of the node the Pod is running on, append the nodeport and access the app through the browser.

You must understand that the port number 30080 is a port on the node in which the Pod is scheduled to run. If the Pod ever gets rescheduled elsewhere, that the same port number will be used on the new node it is running on. So, if you have multiple Pods running on several nodes at the same time - they all will be exposed on respective nodes' IP addresses with a static port number.

### How Kubernetes ensures desired number of Pods is always running?

When a Pod manifest is defined and applied, it creates a Pod that continues running until it is terminated due to an event such as an error, node reboot, or other disruption. However, if we need to ensure that a minimum number of identical Pods—say, three replicas—are always running, we use a ReplicaSet (RS) object. The ReplicaSet’s primary purpose is to maintain a stable set of Pod replicas at all times, ensuring high availability and consistent application performance by automatically creating or replacing Pods as needed.

Let us delete our nginx-pod Pod:

    kubectl delete -f nginx-pod.yaml

Output:

    pod "nginx-pod" deleted

### Create a ReplicaSet
Let us create a rs.yaml manifest for a ReplicaSet object:

```python
#Part 1
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    app: nginx-pod
#Part 2
  template:
    metadata:
      name: nginx-pod
      labels:
         app: nginx-pod
    spec:
      containers:
      - image: nginx:latest
        name: nginx-pod
        ports:
        - containerPort: 80
          protocol: TCP
```
```python
kubectl apply -f rs.yaml
```
```python
kubectl get pods
```
![alt text](<images/image 12.png>)

Here we see three ngix-pods with some random suffixes (e.g., -bqqgb) - it means, that these Pods were created and named automatically by some other object (higher level of abstraction) such as ReplicaSet.

Try to delete one of the Pods:

        kubectl delete po nginx-pod-bqqgb

 ![alt text](<images/image 13.png>)

You can see, that we still have all 3 Pods, but one has been recreated

Explore the ReplicaSet created:

        kubectl get rs -o wide

![alt text](<images/image 14.png>)

Notice, that ReplicaSet understands which Pods to create by using SELECTOR key-value pair.

### Scale ReplicaSet up and down:

In general, there are 2 approaches of Kubernetes Object Management: imperative and declarative.

Let us see how we can use both to scale our Replicaset up and down:

Imperative:

        kubectl scale rs nginx-rs --replicas=5

![alt text](<images/image 15.png>)

Declarative:

To scale down, Declarative way would be employed. Open our rs.yaml manifest, change desired number of replicas in respective section

spec:
  replicas: 3

        kubectl apply -f rs.yaml

![alt text](<images/image 16.png>)

Another practice is to run

        kubectl edit -f rs.yaml

### Advanced label matching

So far, we used a simple selector that just matches a key-value pair and check only 'equality':

        selector:
           app: nginx-pod

But in some cases, we want ReplicaSet to manage our existing containers that match certain criteria, we can use the same simple label matching or we can use some more complex conditions, such as:

        - in
        - not in
        - not equal
        - etc...

Let us look at the following manifest file:

```python
apiVersion: apps/v1
kind: ReplicaSet
metadata: 
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      env: prod
    matchExpressions:
    - { key: tier, operator: In, values: [frontend] }
  template:
    metadata:
      name: nginx
      labels: 
        env: prod
        tier: frontend
    spec:
      containers:
      - name: nginx-container
        image: nginx:latest
        ports:
        - containerPort: 80
          protocol: TCP

```
In the specification file above, the selector section includes both matchLabels and matchExpressions to define key-value criteria for identifying target Pods. The matchLabels field functions the same way as an equality-based selector, while matchExpressions allows for more advanced, set-based selection logic. This capability represents one of the key distinctions between a ReplicaSet and the older, now-deprecated ReplicationController.

Get the replication set:

![alt text](<images/image 17.png>)

### Using AWS Load Balancer to access your service in Kubernetes.
Previously, we accessed the Nginx service using ClusterIP and NodePort, but Kubernetes also provides another service type, LoadBalancer. This service type not only creates a Service object within the cluster but also provisions an external load balancer (such as an Elastic Load Balancer (ELB) in AWS) to route external traffic to your application. To explore this functionality, update your service manifest to use the LoadBalancer type, ensuring that the service’s selector correctly references the Pods managed by your ReplicaSet.

```python
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  selector:
    tier: frontend
  ports:
    - protocol: TCP
      port: 80 # This is the port the Loadbalancer is listening at
      targetPort: 80 # This is the port the container is listening at
```
![alt text](<images/image 18.png>)

        kubectl apply -f nginx-service.yaml
Get the newly created service :

        kubectl get service nginx-service

 ![alt text](<images/image 19.png>)       

 An ELB resource will be created in your AWS console.

 A Kubernetes component in the control plane called **Cloud-controller-manager** is responsible for triggeriong this action. It connects to your specific cloud provider's (AWS) APIs and create resources such as Load balancers. It will ensure that the resource is appropriately tagged:

        kubectl get service nginx-service -o yaml

```python
apiVersion: v1
kind: Service
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"nginx-service","namespace":"default"},"spec":{"ports":[{"port":80,"protocol":"TCP","targetPort":80}],"selector":{"app":"nginx-pod"},"type":"LoadBalancer"}}
  creationTimestamp: "2021-06-18T16:24:21Z"
  finalizers:
  - service.kubernetes.io/load-balancer-cleanup
  name: nginx-service
  namespace: default
  resourceVersion: "21824260"
  selfLink: /api/v1/namespaces/default/services/nginx-service
  uid: c12145d6-a8b5-491d-95ff-8e2c6296b46c
spec:
  clusterIP: 10.100.153.44
  externalTrafficPolicy: Cluster
  ports:
  - nodePort: 31388
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    tier: frontend
  sessionAffinity: None
  type: LoadBalancer
status:
  loadBalancer:
    ingress:
    - hostname: ac12145d6a8b5491d95ff8e2c6296b46-588706163.eu-central-1.elb.amazonaws.com
```
![alt text](<images/image 20.png>)

- A clusterIP key is updated in the manifest and assigned an IP address. Even though you have specified a Loadbalancer service type, internally it still requires a clusterIP to route the external traffic through.
- In the ports section, nodePort is still used. This is because Kubernetes still needs to use a dedicated port on the worker node to route the traffic through. Ensure that port range 30000-32767 is opened in your inbound Security Group configuration.
- More information about the provisioned balancer is also published in the .status.loadBalancer field.
status:
 ```python
  loadBalancer:
    ingress:
    - hostname: ac12145d6a8b5491d95ff8e2c6296b46-588706163.eu-central-1.elb.amazonaws.com
 ```
Copy and paste the load balancer's address to the browser, and you will access the Nginx service

#### Deployment
A Deployment is a higher-level abstraction built on top of ReplicaSets and Pods, offering a more advanced and flexible way to manage application lifecycles. It automates the deployment and updating of ReplicaSets, supports seamless rollbacks to previous versions, and provides declarative control over application updates, making it ideal for performing rolling updates with zero downtime. Official Kubernetes guidelines strongly recommend using Deployments to manage ReplicaSets instead of interacting with ReplicaSets directly.

- Using the Deployment feature, let us delete the ReplicaSet

       kubectl delete rs nginx-rs

- Understand the layout of the `deployment.yaml` manifest below. Lets go through the 3 separated sections:

```python
# Section 1 - This is the part that defines the deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    tier: frontend

# Section 2 - This is the Replica set layer controlled by the deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      tier: frontend

# Section 3 - This is the Pod section controlled by the deployment and selected by the replica set in section 2.
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```
- Putting them together

```python
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```
- Get the Deployment

      kubectl apply -f deployment.yaml

![alt text](<images/image 21.png>)

- Get the ReplicaSet

![alt text](<images/image 22.png>)

- Get the Pods

![alt text](<images/image 23.png>)

- Scale the replicas in the Deployment to 15 Pods

![alt text](<images/image 24.png>)

- Exec into one of the Pod's container to run Linux commands

- Check the content of the default Nginx configuration file

![alt text](<images/image 26.png>)

Now, as we have got acquainted with most common Kubernetes workloads to deploy applications:

### Persisting Data for Pods
Deployments are inherently stateless, meaning that any data stored within a Pod’s container is ephemeral and will not persist once the Pod is terminated. For example, if you modify the `index.html` file inside a running container and the Pod subsequently dies or is replaced, those changes will be lost because the newly created Pod starts with a fresh file system.

```python
NAME                                READY   STATUS        RESTARTS   AGE
nginx-deployment-bd465458f-8csrc   0/1     Terminating   0          45m
nginx-deployment-bd465458f-94766   1/1     Terminating   0          45m
nginx-deployment-bd465458f-9cq7g   0/1     Terminating   0          62m
nginx-deployment-bd465458f-fjsck   1/1     Terminating   0          45m
nginx-deployment-bd465458f-frkhk   1/1     Terminating   0          45m
nginx-deployment-bd465458f-hhz8v   0/1     Terminating   0          45m
nginx-deployment-bd465458f-kngz5   1/1     Terminating   0          45m
nginx-deployment-bd465458f-lwmcx   0/1     Terminating   0          45m
nginx-deployment-bd465458f-mlhjl   0/1     Terminating   0          45m
nginx-deployment-bd465458f-mmccf   0/1     Terminating   0          45m
nginx-deployment-bd465458f-nfg6j   1/1     Running       0          62m
nginx-deployment-bd465458f-s6t6b   1/1     Terminating   0          62m
nginx-deployment-bd465458f-vd2vq   0/1     Terminating   0          45m
nginx-deployment-bd465458f-xlx88   1/1     Terminating   0          45m
nginx-deployment-bd465458f-xxrbr   0/1     Terminating   0          45m
```

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-bd465458f-nfg6j   1/1     Running   0          64m

- Exec into the running container (figure out the command yourself)

- Install `vim` so that you can edit the file

        apt-get update
        apt-get install vim

Update the content of the file and add the code below `/usr/share/nginx/html/index.html`

```python
<!DOCTYPE html>
<html>
<head>
<title>Welcome to DAREY.IO!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to DAREY.IO!</h1>
<p>I love experiencing Kubernetes</p>

<p>Learning by doing is absolutely the best strategy at 
<a href="https://darey.io/">www.darey.io</a>.<br/>
for skills acquisition
<a href="https://darey.io/">www.darey.io</a>.</p>

<p><em>Thank you for learning from DAREY.IO</em></p>
</body>
</html>
```

![alt text](<images/image 27.png>)

Check the browser - You should see this

![alt text](<images/image 28.png>)

Now, delete the only running Pod so that a new one is automatically recreated

kubectl delete po nginx-deployment-56466d4948-tg9j8

Refresh the web page - You will see that the content you saved in the container is no longer there. That is because Pods do not store data when they are being recreated - that is why they are called `ephemeral` or `stateless`.