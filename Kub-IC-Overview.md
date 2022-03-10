# What is an Ingress Controller?
The Kubernetes Ingress Controller (Kub-IC) is a highly specialized load balancing technology specifically designed for Kubernetes environments that alleviate the difficulties associated with traffic routing application traffic, providing a bridge between the Kubernetes services and the outside world.
# How does the Kub-IC Ingress Controller work?
![](https://edgenexus.io/docs/gh-wiki-images/Kubernetes%20Overview.svg)

The above diagram shows where the Kub-IC ingress controller resides, and the information below explains how it works.

The Kub-IC ingress controller is much like a gateway that directs traffic as instructed by the EdgeADC to specific Pods operating on the K8 cluster.

The Kub-IC ingress controller works as a unified system with the EdgeADC outside the Kubernetes platform. Kub-IC automatically creates the virtual services and associated settings, including the ‘real servers’, the representative Pods within Kubernetes.

The Kub-IC ingress controller is equipped with a monitoring methodology to ascertain the health and availability of Pods running in the load-balanced group and automatically adjusts the load balancing policies accordingly. As Pods are replicated or removed, Kub-IC talks to the EdgeADC using its API and configures the EdgeADC accordingly.

The Kub-IC ingress controller performs on both Layer 4 and Layer 7 topologies, enabling you to utilize all the functionality and power of the EdgeADC, including flightPATH, GSLB, and WAF.
