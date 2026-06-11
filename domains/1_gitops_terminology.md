# Domain 1: GitOps Terminology (20% of Exam)

This domain focuses on the core vocabulary and foundational definitions of GitOps. The exam tests whether you can distinguish between different types of states, stores, and loops.

---

## 📌 Glossary of Core Terms

### 1. Continuous
In GitOps, **Continuous** means that synchronization and reconciliation are not one-off actions triggered only when a deployment pipeline runs. Instead, software agents run continuously in the background to ensure that the target system's live state matches the desired state at all times.
* **Exam Tip:** Contrast this with traditional CI/CD pipelines (e.g. Jenkins, GitHub Actions), which run on-demand or upon commit triggers, then terminate.

### 2. Declarative Description
A configuration format where you specify the **desired end state** (the *"what"*) of the system, rather than the specific commands required to achieve that state (the *"how"*).
* **Example:**
  * **Declarative (GitOps way):** A Kubernetes YAML manifest declaring `replicas: 3`.
  * **Imperative (Non-GitOps way):** Running `kubectl scale deployment my-app --replicas=3`.
* **Exam Tip:** GitOps *requires* declarative formats. If a configuration tells the system *how* to change (e.g. a script running `docker run` or `apt-get install`), it is **imperative** and does not satisfy the core principles.

### 3. Desired State
The state of the system as defined by the configurations in the **State Store**. It represents the target system's expected properties, configurations, and topology.
* **Exam Tip:** Be careful not to confuse *Desired State* (what is written in Git) with *Actual/Live State* (what is currently running in Kubernetes).

### 4. State Drift
The difference or divergence between the **Desired State** (declared in Git) and the **Actual State** (running in the cluster).
* **Causes of Drift:**
  * Someone runs `kubectl edit` or `kubectl patch` directly on the cluster (manual intervention).
  * Auto-scaling activities that aren't synced back.
  * Runtime environment changes.
* **Exam Tip:** The system is in a "drifted" state if `Desired State != Actual State`. GitOps tools detect drift automatically.

```
+---------------------------------------+
|  Desired State (Git)                  |
|  - App Version: v1.2.0                |
|  - Replicas: 3                        |
+---------------------------------------+
                   |
                   | (State Drift Detected: Replicas in cluster is 1)
                   v
+---------------------------------------+
|  Actual State (Kubernetes Cluster)    |
|  - App Version: v1.2.0                |
|  - Replicas: 1                        |
+---------------------------------------+
```

### 5. State Reconciliation
The automated process of comparing the desired state (stored in the State Store) with the actual live state, and executing actions to correct any differences (drift) so that they match.
* **Reconciliation loop:**
  1. Read Desired State from the State Store (Git).
  2. Observe Actual State in the system (Kubernetes).
  3. Compare Desired vs. Actual.
  4. If Drift is detected, apply changes to actual state to eliminate the drift.
* **Exam Tip:** Reconciliation is performed by an **agent** (reconciler) running inside or alongside the target system.

### 6. GitOps Managed Software System
The software system being managed by GitOps. This is typically a Kubernetes cluster, but it can be any infrastructure or software system that exposes a declarative API (e.g., cloud resources via Crossplane, or virtual machines via Terraform/OpenTofu managed by a GitOps controller).

### 7. State Store
The repository where the declarative descriptions of the desired state are stored.
* **Requirements:** Must be versioned, immutable, and accessible by the reconciler.
* **Examples:**
  * Git Repositories (GitHub, GitLab, Bitbucket) - the most common.
  * OCI Registries (storing Helm charts or Kustomize manifests).
  * S3-compatible Object Stores.
* **Exam Tip:** While Git is the namesake, GitOps *does not* strictly require Git; any versioned, immutable store (like an OCI registry containing a Helm artifact) can serve as a State Store.

### 8. Feedback Loop
The mechanism by which the GitOps system reports the outcome of the reconciliation process back to human operators or other automated systems.
* **Key Components:**
  * Status messages (e.g. `Healthy`, `Synced`, `Progressing`, `Degraded`).
  * Notifications (sent to Slack, MS Teams, Email).
  * Webhooks (sending events to external systems).
  * Observability metrics (Prometheus metrics exported by Argo CD / Flux).
* **Exam Tip:** Feedback loops close the loop of control by providing visibility into whether reconciliation succeeded or failed.

### 9. Rollback
The process of reverting the system to a previous known-good state.
* **How GitOps Rollback Works:** To perform a rollback, you **revert the commit in the Git repository** (the State Store). Once the change is pushed to Git, the reconciliation engine detects the new (older) desired state and automatically applies it to the cluster.
* **Exam Tip:** Running `kubectl rollout undo` directly on the cluster violates GitOps principles because it bypasses the State Store, creating immediate state drift that the reconciler might overwrite. **A GitOps rollback must start at the State Store.**

---

## 💡 Quick Recall Chart

| Term | What it is | Key characteristics |
| :--- | :--- | :--- |
| **Declarative** | Configuration format | Tells the system *what* to be, not *how* to do it. |
| **Desired State** | Target specification | Stored in Git/State Store. |
| **Actual State** | Live system reality | What is running in the cluster. |
| **Drift** | Divergence | `Desired State != Actual State`. |
| **Reconciliation** | Alignment process | Action taken by the agent to eliminate Drift. |
| **State Store** | Source of truth | Must be versioned and immutable. |
| **Rollback** | Reverting state | Done by changing the State Store, NOT the live cluster. |
| **Feedback Loop** | System response | Emits status, metrics, alerts, and logs. |

---

## 🎯 Exam Patterns: Domain 1

When answering questions in this domain, expect questions to test your ability to:
1. **Differentiate States:** Identify what is the *Desired State* (in Git/State Store) vs the *Actual/Live State* (in the running Kubernetes cluster).
2. **Recognize Imperative Commands:** Spot terms or commands that represent imperative operations (e.g., executing shell scripts, using `kubectl create`, running `docker run`) and understand why they violate GitOps.
3. **Trace the Rollback Path:** Remember that a rollback *always* starts at the State Store (by reverting a commit), never directly on the cluster.
4. **Identify the Trigger of Drift:** Know that any change to the live cluster not represented in Git causes *State Drift*.

---

## 📝 Domain 1 Practice Questions

### Q1.1. A system administrator updates a Kubernetes Service manifest in the main Git repository to change a port from 80 to 8080. The reconciler has not yet run. How are the system states defined at this moment?
* A) The Desired State has port 8080, and the Actual State has port 8080.
* B) The Desired State has port 80, and the Actual State has port 80.
* C) The Desired State has port 8080, and the Actual State has port 80.
* D) The Desired State has port 80, and the Actual State has port 8080.

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: C**
* **Rationale:** The Desired State is defined by what is written in the State Store (Git), which has been updated to port 8080. The Actual State is what is currently running in the cluster. Since the reconciler hasn't applied the update yet, the cluster is still running the old configuration with port 80.
</details>

---

### Q1.2. Which of the following describes an "imperative" configuration action?
* A) Committing a Kubernetes YAML deployment with `replicas: 5` to a Git repository.
* B) Executing a script that runs `kubectl scale deployment my-app --replicas=5`.
* C) Running a Helm release definition applied by a GitOps controller.
* D) Defining a custom resource in Flux to manage an application.

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: B**
* **Rationale:** Executing commands to change state directly (using options, arguments, and action verbs like `scale`) is **imperative** configuration. Declarative configs (Options A, C, and D) specify only the desired end state.
</details>

---

### Q1.3. A team notices that their Kubernetes cluster's live state matches the configuration in Git. However, no notifications or metrics are being exported to the operations team about the sync status. Which component of the GitOps Terminology is missing or broken?
* A) The State Store
* B) The Feedback Loop
* C) State Drift Correction
* D) Managed Software System

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: B**
* **Rationale:** The **Feedback Loop** is responsible for sending status reports, observability metrics, and notifications back to users and operators. If sync works but status metrics or alerts are missing, the feedback loop is failing.
</details>
