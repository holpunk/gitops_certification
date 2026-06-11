# Domain 4: GitOps Patterns (20% of Exam)

This domain focuses on deployment methodologies, progressive delivery, synchronization models, and the architectural setups used to implement GitOps at scale.

---

## 🚀 Deployment and Release Patterns

Decoupling deployment (making code run in production) from release (making code accessible to users) is a core tenant of modern CD.

```mermaid
graph TD
    A[Deployment Patterns] --> B[Blue/Green]
    A --> C[Canary Releases]
    A --> D[Rolling Updates]
    A --> E[Progressive Delivery]
```

### 1. Rolling Update
* **How it works:** Kubernetes' default update strategy. Pods of the new version are spun up one by one while pods of the old version are terminated.
* **GitOps View:** Managed natively by Kubernetes Deployment specifications (`strategy: type: RollingUpdate`). GitOps only needs to update the container image tag in the state store.

### 2. Blue/Green Deployment
* **How it works:** You maintain two identical, isolated environments: **Blue** (active, serving live traffic) and **Green** (idle/staging, running the new version). Once testing succeeds on the Green environment, a router or service definition is updated to redirect all user traffic to Green.
* **GitOps View:** The switch is triggered by committing a change to Git that modifies a service router configuration (e.g. changing an ingress or service label selector).

### 3. Canary Releases
* **How it works:** The new version of the app is deployed to a tiny subset of pods (e.g., 5% of instances) and a small portion of traffic is routed to them. As the system confirms that error rates are low and performance is healthy, traffic is incrementally increased (e.g., 10%, 25%, 50%, 100%).
* **GitOps View:** Managed by controllers like **Argo Rollouts** or **Flux Flagger**. If a canary fails, these controllers can automatically trigger a rollback.

### 4. Progressive Delivery
* **Definition:** An advancement of CD that automates Canary or Blue/Green deployments by using **live metrics analysis** (e.g., Prometheus) to make safety decisions on whether to proceed with or abort the rollout.
* **Feature Flags:** A development pattern where new code is deployed to production but hidden behind conditional statements. This allows decoupling deployment from release.

---

## 🔀 Pull vs. Event-Driven Pull (and Traditional Push)

The exam expects you to understand the tradeoffs of different synchronization patterns.

| Pattern | How it Works | Security Level | Speed / Latency |
| :--- | :--- | :--- | :--- |
| **Traditional Push** | CI runner executes `kubectl apply` directly against the cluster API. | **Low** (requires cluster credentials in external CI runners). | **High** (immediate execution). |
| **Pure Pull (Polling)** | In-cluster reconciler checks the Git store every $X$ minutes (e.g., 3 mins) to see if changes exist. | **High** (credentials stay inside the cluster boundary). | **Low** (up to $X$ minutes delay). |
| **Event-Driven Pull** | Git triggers a webhook containing no credentials that tells the reconciler to sync. Reconciler pulls the update immediately. | **High** (retains agent isolation; webhooks just send a signal, no credentials). | **High** (instant sync). |

---

## 🏗️ Architectural Topology Patterns

How you structure your reconcilers and Git repositories affects scale, reliability, and security.

### 1. In-Cluster Reconciler (Standard)
* The GitOps controller (Argo CD or Flux) runs inside the same Kubernetes cluster that it configures.
* **Pros:** Highly secure, self-contained, no external cluster credentials needed.
* **Cons:** Overhead of running controllers in every single cluster; hard to manage at scale (e.g. managing hundreds of edge clusters).

### 2. External / Hub-and-Spoke Reconciler
* A central "Management Cluster" runs the GitOps controller. This controller is configured to communicate with multiple target "Spoke Clusters" via remote API calls.
* **Pros:** Centralized dashboard, unified management, easier upgrades.
* **Cons:** Management cluster must store administrative kubeconfig credentials for all spoke clusters, increasing security risk if the hub is compromised.

```
                  +--------------------------------+
                  |  Hub (Management Cluster)      |
                  |  - GitOps Reconciler Engine    |
                  +--------------------------------+
                     /             |            \
     (Remote API)   /              |             \  (Remote API)
                   v               v              v
            +-----------+    +-----------+    +-----------+
            |  Spoke 1  |    |  Spoke 2  |    |  Spoke 3  |
            +-----------+    +-----------+    +-----------+
```

### 3. Repository Structure Patterns
* **App Repo vs. Config Repo separation:**
  * **App Repo:** Contains source code (`main.go`, `index.js`) and a CI pipeline config.
  * **Config (Manifest) Repo:** Contains declarative Kubernetes YAMLs, Helm charts, or Kustomize files.
  * **Why separate?** If application code and deployment YAMLs are in the same repo, when a CI pipeline finishes building and writes the new image tag back to the YAML, it triggers a new Git commit. This can lead to **infinite loop building** in poorly configured CI/CD chains. Separation prevents this and enforces strict RBAC (developers can write code, but only platform leads can merge configs to production).
