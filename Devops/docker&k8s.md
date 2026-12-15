# docker&k8s

## Index

- [1. Docker](#docker)
- [2. Docker Architecture and Requirements](#docker-architecture-and-requirements)
  - [2.1 Linux Kernel Features](#21-linux-kernel-features)
  - [2.2 Namespaces](#22-namespaces)
  - [2.3 Cgroups (Control Groups)](#23-cgroups-control-groups)
  - [2.4 OverlayFS (Union Filesystem)](#24-overlayfs-union-filesystem)
  - [2.5 Docker Images and Containers](#25-docker-images-and-containers)
  - [2.6 Docker Images](#26-docker-images)
  - [2.7 Docker Containers](#27-docker-containers)
  - [2.8 Image vs Container Comparison](#28-image-vs-container-comparison)
  - [2.9 Dockerfile Instructions](#29-dockerfile-instructions)
  - [2.10 Docker Repository Concepts](#210-docker-repository-concepts)
  - [2.11 Container Management Commands](#211-container-management-commands)
  - [2.12 Docker Compose](#212-docker-compose)
  - [2.13 Configuration Management](#213-configuration-management)
  - [2.14 Storage and Volumes](#214-storage-and-volumes)
  - [2.15 Networking](#215-networking)
  - [2.16 Container Dependencies](#216-container-dependencies)
  - [2.17 Troubleshooting Common Issues](#217-troubleshooting-common-issues)
  - [2.18 Best Practices](#218-best-practices)
- [3. Kubernetes (K8s)](#kubernetes-k8s)
  - [3.1 Kubernetes Architecture and Overview](#kubernetes-architecture-and-overview)
  - [3.2 Control Plane Components](#control-plane-components)
    - [3.2.1 API Server (kube-apiserver)](#321-api-server-kube-apiserver)
    - [3.2.2 etcd](#322-etcd)
    - [3.2.3 Scheduler (kube-scheduler)](#323-scheduler-kube-scheduler)
    - [3.2.4 Controller Manager (kube-controller-manager)](#324-controller-manager-kube-controller-manager)
    - [3.2.5 Cloud Controller Manager](#325-cloud-controller-manager)
  - [3.3 Worker Node Components](#worker-node-components)
    - [3.3.1 Kubelet](#331-kubelet)
    - [3.3.2 Container Runtime](#332-container-runtime)
    - [3.3.3 Kube-proxy](#333-kube-proxy)
  - [3.4 Core Kubernetes Objects](#core-kubernetes-objects)
    - [3.4.1 Pods](#341-pods)
    - [3.4.2 Deployments](#342-deployments)
    - [3.4.3 Services](#343-services)
    - [3.4.4 ReplicaSets](#344-replicasets)
    - [3.4.5 StatefulSets](#345-statefulsets)
    - [3.4.6 DaemonSets](#346-daemonsets)
    - [3.4.7 Jobs and CronJobs](#347-jobs-and-cronjobs)
  - [3.5 Configuration Management](#configuration-management)
    - [3.5.1 ConfigMaps](#351-configmaps)
    - [3.5.2 Secrets](#352-secrets)
  - [3.6 Storage in Kubernetes](#storage-in-kubernetes)
    - [3.6.1 Volumes](#361-volumes)
    - [3.6.2 Persistent Volumes (PV)](#362-persistent-volumes-pv)
    - [3.6.3 Persistent Volume Claims (PVC)](#363-persistent-volume-claims-pvc)
    - [3.6.4 Storage Classes](#364-storage-classes)
  - [3.7 Networking in Kubernetes](#networking-in-kubernetes)
    - [3.7.1 Cluster Networking Requirements](#371-cluster-networking-requirements)
    - [3.7.2 Network Plugins (CNI)](#372-network-plugins-cni)
    - [3.7.3 Ingress](#373-ingress)
    - [3.7.4 Network Policies](#374-network-policies)
  - [3.8 Namespaces and Resource Management](#namespaces-and-resource-management)
    - [3.8.1 Namespaces](#381-namespaces)
    - [3.8.2 Resource Quotas](#382-resource-quotas)
    - [3.8.3 Limit Ranges](#383-limit-ranges)
  - [3.9 kubectl Command Reference](#kubectl-command-reference)
    - [3.9.1 Basic Commands](#391-basic-commands)
    - [3.9.2 Pod Management](#392-pod-management)
    - [3.9.3 Deployment Management](#393-deployment-management)
    - [3.9.4 Service Management](#394-service-management)
    - [3.9.5 Debugging and Troubleshooting](#395-debugging-and-troubleshooting)
    - [3.9.6 Configuration and Context](#396-configuration-and-context)
  - [3.10 YAML Manifest Structure](#yaml-manifest-structure)
    - [3.10.1 Basic Pod Manifest](#3101-basic-pod-manifest)
    - [3.10.2 Deployment Manifest](#3102-deployment-manifest)
    - [3.10.3 Service Manifest](#3103-service-manifest)
  - [3.11 Resource Management and Optimization](#resource-management-and-optimization)
    - [3.11.1 Resource Requests and Limits](#3111-resource-requests-and-limits)
    - [3.11.2 Quality of Service (QoS) Classes](#3112-quality-of-service-qos-classes)
    - [3.11.3 Horizontal Pod Autoscaler (HPA)](#3113-horizontal-pod-autoscaler-hpa)
    - [3.11.4 Vertical Pod Autoscaler (VPA)](#3114-vertical-pod-autoscaler-vpa)
    - [3.11.5 Cluster Autoscaler](#3115-cluster-autoscaler)
  - [3.12 Security in Kubernetes](#security-in-kubernetes)
    - [3.12.1 Role-Based Access Control (RBAC)](#3121-role-based-access-control-rbac)
    - [3.12.2 Service Accounts](#3122-service-accounts)
    - [3.12.3 Pod Security Standards](#3123-pod-security-standards)
    - [3.12.4 Network Policies](#3124-network-policies)
  - [3.13 Monitoring and Logging](#monitoring-and-logging)
    - [3.13.1 Built-in Monitoring](#3131-built-in-monitoring)
    - [3.13.2 Popular Monitoring Solutions](#3132-popular-monitoring-solutions)
    - [3.13.3 Health Checks](#3133-health-checks)
  - [3.14 Best Practices](#best-practices)
    - [3.14.1 Resource Management](#3141-resource-management)
    - [3.14.2 Security](#3142-security)
    - [3.14.3 Configuration Management](#3143-configuration-management)
    - [3.14.4 High Availability](#3144-high-availability)
    - [3.14.5 Development Workflow](#3145-development-workflow)
  - [3.15 Common Troubleshooting Scenarios](#common-troubleshooting-scenarios)
    - [3.15.1 Pod Issues](#3151-pod-issues)
    - [3.15.2 Resource Issues](#3152-resource-issues)
    - [3.15.3 Network Issues](#3153-network-issues)
    - [3.15.4 Storage Issues](#3154-storage-issues)
  - [3.16 Advanced Topics](#advanced-topics)
    - [3.16.1 Custom Resource Definitions (CRDs)](#3161-custom-resource-definitions-crds)
    - [3.16.2 Operators](#3162-operators)
    - [3.16.3 Service Mesh](#3163-service-mesh)
    - [3.16.4 Multi-cluster Management](#3164-multi-cluster-management)

---

<a id="docker"></a>

# 1. **Docker**

* **Concepts**: Containers, Images, Volumes, Networks.
* **Commands**:

  * `docker build`, `docker run`, `docker ps`, `docker stop`, `docker rm`, `docker exec -it`.
  * `docker-compose up/down` for multi-container apps.
* **Use Cases**:

  * Local development environments.
  * Microservices packaging.
  * Testing Kubernetes YAML manifests before production.
* **Example**:

  ```bash
  docker run -d -p 8080:80 nginx
  docker exec -it container_id bash
  ```

---

<a id="docker-architecture-and-requirements"></a>

# 2. Docker Architecture and Requirements

Docker requires Linux kernel features to run containers. On Windows, Docker integrates with WSL2 to provide a real Linux kernel. Docker containers are process-based and specific to applications, unlike VMs which create separate OS instances.

**Core Linux Features Used by Docker:**
- **Namespaces**: Provide isolation for processes, networks, filesystems
- **Cgroups**: Control resource allocation (CPU, memory, I/O)  
- **UnionFS/OverlayFS**: Layered filesystem for efficient storage

**Docker Engine Behavior:**
- Starts when containers are running
- Remains idle but running when no containers are active
- Only stops when Docker service itself is stopped

<a id="21-linux-kernel-features"></a>

## 2.1 Linux Kernel Features

<a id="22-namespaces"></a>

## 2.2 Namespaces
Isolate different aspects of the system. Each namespace type serves a specific purpose:

**Namespace Types:**
- **PID**: Isolates process IDs
- **NET**: Separate network stack (IP, interfaces)
- **MNT**: Isolates filesystem mount points
- **UTS**: Isolates hostname and domain name
- **IPC**: Isolates inter-process communication
- **USER**: Isolates user/group IDs
- **CGROUP**: Limits CPU, memory, I/O access
- **TIME**: Isolates time settings

<a id="23-cgroups-control-groups"></a>

## 2.3 Cgroups (Control Groups)
Control and limit resource usage for processes:

**Resource Controllers:**
- **cpu**: Limits CPU usage
- **memory**: Controls RAM allocation
- **blkio**: Controls disk I/O speed
- **cpuset**: Assigns specific CPU cores
- **devices**: Restricts hardware access
- **net_cls/net_prio**: Network traffic control
- **pids**: Limits process creation
- **freezer**: Suspend/resume processes

<a id="24-overlayfs-union-filesystem"></a>

## 2.4 OverlayFS (Union Filesystem)
Combines multiple layers into a single virtual filesystem:

**Layer Structure:**
- **LowerDir**: Read-only base layers from image
- **UpperDir**: Writable layer for runtime changes
- **MergedDir**: Combined view of all layers
- **WorkDir**: Temporary workspace for operations

**Copy-on-Write Behavior:**
- Files are copied from lower to upper layer when modified
- Original layers remain unchanged
- Efficient storage through layer sharing

<a id="25-docker-images-and-containers"></a>

## 2.5 Docker Images and Containers

<a id="26-docker-images"></a>

## 2.6 Docker Images
Immutable blueprints containing:
- **Layers**: Read-only segments from Dockerfile instructions
- **Base Image**: Starting image (ubuntu, alpine, etc.)
- **Filesystem Snapshot**: Complete file structure
- **Metadata**: Configuration, environment variables, exposed ports
- **Build Cache**: Cached layers for faster rebuilds

**Base Image Types:**
- **Minimal**: alpine, busybox, scratch
- **General Purpose**: ubuntu, debian, fedora
- **Language-Specific**: python:3.9-slim, node:18-slim
- **Security-Hardened**: distroless, ubi

<a id="27-docker-containers"></a>

## 2.7 Docker Containers
Runtime instances with:
- **Writable Layer**: Top layer capturing runtime changes
- **Runtime State**: Active processes, environment
- **Container ID/Name**: Unique identifiers
- **Resource Limits**: CPU, memory, network constraints
- **Network Settings**: Container-specific networking
- **Logs**: Runtime output and events

<a id="28-image-vs-container-comparison"></a>

## 2.8 Image vs Container Comparison

**Shared Foundations:**
- Same read-only layers and filesystem
- Identical metadata and configuration
- Same base environment setup

**Key Differences:**
- **Images**: Immutable, static blueprints stored on disk
- **Containers**: Dynamic instances with writable layer and runtime state
- **Persistence**: Images permanent, container changes ephemeral unless committed

<a id="29-dockerfile-instructions"></a>

## 2.9 Dockerfile Instructions

**Essential Instructions:**
- **FROM**: Specifies base image
- **RUN**: Executes commands during build
- **COPY**: Copies files from host to image
- **WORKDIR**: Sets working directory
- **ENV**: Sets environment variables
- **EXPOSE**: Documents port usage
- **CMD**: Default command when container starts
- **ENTRYPOINT**: Configures container as executable

**Additional Instructions:**
- **ADD**: Like COPY but supports URLs and archives
- **ARG**: Build-time variables
- **LABEL**: Adds metadata
- **USER**: Sets user for subsequent operations
- **VOLUME**: Creates mount points
- **HEALTHCHECK**: Defines health monitoring

**COPY Options:**
- `--from`: Copy from build stage
- `--chown`: Set file ownership
- `--chmod`: Set permissions
- `--exclude`: Exclude file patterns

<a id="210-docker-repository-concepts"></a>

## 2.10 Docker Repository Concepts

**Repository Terminology:**
- **Repository**: Collection of related images under one name
- **Image Tag**: Version label (latest, v1.0, stable)
- **Image ID**: Unique SHA256 hash for image content
- **Repo Digest**: Content-addressable identifier in registry
- **Build Context**: Directory containing Dockerfile and related files

<a id="211-container-management-commands"></a>

## 2.11 Container Management Commands

**Basic Operations:**
```bash
docker run <image>              # Create and start container
docker run -d <image>           # Run in background
docker run -it <image> bash     # Interactive with shell
docker stop <container>         # Stop running container
docker start <container>        # Start stopped container
docker restart <container>      # Restart container
docker rm <container>          # Remove container
docker logs <container>        # View container logs
docker exec -it <container> bash # Access running container
```

**Image Operations:**
```bash
docker images                   # List all images
docker pull <image>            # Download image
docker push <image>            # Upload image
docker rmi <image>             # Remove image
docker build -t <tag> .        # Build image from Dockerfile
docker history <image>         # Show image layers
docker inspect <image>         # Detailed image information
```

**System Cleanup:**
```bash
docker system prune           # Remove unused data
docker container prune        # Remove stopped containers
docker image prune           # Remove unused images
docker volume prune          # Remove unused volumes
docker network prune         # Remove unused networks
```

<a id="212-docker-compose"></a>

## 2.12 Docker Compose

**Purpose**: Define and manage multi-container applications using YAML files.

**Common Keywords:**
- **version**: Compose file format version
- **services**: Container definitions
- **image**: Specifies container image
- **build**: Build from Dockerfile
- **ports**: Port mapping between host and container
- **volumes**: Persistent storage and bind mounts
- **environment**: Environment variables
- **depends_on**: Service dependencies
- **networks**: Custom networking
- **restart**: Restart policies

**Compose Commands:**
```bash
docker-compose up              # Start services
docker-compose up --build      # Rebuild and start
docker-compose down            # Stop and remove services
docker-compose logs           # View service logs
docker-compose ps             # List running services
```

<a id="213-configuration-management"></a>

## 2.13 Configuration Management

**Configuration Approaches:**
- **Build-time**: Copy config files into image with COPY
- **Runtime**: Mount external config files as volumes
- **Environment Variables**: Pass settings via ENV or docker run -e

**Volume Mounting Benefits:**
- Same image, different configurations per container
- No need to rebuild images for config changes
- Separation of code and configuration

<a id="214-storage-and-volumes"></a>

## 2.14 Storage and Volumes

**Volume Types:**
- **Named Volumes**: Docker-managed persistent storage
- **Bind Mounts**: Direct host directory mapping
- **Anonymous Volumes**: Temporary storage for container lifetime

**Volume Commands:**
```bash
docker volume ls               # List volumes
docker volume create <name>    # Create named volume
docker volume inspect <name>   # Volume details
docker volume rm <name>       # Remove volume
```

<a id="215-networking"></a>

## 2.15 Networking

Docker provides isolated networking for containers:

**Network Types:**
- **Bridge**: Default network for single host
- **Host**: Use host's network directly
- **None**: No networking
- **Custom**: User-defined networks for service discovery

**Network Commands:**
```bash
docker network ls              # List networks
docker network create <name>   # Create network
docker network inspect <name>  # Network details
docker network connect <network> <container>  # Connect container
```

<a id="216-container-dependencies"></a>

## 2.16 Container Dependencies

**Dependency Types:**
- **Functional**: Service stops working without dependency
- **Operational**: Service continues running but fails to operate correctly

**Example**: Sensor container operationally depends on gateway. It keeps retrying connection but remains running when gateway is down.

<a id="217-troubleshooting-common-issues"></a>

## 2.17 Troubleshooting Common Issues

**Port Conflicts:**
```bash
sudo lsof -i :4840            # Check what's using port 4840
sudo fuser -k 4840/tcp        # Kill processes on port 4840
```

**Complete Cleanup:**
```bash
docker stop $(docker ps -aq) && docker system prune -a --volumes -f
```

**Network Issues:**
- Check container can reach other services
- Install network tools: `apt-get install iputils-ping mosquitto-clients`
- Verify DNS resolution between containers

**Container Access:**
```bash
docker exec -it <container> sh    # Access running container
docker restart <container> && docker exec -it <container> bash
```

<a id="218-best-practices"></a>

## 2.18 Best Practices

**Image Building:**
- Use multi-stage builds for smaller images
- Minimize layers by combining RUN commands
- Use .dockerignore to exclude unnecessary files
- Choose appropriate base images (alpine for size, ubuntu for compatibility)

**Container Management:**
- Use health checks to monitor container status
- Implement proper logging with structured output
- Set resource limits to prevent resource exhaustion
- Use volumes for persistent data

**Security:**
- Run containers as non-root users when possible
- Keep base images updated
- Use security-hardened base images for production
- Limit container capabilities and access

**Development Workflow:**
- Use Docker Compose for multi-service development
- Mount source code as volumes for live development
- Separate configuration from application code
- Use environment-specific compose files

---

<a id="kubernetes-k8s"></a>

# 3. **Kubernetes (K8s)**

* **Core Concepts**: Pods, Services, Deployments, Namespaces, Volumes, ConfigMaps, Secrets
* **Commands**:
  * kubectl apply, kubectl get, kubectl describe, kubectl delete, kubectl exec
  * kubectl create, kubectl scale, kubectl rollout
* **Use Cases**:
  * Container orchestration and management
  * Microservices architecture
  * Auto-scaling and load balancing
  * Rolling deployments and rollbacks
* **Example**:
  ```bash
  kubectl apply -f deployment.yaml
  kubectl get pods -o wide
  kubectl exec -it pod-name -- /bin/bash
  ```

<a id="kubernetes-architecture-and-overview"></a>

## 3.1 Kubernetes Architecture and Overview

Kubernetes (K8s) is an open-source system for automating deployment, scaling, and management of containerized applications. It groups containers into logical units for easy management and discovery. A Kubernetes cluster consists of a control plane plus worker nodes that run containerized applications.

**Core Architecture Components:**
- **Control Plane**: Manages cluster state and orchestration
- **Worker Nodes**: Run application workloads
- **etcd**: Distributed key-value store for cluster state
- **API Server**: Central management entity
- **Scheduler**: Assigns pods to nodes
- **Controller Manager**: Manages cluster controllers

**Kubernetes Benefits:**
- **Declarative Configuration**: Define desired state, K8s maintains it
- **Self-healing**: Automatically replaces failed containers
- **Horizontal Scaling**: Scale applications up/down automatically
- **Service Discovery**: Built-in load balancing and networking
- **Rolling Updates**: Zero-downtime deployments
- **Resource Management**: Efficient resource allocation

<a id="control-plane-components"></a>

## 3.2 Control Plane Components

<a id="321-api-server-kube-apiserver"></a>

### 3.2.1 API Server (kube-apiserver)
**Purpose**: Central management component that exposes Kubernetes API
**Functions**:
- Validates and configures API objects
- Authentication and authorization
- Admission control
- Serves REST operations
- Frontend to cluster's shared state

<a id="322-etcd"></a>

### 3.2.2 etcd
**Purpose**: Consistent, highly-available key-value store
**Functions**:
- Stores all cluster data
- Source of truth for cluster state
- Backup and restore capabilities
- Distributed consensus using Raft algorithm

<a id="323-scheduler-kube-scheduler"></a>

### 3.2.3 Scheduler (kube-scheduler)
**Purpose**: Assigns pods to nodes based on resource requirements
**Factors Considered**:
- Resource requirements (CPU, memory)
- Hardware/software constraints
- Affinity/anti-affinity specifications
- Data locality
- Workload interference

<a id="324-controller-manager-kube-controller-manager"></a>

### 3.2.4 Controller Manager (kube-controller-manager)
**Purpose**: Runs controller processes that regulate cluster state
**Controllers Include**:
- **Node Controller**: Monitors node health
- **Job Controller**: Manages one-off tasks
- **EndpointSlice Controller**: Manages network endpoints
- **ServiceAccount Controller**: Creates default ServiceAccounts

<a id="325-cloud-controller-manager"></a>

### 3.2.5 Cloud Controller Manager
**Purpose**: Links cluster to cloud provider APIs
**Functions**:
- Node management
- Route management
- Service load balancer management
- Volume management

<a id="worker-node-components"></a>

## 3.3 Worker Node Components

<a id="331-kubelet"></a>

### 3.3.1 Kubelet
**Purpose**: Primary node agent that communicates with API server
**Responsibilities**:
- Registers node with cluster
- Manages pod lifecycle
- Mounts volumes
- Runs container health checks
- Reports node and pod status

<a id="332-container-runtime"></a>

### 3.3.2 Container Runtime
**Purpose**: Software responsible for running containers
**Supported Runtimes**:
- **containerd**: Industry-standard container runtime
- **CRI-O**: Lightweight container runtime for Kubernetes
- **Docker Engine**: Via dockershim (deprecated)

<a id="333-kube-proxy"></a>

### 3.3.3 Kube-proxy
**Purpose**: Network proxy maintaining network rules on nodes
**Functions**:
- Implements Services concept
- Handles load balancing
- Manages iptables/IPVS rules
- Enables service discovery

<a id="core-kubernetes-objects"></a>

## 3.4 Core Kubernetes Objects

<a id="341-pods"></a>

### 3.4.1 Pods
Pods are the smallest deployable units in Kubernetes. A Pod is a group of one or more containers with shared storage and network resources.

**Pod Characteristics**:
- Share the same network namespace (IP address)
- Share storage volumes
- Scheduled together on same node
- Scale together as a unit
- Ephemeral by nature

**Pod Lifecycle**:
- **Pending**: Pod accepted but not yet scheduled
- **Running**: Pod bound to node, containers created
- **Succeeded**: All containers terminated successfully
- **Failed**: All containers terminated, at least one failed
- **Unknown**: Pod state cannot be determined

<a id="342-deployments"></a>

### 3.4.2 Deployments
**Purpose**: Manage stateless applications with declarative updates
**Features**:
- Rolling updates and rollbacks
- Replica management
- Pod template versioning
- Scaling capabilities
- Update strategies (RollingUpdate, Recreate)

**Deployment Strategies**:
- **RollingUpdate**: Gradual replacement (default)
- **Recreate**: Terminate all, then create new
- **Blue-Green**: Switch traffic between versions
- **Canary**: Route small traffic percentage to new version

<a id="343-services"></a>

### 3.4.3 Services
**Purpose**: Expose applications running on Pods with stable network identities and load balancing

**Service Types**:
- **ClusterIP**: Internal cluster access only (default)
- **NodePort**: Exposes service on each node's IP
- **LoadBalancer**: Creates external load balancer
- **ExternalName**: Maps service to DNS name
- **Headless**: Direct pod access without load balancing

<a id="344-replicasets"></a>

### 3.4.4 ReplicaSets
**Purpose**: Ensures specified number of pod replicas are running
**Functions**:
- Maintains desired replica count
- Replaces failed pods
- Scales pods up/down
- Usually managed by Deployments

<a id="345-statefulsets"></a>

### 3.4.5 StatefulSets
**Purpose**: Manages stateful applications with stable identities
**Features**:
- Stable network identities
- Ordered deployment and scaling
- Stable persistent storage
- Ordered rolling updates

**Use Cases**:
- Databases (MySQL, PostgreSQL)
- Distributed systems (Kafka, Cassandra)
- Applications requiring stable hostnames

<a id="346-daemonsets"></a>

### 3.4.6 DaemonSets
**Purpose**: Ensures one pod runs on each node
**Use Cases**:
- Log collection (Fluentd, Filebeat)
- Monitoring agents (Node Exporter)
- Network plugins
- Storage daemons

<a id="347-jobs-and-cronjobs"></a>

### 3.4.7 Jobs and CronJobs
**Jobs**: Run pods to completion for one-time tasks
**CronJobs**: Run jobs on schedule (like cron)

**Job Types**:
- **Non-parallel Jobs**: Single pod completion
- **Parallel Jobs with Fixed Count**: Specific number of completions
- **Parallel Jobs with Work Queue**: Process items from queue

<a id="configuration-management"></a>

## 3.5 Configuration Management

<a id="351-configmaps"></a>

### 3.5.1 ConfigMaps
**Purpose**: Store non-confidential configuration data in key-value pairs
**Usage Methods**:
- Environment variables
- Command-line arguments
- Configuration files in volumes

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "mongodb://localhost:27017"
  debug_mode: "true"
```

<a id="352-secrets"></a>

### 3.5.2 Secrets
**Purpose**: Store sensitive information (passwords, tokens, keys)
**Secret Types**:
- **Opaque**: Arbitrary user-defined data (default)
- **kubernetes.io/service-account-token**: Service account token
- **kubernetes.io/dockercfg**: Docker registry credentials
- **kubernetes.io/tls**: TLS certificate and key

**Security Features**:
- Base64 encoded (not encrypted by default)
- Stored in etcd
- Only sent to nodes running pods that need them
- Stored in tmpfs (memory) on nodes

<a id="storage-in-kubernetes"></a>

## 3.6 Storage in Kubernetes

<a id="361-volumes"></a>

### 3.6.1 Volumes
**Purpose**: Provide persistent storage that outlives container restarts
**Volume Types**:
- **emptyDir**: Temporary storage, deleted when pod removed
- **hostPath**: Mount directory from node filesystem
- **nfs**: Network File System mount
- **persistentVolumeClaim**: Claims storage from PersistentVolume

<a id="362-persistent-volumes-pv"></a>

### 3.6.2 Persistent Volumes (PV)
**Purpose**: Cluster-wide storage resources provisioned by administrator
**Properties**:
- Independent of pod lifecycle
- Can be statically or dynamically provisioned
- Have access modes (ReadWriteOnce, ReadOnlyMany, ReadWriteMany)
- Reclaim policies (Retain, Delete, Recycle)

<a id="363-persistent-volume-claims-pvc"></a>

### 3.6.3 Persistent Volume Claims (PVC)
**Purpose**: Request for storage by users
**Binding Process**:
1. User creates PVC with specific requirements
2. Kubernetes finds matching PV or creates one dynamically
3. PVC binds to PV
4. Pod uses PVC to access storage

<a id="364-storage-classes"></a>

### 3.6.4 Storage Classes
**Purpose**: Define different types of storage with provisioners
**Dynamic Provisioning**: Automatically creates PVs when PVCs are created

<a id="networking-in-kubernetes"></a>

## 3.7 Networking in Kubernetes

<a id="371-cluster-networking-requirements"></a>

### 3.7.1 Cluster Networking Requirements
- All pods can communicate without NAT
- All nodes can communicate with all pods
- Pod sees same IP as others see it

<a id="372-network-plugins-cni"></a>

### 3.7.2 Network Plugins (CNI)
**Popular CNI Plugins**:
- **Flannel**: Simple overlay network
- **Calico**: Network policy and routing
- **Weave**: Mesh networking
- **Cilium**: eBPF-based networking and security

<a id="373-ingress"></a>

### 3.7.3 Ingress
**Purpose**: Manages external access to services, typically HTTP/HTTPS
**Features**:
- Load balancing
- SSL termination
- Name-based virtual hosting
- Path-based routing

**Ingress Controllers**:
- NGINX Ingress Controller
- Traefik
- HAProxy Ingress
- AWS ALB Ingress Controller

<a id="374-network-policies"></a>

### 3.7.4 Network Policies
**Purpose**: Define rules for pod-to-pod communication
**Policy Types**:
- **Ingress**: Controls incoming traffic to pods
- **Egress**: Controls outgoing traffic from pods

<a id="namespaces-and-resource-management"></a>

## 3.8 Namespaces and Resource Management

<a id="381-namespaces"></a>

### 3.8.1 Namespaces
**Purpose**: Virtual clusters within physical cluster for resource isolation
**Default Namespaces**:
- **default**: Default namespace for objects
- **kube-system**: System components
- **kube-public**: Public resources accessible to all users
- **kube-node-lease**: Node heartbeat information

<a id="382-resource-quotas"></a>

### 3.8.2 Resource Quotas
**Purpose**: Limit resource consumption per namespace
**Resources Controlled**:
- CPU and memory requests/limits
- Number of objects (pods, services, etc.)
- Persistent volume claims
- Load balancers

<a id="383-limit-ranges"></a>

### 3.8.3 Limit Ranges
**Purpose**: Define min/max resource constraints for individual objects
**Constraints**:
- Default resource requests/limits
- Min/max CPU and memory
- Storage requests

<a id="kubectl-command-reference"></a>

## 3.9 kubectl Command Reference

<a id="391-basic-commands"></a>

### 3.9.1 Basic Commands
```bash
# Cluster information
kubectl cluster-info
kubectl get nodes
kubectl get namespaces

# Apply configurations
kubectl apply -f file.yaml
kubectl apply -f directory/
kubectl apply -k kustomization/

# Get resources
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get all

# Describe resources (detailed info)
kubectl describe pod pod-name
kubectl describe service service-name
kubectl describe node node-name

# Delete resources
kubectl delete pod pod-name
kubectl delete -f file.yaml
kubectl delete deployment deployment-name
```

<a id="392-pod-management"></a>

### 3.9.2 Pod Management
```bash
# Create and manage pods
kubectl run nginx --image=nginx
kubectl get pods -o wide
kubectl logs pod-name
kubectl logs -f pod-name  # Follow logs

# Execute commands in pods
kubectl exec -it pod-name -- /bin/bash
kubectl exec pod-name -- ls /app

# Port forwarding
kubectl port-forward pod/pod-name 8080:80
kubectl port-forward service/service-name 8080:80

# Copy files to/from pods
kubectl cp file.txt pod-name:/tmp/
kubectl cp pod-name:/tmp/file.txt ./file.txt
```

<a id="393-deployment-management"></a>

### 3.9.3 Deployment Management
```bash
# Create deployments
kubectl create deployment nginx --image=nginx
kubectl scale deployment nginx --replicas=5

# Update deployments
kubectl set image deployment/nginx nginx=nginx:1.20
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
kubectl rollout undo deployment/nginx

# Autoscaling
kubectl autoscale deployment nginx --cpu-percent=50 --min=1 --max=10
```

<a id="394-service-management"></a>

### 3.9.4 Service Management
```bash
# Create services
kubectl expose deployment nginx --port=80 --type=ClusterIP
kubectl expose deployment nginx --port=80 --type=NodePort
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Get service information
kubectl get services
kubectl get endpoints
```

<a id="395-debugging-and-troubleshooting"></a>

### 3.9.5 Debugging and Troubleshooting
```bash
# Resource usage
kubectl top nodes
kubectl top pods

# Events and logs
kubectl get events
kubectl logs -f deployment/app-name
kubectl logs -f -l app=my-app  # Follow logs by label

# Debugging pods
kubectl describe pod pod-name
kubectl get pod pod-name -o yaml
kubectl exec -it pod-name -- /bin/sh

# Network debugging
kubectl exec -it pod-name -- nslookup service-name
kubectl exec -it pod-name -- wget -qO- service-name
```

<a id="396-configuration-and-context"></a>

### 3.9.6 Configuration and Context
```bash
# Context management
kubectl config get-contexts
kubectl config use-context context-name
kubectl config set-context --current --namespace=namespace-name

# View configurations
kubectl config view
kubectl get configmaps
kubectl get secrets
```

<a id="yaml-manifest-structure"></a>

## 3.10 YAML Manifest Structure

<a id="3101-basic-pod-manifest"></a>

### 3.10.1 Basic Pod Manifest
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.20
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

<a id="3102-deployment-manifest"></a>

### 3.10.2 Deployment Manifest
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.20
        ports:
        - containerPort: 80
```

<a id="3103-service-manifest"></a>

### 3.10.3 Service Manifest
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

<a id="resource-management-and-optimization"></a>

## 3.11 Resource Management and Optimization

<a id="3111-resource-requests-and-limits"></a>

### 3.11.1 Resource Requests and Limits
**Requests**: Minimum resources guaranteed to container
**Limits**: Maximum resources container can use

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"      # 0.25 CPU cores
  limits:
    memory: "128Mi"
    cpu: "500m"      # 0.5 CPU cores
```

<a id="3112-quality-of-service-qos-classes"></a>

### 3.11.2 Quality of Service (QoS) Classes
- **Guaranteed**: Requests = Limits for all containers
- **Burstable**: At least one container has requests < limits
- **BestEffort**: No requests or limits specified

<a id="3113-horizontal-pod-autoscaler-hpa"></a>

### 3.11.3 Horizontal Pod Autoscaler (HPA)
**Purpose**: Automatically scale pod replicas based on metrics
**Metrics**:
- CPU utilization
- Memory utilization
- Custom metrics (queue length, request rate)

<a id="3114-vertical-pod-autoscaler-vpa"></a>

### 3.11.4 Vertical Pod Autoscaler (VPA)
**Purpose**: Automatically adjusts CPU and memory requests/limits
**Modes**:
- **Off**: Only provides recommendations
- **Initial**: Sets requests on pod creation
- **Auto**: Continuously updates requests and restarts pods

<a id="3115-cluster-autoscaler"></a>

### 3.11.5 Cluster Autoscaler
**Purpose**: Automatically adjusts cluster size based on pod resource needs
**Functions**:
- Adds nodes when pods can't be scheduled
- Removes nodes when underutilized

<a id="security-in-kubernetes"></a>

## 3.12 Security in Kubernetes

<a id="3121-role-based-access-control-rbac"></a>

### 3.12.1 Role-Based Access Control (RBAC)
**Components**:
- **Roles**: Define permissions within namespace
- **ClusterRoles**: Define cluster-wide permissions
- **RoleBindings**: Bind roles to subjects within namespace
- **ClusterRoleBindings**: Bind cluster roles to subjects cluster-wide

**Subjects**:
- Users
- Groups
- ServiceAccounts

<a id="3122-service-accounts"></a>

### 3.12.2 Service Accounts
**Purpose**: Provide identity for processes running in pods
**Features**:
- Each namespace has default ServiceAccount
- Can be bound to roles for specific permissions
- Automatically mount tokens in pods

<a id="3123-pod-security-standards"></a>

### 3.12.3 Pod Security Standards
**Security Levels**:
- **Privileged**: Unrestricted policy (most permissive)
- **Baseline**: Minimally restrictive, prevents known privilege escalations
- **Restricted**: Heavily restricted, follows pod hardening best practices

<a id="3124-network-policies"></a>

### 3.12.4 Network Policies
**Default Behavior**: All pods can communicate with each other
**Policy Types**:
- **Ingress**: Controls incoming traffic
- **Egress**: Controls outgoing traffic

<a id="monitoring-and-logging"></a>

## 3.13 Monitoring and Logging

<a id="3131-built-in-monitoring"></a>

### 3.13.1 Built-in Monitoring
**Metrics Server**: Collects resource usage metrics (CPU, memory)
**Usage**:
```bash
kubectl top nodes
kubectl top pods
kubectl top pods --containers
```

<a id="3132-popular-monitoring-solutions"></a>

### 3.13.2 Popular Monitoring Solutions
- **Prometheus + Grafana**: Metrics collection and visualization
- **ELK Stack**: Elasticsearch, Logstash, Kibana for logging
- **Jaeger**: Distributed tracing
- **Fluentd**: Log collection and forwarding

<a id="3133-health-checks"></a>

### 3.13.3 Health Checks
**Probes**:
- **Liveness Probe**: Restarts container if unhealthy
- **Readiness Probe**: Removes pod from service if not ready
- **Startup Probe**: Delays other probes during startup

**Probe Types**:
- HTTP GET requests
- TCP Socket connections
- Command execution

<a id="best-practices"></a>

## 3.14 Best Practices

<a id="3141-resource-management"></a>

### 3.14.1 Resource Management
- Always set resource requests and limits
- Use namespaces to organize resources
- Implement resource quotas and limit ranges
- Monitor resource usage regularly

<a id="3142-security"></a>

### 3.14.2 Security
- Use RBAC to control access
- Never run containers as root
- Regularly update images and scan for vulnerabilities
- Use network policies to restrict communication
- Enable audit logging

<a id="3143-configuration-management"></a>

### 3.14.3 Configuration Management
- Use ConfigMaps and Secrets for configuration
- Avoid hardcoding values in manifests
- Version control all manifests
- Use Helm or Kustomize for template management

<a id="3144-high-availability"></a>

### 3.14.4 High Availability
- Run multiple replicas of critical applications
- Spread pods across multiple nodes using anti-affinity
- Use liveness and readiness probes
- Implement proper backup and disaster recovery

<a id="3145-development-workflow"></a>

### 3.14.5 Development Workflow
- Use namespaces to separate environments
- Implement CI/CD pipelines for deployments
- Use GitOps practices for configuration management
- Test manifests in staging before production

<a id="common-troubleshooting-scenarios"></a>

## 3.15 Common Troubleshooting Scenarios

<a id="3151-pod-issues"></a>

### 3.15.1 Pod Issues
```bash
# Pod stuck in Pending
kubectl describe pod pod-name  # Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Pod CrashLoopBackOff
kubectl logs pod-name --previous  # Previous container logs
kubectl describe pod pod-name     # Check restart reason

# Pod not receiving traffic
kubectl get endpoints service-name  # Check if pod is in endpoints
kubectl describe service service-name  # Verify selector matches
```

<a id="3152-resource-issues"></a>

### 3.15.2 Resource Issues
```bash
# Node resource pressure
kubectl describe node node-name
kubectl top node node-name

# Pod eviction
kubectl get events | grep Evicted
kubectl describe pod evicted-pod-name
```

<a id="3153-network-issues"></a>

### 3.15.3 Network Issues
```bash
# Service discovery problems
kubectl exec -it pod-name -- nslookup service-name
kubectl exec -it pod-name -- nslookup service-name.namespace.svc.cluster.local

# Connectivity testing
kubectl run test-pod --image=busybox -it --rm -- /bin/sh
# Inside pod: wget -qO- service-name:port
```

<a id="3154-storage-issues"></a>

### 3.15.4 Storage Issues
```bash
# PVC binding problems
kubectl describe pvc pvc-name
kubectl get pv  # Check available volumes
kubectl describe storageclass storage-class-name

# Volume mount issues
kubectl describe pod pod-name  # Check volume mount events
kubectl exec -it pod-name -- ls -la /mount/path
```

<a id="advanced-topics"></a>

## 3.16 Advanced Topics

<a id="3161-custom-resource-definitions-crds"></a>

### 3.16.1 Custom Resource Definitions (CRDs)
**Purpose**: Extend Kubernetes API with custom resources
**Components**:
- CRD: Defines new resource type
- Custom Controller: Manages custom resource lifecycle
- Operator: Combines CRDs with controllers for application management

<a id="3162-operators"></a>

### 3.16.2 Operators
**Purpose**: Automate application lifecycle management
**Popular Operators**:
- PostgreSQL Operator
- Redis Operator
- Prometheus Operator
- Istio Operator

<a id="3163-service-mesh"></a>

### 3.16.3 Service Mesh
**Purpose**: Manage service-to-service communication
**Features**:
- Traffic management
- Security (mTLS)
- Observability
- Policy enforcement

**Popular Service Meshes**:
- Istio
- Linkerd
- Consul Connect
- AWS App Mesh

<a id="3164-multi-cluster-management"></a>

### 3.16.4 Multi-cluster Management
**Approaches**:
- Cluster federation
- Multi-cluster services
- Cross-cluster resource sharing
- Disaster recovery across clusters

This comprehensive guide covers all essential Kubernetes concepts, commands, and best practices needed for effective container orchestration and management.
