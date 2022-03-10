# Installation Pre-Checks
Within the Github space, you will find the following folders that are important for a proper installation of Kub-IC. It is important that you follow the steps shown.
* Deployments Folder ([link](https://github.com/edgeNEXUS/kubernetes-ingress/tree/master/deployments))
* Scripts Folder ([link](https://github.com/edgeNEXUS/kubernetes-ingress/tree/master/scripts))

# Installation using the kubectl command
The Edgenexus Kub-IC ingress controller works in conjunction with the Edgenexus EdgeADC load balancer that resides outside of the Kubernetes network.
In order to be able to load balance the Kubernetes endpoints, we need to enable the Kub-IC controller to talk to the EdgeADC.

## Step 1 - RESTful API Paths
Open a command console and run the commands shown below to enable Kub-IC to use custom TEST resource paths on the Kubernetes API server.

`kubectl apply -f common/crds/k8s.edgenexus.io_globalconfigurations.yaml`  
`kubectl apply -f common/crds/k8s.edgenexus.io_policies.yaml`  
`kubectl apply -f common/crds/k8s.edgenexus.io_transportservers.yaml`  
`kubectl apply -f common/crds/k8s.edgenexus.io_virtualserverroutes.yaml`  
`kubectl apply -f common/crds/k8s.edgenexus.io_virtualservers.yaml`  

You can prefix the location of the file with `https://github.com/edgeNEXUS/kubernetes-ingress/blob/master/deployments/`, or you can download the folder to your local system. We recommend the pre-fix method to ensure that you always use the latest files.

## Step 2 - Deploying the Kub-IC Ingress Controller

Within the Deployments folder there is a file called `deploy-edgenexus-ic-cloud.yaml`. Download link [here](https://github.com/edgeNEXUS/kubernetes-ingress/blob/master/deployments/deploy-edgenexus-ic-cloud.yaml).

You will need to download this file to your Kubernetes system and edit it prior to deployment. Find the following line items and edit the values accordingly to suit your EdgeADC installation.

`loadBalancerIP: 192.168.2.132` *(This is the management IP address for the EdgeADC)*  
`-edge-balancer-ip=192.168.2.132` *(This is the management IP address for the EdgeADC)*  
`-edge-external-ip=192.168.2.135` *(This is the Ingress VIP that will be used for the Services)*  
`-edge-balancer-user=admin` *(change this only if you have changed the admin login name)*  
`-edge-balancer-pass=jetnexus` *(change this if you have changed the password for the admin user)*  

Once you have made the changes, we can issue the deploy command. From within the command line console type:

`kubectl apply -f deploy-edgenexus-ic-cloud.yaml`

As the deployment proceeds, you will see the following information on-screen.

`# namespace/edgenexus-ingress created`  
`# serviceaccount/edgenexus-ingress created`  
`# serviceaccount/edgenexus-ingress configured`  
`# secret/edgenexus-ingress-default-server-tls created`  
`# configmap/edgenexus-ingress created`  
`# configmap/edgenexus-ingress-leader-election created`  
`# clusterrole.rbac.authorization.k8s.io/edgenexus-ingress created`  
`# clusterrolebinding.rbac.authorization.k8s.io/edgenexus-ingress created`  
`# service/edgenexus-ingress created` 
`# deployment.apps/edgenexus-ingress created`  
`# ingressclass.networking.k8s.io/edgenexus created`  

You can get details of the Kub-IC deployment by using the following commands:

`kubectl describe svc edgenexus-ingress --namespace=edgenexus-ingress`  
`kubectl get pods --all-namespaces`  
`kubectl get events --namespace=edgenexus-ingress`  

The Kub-IC ingress controller is now installed and ready for use.

