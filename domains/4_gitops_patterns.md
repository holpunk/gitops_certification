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

---

## 🎯 Exam Patterns: Domain 4

When answering questions in this domain, expect questions to test your knowledge of:
1. **Decoupled Repositories:** Understand the "infinite loop build" problem and why separating app code and deployment configurations resolves it.
2. **Architectural Topologies:** Compare In-Cluster controllers (which need no credentials outside the cluster boundary) with Hub-and-Spoke (centralized but requires credential sharing from spokes to the hub).
3. **Progressive Delivery triggers:** Recognize that in GitOps, progressive delivery engines (like Argo Rollouts or Flagger) analyze metrics (Prometheus) and automate rollbacks via the cluster's internal state, but ideally communicate back to the configuration system.

---

## 📝 Domain 4 Practice Questions

### Q4.1. An organization uses a single Git repository to host both their Java application code and their Kubernetes Deployment manifests. Every commit to this repository triggers a CI pipeline that builds the app, pushes the image, and commits the new image tag back to the Deployment manifest. What is the main risk of this pattern?
* A) The reconciler will crash due to parsing Java code.
* B) The CI pipeline will enter an infinite loop of building and committing.
* C) Developers will be blocked from viewing the repository.
* D) The Kubernetes API server will reject the updates.

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: B**
* **Rationale:** Writing the new image tag back to the same repository triggers a new commit event. If the CI trigger is configured to run on *any* commit to that repository, this new commit will start another CI run, creating an infinite build loop.
</details>

---

### Q4.2. A platform architect is designing a multi-cluster GitOps solution for 500 edge Kubernetes clusters located in retail stores. Which architecture pattern has the lowest credential security risk?
* A) A single centralized Management Cluster executing remote API commands to all 500 clusters (Hub-and-Spoke).
* B) Installing a GitOps reconciler agent in each of the 500 edge clusters, with each pulling manifests independently (In-Cluster).
* C) Storing all cluster admin tokens in a public S3 bucket.
* D) Using a push-based CD runner from a shared corporate runner.

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: B**
* **Rationale:** In-Cluster reconcilers keep administrative access credentials inside the boundary of each edge cluster. A central hub cluster (Option A) would need to store credentials for all 500 store clusters, representing a single point of compromise.
</details>

---

### Q4.3. During a canary deployment managed by Argo Rollouts, the error rate of the new application version spikes. The controller automatically diverts all traffic back to the old version. What is this process called?
* A) Manual Sync
* B) State Store Purge
* C) Automated Progressive Rollback (or Rollback Promotion)
* D) Drift Correction

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: C**
* **Rationale:** Progressive delivery controllers continuously check metrics and dynamically alter traffic routing. If metric thresholds are violated, the controller automatically rolls back the traffic routing to the previous stable version.
</details>

