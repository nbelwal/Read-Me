These comprehensive study notes are designed to help you understand and retain the key concepts discussed in the video transcript.

---

# Kubernetes Fundamentals: Pods, Labels, Replicas, and Deployments

## Learning Objectives

Upon completing these notes, you should be able to:
*   Understand the basic architecture of Kubernetes clusters (Master/Worker nodes).
*   Recall the fundamental unit of deployment: **Pods**, and their ephemeral nature.
*   Grasp the purpose and application of **Labels** and **Selectors** for organizing and filtering Kubernetes objects.
*   Differentiate between **ReplicationController** and **ReplicaSet**, and understand why ReplicaSets are preferred.
*   Explain the need for **Replication** to ensure high availability and scalability of Pods.
*   Understand how **ReplicaSets** maintain a desired number of identical Pods and acquire existing Pods.
*   Define **Annotations** and distinguish them from Labels.
*   Comprehend the role of **Deployments** as a higher-level abstraction for managing Pods and ReplicaSets.
*   Identify and explain various **Deployment Strategies** (Recreate, Rolling Update, Canary, Blue/Green), their use cases, and decision factors (Business Use Case, Error Budget, Application Architecture).
*   Perform basic Kubernetes operations like creating, updating, scaling, and rolling back Deployments using `kubectl`.
*   Appreciate the importance of **declarative configuration (YAML)** over imperative command-line operations for production environments.

---

## 1. Kubernetes Architecture (Revision)

*   **Cluster Structure**: Kubernetes clusters consist of two main types of nodes:
    *   **Master Node (Control Plane)**: Manages the cluster. Contains components like:
        *   **Kube-API-Server**: Front-end for the Kubernetes control plane.
        *   **ETCD**: Key-value store for all cluster data.
        *   **Scheduler**: Assigns Pods to Worker Nodes.
        *   **Controller Manager**: Runs various controllers (e.g., Node Controller, Replication Controller).
    *   **Worker Node**: Runs the actual application workloads. Contains components like:
        *   **Kubelet**: Agent that runs on each node in the cluster and ensures containers are running in a Pod.
        *   **Container Runtime**: Software that runs containers (e.g., Docker, containerd).
        *   **Kube-Proxy**: Network proxy that maintains network rules on nodes.
*   **Abstraction Layers**: Kubernetes is built on layers of abstraction, providing greater security and customization.
    *   `Cluster` -> `Nodes` -> `Namespaces` -> `Deployments` -> `ReplicaSets` -> `Pods` -> `Containers`.
*   **Data Persistence**: When a cluster is deleted, all resources are typically deleted *except for Persistent Volumes* to prevent data loss.

## 2. Kubernetes Cluster Setup & Basic Interaction

*   **GKE (Google Kubernetes Engine)**: The speaker prefers GKE for demonstrations due to its fast updates and origin with Kubernetes.
*   **`kubectl` alias**: For efficiency in certification exams and demonstrations, `kubectl` can be aliased to `k`.
    ```bash
    alias k=kubectl
    ```

## 3. Pods: The Smallest Deployable Unit (Revision)

*   **Definition**: A **Pod** is the smallest and simplest deployable unit in Kubernetes. It represents a single instance of a running process in your cluster.
*   **Contents**: A Pod can contain one or more **Containers** (e.g., Docker containers).
*   **Ephemeral Nature**: Pods are **ephemeral** (short-lived). If a Pod dies, it's recreated with a new IP address and its data is lost. This is why higher-level controllers are needed.
*   **Creating a Pod (Imperative)**:
    ```bash
    k run dev-five --image=nginx
    ```
*   **Inspecting a Pod (Declarative Output)**:
    ```bash
    k get pod dev-five -o yaml
    ```
    *   `-o yaml` outputs the Pod's configuration in YAML format.

### 3.1 Pod YAML Structure Breakdown

The YAML file for a Pod (or any Kubernetes object) is divided into several main sections:

1.  **`apiVersion`**: Specifies the Kubernetes API version being used (e.g., `v1` for core Pods). Different resources belong to different API groups (e.g., `apps/v1` for Deployments).
2.  **`kind`**: The type of Kubernetes object being created (e.g., `Pod`, `ReplicaSet`, `Deployment`).
3.  **`metadata`**: Data that helps uniquely identify the object.
    *   **`name`**: Unique name for the Pod within its namespace.
    *   **`labels`**: Key-value pairs for organizing and selecting objects (discussed in Section 4).
    *   **`namespace`**: Logical boundary for resources (discussed later, default is `default`).
    *   **`uid`**: Unique identifier for the object.
    *   **`creationTimestamp`**: Time the object was created.
4.  **`spec`**: Describes the desired state of the object.
    *   **`containers`**: List of containers to run within the Pod.
        *   **`name`**: Name of the container.
        *   **`image`**: Docker image to use (e.g., `nginx`). Can be from public or private repositories.
        *   **`imagePullPolicy`**: Strategy for pulling images (`IfNotPresent` (default), `Always`, `Never`). `IfNotPresent` is recommended for cost/bandwidth.
        *   **`resources`**: CPU/memory requests and limits for the container (discussed in cost optimization).
    *   **`nodeName`**: (Optional) Specifies the node where the Pod should run.
    *   **`priority`**: Scheduling priority. High-priority pods can preempt lower-priority ones.
    *   **`restartPolicy`**: What to do when a container terminates (`Always`, `OnFailure`, `Never`).
    *   **`schedulerName`**: The scheduler responsible for assigning the Pod to a Node.
    *   **`securityContext`**: Defines security settings for the Pod/container (e.g., file system permissions, privilege escalation).
    *   **`serviceAccountName`**: Identity for processes in the Pod when interacting with the K8s API.
    *   **`terminationGracePeriodSeconds`**: Time given for a Pod to gracefully shut down before being forcefully killed.
    *   **`tolerations`**: Allows pods to be scheduled on nodes with **Taints** (discussed in scheduling).
    *   **`volumes`**: Persistent storage that can be mounted into containers (e.g., Persistent Volumes).
5.  **`status`**: Describes the current state of the object (managed by Kubernetes).
    *   **`phase`**: Current phase of the Pod (e.g., `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`).
    *   **`containerStatuses`**: Status of individual containers within the Pod.
        *   **`ready`**: Whether the container is ready to serve traffic.
        *   **`restartCount`**: Number of times the container has restarted.
    *   **`hostIP`**: IP address of the node running the Pod.
    *   **`podIP`**: IP address assigned to the Pod.

## 4. Understanding Labels and Selectors

*   **Labels**: **Key-value pairs** attached to Kubernetes objects (Pods, Deployments, Services, etc.). They are used to:
    *   **Organize**: Group related resources.
    *   **Identify**: Distinguish objects for management.
    *   **Select**: Filter objects based on specific criteria.
    *   **Analogy**: Like "name slips" on school books to quickly identify content.
*   **Structure**: `key: value` (e.g., `environment: staging`, `release: alpha-1.1`, `tier: frontend`).
*   **Default Labels**: If no labels are explicitly defined for a Pod, Kubernetes automatically adds a `run: <pod-name>` label.
*   **Best Practices for Labels**: While flexible, use meaningful labels that relate to your application's lifecycle, environment, tiers, etc., to enhance readability and manageability.
*   **Adding Labels (Declarative)**: Include them in the `metadata.labels` section of your YAML file.
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: label-demo
      labels:
        release: alpha-1.1
        environment: staging
        tier: cubetech
    # ... rest of Pod spec
    ```
*   **Viewing Labels**:
    ```bash
    k get pods --show-labels
    ```
*   **Adding/Updating Labels (Imperative - for quick tests)**:
    ```bash
    k label pod label-demo work=tutorial # Adds a new label
    k label pod label-demo release=beta-2.0 --overwrite # Updates an existing label
    ```
    *   **Note**: In production, always update labels via the declarative YAML file, not direct CLI commands, to maintain consistency and version control.
*   **Selectors**: Mechanisms to query and filter Kubernetes objects based on their labels. Used by controllers (like ReplicaSets and Deployments) and Services.
    *   **Equality-based Selectors**: Match objects where a label has a specific value.
        ```bash
        k get pods -l release=alpha-1.1 # Get pods with release label as alpha-1.1
        k get pods -l 'run=dev-five' # Get the pod created imperatively
        ```
    *   **Non-equality-based Selectors**: Match objects where a label does *not* have a specific value.
        ```bash
        k get pods -l 'run!=dev-five' # Get pods where run label is NOT dev-five
        ```

## 5. Pod Ephemerality and Out-Of-Memory (OOM)

*   **Problem with single Pods**:
    *   **No Self-Healing**: If a Pod dies (e.g., node failure, application crash), it's gone.
    *   **No Scaling**: Cannot easily run multiple identical instances for load balancing or increased capacity.
    *   **Ephemeral Nature**: Data and IP change on recreation.
*   **OOM (Out Of Memory) Issue**: If a container requests 1GB of RAM but tries to consume 1.2GB, the Pod can be killed by the node's Kubelet. This requires higher-level management.

## 6. Replication: Ensuring Pod Availability & Scaling

*   **Need for Replication**: To overcome the limitations of single Pods, Kubernetes uses controllers to manage sets of identical Pods, ensuring a desired number are always running.
*   **ReplicationController (RC)**:
    *   An older, deprecated Kubernetes controller.
    *   YAML `apiVersion: v1`, `kind: ReplicationController`.
    *   It performed basic replication but lacked flexibility and advanced features needed for modern deployments.
    *   **Not recommended for new deployments.**
*   **ReplicaSet (RS)**:
    *   The current standard for basic Pod replication.
    *   Provides more powerful **label selectors** than ReplicationController.
    *   Used by Deployments as their underlying mechanism.
*   **ReplicaSet YAML Structure**:
    ```yaml
    apiVersion: apps/v1 # API group for ReplicaSets
    kind: ReplicaSet
    metadata:
      name: rs-demo
      labels:
        type: rs
        app: dev-five
    spec:
      replicas: 3 # Desired number of Pods
      selector: # Selects Pods to manage
        matchLabels:
          release: alpha-1.2 # Must match labels in template below
      template: # Defines the Pods to be created/managed
        metadata:
          labels:
            release: alpha-1.2 # Pods created by this RS will have this label
        spec:
          containers:
          - name: nginx
            image: nginx:latest
    ```
    *   **`replicas`**: The desired number of identical Pods the ReplicaSet should maintain.
    *   **`selector.matchLabels`**: The key-value pairs that the ReplicaSet uses to identify and manage Pods. **Crucially, these labels must match the `metadata.labels` defined in the `template` section.**
    *   **`template`**: A Pod template that defines the Pods the ReplicaSet will create.
*   **Homogeneous vs. Heterogeneous Pods**:
    *   **Homogeneous**: All Pods managed by the RS run the same container image and configuration. This is the intended use.
    *   **Heterogeneous (Advanced)**: A ReplicaSet *can* acquire existing Pods with *different* container images if their labels match the `selector.matchLabels` of the ReplicaSet. This is an advanced technique, but generally, Deployments are better suited for managing varied application components.
*   **ReplicaSet Operations**:
    *   **Create**: `k apply -f rs-demo.yaml`
    *   **View**: `k get rs`
    *   **View Managed Pods**: `k get pods -l release=alpha-1.2`
    *   **Scale**: `k scale rs rs-demo --replicas=5`
    *   **Self-Healing**: If a Pod managed by an RS is deleted, the RS automatically creates a new one to maintain the desired count.
        ```bash
        k delete pod <pod-name-from-rs>
        k get pods # Observe a new pod being created
        ```
*   **Pod Ownership (`ownerReference`)**:
    *   To determine if a Pod is managed by a ReplicaSet (or any controller), check its YAML output for the `metadata.ownerReferences` field.
    *   If present, it indicates the managing controller (`kind: ReplicaSet`, `controller: true`).
    *   If absent, the Pod is a standalone Pod and not managed by any controller.
    ```yaml
    # Excerpt from k get pod <pod-name> -o yaml
    metadata:
      # ...
      ownerReferences:
      - apiVersion: apps/v1
        blockOwnerDeletion: true
        controller: true # Indicates it's managed by this controller
        kind: ReplicaSet # The type of controller
        name: rs-demo
        uid: <some-uid>
    ```
*   **ReplicaSet Scaling Down Logic**: When scaling down (e.g., from 10 to 5 replicas), Kubernetes employs a specific algorithm to determine which Pods to terminate first:
    1.  Delete any Pods that are in a `Pending` state.
    2.  Delete Pods that have specific "eviction" annotations (e.g., `cluster-autoscaler.kubernetes.io/safe-to-evict`).
    3.  Delete Pods with the highest number of replicas.
    4.  Delete Pods that have been running for the longest time.

## 7. Annotations: Adding Non-Identifying Metadata

*   **Definition**: **Annotations** are key-value pairs used to attach arbitrary, non-identifying metadata to Kubernetes objects.
*   **Distinction from Labels**:
    *   **Labels**: Used for *identifying and organizing* objects. Kubernetes controllers and services use labels to select objects.
    *   **Annotations**: Used for *descriptive metadata* that is not used by Kubernetes for direct selection or grouping. They provide additional information for humans or tools.
*   **Use Cases**:
    *   Contact information for maintainers (e.g., email, pagerduty link).
    *   Build/release information (e.g., Git commit ID, build server URL).
    *   Configuration for third-party tools (e.g., service mesh, monitoring agents).
    *   License information, expiry dates.
*   **Adding Annotations (Imperative)**:
    ```bash
    k annotate pod label-demo maintainer="john.doe@example.com"
    ```
*   **Viewing Annotations**:
    ```bash
    k describe pod label-demo
    ```
    (Look for the `Annotations` section in the output).

## 8. StatefulSets (Brief Introduction)

*   **Purpose**: Used to manage stateful applications (e.g., databases, message queues) that require:
    *   **Stable, unique network identifiers**: Each Pod in a StatefulSet has a unique and persistent hostname.
    *   **Stable, persistent storage**: Each Pod has its own dedicated Persistent Volume, which is retained even if the Pod is rescheduled.
    *   **Ordered, graceful deployment and scaling**: Pods are created and deleted in a defined order.
*   **Difference from Deployments/ReplicaSets**: While Deployments and ReplicaSets are good for stateless applications, StatefulSets cater to the specific needs of stateful applications where Pod identity and persistent data are crucial. (Detailed explanation deferred).

## 9. Deployments: The Preferred Abstraction for Managing Applications

*   **Definition**: A **Deployment** is a higher-level Kubernetes object that provides declarative updates for Pods and ReplicaSets. It's the **recommended way to run your applications** in Kubernetes.
*   **Why Deployments over ReplicaSets?**:
    *   **Declarative Updates**: You define the *desired state*, and Kubernetes handles the transition from the *current state* to the desired state.
    *   **Automated Rollouts & Rollbacks**: Easily update your application to a new version or revert to a previous one.
    *   **Advanced Deployment Strategies**: Support for various strategies to minimize downtime and risk during updates.
    *   **Abstraction**: Deployments manage ReplicaSets for you, so you don't interact with ReplicaSets directly.
*   **Deployment YAML Structure**:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: rollout-demo
      labels:
        app: my-app # Label for the Deployment itself
    spec:
      replicas: 3
      selector: # Must match Pod labels
        matchLabels:
          app: my-app # Pods managed by this Deployment will have this label
      template: # Pod template
        metadata:
          labels:
            app: my-app
        spec:
          containers:
          - name: nginx-container
            image: nginx:1.14.2 # Initial image
      strategy: # Deployment Strategy (details below)
        type: RollingUpdate
        rollingUpdate:
          maxSurge: 25%       # Max pods that can be created above desired
          maxUnavailable: 25% # Max pods that can be unavailable during update
    ```

### 9.1 Deployment Strategies

These strategies control how updates are rolled out to your application, balancing speed, downtime, and risk.

1.  **Recreate**:
    *   **Mechanism**: Terminates all existing Pods, then creates all new Pods.
    *   **Downtime**: Significant downtime as the old version is completely removed before the new one is deployed.
    *   **Use Case**: Not suitable for production with high availability requirements. Can be used for development/testing where downtime is acceptable.

2.  **Rolling Update (Default)**:
    *   **Mechanism**: Gradually replaces old Pods with new Pods in a controlled manner. It ensures a minimum number of Pods are always available.
    *   **Downtime**: Generally **zero-downtime** if configured correctly.
    *   **Parameters**:
        *   **`maxSurge`**: (e.g., `25%` or `1`) The maximum number of Pods that can be created *above* the desired number of replicas during an update. Allows for new pods to start before old ones are terminated.
        *   **`maxUnavailable`**: (e.g., `25%` or `1`) The maximum number of Pods that can be *unavailable* during the update process. Ensures a minimum number of running pods.
    *   **Recommendation**: Most common and recommended strategy for production.

3.  **Canary**:
    *   **Mechanism**: A new version of the application is rolled out to a *small subset of users/traffic* (e.g., 5-10%). If successful, it's gradually rolled out to more users.
    *   **Downtime**: Zero-downtime for most users.
    *   **Use Case**: Testing new features or versions with a small audience to gather feedback and detect issues before a full rollout. Requires external tools like **Ingress Controllers** or **Service Meshes** to manage traffic splitting.
    *   **Visual**: Traffic flow splits, a small percentage goes to the new version, the rest to the old.

4.  **Blue/Green**:
    *   **Mechanism**: A completely new, identical environment ("Green") with the new version is deployed alongside the existing stable environment ("Blue"). Once the Green environment is verified, traffic is instantly switched from Blue to Green.
    *   **Downtime**: Near zero-downtime during the switch, but potential for issues if the Green environment has problems.
    *   **Cost**: Very expensive, as it requires double the infrastructure resources.
    *   **Use Case**: High-risk, critical releases where instant rollback to the old version is crucial. Generally **not recommended** due to high cost and complexity unless business needs absolutely demand it.
    *   **Visual**: Two identical sets of infrastructure (Blue and Green). A switch redirects all traffic from one to the other.

### 9.2 Decision Factors for Deployment Strategies

When choosing a deployment strategy, consider:
1.  **Business Use Case**: What kind of application is it? (e.g., Banking, Gaming, SaaS). High-transactional or money-critical apps need more cautious strategies.
2.  **Error Budget / SLA**: How much downtime can the business tolerate? (e.g., 99.99% availability means very little downtime). An error budget defines the acceptable percentage of failed requests or downtime.
3.  **Application Architecture**: Is the application monolithic or microservices? How complex are its dependencies?

### 9.3 Deployment Operations (CLI for demonstration)

*   **Create a Deployment**:
    ```bash
    k apply -f rollout-deployment.yaml
    ```
*   **View Deployments**:
    ```bash
    k get deploy
    # Output will show DEPLOYMENT_NAME, READY, UP-TO-DATE, AVAILABLE, AGE
    ```
*   **View Underlying ReplicaSets**:
    ```bash
    k get rs
    # A Deployment creates and manages ReplicaSets automatically.
    # You'll see ReplicaSets named like 'rollout-demo-<hash>'.
    ```
*   **Scale a Deployment**:
    ```bash
    k scale deploy rollout-demo --replicas=10
    # Observe pods being created gradually if maxSurge is configured.
    ```
*   **View Rollout History**:
    ```bash
    k rollout history deployment rollout-demo
    # Shows revisions, change-cause (if specified in YAML).
    ```
*   **Update Image (Trigger a Rollout)**:
    ```bash
    k set image deployment/rollout-demo nginx-container=nginx:latest
    # Watch the pods being updated in a rolling fashion.
    # 'nginx-container' is the name of the container inside the Pod spec.
    ```
    *   `kubectl watch pods` in a separate terminal to see the rolling update in real-time (new pods creating, old ones terminating).
*   **Check Rollout Status**:
    ```bash
    k rollout status deployment/rollout-demo
    ```
*   **Rollback to a Previous Revision**:
    ```bash
    k rollout undo deployment/rollout-demo --to-revision=1
    # Rolls back to a specific version.
    # If --to-revision is omitted, it rolls back to the immediate previous version.
    ```
*   **Pause/Resume a Rollout**:
    ```bash
    k rollout pause deployment/rollout-demo # Stops an ongoing rollout
    k rollout resume deployment/rollout-demo # Resumes a paused rollout
    ```
*   **Default Revision History**: Deployments keep a history of the last **10 revisions** by default. Older revisions are pruned.

## 10. CLI vs. Declarative Management (YAML)

*   **Imperative (CLI) `kubectl` commands**:
    *   **Pros**: Quick for one-off tasks, testing, and certification exams.
    *   **Cons**:
        *   Not easily repeatable or auditable.
        *   Changes made via CLI are not stored in a version-controlled YAML file.
        *   Risk of human error due to forgotten parameters or conflicting commands.
        *   Less robust for complex production environments.
*   **Declarative (YAML files)**:
    *   **Pros**:
        *   **Version Control**: YAML files can be stored in Git, allowing for full history and collaboration.
        *   **Consistency**: Ensures the desired state is consistently applied.
        *   **Auditable**: Every change is tracked.
        *   **Idempotent**: Applying the same YAML multiple times has the same effect.
        *   **Recommended for Production**: Always update your YAML definition and then apply it (`k apply -f my-deployment.yaml`).
*   **Key takeaway**: While CLI commands are useful for learning and quick debugging, **always use declarative YAML files for managing resources in production environments.**

---

## 11. Study Questions for Self-Assessment

1.  What is the primary difference between a Kubernetes Pod and a Docker Container?
2.  Explain the concept of "ephemeral" in the context of Kubernetes Pods and why it necessitates higher-level controllers.
3.  How do **Labels** and **Selectors** facilitate the organization and management of Kubernetes resources? Provide examples of `kubectl` commands using both equality and non-equality-based selectors.
4.  Distinguish between **Labels** and **Annotations**. When would you use one over the other? Provide an example of annotating a Pod.
5.  Why is a **ReplicaSet** generally preferred over a **ReplicationController** in modern Kubernetes deployments?
6.  Describe the purpose of the `replicas`, `selector.matchLabels`, and `template.metadata.labels` fields within a ReplicaSet or Deployment YAML. What happens if `selector.matchLabels` and `template.metadata.labels` do not match?
7.  If a Pod managed by a ReplicaSet crashes or is manually deleted, what happens, and why? How can you verify that a Pod is managed by a controller?
8.  Explain the advantages of using a **Deployment** over a direct **ReplicaSet** for managing applications.
9.  Compare and contrast the **Rolling Update**, **Canary**, and **Blue/Green** deployment strategies. Discuss a suitable business use case for each, considering factors like downtime tolerance and cost.
10. You have a Deployment with 5 replicas and are performing a rolling update with `maxSurge: 1` and `maxUnavailable: 1`. Describe the step-by-step process of how Pods will be updated during this rollout.

## 12. Quick Reference Checklist

| Concept / Command             | Description                                                                 |
| :---------------------------- | :-------------------------------------------------------------------------- |
| `alias k=kubectl`             | Alias for `kubectl`.                                                      |
| `k run <name> --image=<img>`  | Create a Pod imperatively.                                                  |
| `k get pod <name> -o yaml`    | Get Pod YAML configuration.                                                 |
| `apiVersion`, `kind`, `metadata`, `spec`, `status` | Standard K8s object YAML sections.                                          |
| **Labels**                    | Key-value pairs for organizing/selecting resources (e.g., `app: myapp`).   |
| `k get pods --show-labels`    | Show labels for all pods.                                                   |
| `k label pod <name> k=v`      | Add/update a label (imperative).                                            |
| `k get pods -l k=v`           | Select pods with specific labels.                                           |
| **Annotations**               | Key-value pairs for descriptive metadata (not for selection).               |
| `k annotate pod <name> k=v`   | Add/update an annotation (imperative).                                      |
| **Pod Ephemerality**          | Pods are short-lived; new IP/data loss on recreation.                       |
| **ReplicaSet (RS)**           | Ensures desired number of identical pods (self-healing, scaling).           |
| `spec.replicas`               | Desired number of pods for RS/Deployment.                                   |
| `spec.selector.matchLabels`   | RS/Deployment selects pods with these labels.                               |
| `metadata.ownerReferences`    | Field in Pod YAML indicating its managing controller.                       |
| `k scale rs <name> --replicas=<num>` | Scale a ReplicaSet.                                                         |
| **Deployment**                | High-level controller for declarative updates of Pods/ReplicaSets.          |
| `k get deploy`                | List Deployments.                                                           |
| `k scale deploy <name> --replicas=<num>` | Scale a Deployment.                                                         |
| **Rolling Update**            | Default Deployment strategy: gradual replacement, zero-downtime.            |
| `maxSurge`                    | Max extra pods during rolling update.                                       |
| `maxUnavailable`              | Max unavailable pods during rolling update.                                 |
| **Canary Deployment**         | Roll out to small traffic subset.                                           |
| **Blue/Green Deployment**     | Deploy new environment, switch traffic instantly (expensive).               |
| `k rollout history deploy <name>` | View Deployment revision history.                                           |
| `k set image deploy/<name> <c>=<img>` | Update container image in a Deployment (triggers rollout).                |
| `k rollout status deploy <name>` | Check status of ongoing rollout.                                            |
| `k rollout undo deploy <name> --to-revision=<num>` | Rollback Deployment to previous version.                                    |
| **Declarative vs. Imperative**| YAML files preferred for production (version control, consistency).         |

## 13. Resources & References

*   **Previous Episodes**: Refer to Episode 1 (Kubernetes Architecture) and Episode 2 (Scheduling, Containers, Sidecar, Init Containers) for foundational knowledge.
*   **Kubernetes Official Documentation**: Always the best source for detailed and up-to-date information on any Kubernetes concept or API.
    *   [Kubernetes Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
    *   [Kubernetes Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
    *   [Kubernetes ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
    *   [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
*   **GKE Documentation**: For specific details on Google Kubernetes Engine.
*   **Kubelinter**: A tool for linting Kubernetes YAML files to enforce best practices and identify potential issues (mentioned in Day 1).

## 14. Practice Exercises

1.  **Experiment with Pods**:
    *   Create a simple Nginx Pod using `kubectl run`.
    *   Inspect its YAML using `k get pod -o yaml`. Identify the `apiVersion`, `kind`, `name`, and default `labels`.
    *   Delete the Pod.
2.  **Labels and Selectors**:
    *   Create a Pod using a YAML file that includes custom labels for `environment` and `tier`.
    *   Use `k get pods --show-labels` to verify the labels.
    *   Add a new label to your Pod using `k label`.
    *   Update an existing label using `k label --overwrite`.
    *   Practice filtering Pods using equality and non-equality-based selectors.
3.  **ReplicaSet Behavior**:
    *   Create a ReplicaSet YAML file (e.g., `replicas: 3`) and apply it.
    *   Observe the three Pods created by the ReplicaSet (`k get pods`).
    *   Delete one of the Pods (`k delete pod <pod-name>`) and observe how the ReplicaSet automatically re-creates it.
    *   Scale the ReplicaSet up and down (`k scale rs <name> --replicas=<count>`).
    *   Inspect the YAML of one of the Pods created by the ReplicaSet and locate the `ownerReferences` field.
4.  **Annotations**:
    *   Annotate one of your Pods with `maintainer` and `release-notes` information using `k annotate`.
    *   Use `k describe pod <pod-name>` to view the added annotations.
5.  **Deployment Strategies**:
    *   Create a basic Deployment YAML with `replicas: 3` and `nginx:1.14.2` image, using the default `RollingUpdate` strategy.
    *   Apply the Deployment and verify it's running (`k get deploy`, `k get rs`, `k get pods`).
    *   In a separate terminal, run `k watch pods`.
    *   Update the Deployment's image to `nginx:latest` using `k set image`. Observe the rolling update process in the `watch` terminal.
    *   View the rollout history (`k rollout history deployment <name>`).
    *   Rollback the Deployment to the previous revision (`k rollout undo deployment <name>`). Observe the rollback process.
    *   (Advanced) Try to modify the `maxSurge` and `maxUnavailable` parameters in the Deployment YAML and observe their effect on the rolling update process.

---