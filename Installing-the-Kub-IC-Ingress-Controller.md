# What is an Ingress Controller?
The Kubernetes Ingress Controller (Kub-IC) is a highly specialized load balancing technology specifically designed for Kubernetes environments that alleviate the difficulties associated with traffic routing application traffic, providing a bridge between the Kubernetes services and the outside world.
# How does the Kub-IC Ingress Controller work?
![](https://edgenexus.io/docs/gh-wiki-images/Kubernetes%20Overview.jpg)

The above diagram shows where the Kub-IC ingress controller resides, and the information below explains how it works.

The Kub-IC ingress controller is much like a gateway that directs traffic as instructed by the EdgeADC to specific Pods operating on the K8 cluster.

The Kub-IC ingress controller works as a unified system with the EdgeADC outside the Kubernetes platform. Kub-IC automatically creates the virtual services and associated settings, including the ‘real servers’, the representative Pods within Kubernetes.

The Kub-IC ingress controller is equipped with a monitoring methodology to ascertain the health and availability of Pods running in the load-balanced group and automatically adjusts the load balancing policies accordingly. As Pods are replicated or removed, Kub-IC talks to the EdgeADC using its API and configures the EdgeADC accordingly.

The Kub-IC ingress controller performs on both Layer 4 and Layer 7 topologies, enabling you to utilize all the functionality and power of the EdgeADC, including flightPATH, GSLB, and WAF.


# Installation Pre-Checks
Within the Github space, you will find the following folders that are important for a proper installation of Kub-IC. It is important that you follow the steps shown.
* Deployments Folder ([link](https://github.com/edgeNEXUS/kubernetes-ingress/tree/master/deployments))
* Scripts Folder ([link](https://github.com/edgeNEXUS/kubernetes-ingress/tree/master/scripts))

# Installation using the kubectl command
The Edgenexus Kub-IC ingress controller works in conjunction with the Edgenexus EdgeADC load balancer that resides outside of the Kubernetes network.
In order to be able to load balance the Kubernetes endpoints, we need to enable the Kub-IC controller to talk to the EdgeADC.

## Step 1 - RESTful API Paths
Open a command console and run the commands shown below to enable Kub-IC to use custom REST resource paths on the Kubernetes API server.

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

