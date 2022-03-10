Now that the installation of Kub-IC has finished, we can test it using some sample scripts provided from the Community.
# Testing Stage 1 - Deploying the test Services

In the Deployments folder you will find several .yaml files that allow you to set up a set of test Services. These are **echo** and **httpbin**.

To deploy these Services, you can use the URL prefix (https://github.com/edgeNEXUS/kubernetes-ingress/blob/master/) we stated earlier, or download them to your Kubernetes platform. The commands you need to enter are:

    kubectl apply -f 010-deploy-echo.yaml
    kubectl apply -f 011-deploy-httpbin.yaml

In order to check that the deployment process has been successful, the following command should be entered for each of the Services.

    kubectl get services -n echo

    # NAME           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE   
    # echo-service   ClusterIP   10.101.119.221   <none>        80/TCP    39h

    kubectl get events --namespace=echo

    # LAST SEEN   TYPE     REASON           OBJECT                                MESSAGE
    # 15s         Normal   SandboxChanged   pod/echo-deployment-b97d6c86f-pphwv   Pod sandbox changed, it will be killed and re-created.
    # 14s         Normal   Pulling          pod/echo-deployment-b97d6c86f-pphwv   Pulling image "mendhak/http-https-echo"
    # 13s         Normal   Pulled           pod/echo-deployment-b97d6c86f-pphwv   Successfully pulled image "mendhak/http-https-echo" in 1.026127723s
    # 13s         Normal   Created          pod/echo-deployment-b97d6c86f-pphwv   Created container echo
    # 13s         Normal   Started          pod/echo-deployment-b97d6c86f-pphwv   Started container echo
    # 42s         Normal   AddedOrUpdated   ingress/echo-ingress                  Configuration for echo/echo-ingress was added or updated  

    kubectl get services -n httpbin

    # NAME      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
    # httpbin   ClusterIP   10.110.41.17   <none>        80/TCP    39h

Although we have not detailed the results here, you can run the get events command for the httpbin Service.

# Testing Stage 2 - Enabling the sample Services
Now that we have deployed the sample Services, we need to enable them for ingress. For this, we have provided two .yaml files: 020-ingress-echo.yaml and 021-ingress-httpbin.yaml, both of which are within the Deployments folder.

Please note that the 020-ingress-echo.yaml has an SSL certificate integrated for HTTPS communications. The definition of this SSL is as follows:

    apiVersion: v1
    kind: Secret
    metadata:
      name: echo-secret
      namespace: echo
    type: kubernetes.io/tls
    data:
      tls.crt: LS0tLS...
      tls.key: LS0tLS...

In the current example configuration, the EdgeADC API server address is `192.168.2.132`, and the Virtual Service IP for Kubernetes endpoint access is `192.168.2.135`. You may have changed this for your infrastructure requirements. The Kub-IC ingress controller creates the following when a service is enabled.

* An Ingress VIP/VS (*in our case, 192.168.2.135*) - this is directed a Real Server which is the private internal VIP (*see next item*)
* A private internal VIP that starts with a 127 octet, and uses the last three octets of the Ingress VIP - so in this case 127.168.2.132
* The Real Servers, which are the IP address of the Pods comprising the Service
* A flightPATH rule(s) as specified in the Service .yaml file

#### See the example image below showing the VIP/VS created and the Real Servers (Pods).
![](https://edgenexus.io/docs/gh-wiki-images/Showing%20Pods.jpg)

#### See the example image below showing the flightPATH rule created.
![](https://edgenexus.io/docs/gh-wiki-images/Showing%20FP%20Rules.jpg)

#### See the example image below showing the allocation of the flightPATH rule to the VIP/VS.
![](https://edgenexus.io/docs/gh-wiki-images/Showing%20FP%20Rule%20Allocation.jpg)

On enabling the sample services, you can examine how the Kub-IC ingress controller works by looking at the log output. We have provided a diagnostic script within the Scripts folder for this purpose, called *ingress-diag.sh*.

On running this, you will see something like the example below:

    2021-10-04 18:29:53 +0000 [14] [info ] edge/manager/web: Received request to return version of applied YAML config
    2021-10-04 18:29:53 +0000 [14] [info ] edge/manager/web: Return config version: 0
    2021-10-04 18:29:54 +0000 [275] [warn ] edge/clientapi/request/flightpath: ALB API request to drag-n-drop FPs raised a warning in manage_vs_fps(): 'Terminal flightPATH rule Kubernetes Ingress 1633372143.20388 can prevent later rules from running.'
    2021-10-04 18:29:54 +0000 [14] [info ] edge/clientapi/feed: Created and enabled flightPATH 'Kubernetes Ingress 1633372143.20388' for 192.168.2.135/255.255.255.255:80
    2021-10-04 18:29:54 +0000 [14] [info ] edge/clientapi/feed: VS 192.168.2.135/255.255.255.255:80 is completely configured
    2021-10-04 18:29:54 +0000 [14] [info ] edge/clientapi/feed: Determine and configure VSs that are not created...
    2021-10-04 18:29:54 +0000 [14] [info ] edge/clientapi/feed: No new VSs to add
    2021-10-04 18:29:54 +0000 [14] [info ] edge/clientapi/feed: Provide applied config version: 1
    2021-10-04 18:29:54 +0000 [14] [info ] edge/clientapi/feed: 
    2021-10-04 18:29:54 +0000 + -------------------------------------------------------
    2021-10-04 18:29:54 +0000 + Congrats! Feeding done. Config version in use is 1.
    2021-10-04 18:29:54 +0000 + -------------------------------------------------------
    2021-10-04 18:29:57 +0000 [14] [info ] edge/manager/web: Received request to return version of applied YAML config
    2021-10-04 18:29:57 +0000 [14] [info ] edge/manager/web: Return config version: 1

The next section will deal with scaling Services up and down.

# Scaling and Removing Services

We can test to see what happens when Services are scaled or removed.

When you issue a `kubectl scale` command, the Kub-IC ingress controller will automatically detect this, and send commands to the EdgeADC via its API. These commands will automatically create the appropriate Real Servers for the Pod changes, together with any flightPATH rule changes.

    kubectl scale --replicas=2 deployment/echo-deployment -n echo
    kubectl scale --replicas=2 deployment/httpbin -n httpbin

When you remove a Service, all associated elements within the EdgeADC will also be removed automatically. You can test this using the following commands:

    kubectl delete ingress echo-ingress -n echo
    kubectl delete deployments echo-deployment -n echo

    kubectl delete ingress httpbin-ingress -n httpbin
    kubectl delete deployments httpbin -n httpbin

We welcome users to post in the Discussion section with any ideas or issues.
