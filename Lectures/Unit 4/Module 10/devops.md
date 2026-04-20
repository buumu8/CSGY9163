# Minikube
- Master and Worker processes in one node
- it is one node K8s cluster

# Kubectl
- Api Server is the main gate
- Kubectl helps communicate with Api Server to command line

# Commands
minikube start --vm-driver=hyperkit
minikube get nodes
kubectl version
kubectl create deployment nginx-depl --image=nginx
kubectl get pods
kubectl get replicaset
kubectl logs nginx-depl-66859c8f65-vfjjk
kubectl create deployment mongo-depl --image=mongo
kubectl logs mongo-depl-67f895857c-fkspm
kubectl exec -it mongo-depl-67f895857c-fkspm
kubectl delete deployment mongo-depl
kubectl apply -f nginx-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: nginx-deployment
    labels:
        app: nginx
spec: # spec for deployment
    replicas: 1
    selector:
        matchLabels:
            app: nginx
    template: #  below here specifies a pod
        metadata:
            labels:
                app: nginx
        spec: # spec for the pods
            containers:
            - name: nginx
              image: nginx: 1.16
              ports:
              - containerPort: 80       
```

# YAML: configuration files
- strict indentation
- Each configuration file has 3 parts
    - metadata
    - specification
    - status (automatically generated -  basis of self-healing)
- Service selector connects to the labels of the deployment
- Service need ports setting (targetPort should match with container setting)

# Pod
- smallest unit of K8s
- Abstraction over container
- Usually 1 application per Pod
- Each Pod gets its own IP address
- New IP address on re-creation

# Service
- permanent IP address attached to each pod
- if pod dies, service will stay
- Ingress => External Service

# ConfigMap
- external configuration of your application
- contains url and port of the database etc.

# Secret
- used to store secret data in base64 encoded

# Volumes
- attach physical storage on a local machine to the pod

# Worker Nodes
- each node has multiple pods on it
- 3 processes must be installed on every node
    - container runtime
    - kubelet
        - interacts with both the container and node
    - kube proxy

# Master
- Api Server
    - cluster gateway
    - validates requests
- Scheduler
    - where to put the pod?
- Controller Manager
    - detect and reschedule pod state changes
- Etcd
    - the cluster brain
    - cluster changes get stored in the etcd
    - is a key-value stored
    - Application data is not stored in etcd

# Sealed Secrets
- SealedSecrets allow you to encrypt secrets to safety store in a public repository
