import pypandoc

markdown = r"""# Kubernetes – Complete Revision Notes

*Beginner-friendly notes | What → Why → How → Example*

## 1. What is Kubernetes?

**Kubernetes (K8s)** is an open-source container orchestration platform used to manage containers across multiple machines.

In simple words, Kubernetes helps you deploy, run, manage, scale, and monitor your applications automatically.

### Why do we need Kubernetes?

Suppose you have developed a Java application.

- 100 users are using your application.
- Suddenly, 10,000 users start using it.
- One machine may not handle all the requests.
- Your application might crash.
- You need multiple copies of your application.

Kubernetes helps solve these problems by managing multiple machines and application containers.

## 2. Important concepts

Understand these four concepts first.

### 1. Dockerfile

Instructions to build your application image.

```dockerfile
FROM eclipse-temurin:21
COPY app.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

### 2. Docker Image

A packaged application containing the runtime and required dependencies.

### 3. Container

A running instance of an image.

Example: Your Java application running inside a container.

### 4. Pod

The smallest deployable unit in Kubernetes. It contains one or more containers.

Example:

```text
Pod
├── Container 1: Java Backend
└── Container 2: Log Agent
```

Both containers share the Pod's network and can share storage volumes.

**Remember this relationship:**

```text
Dockerfile
    |
    v
  Image
    |
    v
Container
    |
    v
Pod (contains one or more containers)
```

One or more containers can run inside a Pod. Usually, a Pod has one main application container.

## 3. What is a Kubernetes Cluster?

A **Cluster** is a group of machines working together to run and manage applications.

It has two main parts:

1. **Control Plane** – Brain of the cluster.
2. **Worker Nodes** – Machines that run applications.

```text
                 KUBERNETES CLUSTER
                         |
             +-----------+-----------+
             |                       |
        CONTROL PLANE           WORKER NODES
        Manages cluster         Run application Pods
                                     |
                         +-----------+-----------+
                         |                       |
                    Worker Node 1           Worker Node 2
                    - Pod 1                 - Pod 3
                    - Pod 2                 - Pod 4
```

**Control Plane + Worker Nodes = Kubernetes Cluster**

## 4. Kubernetes Architecture

There are two major parts.

## A. Control Plane (Brain)

The Control Plane manages the entire cluster and decides what should happen.

There are four important components.

### 1. API Server – Entry Point

- Receives requests from users and other components.
- Validates and processes Kubernetes API requests.
- Communicates with etcd and other components.

Example:

```bash
kubectl apply -f deployment.yaml
```

Your request reaches the API Server.

Think of the API Server as the main communication entry point for Kubernetes.

**Remember:** `kubectl` is a command-line client. The API Server is the component that receives and processes Kubernetes API requests.

### 2. Scheduler – Decision Maker

- Decides which Worker Node should run a Pod.
- Checks available CPU, memory, and scheduling rules.

Example: You have two Worker Nodes. The Scheduler chooses a suitable node for your Java application Pod.

**Remember:** Scheduler decides *where* a Pod should run.

### 3. Controller Manager – Maintains Desired State

- Runs controllers that monitor the cluster.
- Works to maintain the desired number of Pods.
- Helps replace failed Pods through the relevant controllers.

Example:

You want 3 Pods. One crashes. The Deployment controller notices that only 2 replicas are available and creates a replacement.

**Remember:** Controllers continuously work to bring the actual state closer to the desired state.

### 4. etcd – Database

- Stores Kubernetes cluster data.
- Stores configuration and desired/current state information.

Example: etcd stores information about your Deployments, Pods, and cluster configuration.

**Remember:** etcd is a distributed key-value store. It does not store your application's container images.

### Control Plane quick revision

| Component | Remember as |
|---|---|
| API Server | Entry point |
| Scheduler | Chooses machine |
| Controller Manager | Maintains desired state |
| etcd | Database |

## B. Worker Node (Runs Applications)

Worker Nodes are physical or virtual machines where your application Pods actually run.

They have three important components.

### 1. Kubelet – Node Agent

- Runs on every Worker Node.
- Communicates with the API Server.
- Ensures assigned Pods are running as expected.
- Works with the container runtime to start containers.

Example: The Scheduler assigns a Java application Pod to Worker Node 1. Kubelet on that node ensures the Pod is running.

**Remember:** Kubelet ensures that Pods assigned to its node are running as expected.

### 2. kube-proxy – Networking

- Implements Kubernetes Service networking rules.
- Helps route traffic to appropriate Pod endpoints.

Example: Your backend has three Pods. A Kubernetes Service provides a stable way to reach them, and kube-proxy helps implement the networking rules.

```text
             User Request
                  |
                  v
                Service
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Pod 1   Pod 2   Pod 3
```

**Remember:** kube-proxy helps implement Kubernetes Service networking.

### 3. Container Runtime – Runs Containers

- Actually starts and manages containers.
- Examples: `containerd` and `CRI-O`.

**Important:** Docker is commonly used to build images, but modern Kubernetes generally uses containerd or CRI-O as its container runtime. Kubernetes does not normally use Docker Engine directly as its runtime.

### Worker Node quick revision

| Component | Remember as |
|---|---|
| Kubelet | Ensures assigned Pods run |
| kube-proxy | Helps implement Service networking |
| Container Runtime | Runs containers |

## 5. Kubernetes Architecture – Complete Diagram

```text
+-------------------+       +------------------------------------------+
|        UI         | ----> |              CONTROL PLANE               |
+-------------------+       |                                          |
                            |  +------------+  +-----------+            |
+-------------------+       |  | API Server |  | Scheduler |            |
|        CLI        | ----> |  +------------+  +-----------+            |
+-------------------+       |                                          |
                            |  +------------------+  +------+           |
                            |  | Controller       |  | etcd |           |
                            |  | Manager           |  |      |           |
                            |  +------------------+  +------+           |
                            +------------------------------------------+
                                           |
                      +--------------------+--------------------+
                      |                                         |
                      v                                         v
       +--------------------------------+       +--------------------------------+
       |         WORKER NODE 1          |       |         WORKER NODE 2          |
       |                                |       |                                |
       |  +-----------+  +-----------+  |       |  +-----------+  +-----------+  |
       |  |   Pod 1   |  |   Pod 2   |  |       |  |   Pod 3   |  |   Pod 4   |  |
       |  | Container |  | Container |  |       |  | Container |  | Container |  |
       |  +-----------+  +-----------+  |       |  +-----------+  +-----------+  |
       |                                |       |                                |
       |  +---------+ +-------------+   |       |  +---------+ +-------------+   |
       |  | Kubelet | | kube-proxy  |   |       |  | Kubelet | | kube-proxy  |   |
       |  +---------+ +-------------+   |       |  +---------+ +-------------+   |
       |                                |       |                                |
       |       Container Runtime        |       |       Container Runtime        |
       +--------------------------------+       +--------------------------------+
```

*Note: This is a simplified learning diagram. The Control Plane components communicate through the API Server, and Worker Node components interact with the Control Plane through Kubernetes APIs. A CNI plugin provides Pod networking.*

## 6. How everything works together (Real-life example)

Suppose you created a Java backend application.

You want Kubernetes to run **3 copies** of your application.

### Step 1: Build the image

You create a Dockerfile with Java 21 and your application.

```bash
docker build -t my-backend:v1 .
```

Push it to Docker Hub or another container registry:

```bash
docker push my-backend:v1
```

### Step 2: Create a Deployment

Tell Kubernetes you need 3 copies of your application.

Simplified configuration:

```yaml
replicas: 3
image: my-backend:v1
```

This is only an illustration of the important settings, not a complete Deployment file.

### Step 3: Send the request

```bash
kubectl apply -f deployment.yaml
```

The API Server receives the request.

### Step 4: Store the information

etcd stores the cluster state, including the desired configuration.

### Step 5: Create Pods

The Deployment controller creates the required Pod objects through the Kubernetes API.

### Step 6: Choose Worker Nodes

The Scheduler selects suitable Worker Nodes for the Pods.

### Step 7: Run containers

Kubelet on the selected Worker Nodes communicates with the container runtime to pull the image if needed and start the containers.

### Step 8: Monitor the application

Controllers continuously work to maintain 3 replicas. If a Pod fails, the relevant controller works to replace it.

### Final result

```text
                KUBERNETES CLUSTER
                       |
             +---------+---------+
             |                   |
        Worker Node 1       Worker Node 2
             |                   |
        +----+----+              |
        |         |              |
      Pod 1     Pod 2          Pod 3
        |         |              |
      Java      Java           Java
    Container Container      Container

             3 application replicas
```

## 7. Development, Testing, and Production

One important correction: **Pods are not environments.**

You can use **Namespaces** to logically separate environments within a cluster.

```text
                 KUBERNETES CLUSTER
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     DEVELOPMENT      TESTING       PRODUCTION
      NAMESPACE      NAMESPACE       NAMESPACE
          |              |              |
       Dev Pod        Test Pod       Prod Pod 1
       Dev Pod        Test Pod       Prod Pod 2
                                     Database Pod
```

Namespaces provide logical separation, but they do not automatically provide complete security or resource isolation.

You can also use separate clusters for environments when stronger isolation or different operational requirements are needed.

## 8. Important Kubernetes Terms

| Term | Simple meaning |
|---|---|
| Cluster | Group of machines managed by Kubernetes |
| Node | A machine in a cluster |
| Pod | Smallest deployable unit |
| Container | Runs the application |
| Image | Packaged application |
| Deployment | Manages application replicas and updates |
| ReplicaSet | Maintains the desired number of Pods |
| Namespace | Logical separation inside a cluster |
| Service | Provides a stable way to access Pods |
| CNI | Provides Pod networking |
| Container Registry | Stores container images |

## 9. Quick Revision – One-line Notes

- **Kubernetes:** Container orchestration platform.
- **Cluster:** Control Plane + Worker Nodes.
- **Control Plane:** Brain of Kubernetes.
- **API Server:** Entry point for Kubernetes API requests.
- **Scheduler:** Selects a suitable Worker Node for a Pod.
- **Controller Manager:** Runs controllers that maintain desired state.
- **etcd:** Stores Kubernetes cluster information.
- **Worker Node:** Machine where application Pods run.
- **Pod:** Smallest deployable unit in Kubernetes.
- **Container:** Runs the application.
- **Image:** Packaged application and its dependencies.
- **Kubelet:** Ensures assigned Pods are running.
- **kube-proxy:** Helps implement Service networking.
- **Container Runtime:** Runs containers.
- **Deployment:** Manages application replicas and updates.
- **ReplicaSet:** Maintains the desired number of Pod replicas.
- **Namespace:** Logical separation inside a cluster.
- **Service:** Stable way to access a changing set of Pods.
- **CNI:** Provides Pod networking.

## 10. Test Your Understanding

Try answering these questions without looking at the notes.

1. What is Kubernetes, and why do we need it?
2. What is the difference between a Dockerfile, image, container, and Pod?
3. What is a Kubernetes Cluster?
4. What are the two main parts of Kubernetes architecture?
5. What is the role of the API Server?
6. Who decides which Worker Node should run a Pod?
7. What happens when one of your 3 application Pods crashes?
8. What is the role of etcd?
9. What is the difference between Kubelet and kube-proxy?
10. Can one Pod contain multiple containers?
11. Are Development, Testing, and Production Pods or environments?
12. What is the difference between a Deployment and a ReplicaSet?

## 11. What to Learn Next

Recommended learning order:

1. Kubernetes Objects
2. Pods
3. ReplicaSets
4. Deployments
5. Services
6. Namespaces

**Recommended next topic: Deployment and ReplicaSet.**

Understand these because they explain how Kubernetes maintains multiple copies of your application automatically.
"""

output_path = "/mnt/data/kubernetes_revision_notes.md"
pypandoc.convert_text(
    markdown,
    to="md",
    format="md",
    outputfile=output_path,
    extra_args=["--standalone"]
)
print(f"Created: {output_path}")
