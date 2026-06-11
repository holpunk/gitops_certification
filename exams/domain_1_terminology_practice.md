# Domain 1 Practice Exam: GitOps Terminology

This practice test contains **8 questions** focusing on Domain 1: GitOps Terminology. Use this to assess your vocabulary and conceptual understanding.

---

### Q1. A platform engineer observes that a service replica count was changed from 3 to 5 via a manual `kubectl scale` command. What term best describes this situation?
* A) State Reconciliation
* B) State Drift
* C) Desired State Update
* D) Feedback Loop

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** **State Drift** is the divergence between the desired state (configured in the state store, which still says 3 replicas) and the actual live state in the cluster (now 5 replicas).
* **Why others are incorrect:** 
  * *A* is the process of fixing this divergence. 
  * *C* is incorrect because the change was made imperatively in the cluster, not declaratively in the state store. 
  * *D* is the system reporting this mismatch, not the mismatch itself.
</details>

---

### Q2. Which of the following best defines the "Desired State" in a GitOps system?
* A) The state that the cluster is currently running.
* B) The configuration target defined in the State Store.
* C) The intermediate state during a rolling deployment.
* D) The output of a telemetry monitoring system.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** The **Desired State** is the target state of the system, expressed declaratively and saved in the versioned State Store (such as a Git repository).
* **Why others are incorrect:** 
  * *A* describes the *Actual State* (or Live State).
  * *C* is a transitional state.
  * *D* describes telemetry data.
</details>

---

### Q3. In GitOps, how is a Rollback initiated?
* A) By executing a rollback command (e.g. `kubectl rollout undo`) on the target cluster.
* B) By stopping the reconciliation loop and manually deleting the drifted pods.
* C) By pushing a commit to the State Store that reverts the configuration to a previous state.
* D) By executing an automated shell script from a local workstation.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** All state changes in GitOps must originate from the State Store. To roll back, you must revert the files in Git/State Store. The reconciler will then pull the updated (older) desired state and synchronize the cluster.
* **Why others are incorrect:** 
  * *A* is an imperative action directly in the cluster which violates GitOps and creates state drift.
  * *B* and *D* bypass the State Store and violate automation principles.
</details>

---

### Q4. Which of the following is considered a valid "State Store" under GitOps standards? (Select TWO)
* A) A Git Repository
* B) An OCI Container Registry storing Helm charts
* C) A local folder on a developer's laptop
* D) A volatile Redis cache

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: A & B**
* **Rationale:** A State Store must be versioned, immutable, and accessible by the reconciler. Both Git repositories and OCI registries (storing versioned artifacts like Helm charts or Kustomize packages) satisfy this.
* **Why others are incorrect:** 
  * *C* is not accessible by the cluster reconciler and is not versioned or shared.
  * *D* is volatile (non-persistent) and lacks immutable version history.
</details>

---

### Q5. What is the role of a Feedback Loop in GitOps?
* A) To automatically commit manual cluster overrides back into Git.
* B) To block developers from making pull requests.
* C) To report reconciliation status, drift metrics, and errors to operators or external notification services.
* D) To compile application source code inside the cluster.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** The feedback loop provides visibility by conveying the sync status, health metrics, and drift warnings back to the system users or external alerting systems.
* **Why others are incorrect:** 
  * *A* is incorrect because live cluster changes are not pushed back into Git (doing so automatically could lead to loops or validate drift).
  * *B* and *D* are unrelated to feedback loops.
</details>

---

### Q6. A system administrator updates a Kubernetes Service manifest in the main Git repository to change a port from 80 to 8080. The reconciler has not yet run. How are the system states defined at this moment?
* A) The Desired State has port 8080, and the Actual State has port 8080.
* B) The Desired State has port 80, and the Actual State has port 80.
* C) The Desired State has port 8080, and the Actual State has port 80.
* D) The Desired State has port 80, and the Actual State has port 8080.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** The Desired State is defined by what is written in the State Store (Git), which has been updated to port 8080. The Actual State is what is currently running in the cluster. Since the reconciler hasn't applied the update yet, the cluster is still running the old configuration with port 80.
</details>

---

### Q7. Which of the following describes an "imperative" configuration action?
* A) Committing a Kubernetes YAML deployment with `replicas: 5` to a Git repository.
* B) Executing a script that runs `kubectl scale deployment my-app --replicas=5`.
* C) Running a Helm release definition applied by a GitOps controller.
* D) Defining a custom resource in Flux to manage an application.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Executing commands to change state directly (using options, arguments, and action verbs like `scale`) is **imperative** configuration. Declarative configs (Options A, C, and D) specify only the desired end state.
</details>

---

### Q8. A team notices that their Kubernetes cluster's live state matches the configuration in Git. However, no notifications or metrics are being exported to the operations team about the sync status. Which component of the GitOps Terminology is missing or broken?
* A) The State Store
* B) The Feedback Loop
* C) State Drift Correction
* D) Managed Software System

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** The **Feedback Loop** is responsible for sending status reports, observability metrics, and notifications back to users and operators. If sync works but status metrics or alerts are missing, the feedback loop is failing.
</details>
