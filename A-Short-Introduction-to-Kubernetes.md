Relatively new, many people wonder what Kubernetes is and how it can be utilized within their IT infrastructure.
Originally developed by Google and intended for internal use, Kubernetes is now maintained by the Cloud Native Computing Foundation and is essentially an open-source-based container-orchestration technology for automating deployment, scaling, and operations of container-based workloads.
## Kubernetes and its components
The advent of containerized microservice applications has led to a large technology uptake, saving organizations significant acquisition and operation costs. Organizations that have braced this approach can have tens, hundreds, and perhaps thousands of containers running within their environment.
Management of the containers and their microservice applications referred to as container Orchestration is of prime importance, and it is from this need, Kubernetes has risen. IT and cloud administrators alike have adopted Kubernetes on what can only be described as a massive scale. Kubernetes has a highly comprehensive set of inbuilt functionality to deliver highly efficient and reliable container orchestration.
The Kubernetes architecture is relatively simple and consists of logical and physical modules.
### Clusters
Clusters form the Kubernetes system’s core and comprise worker Nodes used to manage, deploy, and run the containers. A Cluster also has a Master Node that controls and monitors the worker Nodes.
Nodes
A Kubernetes host, either a physical or virtual entity, hosts the clusters that hold the Nodes and containers. As mentioned earlier, the Nodes can act as a worker or as Master Nodes and exist within a Kubernetes Cluster.
The worker Nodes are given the task of hosting and running the containers and hosting an agent called a Kubelet used for its management by the Master Node. A Master Node has to be present in each Cluster and is responsible for running and monitoring the worker Nodes.
### Pods
Essentially, Pods are groups of containers that share the compute resources and the network. It is considered best practice to group containers into a pod where a functional linkage exists between their applications. The beauty of the Kubernetes technology is its ability to scale compute resources as demand increases. It does this at the Pod level. When demand is high and additional capacity is required, Kubernetes auto-scales by replicating the Pod to manage the demand.
### Deployments
The Deployments component is used when creating a containerized application is required. It is also used to keep it in a running state using stateful monitoring in real-time. The Deployment component is also responsible for controlling the number of Pod replicas that run within the Container. Should a Pod fail for any reason, the Deployment module ensures that it is recreated.
