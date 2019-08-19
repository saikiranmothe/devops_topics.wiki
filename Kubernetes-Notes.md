# Kubernetes(K8s) 
Open-source system for automating deployment, scaling, and management of containerized applications

## Features
*  Run Anywhere - on-premises, hybrid, or public cloud infrastructure
*  Never Outgrow
* Planet Scale - Run billions of containers a week, Kubernetes can scale without increasing your ops team. 
* Service discovery and load balancing - Kubernetes gives Pods their own IP addresses and a single DNS name for a set of Pods, and can load-balance across them.
* Storage orchestration 
* Automated rollouts and rollbacks
* Self-Healing
* Secret and configuration management
* Batch execution
* Horizontal scaling - Scale your application up and down with a simple command, with a UI, or automatically based on CPU usage.


### Kubernetes is a portable, extensible, open-source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation

### Kubernetes offers deployment, scaling, load balancing, logging, and monitoring

![deployment evolution](https://d33wubrfki0l68.cloudfront.net/26a177ede4d7b032362289c6fccd448fc4a91174/eb693/images/docs/container_evolution.svg)

[https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/](What is kubernetes)

* Kubernetes provides you with a framework to run distributed systems resiliently
* It takes care of your scaling requirements, failover, deployment patterns, and more.
* Kubernetes aims to support an extremely diverse variety of workloads, including stateless, stateful, and data-processing workloads
* If an application can run in a container, it should run great on Kubernetes.

## [https://kubernetes.io/docs/concepts/overview/components/#cloud-controller-manager](Components)

* **Master components** provide the cluster’s control plane. Master components make global decisions about the cluster (for example, scheduling), and they detect and respond to cluster events
* **kube-apiserver** - Component on the master that exposes the Kubernetes API 
* **etcd** - Consistent and highly-available **key value store** used as Kubernetes’ backing store for all cluster data.
* **kube-scheduler ** - Component on the master that watches newly created pods that have no node assigned, and selects a node for them to run on.
* **kube-controller-manager** 
    * Node Controller: Responsible for noticing and responding when nodes go down.
    * Replication Controller: Responsible for maintaining the correct number of pods for every replication controller object in the system.
   * Endpoints Controller: Populates the Endpoints object (that is, joins Services & Pods).
   * Service Account & Token Controllers: Create default accounts and API access tokens for new namespaces.
* **cloud-controller-manager **

## Kubernetes Object Management
* **kubectl** command-line tool supports several different ways to create and manage Kubernetes objects 

* Names - A client-provided string that refers to an object in a resource URL, such as /api/v1/pods/some-name.
* UIDS - A Kubernetes systems-generated string to uniquely identify objects.
* Namespaces - Kubernetes supports multiple virtual clusters backed by the same physical cluster. These virtual clusters are called namespaces.
  * ```kubectl get namespace```
  * ``` kubectl run nginx --image=nginx --namespace=<insert-namespace-name-here> ```
    ``` kubectl get pods --namespace=<insert-namespace-name-here> ```
* Namespaces and DNS  -- ``` kubectl api-resources --namespaced=true ``` 
* Lables and Selectors 
* Annotations
* Field Selectors 
* Recommended Labels 

## Kubernetes Architecture
* Node  
  * A node is a worker machine in Kubernetes, previously known as a minion.
  * A node may be a VM or physical machine
  * services on a node include the container runtime, kubelet and kube-proxy
  * ``` kubectl describe node <insert-node-name-here> ```

* Node Controller
  * The node controller is a Kubernetes master component which manages various aspects of nodes.

[https://kubernetes.io/docs/concepts/architecture/cloud-controller/](https://kubernetes.io/docs/concepts/architecture/cloud-controller/)

![architecture of a Kubernetes cluster without the cloud controller manager ](https://d33wubrfki0l68.cloudfront.net/e298a92e2454520dddefc3b4df28ad68f9b91c6f/70d52/images/docs/pre-ccm-arch.png)

![Kubernetes and the cloud provider are integrated through several different components:](https://d33wubrfki0l68.cloudfront.net/518e18713c865fe67a5f23fc64260806d72b38f5/61d75/images/docs/post-ccm-arch.png)

## Components of the CCM
* Node controller
* Route controller
* Service controller



# References
* https://minikube.sigs.k8s.io/
* https://github.com/kubernetes/examples

## Containers 
[https://kubernetes.io/docs/concepts/containers/images/](Images)
* Images - You create your Docker image and push it to a registry before referring to it in a Kubernetes pod.
  










