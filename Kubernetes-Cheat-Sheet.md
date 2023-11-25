## 1. Minikube (For local development)
Minikube runs a single-node Kubernetes cluster inside a virtual machine (VM) on your machine.

### Steps
```
# Starts a local kubernetes cluster
minikube start

# Run the Kubernetes Dashboard on browser
minikube dashboard

# Run this command for each file. This will push the deployment and service to the cluster.
kubectl apply -f [file-name.yaml]

## 2. Kubectl

### Startup
1. Assuming if you have Kubernetes installed on your computer, you need to setup the cluster first inside the config file in .kube directory. You can find the config file in the following path: ~/.kube/config
2. Open the file and configure the cluster (copy-paste the kubeconf.yaml file given inside config file) 
3. Now you can run the following commands to check the cluster status
```
kubectl get nodes
```
The command should show your cluster name and status as ready.

### Deployment and services
There should be 2 files for each deployment and service. For example, if you want to deploy a nodejs application, you need to create 2 files: nodejs-deployment.yaml and nodejs-service.yaml. The deployment file contains the configuration of the application and the service file contains the configuration of the service.
```
# Apply each file to the cluster. This will create the deployment and service
kubectl apply -f [file-name.yaml]

# This command deploys the Kubernetes Dashboard
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0/aio/deploy/recommended.yaml
```

## To connect to our API, follow these steps :
1. Get our Internal IP
```
kubectl get nodes -o wide
```
2. Get our services port
```
kubectl get services -o wide
```
3. Go to our web browser and type in the address and port of our service.  In our case, it should be something like :
```
10.194.33.112:30101/swagger/index.html
[host]:[port]
```


## Some commands to make sure everything goes well
#### Shows everything in the namespace
```
kubectl get all --namespace team7-namespace
```
#### Show the services
```
kubectl get services
```
#### Show the deployments
```
kubectl get deployment
```
#### Delete a specific service
```
kubectl delete service [name-of-service]
```
#### Delete a specific deployment
```
kubectl delete deployment [name-of-deployment]
```
#### Get logs of cluster
```
kubectl cluster-info dump
```
