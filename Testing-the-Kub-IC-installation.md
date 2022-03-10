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

## Enabling the sample Services
Now that we have deployed the sample Services, we need to enable them for ingress. For this, we have provided two .yaml files: 020-ingress-echo.yaml and 021-ingress-httpbin.yaml, both of which are within the Deployments folder.

Please note