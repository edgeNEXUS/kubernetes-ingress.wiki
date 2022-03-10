# Installation Pre-Checks
Within the Github space, you will find the following folders that are important for a proper installation of Kub-IC. It is important that you follow the steps shown.
* Deployments Folder ([link](https://github.com/edgeNEXUS/kubernetes-ingress/tree/master/deployments))
* Scripts Folder ([link](https://github.com/edgeNEXUS/kubernetes-ingress/tree/master/scripts))

# Installation Step 1 - RESTful API Paths
Open a command console and run the commands shown below to enable Kub-IC to use custom TEST resource paths on the Kubernetes API server.

`kubectl apply -f common/crds/k8s.edgenexus.io_globalconfigurations.yaml`<br>
`kubectl apply -f common/crds/k8s.edgenexus.io_policies.yaml`<br>
`kubectl apply -f common/crds/k8s.edgenexus.io_transportservers.yaml`<br>
`kubectl apply -f common/crds/k8s.edgenexus.io_virtualserverroutes.yaml`<br>
`kubectl apply -f common/crds/k8s.edgenexus.io_virtualservers.yaml`

You can prefix the location of the file with `https://github.com/edgeNEXUS/kubernetes-ingress/blob/master/deployments/`, or you can download the folder to your local system. We recommend the pre-fix method to ensure that you always use the latest files.
# Installation Step 2 - Deploy the Kub-IC Ingress Controller
Within the Deployments folder there is a file called `deploy-edgenexus-ic-cloud.yaml`. Download link [here](https://github.com/edgeNEXUS/kubernetes-ingress/blob/master/deployments/deploy-edgenexus-ic-cloud.yaml).

You will need to download this file to your Kubernetes system and edit it prior to deployment. Find the following line items and edit the values accordingly to suit your EdgeADC installation.

* loadBalancerIP: 192.168.2.132 (This is the management IP address for the EdgeADC)
* -edge-balancer-ip=192.168.2.132 (This is the management IP address for the EdgeADC)
* -edge-external-ip=192.168.2.135 (This is the Ingress VIP that will be used for the Services)
* -edge-balancer-user= admin (change this only if you have changed the admin login name)
* -edge-balancer-pass=jetnexus (change this if you have changed the password for the admin user)

ab
c
d

