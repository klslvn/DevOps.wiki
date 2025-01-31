# Docker
## Components
Volume - to persist data after container is destroyed
## Default
30s - interval and timeout<br>
3 - retry<br>
0s - start period<br>
library is the default docker id<br>
docker.io is the default registry<br>
Home directory of the host is shared to the container<br>
172.17.0.1 is the gateway<br>
Ingress is the default overlay<br>
5000 is the port for Docker registry<br>
Non secure registries are not trusted
## Dockerfile
Instructions to package an application
CMD [ “COMMAND”, “ARGUMENT” ] - to run during container creation, default process<br>
COPY LOCAL_FILE REMOTE_FILE - to copy the file from the host to the container<br>
COPY . . - to copy all files in the current directory to the container<br>
ENTRYPOINT CMD - run during container startup<br>
ENV VARIABLE VALUE - to specify an environment variable<br>
EXPOSE N - to listen on the port, doesn't publish the port<br>
FROM - to specify the base image, mandatory<br>
HEALTHCHECK - to do health check<br>
MAINTAINER X - to specify a package to download from docker hub uploaded by X<br>
RUN - to run a command during the build<br>
USER N:N - to use non-root user<br>
VOLUME DIRECTORY - to identify the directory used by volume<br>
WORKDIR DIRECTORY - to change the working directory
## Docker swarm
swarm is not enabled, by default<br>
Manager - worker with permissions to control the swarm<br>
Services in Docker swarm contain tasks to create / manage containers<br>
Dispatcher in Manager connects with Worker<br>
Manager contains API, Orchestrator, Allocator, Scheduler, Dispatcher<br>
Worker contains worker, executor<br>
Only one manager can be a leader<br>
Swarm will not deploy services across all nodes. Stack deploy services across all nodes<br>
Swarm creates an overlay network
## Environment Variable
DOCKER_HOST=ssh://USER@HOST - to connect to remote docker engine<br>
REGISTRY_HTTP_TLS_CERTIFICATE, REGISTRY_HTTP_TLS_KEY, REGISTRY_AUTH, REGISTRY_AUTH_HTPASSWD_REALM, REGISTRY_AUTH_HTPASSWD_PATH - to enable password authentication to registry
## Files
HOME/.docker/config.json - contains credentials to connect to the registry, to enable plugins<br>
HOME/.docker/cli-plugins - contains the binary of plugins, docker-changelog<br>
HOME/.docker/contexts/meta/HASH/meta.json - contains the remote context that docker daemon should connect to<br>
HOME/.docker/cluster/clusters/HASH - contains information about the cluster<br>
docker-compose.yml - contains details about services, volumes, networks. v2 is used for local, v3 is used for clusters. Applied before docker-compose-override.yml<br>
/run/secrets/SECRET is the key and its content is the value<br>
/var/lib/docker/swarm - holds all the data needed for quorum
## Releases
17.05 - --detach in service<br>
17.10 - --detach defaults to false<br>

1.12 - HEALTHCHECK in DockerFile<br>
1.13 - Stacks
## Trivia
Docker desktop consists of Engine, Compose, Kubernetes, Credentials, Snyk<br>
Containers require kernel<br>
docker compose supersedes docker-compose<br>
image - binary, libraries that make up the application, ordered collection of root file system changes and parameters to be used with container runtime<br>
container - running instance of an image, restricted process running in the kernel, rw layer on top of an image<br>
bash is default for Ubuntu. sh is default for alpine<br>
Container stops when the default process is stopped<br>
Networking - None, Host, Bridge (default)<br>
bridge - allows container in the same host to communicate<br>
Container can be attached to more than 1 virtual network<br>
docker0 is the default network<br>
nginx:alpine contains ping utility. nginx:latest doesn't<br>
layers - changes in an image over a period of time<br>
Latest layer of an image will have the image id<br>
Refer repository by USER/IMAGE:TAG<br>
Bind mounts cannot be specified in the Dockerfile<br>
nginx main process runs as root (UID 0), subprocess runs as nginx (UID 101)<br>
ports in a docker-compose.yml file publishes the service on a port. EXPOSE in a Dockerfile doesn’t publish the port<br>
Routing mesh - stateless load balancer, layer 3<br>
Stacks - compose files for production swarm<br>
Compose ignores deploy. Swarm ignores build<br>
Secrets supports contents up to 500 Kb in size, stored on disk on manager nodes, and assigned to service<br>
Removing the secret redeploy the service<br>
Version should be at least 3.1 for using secrets in the stacks<br>
Removing the stack removes the associated secrets as well<br>
Only file based secrets can be used in docker compose. External based can be used in stack<br>
Container states - starting, healthy, unhealthy<br>
Service status - Preparing, Starting, Running<br>
registry image is used to run local registry<br>
/v2/_catalog in the registry will list the repositories<br>
Kernel 3.10 minimum to run docker<br>
Quorum - Minimum number of votes that a consensus group needs in order to be allowed to perform an operation<br>
Log - append only, time based record of data<br>
Custom networks cannot be created if we’re running Docker in rootless mode<br>
supervisord - runs in PID 1, supports multiple apps in a single container<br>
Used dockershim prior to 1.24. Using containerd (CRI) since 1.24<br>
Interface number in container is +1 of interface number in bridge network
# Kubernetes
## API
/version - to get the version of the cluster<br>
/api/v1/pods - to list the pods<br>
/api/v1/proxy/namespaces/kube-system/services/monitoring-grafana<br>
/metrics, /healths - to monitor<br>
/logs - to integrate with 3rd party logging<br>
/ip
## Attributes
env - name, value<br>
rules - apiGroups, resources, verbs, resourceNames<br>
securityContext - runAsUser<br>
PersistentVolume - accessModes, capacity<br>
PersistentVolumeClaim - accessModes, resources<br>
storageClass - provisioner<br>
Ingress - backend - serviceName, servicePort<br>
Ingress - rules - paths, host<br>
gcePersistentDisk - pdName, fsType, readOnly<br>
awsElasticBlockStore - volumeID, fsType<br>
securityContext - runAsNonRoot
## Cluster
API server in multi-node can be Active Active<br>
Controller Manager in multi-node can be Active Standby
## Components
kubectl - CLI to configure k8s and manage apps<br>
Node - server in the k8s cluster<br>
Cluster - Collection of nodes<br>
Kubelet - k8s agent running on the node, informs container runtime to create containers, provides node health information to master, interacts with API server to update the state and start workload invoked by the scheduler<br>
Control plane - manages the cluster, includes API server, controller manager, scheduler, etcd, Core DNS<br>
Kube-proxy - controls the networking in the node, deployed as a daemon set, configures port forwarding, connects services to pods<br>
Pod - Basic unit of deployment, layer of abstraction, controlling object for containers<br>
kube-apiserver - primary management component<br>
Controller - creates / manages objects, brings the system to the desired state<br>
etcd - distributed, reliable, consistent key value store of the cluster that is simple, secure, fast, keeps track of current state<br>
Scheduler - assigns containers to nodes, static pod and daemon sets are ignored<br>
Service - network endpoint to connect to a pod, enables loose coupling between the applications, port is mandatory<br>
Namespace - virtual cluster, doesn't need spec<br>
CoreDNS - Internal DNS since 1.11<br>
Context - refer cluster, authentication and namespace<br>
Service mesh - proxy for the entire cluster<br>
Daemon set - ensure one pod is running in all the nodes, runs in every node of the cluster<br>
Static pod - Pod created by kubelet without instructions from kube-apiserver, has -NODE as suffix in the name, owned by node, cannot be edited by kube-api<br>
Persistent volume - cluster scoped, created by admin<br>
Persistent volume claim - namespace scoped, created by user<br>
Service accounts - used by external parties to interact with Kube API<br>
Storage classes - dynamic provisioning<br>
Ingress - Layer 7 Load balancer<br>
Ingress Controller - Solution to configure Ingress, not installed by default, needs deployment, service, config map, service account<br>
Quorum - N/2 + 1 - Minimum number of nodes that must be available for the cluster to function properly or to make a successful write<br>
endpoint - keeps track of pool of pod IP<br>
jobs - short running tasks<br>
Stateful sets are named SET-N, started from 0 to N, terminated from N to 0<br>
ConfigMaps - constructs that store key value pairs, can be accessed via environment variables or mount volumes
## Default
Node controller - monitors node status every 5 seconds, waits 40 seconds before marking the node as unreachable, waits 5 minutes before evicting a node<br>
RESOURCE.NAMESPACE.TYPE.DOMAIN is the FQDN for a resource. For pod, replace . with -<br>
cluster.local is the default domain<br>
pkgs.k8s.io is the repository<br>
For every namespace, a service account is created<br>
For every pod, default service account tokens are mounted as volume mount /var/run/secrets/kubernetes.io/serviceaccount<br>
gcr.io is Google’s registry<br>
Data stored in /var/lib/docker<br>
aufs - storage driver for Ubuntu<br>
local - volume driver plugin<br>
--leader-elect - true<br>
--leader-elect-lease-duration - 15 seconds<br>
--leader-elect-renew-duration - 10 seconds<br>
--leader-elect-retry-period - 2 seconds<br>
30000-32767 is the port range for NodePort service<br>
Number of nodes in the GKE cluster is 3<br>
Number of nodes in the AWS cluster is 4<br>
## Environment Variable
ETCDCTL_API<br>
KUBERNETES_PROVIDER<br>
NUM_MINIONS - 4<br>
KUBE_AUTOSCALER_MIN_NODES, KUBE_AUTOSCALER_MAX_NODES, KUBE_ENABLE_CLUSTER_AUTOSCALER<br>
OVERRIDE_CONTEXT
## Files
HOME/.kube/config - default kubernetes config, has clusters, users, context<br>
KUBERNETES_DIRECTORY/client/bin/kubectl<br>
KUBERNETES_DIRECTORY/client/bin/kubefed<br>
KUBERNETES_DIRECTORY/manifests/kube-apiserver.yaml - API server config<br>
KUBERNETES_DIRECTORY/manifests/kube-apiserver.manifest<br>
KUBERNETES_DIRECTORY/manifests/kube-controller-manager.yaml - controller manager config<br>
KUBERNETES_DIRECTORY/manifests/kube-scheduler.yaml - scheduler config
/opt/cni/bin - Network plugin binaries<br>
/etc/cni/net.d/PRIORITY-PLUGIN.conf - plugin configuration<br>
/etc/containerd/config.toml - plugins<br>
/var/lib/kubelet/config.yaml - staticPodPath<br>
/etc/kubernetes/kubelet.conf - used by kubelet to connect to the kube-apiserver<br>
/var/lib/kubelet/plugins/kubernetes.io/DISK/mounts/VOLUME
## Releases
1.11 / 1.12 - coredns<br>
1.14 - kustomize<br>
1.18 - run creates pod<br>
1.19 - Basic authentication deprecated<br>
1.22 - Token request via API having an expiration date<br>
1.24 - Token should be created explicitly for a service account<br>
1.27 - package moved from k8s.gcr.io to registry.k8s.io, seccomp can be enabled for container security, node log accessible via API, mutable scheduling of jobs, ReadWriteOncePod mode for persistent volume<br>
1.28 - Awareness of side car containers, NodeOutOfServiceVolumeDetach set to true by default, validation of CRD simplified, storageClassname set for PVC, SelfSubjectReview API, Backdated CA certs, config validation in kubeadm<br>
1.29 - In place adjustment of CPU and memory of pod, page list for kubernetes API, web sockets used for API instead of SPDY, signerName is mandatory for CertificateSigningRequest
## Specification
| Object | spec |
|:---|:---|
|ReplicationController|template, replicas|
|ReplicaSet|template, replicas, selector|
|Service|type, ports, selector|
|EncryptionConfiguration|resources, encryption, decryption algorithm|
|CertificateSigningRequest|Request, Usages|
|RoleBinding|subjects, roleRef|
|Role|rules|
|livenessProbe|httpGet, exec, tcpSocket|
|HorizontalPodAutoscaler|minReplicas, maxReplicas, scaleTargetRef|
|CronJob|schedule, jobTemplate|
|StorageClass|provisioner, parameters|
|ConfigMap|data|
## Syntax
LABEL in (VALUE_1, VALUE_2)
## Tools
Flannel - doesn't support network policies<br>
CoreOS - 2 partitions, reboot promotes the secondary partition<br>
Tectonic - CoreOS enterprise offering
## Trivia
Orchestration - process of automatically deploying and managing containers<br>
Deployment creates a Replica set<br>
Service types - ClusterIP (default), NodePort (listens on a port in node and forward it to pod), LoadBalancer, ExternalName<br>
ExternalName - adds CNAME record to CoreDNS, map CNAME to a service<br>
DNS works only for services in the same namespace<br>
Annotations - large, complex data<br>
Selectors - link resource dependencies, has matchLabels attribute, cannot be passed as an option, passed as spec<br>
Volumes tied to pod. Persistent volume tied to the cluster<br>
apiVersion, kind, metadata and spec are available in Kubernetes configuration / resource definition file<br>
ConfigMap contains data instead of spec<br>
Deployment Strategy - RollingUpdate (default), Recreate<br>
kube-system namespace is used by default kubernetes pods<br>
kube-system, default, kube-public namespaces are created<br>
Taints for nodes. Tolerations for Pods<br>
Taint effect - NoSchedule, PreferNoSchedule (Pod Schedule not guaranteed), NoExecute (existing pods removed)<br>
Image, tolerations, activeDeadlineSeconds could be changed for running pod<br>
Scheduling --> Filtering --> Scoring --> Binding are the steps to schedule a pod<br>
args in pod definition overrides CMD in the container<br>
command in pod definition overrides entrypoint in the container<br>
Multi-container pod patterns - Sidecar, Adapter, Ambassador<br>
Alpha - Bug fixes tested. Beta - Features tested<br>
etcd and coredns are managed separately<br>
Stop kube-apiserver service before restoring etcd snapshot<br>
etcd snapshot will work only with ETCDCTL_API version 3<br>
If etcd is running in the control plane, it’s stacked<br>
etcd server and client certificate must be signed by the same Certificate Authority<br>
resource scope - namespace, cluster<br>
Setting in the container overrides the setting in the pod<br>
Capabilities - allow containers to have privileges on the host, not displayed in describe output<br>
Persistent volume and claim have a 1:1 relationship<br>
persistentVolumeReclaimPolicy - Retain (default), Delete, Recycle<br>
Network of the type bridge is actually a switch<br>
Proxy mode - userspace, iptables (default), ipvs<br>
Leader election is done through RAFT protocol<br>
Fault tolerance = number of nodes - Quorum<br>
After initializing the cluster, the pod network should be created before a worker node can join the cluster<br>
Cgroup drivers - cgroupfs (default), systemd<br>
KEP states - Provisional, Implementable, Implemented, Deferred, Rejected, Withdrawn, Replaced<br>
kubernetes service is the core API server for the cluster<br>
pause container setup and hold the networking namespace and resource limit for each pod<br>
Members of the service are determined by selectors and labels<br>
Name, labels, annotations for metadata<br>
overlay driver uses a distributed key value store to synchronize the network creation across multiple hosts<br>
targetPort specifies the port of a pod / container<br>
Rolling update of replication controller deletes the old replication controller and renames the new replication controller to the old name. It doesn't rename the pod<br>
RollingUpdate provisions new pod before deleting old. Recreate deletes old pods before creating the new<br>
emptyDir volume uses the storage volume of the host or RAM<br>
Access storage class through annotations in volumeClaimTemplates<br>
cAdvisor reports resource usage<br>
If ConfigMap is mounted as volume, file name is the key and its content is the value<br>
Secrets should be base64 encoded<br>

Federation control plane uses federation-system namespace<br>
Deployments and events are visible in the federation context. Pods are not visible in the federation context<br>

Quota set at the namespace<br>
Limits set at pod / container<br>

Controller Manager and kube-scheduler can be 1 version lower than kube-apiserver<br>
Kubelet and kube-proxy can be 2 versions lower than kube-apiserver<br>
Kubectl can be 1 version higher than kube-apiserver<br>

Upgrade the master before upgrading the worker<br>
Upgrade kubeadm before upgrading the nodes<br>

Kubelet server certificates will be named after the node<br>
Kubelet client certificates should have system:node:NODE in its name and system:nodes in the organization<br>
kubeadm names the CA as kubernetes

certificate-authority has file details<br>
certificate-authority-data has an encoded certificate<br>

Bind mounts refer to a path in the host<br>
Named volumes refer to /var/lib/docker/volumes/VOLUME<br>

Container runtime must create a network namespace, identify the network it should attach to, invoke network plugin when container is added / deleted, provide JSON format of the network configuration<br>
Network plugin must support ADD/DEL, must support argument container name and namespace, must manage IP assignment to pod, generate output in specific format<br>

livenessProbe restarts a container on a health check fail<br>
readinessProbe removes a container on a health check fail<br>

|Property|Docker|Kubernetes|
|:---|:---|:---|
|Port|HOST_PORT:CONTAINER_PORT|CONTAINER_PORT:HOST_PORT|
|daemon|runs as root|rkt runs as noon root|