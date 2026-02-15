# https://kind.sigs.k8s.io/docs/user/quick-start

# creating the cluster.

kind create cluster # Default cluster context name is `kind`.
...
kind create cluster --name single-node-demo

In order to interact with a specific cluster, you only need to specify the cluster name as a context in kubectl:

kubectl cluster-info --context kind-kind
kubectl cluster-info --context kind-kind-2

kind create cluster --name 4-node-cluster --config=multi-node-k8s-cluster.yaml

# Get cluster

kind get clusters

SHUBHAMs-MacBook-Air:~ shubhamsaurav$ kind get clusters
single-node-demo
SHUBHAMs-MacBook-Air:~ shubhamsaurav$ kubectl config current-context
kind-single-node-demo

# deleting a cluster

If you created a cluster with kind create cluster then deleting is equally simple:

kind delete cluster

If the flag --name is not specified, kind will use the default cluster context name kind and delete that cluster.

# Loading an Image Into Your Cluster

kind load docker-image my-app:latest
kind load docker-image my-app:latest my-db:latest my-cache:latest

Note: If using a named cluster you will need to specify the name of the cluster:
kind load docker-image my-app:latest --name test-cluster

workflow:
docker build -t my-custom-image:unique-tag ./my-image-dir
kind load docker-image my-custom-image:unique-tag
kubectl apply -f my-manifest-using-my-image.yaml


# creating dash-board

kubectl delete namespace kubernetes-dashboard

kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.6.1/aio/deploy/recommended.yaml

kubectl get pods -n kubernetes-dashboard

kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443

now need to create the token

1. create service acc for dash-board access
kubectl create serviceaccount dashboard-admin-sa -n kubernetes-dashboard

2. give it admin permissions
kubectl create clusterrolebinding dashboard-admin-sa \
  --clusterrole=cluster-admin \
  --serviceaccount=kubernetes-dashboard:dashboard-admin-sa

3. generte login token
kubectl -n kubernetes-dashboard create token dashboard-admin-sa


