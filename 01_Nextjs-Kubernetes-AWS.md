# Next.js on Kubernetes and AWS – Complete Revision Notes

*Beginner-friendly notes | What → Why → How → Example*

## 1. What is Next.js on Kubernetes?

**Next.js** runs a web application; **Kubernetes** manages containerized copies of it. Amazon EKS provides a managed Kubernetes control plane on AWS.

Imagine an exam timetable website: students keep using one address even when the server answering a request changes. A Service supplies a stable name, and a Deployment maintains the requested number of Pods.

## 2. Important Concepts

1. **Dockerfile:** Instructions for packaging the Next.js application and its dependencies.
2. **Image:** The packaged application; a container is a running instance of an image.
3. **Pod:** The smallest deployable Kubernetes unit, containing one or more containers that share networking.
4. **Node and cluster:** A node runs Pods; a cluster combines a control plane with its nodes.
5. **Namespace:** A named scope for resources. A Service selects Pods in its own namespace.
6. **Manifest:** YAML describing desired objects. `kubectl apply -f <FILE>` sends that configuration to the Kubernetes API.
7. **Labels and selectors:** Labels identify Pods; a Service selector must match every specified key and value.

```text
Dockerfile → image → container → Pod → node → cluster
                                  ↑
                    Service selects ready Pods by label
```

**Remember:** A manifest's `spec` describes the desired state; Kubernetes reports observed state in `status`.

## 3. Core Structure / Big Picture

```text
Student → Service (port 80) → ready Next.js Pod (port 3000)
                                 ↑
                   Deployment → ReplicaSet maintains Pods
```

**Deployment + Pods + Service = a maintainable, reachable application.**

## 4. Architecture / Main Parts

### A. Application and Kubernetes

#### 1. Next.js – Web Server

- Handles HTTP requests and listens on port 3000 in this example.
- Its Docker image must be available to the worker that runs it.

Example: The timetable page displays the responding Pod's hostname.

**Remember:** `containerPort` documents a port; it does not configure the server.

#### 2. Pod – Running Workload

- Hosts the application container; it has its own cluster IP address.
- A readiness probe controls whether it normally receives Service traffic.

Example: `webapp` runs one copy of the Next.js image.

**Remember:** A standalone Pod is not automatically recreated after deletion.

#### 3. Service – Stable Address

- Finds matching Pods using labels and directs traffic to ready endpoints.
- Its port can differ from the application target port.

Example: `webappsvc:80` sends requests to port 3000 on a matching Pod.

**Remember:** The Service name stays stable while Pod IPs can change.

#### 4. Deployment – Desired Replicas

- Manages rollout changes and uses a ReplicaSet to maintain Pod count.
- Scaling changes the requested number of replicas.

Example: A two-replica Deployment replaces a deleted Pod.

**Remember:** The ReplicaSet creates the replacement Pod.

| Component | Remember as |
|---|---|
| Next.js | HTTP application |
| Pod | Running application unit |
| Service | Stable name and traffic mapping |
| Deployment / ReplicaSet | Desired updates and Pod count |

### B. AWS Infrastructure

#### 5. VPC and Subnets – Private Network

- A VPC supplies the network; subnets divide it across Availability Zones.
- Private nodes can use a NAT gateway for outbound access.

Example: The lab uses `10.20.0.0/16` with two public and two private subnets.

**Remember:** The example's single NAT gateway is a single point of failure and incurs charges.

#### 6. EKS and ECR – Cluster and Registry

- EKS manages the Kubernetes control plane; EKS Auto Mode can provision worker capacity.
- ECR stores the image so AWS workers can pull it.

Example: Terraform creates the network and EKS; Docker pushes the app image to ECR.

**Remember:** A remote AWS worker cannot pull an image directly from your laptop's Docker image store.

| Component | Remember as |
|---|---|
| VPC / subnet | Network and its subdivisions |
| NAT gateway | Outbound access for private nodes |
| EKS | Managed Kubernetes |
| ECR | Container image registry |
| Terraform | Declarative infrastructure and state |

## 5. Complete Diagram

```text
Student / cluster client
          |
          v
Optional AWS load balancer → Service :80
                                  |
                   label selector + ready endpoints
                          /              \
                         v                v
                 Next.js Pod :3000  Next.js Pod :3000
                          ^                ^
                          +-- ReplicaSet --+
                                  ^
                              Deployment

ECR → image pulled by workers in private VPC subnets
Terraform → VPC, networking and EKS infrastructure
```

*Note: This is simplified. AWS IP targets can send traffic directly to Pod IPs without traversing the Service virtual IP.*

## 6. How Everything Works Together

1. Build the Next.js app and package it as a Docker image.
2. Load the image into kind for the local lab, or push it to ECR for AWS.
3. Apply a Pod and Service locally; use labels to connect the Service to its Pod.
4. In AWS, create the network and EKS infrastructure, then apply the Deployment and Service.
5. The Deployment's ReplicaSet maintains two Pods. Delete one and observe its replacement.
6. Scale the Deployment, inspect endpoints, and clean up the lab resources.

```text
Desired: 2 Pods → delete 1 → ReplicaSet creates 1 → 2 Pods ready again
```

The complete commands, configurations, source code and cleanup steps are in section 14.

## 7. Important Corrections / Common Misconceptions

- **Important:** Deleting a standalone Pod does not make Kubernetes recreate it; a controller such as a ReplicaSet must own it.
- **Important:** A failed readiness probe removes a Pod from normal Service traffic; readiness failure alone does not restart the container.
- **Important:** `port` is the Service port; `targetPort` is the destination application port. Changing `containerPort` does not change the server's listening port.
- **Important:** Port-forwarding tests a tunnel to a selected Pod; it does not prove normal Service routing or the AWS load balancer works.
- **Important:** A budget alert is a notification; it does not stop AWS charges. Deleting a Pod does not shut down EKS.

## 8. Key Services and Subtopics

| Service type | Purpose | Example |
|---|---|---|
| ClusterIP | Internal cluster address, the default | `webappsvc:80` |
| NodePort | Exposes a port on nodes; network access must be allowed | Node port `30007` |
| LoadBalancer | Requests a load balancer from a supported integration | Optional AWS NLB |
| ExternalName | DNS alias to another name; no Pod selector | Alias to an external hostname |

A Service's selector must match Pod labels. EndpointSlices list endpoints and their readiness. Check these, the target port, logs, image access and scheduling events when requests fail.

The AWS lab creates billable infrastructure in `ap-south-1`. The public load balancer is optional, uses HTTP, and restricts access to your public IPv4 address. Follow the cleanup section before leaving AWS.

## 9. Command Cheat Sheet & Universal Variables

### Apply a manifest

```bash
kubectl -n <NAMESPACE> apply -f <MANIFEST>
```

Example:

```bash
kubectl -n webapp-lab apply -f manifests/k8s-pod-service-manifest.yml
```

### Inspect Pods and endpoints

```bash
kubectl -n <NAMESPACE> get pods -o wide
kubectl -n <NAMESPACE> get endpointslices -l kubernetes.io/service-name=<SERVICE>
```

Example:

```bash
kubectl -n webapp-lab get pods -o wide
kubectl -n webapp-lab get endpointslices -l kubernetes.io/service-name=webappsvc
```

### Scale a Deployment

```bash
kubectl -n <NAMESPACE> scale deployment/<DEPLOYMENT> --replicas=<COUNT>
```

Example:

```bash
kubectl -n nextjs-practice scale deployment/nextjs-web --replicas=3
```

### Review Terraform changes

```bash
terraform -chdir=<DIRECTORY> plan
```

Example:

```bash
terraform -chdir=terraform plan
```

| Placeholder | Example |
|---|---|
| `<NAMESPACE>` | `webapp-lab` or `nextjs-practice` |
| `<MANIFEST>` | `manifests/k8s-pod-service-manifest.yml` |
| `<SERVICE>` | `webappsvc` |
| `<DEPLOYMENT>` | `nextjs-web` |
| `<COUNT>` | `3` |
| `<DIRECTORY>` | `terraform` |

**Remember:** `kubectl` manages Kubernetes objects; `docker` builds and runs images; `kind` creates a local cluster; `aws` manages AWS services; `terraform` manages the declared infrastructure. The complete lab commands are preserved below.

## 10. Important Terms

| Term | Simple meaning |
|---|---|
| Manifest | File describing desired Kubernetes objects |
| ReplicaSet | Controller that maintains a requested Pod count |
| Readiness probe | Check used to determine whether a Pod can receive traffic |
| EndpointSlice | Record of Service endpoints and their conditions |
| ECR | AWS container image registry |
| EKS Auto Mode | EKS capability that can provision and manage worker capacity |
| NAT gateway | AWS service enabling outbound connectivity for private subnets |
| Terraform state | Record Terraform uses to track managed infrastructure |

## 11. Quick Revision – One-line Notes

- **Image:** Packaged app and dependencies.
- **Pod:** Kubernetes unit that runs containers.
- **Service:** Stable discovery and access to matching endpoints.
- **Deployment:** Manages updates and desired replicas through ReplicaSets.
- **Readiness:** Determines whether a Pod normally receives Service traffic.
- **ECR:** Stores the image for AWS workers.
- **EKS:** Managed Kubernetes control plane.
- **Terraform:** Defines and tracks infrastructure.

## 12. Test Your Understanding

1. Why does a Service help when a Pod's IP changes?
2. How do labels and selectors connect a Service to Pods?
3. Which port does a client use when the Service port is 80 and target port is 3000?
4. What happens after deleting a standalone Pod?
5. Which controller creates a replacement for a Deployment's deleted Pod?
6. Does changing `containerPort` change the Next.js server's listening port?
7. What does a failed readiness probe mean for Service traffic?
8. Why must an AWS worker pull the image from a registry?
9. Does successful port-forwarding prove that the load balancer works?
10. Why remove the public Service before destroying EKS?

## 13. What to Learn Next

1. Practice reading Pod, Service and Deployment manifests.
2. Complete the local kind lab and inspect EndpointSlices.
3. Learn Terraform plans, state and AWS VPC networking.
4. Complete the EKS lab and verify cleanup.
5. Explore TLS, Ingress, observability and production security.

**Recommended next topic: Kubernetes Deployments and Services.** Understanding their relationship makes scaling and troubleshooting much easier.

## 14. Complete Hands-on Labs and Source

The original walkthrough is retained below, including both labs, all commands, application and Terraform source, troubleshooting, cleanup and references. Its original line-number index refers to the text file.

NEXT.JS ON KUBERNETES

### Study notes and two hands-on labs                                      Pratyush


The big idea
A Pod runs your Next.js server. A Service gives callers a stable way to reach
it. A Deployment keeps the requested number of Pods running. You will see the
difference by deleting one Pod and watching what Kubernetes does next.

HOW TO USE THIS FILE
  First time learning Kubernetes? Read 01–04 and do Lab 1.
  Ready for AWS? Prepare the app in 03, then follow 06–09. A local cluster
  is optional. The AWS lab stands on its own.
  Already have the earlier ZIP? Use its kubernetes-lab directory as your
  project root. The same app and Terraform sources are included here too.

  The commands use macOS or Linux with Bash or Zsh. Run one block at a time.
  Stop on errors. Sample results are illustrations. Never paste this entire
  text file into a shell. Search for a section number or use the line index.

  Line   43    01  THE PIECES AND HOW THEY FIT
  Line   81    02  READ A MANIFEST WITHOUT MEMORIZING IT
  Line  133    03  BUILD THE NEXT.JS APPLICATION
  Line  205    04  LAB 1  |  ONE POD AND ONE SERVICE ON YOUR COMPUTER
  Line  393    05  PORTS AND SERVICE TYPES  |  A SHORT REFERENCE
  Line  432    06  TWO TERRAFORM ASSIGNMENTS  |  NETWORK FIRST, THEN EKS
  Line  474    07  LAB 2  |  DEPLOY NEXT.JS ON AWS AND WATCH EKS REPLACE A POD
  Line  743    08  OPTIONAL AWS NETWORK LOAD BALANCER
  Line  792    09  CLEANUP  |  DO THIS BEFORE LEAVING AWS
  Line  864    10  TROUBLESHOOTING AND REVISION
  Line  938    A   APPENDIX  |  COMPLETE NEXT.JS SOURCE
  Line 1034    B   APPENDIX  |  COMPLETE TERRAFORM SOURCE
  Line 1151    C   REFERENCES AND VERIFICATION

COST AND SCOPE
  Lab 1 uses your own computer. Lab 2 creates billable AWS resources in
  Mumbai (ap-south-1). Read section 09 before creating anything. A stopped
  terminal does not stop AWS billing. Use a disposable lab account, set a
  budget alert and finish cleanup in the same session. A budget alert is
  a notification and does not automatically stop charges.



### 01  THE PIECES AND HOW THEY FIT


Imagine you open a website to see your exam timetable. The URL stays the same
even when the server behind it changes. Kubernetes can provide that separation
between a stable address and replaceable servers.

What                 Why it exists and how this lab uses it
-------------------  ---------------------------------------------------------
Next.js              Handles HTTP requests. Our Node.js process listens on 3000.
Docker image         Packages code and dependencies so other machines can run it.
Container            A running copy of that image with its own process.
Pod                  The smallest unit Kubernetes schedules. Its containers
                     share a network address and can share mounted storage.
Node                 A machine that runs Pods. One node can host many Pods.
Cluster              A control plane and the machines it manages.
Control plane        Accepts API requests, schedules Pods and runs controllers
                     that work to make the actual state match the desired one.
Namespace            A named area of a cluster. We separate local and AWS work.
kubectl              A client that submits requests to the Kubernetes API.
Manifest             A file describing a desired Kubernetes object.
Service              A stable name and usually an IP for a changing set of Pods.
Deployment           Manages updates and uses ReplicaSets to maintain Pod count.
ReplicaSet           A controller that creates or removes Pods to reach a count.

Follow one request
  1. A client inside the namespace asks for http://webappsvc/.
  2. Cluster DNS resolves the name to the Service's internal address.
  3. The Service networking implementation selects a ready endpoint.
  4. Traffic reaches that Pod's IP on port 3000. Next.js returns a page.
  5. A replacement Pod can receive a different IP. The client keeps using
     webappsvc. Kubernetes updates the endpoint records for the Service.

An external load balancer adds an entry point. With AWS IP targets, a load
balancer can send traffic directly to Pod IPs. The Service defines the mapping
even when the packets bypass the Service's virtual IP.



### 02  READ A MANIFEST WITHOUT MEMORIZING IT


WHAT    YAML is a text format. A manifest written in YAML makes a request
        such as "run this image in a Pod called webapp."
WHY     You can review the file, keep it in Git and reapply it to another lab.
HOW     kubectl apply -f FILE sends the desired configuration to the API.
        It creates missing objects and updates supported fields on existing
        ones. Some Pod fields require recreation. The file is not a program.

Read the four common fields as four questions
  apiVersion   Which API understands this object?

```bash
kind         What am I creating?
metadata     What is its name, namespace and set of labels?
spec         How should it run or behave?
```


Kubernetes fills in status to describe what it observes. For example, you can
request two replicas in spec while status reports only one ready replica.

API examples
  v1                    Pod, Service, ConfigMap, Secret
  apps/v1               Deployment, ReplicaSet, StatefulSet
  batch/v1              Job
  networking.k8s.io/v1  Ingress

Use the exact capitalization of kind. The API version belongs to the resource.
It is separate from your Kubernetes release number. Discover fields with


```bash
kubectl api-resources
kubectl explain pod.spec.containers
kubectl explain service.spec.ports
kubectl explain deployment.spec.replicas
```


YAML basics
  .yml and .yaml both work. Indent with spaces. Use two per level here.
  A colon separates a key from its value. Nested lines belong to a parent.
  A dash introduces one list item. A # begins a comment outside quotes.
  --- separates documents in the same file. A final ... is optional.
  metadata and spec are maps containing fields. containers and ports are lists.

Example of a list with two container names, shown only for syntax

  containers:
    - name: frontend
      image: nextjs-lab:1.0
    - name: proxy
      image: nginx:alpine

A Pod can have multiple containers. Most of this lesson uses one so that you
can easily see which program is answering requests.



### 03  BUILD THE NEXT.JS APPLICATION


Use a fresh terminal with Docker running. For the app use Node.js 24 and npm.
Lab 1 also uses kind and kubectl. Lab 2 adds the AWS CLI, Docker Buildx and
Terraform. Check each tool before the section that needs it.


```bash
node --version
npm --version
docker version
```


Choose one starting point.

A. If using the ZIP, open the directory containing nextjs and terraform.
   The dependency lockfile is already present. Skip to "Run the server".

B. If using only this text, start in a directory where you keep projects.


```bash
mkdir nextjs-k8s-practice
cd nextjs-k8s-practice
mkdir -p nextjs/app manifests terraform
```


Copy the five app files and .dockerignore from Appendix A into the paths
shown there. Copy both Terraform files from Appendix B before the AWS lab.
From this new project root, generate the dependency lockfile once.


```bash
(cd nextjs && npm install --package-lock-only)
```


Keep the project root as your working directory for the remaining sections.
Parentheses run commands in a temporary subshell, leaving your directory intact.

Run the server

```bash
(cd nextjs && npm ci && npm run build && npm start)
```


Visit http://localhost:3000/ and look for "Hello from Next.js". The sample
shows the hostname and server time. Stop with Ctrl+C. For your own new project
you can also use npx create-next-app@latest and npm run dev. The sample in
this file uses a production build and a start script instead.

Build a local image and test it

```bash
docker build -t nextjs-lab:1.0 ./nextjs
docker run --rm -p 127.0.0.1:3000:3000 nextjs-lab:1.0
```


Open http://localhost:3000/ again. The first 3000 is on your laptop. The
second is inside the container. Press Ctrl+C before continuing.

Read the Dockerfile
  FROM picks a base image. WORKDIR sets the directory inside it.
  COPY brings files into the image. RUN npm ci installs locked dependencies.
  RUN npm run build generates the production bundle. The second FROM starts
  the runtime stage. COPY --from=build takes the files the server needs.
  USER node runs the app as an unprivileged user. EXPOSE documents the port.
  CMD invokes npm start. The package.json script starts the actual server
  with next start -H 0.0.0.0 -p 3000. The bind address permits Pod IP traffic.

Why the image name changes later
  nextjs-lab:1.0 is a local image name plus a version tag. A remote worker
  cannot read your laptop's Docker image store. Lab 1 loads it into kind.
  Lab 2 pushes it to a private Amazon ECR repository.

Optional alternative for a public Docker Hub demo
  Use only if you intentionally want to publish the demo to your repository.
  Replace YOUR_USERNAME with your own Docker Hub account. Skip for Lab 2.


```bash
docker login
docker tag nextjs-lab:1.0 YOUR_USERNAME/nextjs-lab:1.0
docker push YOUR_USERNAME/nextjs-lab:1.0
```


  Use the full repository and tag as the Pod's image. Build for your worker
  architecture. For different CPU architectures see the Buildx example in 07.



### 04  LAB 1  |  ONE POD AND ONE SERVICE ON YOUR COMPUTER


Goal    Run the app, discover how labels connect it to a Service, and learn
        which port to check when traffic breaks.


#### Step 1. Start an isolated local cluster with kind


```bash
kind create cluster --name nextjs-study
kubectl config current-context
kind load docker-image nextjs-lab:1.0 --name nextjs-study
kubectl create namespace webapp-lab
```


Check that the context is kind-nextjs-study. If that cluster already exists,
verify it belongs to this lab before using it. On an existing Minikube lab,
use minikube image load nextjs-lab:1.0 instead of the kind commands.


#### Step 2. Save the Pod as manifests/k8s-pod-manifest.yml



```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  labels:
    app: nextjs
spec:
  containers:
    - name: nextjs
      image: nextjs-lab:1.0
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 3000
      readinessProbe:
        httpGet:
          path: /
          port: 3000
        periodSeconds: 5
```


Read it in plain English
  metadata.name identifies the Pod as webapp. The container's name is nextjs.
  The app label has the value nextjs. It is a tag that we chose ourselves.
  spec.containers is a list. Each item names a container and provides an image.
  IfNotPresent uses a cached image if available. Rebuild with a new tag when
  testing new code to avoid accidentally reusing the old build.
  containerPort documents the expected port. It cannot start the server.
  The readiness probe checks GET / on port 3000 every five seconds. If it
  fails, the Pod normally stops receiving Service traffic. A failed readiness
  probe alone does not restart the container.


#### Step 3. Run the Pod


```bash
kubectl -n webapp-lab apply -f manifests/k8s-pod-manifest.yml
kubectl -n webapp-lab wait --for=condition=Ready pod/webapp --timeout=180s
kubectl -n webapp-lab get pods
kubectl -n webapp-lab get pods -o wide
kubectl -n webapp-lab describe pod webapp
kubectl -n webapp-lab logs webapp
```


Example
  NAME     READY   STATUS    RESTARTS   AGE
  webapp   1/1     Running   0          85s

  NAME is the Pod name. READY counts ready containers out of the total.
  1/2 means one of two is ready. STATUS is a summary and Running alone does
  not guarantee the web server is ready. RESTARTS counts container restarts.
  AGE is time since creation. Wide output adds fields such as node and Pod IP.
  Use logs -f webapp to follow output and Ctrl+C to stop following it.
  The -n option chooses a namespace. Without it, kubectl uses the current one.


#### Step 4. Save the Service as manifests/k8s-service-manifest.yml



```yaml
apiVersion: v1
kind: Service
metadata:
  name: webappsvc
spec:
  type: ClusterIP
  selector:
    app: nextjs
  ports:
    - port: 80
      targetPort: 3000
```


  A Service called webappsvc finds Pods with app=nextjs in its namespace.
  Any Pod with app=backend is outside this group. Extra labels are allowed.
  With several selector entries, all of them must match the same Pod.
  The selector looks at Pod labels. Pod names need not match Service names.


#### Step 5. Connect and inspect


```bash
kubectl -n webapp-lab apply -f manifests/k8s-service-manifest.yml
kubectl -n webapp-lab get svc
kubectl -n webapp-lab get pods -l app=nextjs --show-labels
kubectl -n webapp-lab describe service webappsvc
kubectl -n webapp-lab get endpointslices -l kubernetes.io/service-name=webappsvc
```


  svc is short for service. Look for the Pod IP from step 3 in the endpoints.
  Creating a Pod alone does not automatically create a Service for the app.
  The kubernetes Service in the default namespace is for the API server.


#### Step 6. Try two different network tests


```bash
kubectl -n webapp-lab port-forward service/webappsvc 9090:80
```


  Keep the terminal open. Visit http://localhost:9090/ or run in terminal 2


```bash
curl -i http://localhost:9090/
```


  Expect HTTP 200 and "Hello from Next.js". Press Ctrl+C in terminal 1.
  Port forwarding finds a selected Pod and tunnels to its application port.
  It does not test normal Service networking or an external load balancer.

  Test the Service name and internal routing from inside the cluster too.


```bash
kubectl -n webapp-lab run webapp-test --rm -i --restart=Never --image=busybox:1.37 -- wget -S -O - http://webappsvc:80/
```


  The temporary client uses DNS and Service port 80. It needs access to the
  BusyBox image. If the image pull fails, inspect the client Pod first.


#### Step 7. Try the combined manifest

  The file below contains the same two objects. Reapplying it in the same
  namespace with the same names updates those objects rather than making
  two copies. Save as manifests/k8s-pod-service-manifest.yml.


```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  labels:
    app: nextjs
spec:
  containers:
    - name: nextjs
      image: nextjs-lab:1.0
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 3000
      readinessProbe:
        httpGet:
          path: /
          port: 3000
        periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: webappsvc
spec:
  type: ClusterIP
  selector:
    app: nextjs
  ports:
    - port: 80
      targetPort: 3000
```



```bash
kubectl -n webapp-lab apply -f manifests/k8s-pod-service-manifest.yml
kubectl -n webapp-lab get pods,svc
```



#### Step 8. Break the label deliberately, then fix it


```bash
kubectl -n webapp-lab label pod webapp app=other --overwrite
kubectl -n webapp-lab get pods --show-labels
kubectl -n webapp-lab describe svc webappsvc
```


  Wait briefly for the controller to catch up. The Pod still runs, but the
  Service has no matching endpoint. Restore the exact label and recheck.


```bash
kubectl -n webapp-lab label pod webapp app=nextjs --overwrite
kubectl -n webapp-lab describe svc webappsvc
```



#### Step 9. Delete the standalone Pod and check what happens


```bash
kubectl -n webapp-lab delete pod webapp
kubectl -n webapp-lab get pods,svc
```


  The Service remains. No controller owns this standalone Pod, so it stays
  gone. A container restart inside a Pod is different from replacing a Pod.


```bash
kubectl -n webapp-lab apply -f manifests/k8s-pod-service-manifest.yml
kubectl -n webapp-lab get pods
```



#### Step 10. Remove just this exercise


```bash
kubectl config current-context
kubectl -n webapp-lab delete -f manifests/k8s-pod-service-manifest.yml
```


  If you used only separate files, delete using those two -f arguments.
  Delete the temporary kind cluster only if you created it for this lab.


```bash
kind delete cluster --name nextjs-study
```


  Avoid kubectl delete all --all in a shared namespace. It can delete other
  applications and the all category still misses some kinds of resources.



### 05  PORTS AND SERVICE TYPES  |  A SHORT REFERENCE


localhost:9090     Laptop port opened by kubectl for the local test.
port: 80           Port that clients use when calling webappsvc.
targetPort: 3000   Destination port that must reach the Next.js server.
containerPort      Documents the expected port, here 3000. It can also be named.
nodePort: 30007    Example port on a node for a NodePort Service.

If the Service has port 5000 and targetPort 3000, use http://webappsvc:5000/.
The application still runs on 3000. A wrong targetPort can produce a refused
connection even if the correct Pod IP appears in the endpoint list.

ClusterIP     Default Service type. The cluster provides an internal address.
NodePort      Adds a port on the nodes, normally from 30000 to 32767.
              A reachable node and suitable network rules are required.
LoadBalancer  Asks an integration to provision a load balancer. Its address
              can be internal or public. Local clusters may need extra support.
ExternalName  Returns a DNS alias to another name. No Pod selector is needed.

Example NodePort settings inside a Service spec
  type: NodePort
  selector:
    app: nextjs
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30007

Example output from kubectl get svc
  NAME        TYPE           CLUSTER-IP     EXTERNAL-IP        PORT(S)
  webappsvc   LoadBalancer   10.100.2.45    example.invalid    80:32328/TCP

The name is illustrative. In 80:32328/TCP, 80 is the Service port, 32328 is
an allocated node port and TCP is the protocol. Some load balancers do not
need a NodePort. An EXTERNAL-IP entry may be a DNS hostname. A pending value
can mean provisioning is underway or that the integration needs attention.



### 06  TWO TERRAFORM ASSIGNMENTS  |  NETWORK FIRST, THEN EKS


Use this section to understand the infrastructure. Section 07 tells you when
to run each command. The same two Terraform files support both assignments.

Assignment A. Create an AWS VPC
  What    A virtual private cloud is a network in your AWS account.
  Why     Worker nodes need private addresses and routes to other services.
  How     vpc.tf requests 10.20.0.0/16 and divides part of it into four
          /24 subnets across two Availability Zones in ap-south-1.

          Public       10.20.1.0/24     10.20.2.0/24
          Private      10.20.11.0/24    10.20.12.0/24

  The public subnets have an internet gateway route. The private subnets
  host workers. Subnet tags identify suitable networks for load balancers.
  A NAT gateway lets private workers initiate outbound connections, such as
  image downloads. This lab enables one only when you enable EKS. One shared
  gateway keeps the example simple but introduces a single point of failure.

Assignment B. Add an EKS cluster
  What    EKS is Amazon's managed Kubernetes service.
  Why     AWS manages the control plane. Auto Mode can also provision worker
          capacity when a workload needs it.
  How     eks.tf takes the VPC ID and private subnet IDs from the VPC module.
          The general-purpose node pool provides capacity. Nodes use the
          private API endpoint. Your public IPv4 address with /32 permits one
          address to connect to the public API endpoint. Authentication and
          authorization are still required. The Terraform caller gets cluster
          admin permissions for this practice cluster.

  With admin_cidr unset, the configuration creates a VPC with no EKS cluster
  and no NAT gateway. With the variable set, it requests the VPC, NAT and EKS.
  Terraform reads all .tf files together. A reference such as module.vpc.vpc_id
  passes one module's output into another. The state file records what it owns.

  Important: Keep terraform.tfvars until cleanup. Removing it and applying
  again would plan to remove the cluster and NAT gateway. Never commit state,
  saved plans, secrets or credentials to a public repository.



### 07  LAB 2  |  DEPLOY NEXT.JS ON AWS AND WATCH EKS REPLACE A POD


Your challenge
  Put a private image in Amazon ECR, run two copies on EKS, access the app,
  delete one copy, verify its replacement and scale to three. Optionally
  create an AWS Network Load Balancer in section 08. Finish with section 09.

Cost checkpoint
  EKS cluster time, Auto Mode, EC2 workers, NAT gateway time and data, public
  IPv4 addresses, storage, ECR, logs, traffic and load balancers can cost money.
  You can stop after a Terraform plan to study the proposed infrastructure.
  The ECR commands also create resources, so do them only for a live lab.


#### Step 1. Confirm the account and tools

  Start in your project root from section 03. Use one terminal for the main
  steps. Install AWS CLI v2, Terraform 1.5.7 or newer in the 1.x series,

```bash
kubectl compatible with your EKS version, Docker and Buildx. Use a lab role
with approved access for EKS, EC2/VPC, IAM roles, ECR and related resources.
Avoid using the AWS root account. Use a temporary login or approved profile.
```



```bash
aws --version
terraform version
kubectl version --client
docker version
docker buildx version
```


  If your account uses IAM Identity Center, use your own profile name below.
  Skip these two lines if your active AWS credentials are already configured.


```bash
export AWS_PROFILE=YOUR_LAB_PROFILE
aws sso login --profile "$AWS_PROFILE"
```



```bash
export AWS_REGION=ap-south-1
export AWS_DEFAULT_REGION="$AWS_REGION"
export AWS_PAGER=""
aws sts get-caller-identity
pwd
ls nextjs/Dockerfile terraform/vpc.tf terraform/eks.tf
```


  Check the account ID and role ARN. Make sure webapp-lab is a new cluster
  name in this account and region. Use a fresh Terraform directory or the
  same state if you already created Assignment A. Never reuse unrelated state.


#### Step 2. Preview the network assignment

  For the first run, leave terraform.tfvars absent and admin_cidr unset.
  If you already created EKS with these files, keep your existing variables
  and state and resume at step 5. Do not disable an active lab by accident.


```bash
terraform -chdir=terraform init
terraform -chdir=terraform fmt -check
terraform -chdir=terraform validate
terraform -chdir=terraform plan
```


  init downloads providers and modules. fmt -check checks formatting. If the
  check finds formatting differences, run terraform -chdir=terraform fmt.
  validate checks the configuration. plan previews changes against state.

  Checkpoint: look for a VPC, subnets and routes. There should be no EKS
  cluster in this first plan. To complete just the VPC assignment, review
  and run terraform -chdir=terraform apply, then use the Terraform cleanup
  in 09 when done. For both assignments, skip that apply and continue.


#### Step 3. Allow your laptop to connect to the EKS API

  Get the current public IPv4 address of your internet connection, using your
  approved network details or this optional AWS address check.


```bash
curl -4 -fsS https://checkip.amazonaws.com
```


  Create terraform/terraform.tfvars with ONE line like this. Replace the
  example IP with the actual public IPv4 result. Keep the /32 suffix.

  admin_cidr = "203.0.113.10/32"

  The example address is reserved for documentation. A private laptop IP such
  as 192.168.1.5 will not work over the internet. If your VPN or IP changes,
  update this file and review a new plan. Do not allow the entire internet.


#### Step 4. Create the VPC and cluster


```bash
terraform -chdir=terraform plan
terraform -chdir=terraform apply
```


  Check the plan for EKS, NAT, IAM and network resources in your lab account.
  Confirm only the reviewed changes. If there are unexpected deletions, stop.
  Allow time for provisioning. Keep the Terraform directory and state intact.


```bash
terraform -chdir=terraform output
aws eks describe-cluster --name webapp-lab --query 'cluster.status' --output text
```


  Checkpoint: expect ACTIVE. In the AWS console, select Mumbai, open EKS and
  look for webapp-lab under Clusters. In VPC, inspect the four lab subnets.


#### Step 5. Connect kubectl

  Use the same AWS role that created the cluster. The command below writes
  a dedicated kubeconfig file in your home directory to keep the practice
  context separate. Use a fresh file path if that name is already in use.


```bash
export KUBECONFIG="$HOME/.kube/webapp-lab-practice"
mkdir -p "$HOME/.kube"
aws eks update-kubeconfig --region "$AWS_REGION" --name webapp-lab --alias webapp-lab-practice
kubectl config current-context
kubectl cluster-info
kubectl get nodes
kubectl create namespace nextjs-practice
```


  Checkpoint: context webapp-lab-practice. With Auto Mode you may see zero
  nodes until there is work to schedule. Stop if the namespace already exists
  and you cannot verify it belongs exclusively to this exercise.


#### Step 6. Create a private ECR repository

  ECR stores Docker images. EKS runs the Pods that use those images. Keep
  both in the same account and region. Pick a fresh, lab-only repository.


```bash
export REPO=nextjs-webapp-practice
aws ecr create-repository --repository-name "$REPO" --image-tag-mutability IMMUTABLE
REPO_URI=$(aws ecr describe-repositories --repository-names "$REPO" --query 'repositories[0].repositoryUri' --output text)
export REPO_URI
export REGISTRY=${REPO_URI%%/*}
export IMAGE="$REPO_URI:v1"
echo "$IMAGE"
```


  If creation says the name exists, stop. Set a fresh REPO name and repeat
  creation and the exports. Never delete someone else's images at cleanup.
  Record your chosen name. An immutable tag must be new on each push.

  Expected shape, with your actual account number
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/nextjs-webapp-practice:v1


#### Step 7. Authenticate, build and push


```bash
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$REGISTRY"
docker buildx build --platform linux/amd64 -t "$IMAGE" --push ./nextjs
aws ecr describe-images --repository-name "$REPO" --image-ids imageTag=v1 --query 'imageDetails[0].imageDigest' --output text
```


  Checkpoint: expect a sha256 digest. You can also inspect the v1 tag in
  Amazon ECR under Private repositories. The build targets x86-64 Linux to
  match this lab's workers, including when building from an Apple Silicon Mac.
  Docker login authenticates your push. EKS workers use their own IAM role to
  pull from ECR. Avoid placing registry passwords in Kubernetes YAML.


#### Step 8. Write the Deployment and Service

  In the project root, confirm echo "$IMAGE" prints the full ECR image.
  Copy the entire block from cat through the final EOF. The
  shell expands ${IMAGE} into an actual image URI while writing the file.
  Keep the closing EOF at the start of its line. If using an editor instead,
  save only the YAML and replace ${IMAGE} manually with the URI from step 6.

cat > manifests/aws-nextjs.yml <<EOF

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nextjs-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nextjs-web
  template:
    metadata:
      labels:
        app: nextjs-web
    spec:
      containers:
        - name: nextjs
          image: ${IMAGE}
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /
              port: 3000
            periodSeconds: 5
            timeoutSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: nextjs-svc
spec:
  type: ClusterIP
  selector:
    app: nextjs-web
  ports:
    - port: 80
      targetPort: 3000
EOF
```


  Why these fields matter
    replicas: 2                Maintain two copies of the application.
    selector.matchLabels       Identify the Pods owned by this workload.
    template.metadata.labels   Label every Pod made from this template.
    template.spec              Describe the containers each new Pod runs.
    requests                   Reserve scheduling capacity for each Pod.
    cpu: 100m                  A tenth of one CPU. This is a request.
    memory: 256Mi              Request 256 mebibytes for each container.
    Service selector           Find these same Pod labels to deliver traffic.

  Two replicas can share a node. This exercise demonstrates replacement of a
  Pod. It does not guarantee that the copies run in different zones or nodes.


#### Step 9. Validate, deploy and inspect

  grep 'image:' manifests/aws-nextjs.yml

```bash
kubectl -n nextjs-practice apply --dry-run=server -f manifests/aws-nextjs.yml
kubectl -n nextjs-practice apply -f manifests/aws-nextjs.yml
kubectl -n nextjs-practice rollout status deployment/nextjs-web --timeout=10m
kubectl -n nextjs-practice get deploy,rs,pods,svc -o wide
kubectl -n nextjs-practice get endpointslices -l kubernetes.io/service-name=nextjs-svc
```


  The server dry run checks the request without persisting it. The second
  apply creates objects. rs means ReplicaSet. Look for 2/2 ready on the
  Deployment, two Pods each showing 1/1, and two ready endpoint addresses.
  Initial worker provisioning and downloads can take time. See 10 on errors.


#### Step 10. Test from your browser, then from the cluster


```bash
kubectl -n nextjs-practice port-forward service/nextjs-svc 9090:80
```


  Visit http://localhost:9090/ and write down the hostname on the page.
  A port-forward session chooses one Pod. Reloading that session does not
  prove balancing. Press Ctrl+C before testing a Pod replacement.

  The next command runs Node.js in an existing Pod and makes an HTTP request
  to the internal Service name. It avoids downloading another test image.


```bash
kubectl -n nextjs-practice exec deployment/nextjs-web -- node -e 'fetch("http://nextjs-svc/").then(async r=>console.log(r.status,(await r.text()).includes("Hello from Next.js")))'
```


  Expected result: 200 true. This checks DNS, the Service and the app.
  Use section 08 if you want to test a real AWS load balancer as well.


#### Step 11. Prove self-healing


```bash
kubectl config current-context
kubectl -n nextjs-practice get pods -l app=nextjs-web -o wide
```


  Wait for both Pods to be ready. Record both names. In the command below,
  replace POD_NAME with exactly one of those two names. Do not delete the
  Deployment. Keep the other replica running.


```bash
kubectl -n nextjs-practice delete pod POD_NAME
kubectl -n nextjs-practice get pods -l app=nextjs-web -w
```


  Look for a different Pod name becoming Ready. It may already be running
  by the time the watch opens. Press Ctrl+C when both are ready.


```bash
kubectl -n nextjs-practice get deployment nextjs-web
kubectl -n nextjs-practice get endpointslices -l kubernetes.io/service-name=nextjs-svc
```


  Expected result: one old name survives and one is new. The Deployment
  still requests two replicas. Its ReplicaSet notices one is missing and
  creates a replacement. nextjs-svc keeps the same name and ClusterIP.
  Repeat the internal HTTP test from step 10. Compare with Lab 1, step 9.


#### Step 12. Scale up and back down


```bash
kubectl -n nextjs-practice scale deployment/nextjs-web --replicas=3
kubectl -n nextjs-practice rollout status deployment/nextjs-web --timeout=10m
kubectl -n nextjs-practice get pods -l app=nextjs-web -o wide
kubectl -n nextjs-practice get deployment nextjs-web
```


  Checkpoint: wait for 3/3 ready. The Service selector still works because
  the third Pod inherits the same label. Observe the endpoints again.


```bash
kubectl -n nextjs-practice scale deployment/nextjs-web --replicas=2
kubectl -n nextjs-practice rollout status deployment/nextjs-web --timeout=10m
```


  The YAML file still specifies two replicas. For a permanent change, edit
  the file as well. Continue to optional section 08 or go directly to 09.



### 08  OPTIONAL AWS NETWORK LOAD BALANCER


This creates an additional billable resource and an internet-facing DNS name.
Use only the sample app. It serves plain HTTP. Do not submit private data.
Restrict access to your own current public IPv4 address using /32. The EKS
API rule in Terraform is separate from the website access rule.

Use a second Service so that the internal test continues to work unchanged.
Save the YAML below as manifests/aws-public.yml. Replace the reserved example
IP before applying. The annotations are for EKS Auto Mode.


```yaml
apiVersion: v1
kind: Service
metadata:
  name: nextjs-public
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
spec:
  type: LoadBalancer
  loadBalancerSourceRanges:
    - "203.0.113.10/32"
  selector:
    app: nextjs-web
  ports:
    - port: 80
      targetPort: 3000
```



```bash
kubectl -n nextjs-practice apply -f manifests/aws-public.yml
kubectl -n nextjs-practice get svc nextjs-public -w
```


Wait for a DNS hostname in EXTERNAL-IP, then press Ctrl+C.


```bash
LB_HOST=$(kubectl -n nextjs-practice get svc nextjs-public -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "$LB_HOST"
curl -i --max-time 15 "http://$LB_HOST/"
```


Use http:// followed by the hostname in a browser from the permitted network.
Allow time for DNS and health checks. In the EC2 console, find the matching
load balancer by DNS name and inspect its target group's healthy targets.
If the Service remains pending, inspect its events with


```bash
kubectl -n nextjs-practice describe service nextjs-public
```


Record the hostname for cleanup. A DNS entry alone does not demonstrate that
the targets are healthy. Remove the public Service as soon as you finish.



### 09  CLEANUP  |  DO THIS BEFORE LEAVING AWS


Only remove resources you created for this lab. If you stopped early, skip
steps for resources that were never created. VPC-only users need step D.
Do not run these commands against a shared cluster or a shared repository.

A. Verify the account, region and cluster

```bash
aws sts get-caller-identity
echo "$AWS_REGION"
kubectl config current-context
kubectl -n nextjs-practice get deploy,svc,pods
```


  Expect your lab account, ap-south-1 and webapp-lab-practice. If you opened
  another terminal, restore the original profile, region, KUBECONFIG and
  repository variables from 07. Reconnect with update-kubeconfig if needed.

B. Remove the optional load balancer first

```bash
kubectl -n nextjs-practice delete service nextjs-public --ignore-not-found
```


  If you created it, confirm in the EC2 console that the matching load balancer
  and its lab target group have been removed. Leave EKS running until cleanup
  finishes. If deletion stalls, inspect events and permissions. Avoid forcing
  away finalizers because AWS resources could be left behind.

C. Delete the workload and its internal Service

```bash
kubectl -n nextjs-practice delete -f manifests/aws-nextjs.yml --ignore-not-found
kubectl -n nextjs-practice get all
```


  If the namespace belongs exclusively to your lab and contains nothing else
  you need, remove it. This also removes any remaining namespaced resources.


```bash
kubectl delete namespace nextjs-practice
```


D. Destroy only the Terraform-managed practice infrastructure

```bash
aws sts get-caller-identity
terraform -chdir=terraform state list
terraform -chdir=terraform plan -destroy
terraform -chdir=terraform destroy
```


  Review the resources before confirming. Use the original state directory
  and variables. Confirm destroy completed. If removal fails, investigate the
  named dependency, resolve it and rerun the destroy plan. Keep the state
  until everything is removed. Deleting a Pod does not shut down EKS.

E. Remove the ECR image and the dedicated repository
  The repository was created by the AWS CLI outside Terraform. Verify its
  exact name, account and contents first. These commands assume one v1 tag.


```bash
echo "$REPO"
aws ecr describe-repositories --repository-names "$REPO" --query 'repositories[0].repositoryUri'
aws ecr list-images --repository-name "$REPO"
aws ecr batch-delete-image --repository-name "$REPO" --image-ids imageTag=v1
aws ecr list-images --repository-name "$REPO"
```


  If no images remain, run


```bash
aws ecr delete-repository --repository-name "$REPO"
```


  Buildx may leave untagged manifests. If the list still has entries, open
  the exact private repository in ECR. Verify they belong to this lab and
  delete the remaining lab artifacts, then retry the empty-repository command.
  Never force-delete an unfamiliar repository.

F. Check the AWS console in Mumbai
  Verify the lab EKS cluster, worker instances, load balancer, NAT gateway,
  Elastic IP allocation, VPC and ECR repository are gone. Check lab volumes
  and log groups if present. Billing data can arrive later. Remove only the
  lab resources you recognize. Restore your usual terminal environment by
  opening a new terminal after the checks.



### 10  TROUBLESHOOTING AND REVISION


Start with the symptom. Use the namespace and names for the lab you are in.
For Lab 2, replace POD_NAME with a name from the first command.


```bash
kubectl -n nextjs-practice get pods -o wide
kubectl -n nextjs-practice describe pod POD_NAME
kubectl -n nextjs-practice logs POD_NAME
kubectl -n nextjs-practice logs POD_NAME --previous
kubectl -n nextjs-practice get events --sort-by=.metadata.creationTimestamp
kubectl -n nextjs-practice describe service nextjs-svc
kubectl -n nextjs-practice get endpointslices -l kubernetes.io/service-name=nextjs-svc -o yaml
```


Pending
  Read scheduling events. EKS Auto Mode may still be starting workers.
  Check available capacity, quotas and subnet addresses.

ImagePullBackOff
  Check the exact image name and tag. A laptop image must be loaded into

```bash
kind or pushed to a registry. For ECR check the account, region, network
route and worker role's pull permissions.
```


CrashLoopBackOff
  Inspect current and previous logs. Check the start command and environment.
  An "exec format error" can indicate the wrong CPU architecture.

Running but 0/1 ready
  Check that / returns a successful HTTP response on port 3000. Confirm the
  process binds to 0.0.0.0. Inspect readiness failures in describe pod.

No matching endpoints
  Compare the Service selector with actual Pod labels in the same namespace.
  If addresses appear in EndpointSlices, check conditions.ready as well.

Service fails but Pod works
  Test the Pod directly with kubectl -n nextjs-practice port-forward pod/POD_NAME 9091:3000
  and visit http://localhost:9091/. Check targetPort and the internal DNS
  test. A 404 means an HTTP server answered but did not find the requested path.

AWS access denied or timed out
  Verify aws sts get-caller-identity, region, KUBECONFIG and your public IP.
  A timeout suggests a network path problem. Unauthorized or Forbidden suggests
  credentials or cluster permissions. Never paste private tokens into notes.

Revision questions
  1. Next.js runs on 3000. The Service exposes 80. Which port does a client
     inside the namespace use when calling the Service?
  2. A Service selects app=nextjs. Will app=nextjs-web match?
  3. What happens when a standalone Pod is deleted?
  4. Why can Kubernetes replace a Pod in Lab 2?
  5. Does changing containerPort reconfigure Next.js?
  6. Does a successful port-forward prove the AWS load balancer works?
  7. Why remove the public Service before destroying EKS?

Answers
  1. Port 80. The targetPort directs the connection to 3000.
  2. No. Both the key and the value must match.
  3. It stays deleted until you or another controller create a new one.
  4. The Deployment's ReplicaSet maintains the desired replica count.
  5. No. Change the server command or environment and align the manifest.
  6. No. Test the actual load balancer hostname from a permitted network.
  7. The cluster integration needs time to delete its AWS resources.

Practice record
  Lab 1 Pod IP before label change    _________________________________
  Lab 1 endpoints after label change  _________________________________
  Lab 2 original Pod names            _________________________________
  Lab 2 replacement Pod name          _________________________________
  Service IP before and after         _________________________________
  Replicas after scaling              _________________________________
  AWS cleanup verified at             _________________________________



### A   APPENDIX  |  COMPLETE NEXT.JS SOURCE


Create the files at the paths given. Copy only the content between each
BEGIN FILE and END FILE marker. The markers are labels, not part of the file.
Section 03 generates package-lock.json with npm. Keep it for later builds.


#### `nextjs/package.json`

```json
{
  "name": "nextjs-lab",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "next build",
    "start": "next start -H 0.0.0.0 -p 3000"
  },
  "dependencies": {
    "next": "16.5.3",
    "react": "19.3.1",
    "react-dom": "19.3.1"
  }
}
```



#### `nextjs/app/layout.js`

```javascript
import "./style.css";

export const metadata = { title: "Next.js | Kubernetes lab" };

export default function Layout({ children }) {
  return <html lang="en"><body>{children}</body></html>;
}
```



#### `nextjs/app/page.js`

```javascript
export const dynamic = "force-dynamic";

export default function Home() {
  return (
    <main>
      <header><strong>Kubernetes lab</strong><span>Server online</span></header>
      <h1>Hello from Next.js</h1>
      <p>This response came from <code>{process.env.HOSTNAME || "localhost"}</code>.</p>
      <section aria-label="Configured Kubernetes ports">
        <div>Service port<strong>80</strong></div>
        <div>Next.js port<strong>3000</strong></div>
      </section>
      <footer>Server time · {new Date().toUTCString()}</footer>
    </main>
  );
}
```



#### `nextjs/app/style.css`

```css
* { box-sizing: border-box; }
body { margin: 0; background: #eef4f8; color: #162c40; min-height: 100svh; display: grid; place-items: center; font: 17px/1.55 system-ui, sans-serif; }
main { background: white; width: min(92vw, 640px); padding: clamp(20px, 5vw, 48px); border: 1px solid #dce6ed; border-radius: 22px; }
header, section { display: flex; gap: 12px; justify-content: space-between; flex-wrap: wrap; }
header, footer { font-size: 14px; color: #496073; }
header span { color: #047456; }
header span::before { content: "● "; }
h1 { margin: 44px 0 8px; font-size: clamp(28px, 6vw, 44px); line-height: 1.12; letter-spacing: -.045em; }
p { margin: 0; overflow-wrap: anywhere; }
section { margin: 28px 0; }
section div { padding: 18px; border-radius: 12px; flex: 1 1 132px; background: #edf4ff; font-size: 15px; }
section strong { display: block; font-size: 30px; color: #1646a9; }
```



#### `nextjs/Dockerfile`

```text
FROM node:24-bookworm-slim AS build
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY package.json package-lock.json ./
RUN npm ci
COPY app ./app
RUN npm run build

FROM node:24-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1
COPY --from=build /app/package.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/.next ./.next
USER node
EXPOSE 3000
CMD ["npm", "start"]
```



#### `nextjs/.dockerignore`

```text
node_modules
.next
.git
.env*
```




### B   APPENDIX  |  COMPLETE TERRAFORM SOURCE


Keep both files together. Section 07 supplies the separate terraform.tfvars
setting. No AWS credentials belong in these files.


#### `terraform/vpc.tf`

```hcl
terraform {
  required_version = ">= 1.5.7, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

variable "region" {
  type        = string
  description = "AWS region for the lab."
  default     = "ap-south-1"
}

variable "admin_cidr" {
  description = "Set your public IPv4 address with /32 to enable EKS. Null creates the network only."
  type        = string
  default     = null

  validation {
    condition     = var.admin_cidr == null ? true : can(cidrnetmask(var.admin_cidr)) && endswith(var.admin_cidr, "/32")
    error_message = "Use an IPv4 address followed by /32."
  }
}

provider "aws" {
  region = var.region
}

data "aws_availability_zones" "available" {
  state = "available"
  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "webapp-lab"
  cidr = "10.20.0.0/16"

  azs             = slice(data.aws_availability_zones.available.names, 0, 2)
  public_subnets  = ["10.20.1.0/24", "10.20.2.0/24"]
  private_subnets = ["10.20.11.0/24", "10.20.12.0/24"]

  enable_dns_support   = true
  enable_dns_hostnames = true

  # A single NAT gateway costs money and is a single point of failure.
  # It lets private nodes pull images from public registries.
  enable_nat_gateway = var.admin_cidr != null
  single_nat_gateway = true

  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
  }
}

output "vpc_id" {
  value = module.vpc.vpc_id
}

output "private_subnet_ids" {
  value = module.vpc.private_subnets
}
```



#### `terraform/eks.tf`

```hcl
# Keep vpc.tf in this directory. Both files form one Terraform configuration.
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"
  count   = var.admin_cidr == null ? 0 : 1

  name = "webapp-lab"
  # Omit kubernetes_version to use the AWS default for new clusters.
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  endpoint_private_access      = true
  endpoint_public_access       = true
  endpoint_public_access_cidrs = [var.admin_cidr]

  # Grant the Terraform caller cluster administration rights for the lab.
  enable_cluster_creator_admin_permissions = true

  # Auto Mode provisions workers as workloads need capacity.
  compute_config = {
    enabled    = true
    node_pools = ["general-purpose"]
  }

  # Wait for routes and the NAT gateway too.
  depends_on = [module.vpc]
}

output "cluster_name" {
  value = one(module.eks[*].cluster_name)
}
```




### C   REFERENCES AND VERIFICATION


The sample app was built and its home page tested locally on port 3000.
The Kubernetes manifests passed offline schema checks. The Terraform files
were parsed as HCL. No Docker build, live Kubernetes deployment, Terraform
provider validation or AWS deployment was performed for this guide.
Run the validation and plan commands before using your AWS account.

Kubernetes objects
https://kubernetes.io/docs/concepts/overview/working-with-objects/
Pods and Services
https://kubernetes.io/docs/concepts/workloads/pods/
https://kubernetes.io/docs/concepts/services-networking/service/
Deployments and kubectl
https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
https://kubernetes.io/docs/reference/kubectl/quick-reference/
Next.js command line
https://nextjs.org/docs/app/api-reference/cli/next
Local kind clusters
https://kind.sigs.k8s.io/docs/user/quick-start/
AWS CLI setup
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
Amazon ECR image lifecycle
https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html
EKS access and load balancers
https://docs.aws.amazon.com/cli/latest/reference/eks/update-kubeconfig.html
https://docs.aws.amazon.com/eks/latest/userguide/auto-learn-iam.html
https://docs.aws.amazon.com/eks/latest/userguide/auto-configure-nlb.html
Terraform VPC and EKS modules
https://github.com/terraform-aws-modules/terraform-aws-vpc
https://github.com/terraform-aws-modules/terraform-aws-eks
Pricing
https://aws.amazon.com/eks/pricing/
https://aws.amazon.com/vpc/pricing/
https://aws.amazon.com/elasticloadbalancing/pricing/
https://aws.amazon.com/ecr/pricing/

END OF NOTES
