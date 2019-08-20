# Kubernetes(K8s) 
Open-source system for automating deployment, scaling, and management of containerized applications

[AWS EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)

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

## Pods
* the smallest deployable object in the Kubernetes object model.
* A Pod is the basic execution unit of a Kubernetes application
* A Pod represents processes running on your Cluster .
* A Pod encapsulates an application’s container (or, in some cases, multiple containers), storage resources, a unique network IP
* A Pod represents a unit of deployment: a single instance of an application in Kubernetes
* A Pod is a single container or a small number of containers that are tightly coupled and that share resources.
* The “one-container-per-Pod” model is the most common Kubernetes use case
* **Scale** your application **horizontally** (e.g., run multiple instances), you should **use multiple Pods**, one for each instance.
* In Kubernetes, this is generally referred to as **replication**.
* **Replicated Pods** are usually created and managed as a group by an abstraction called a **Controller**.
* **Networking**
    * Each Pod is assigned a unique IP address.
    * Every container in a Pod shares the network namespace, including the IP address and network ports
* **Pod** The Pod remains on that Node until the process is terminated, the pod object is deleted, the Pod is evicted for lack of resources, or the Node fails.
* ** pods ** are managed using **controller** 
 [https://kubernetes.io/docs/concepts/workloads/pods/pod-overview/#pods-and-controllers](pods and controller)
* 



## Containers 
[https://kubernetes.io/docs/concepts/containers/images/](Images)
* Images - You create your Docker image and push it to a registry before referring to it in a Kubernetes pod.
 
## ReplicaSet
[https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/](Replica)
   * ``` kubectl apply -f https://kubernetes.io/examples/controllers/frontend.yaml ```
   * current ReplicaSets deployed  ``` kubectl get rs ```
   * ``` kubectl describe rs/frontend ```
   * ``` kubectl get Pods ```
   * ``` kubectl apply -f https://kubernetes.io/examples/pods/pod-rs.yaml ```

## Replication Controller 
* manages pod health 
* [https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/](Replication Controller)

## [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](Deployment)

## StatefulSets 
  * [https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#deployment-and-scaling-guarantees](StatefulSet )
 * Deployment with statefulSets 
   [https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#deployment-and-scaling-guarantees](Disadvantages with StatefulSet - Not recommended to use.)


## [https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/](DaemonSet)

## [Storage](https://kubernetes.io/docs/concepts/storage/volumes/)

## Monitering:
* [# References * https://minikube.sigs.k8s.io/ * https://github.com/kubernetes/examples](Prometheus)

# References

* https://minikube.sigs.k8s.io/
* https://github.com/kubernetes/examples
* [Terminology](https://kubernetes.io/docs/concepts/services-networking/ingress/#terminology)
* [Kubernetes deployment](https://medium.com/@dwdraju/how-deployment-service-ingress-are-related-in-their-manifest-a2e553cf0ffb)
* [KubeCtrl Docs](https://kubectl.docs.kubernetes.io/pages/kubectl_book/getting_started.html)
* 











