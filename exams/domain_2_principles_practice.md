# Domain 2 Practice Exam: GitOps Principles

This practice test contains **8 questions** focusing on Domain 2: GitOps Principles. Use this to assess your knowledge of the 4 OpenGitOps principles.

---

### Q1. A team uses a Jenkins pipeline that runs on every commit, builds a container image, logs into the production Kubernetes cluster, and executes `helm install`. Does this comply with the "Pulled Automatically" principle of GitOps?
* A) Yes, because the deployment is automated.
* B) Yes, because it is triggered by a commit in Git.
* C) No, because the configuration is pushed from the outside by the Jenkins runner.
* D) No, because Helm is not a GitOps tool.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** The **Pulled Automatically** principle requires that an in-cluster software agent pull configuration changes. Running `helm install` from an external CI server like Jenkins is a **push-based** model and violates this principle.
* **Why others are incorrect:** 
  * *A* and *B* are incorrect because automation and Git triggers alone do not satisfy the pull-based requirement.
  * *D* is incorrect because Helm charts are valid packaging formats and can be reconciled in a GitOps-compliant way using a pull agent.
</details>

---

### Q2. What does the "Versioned and Immutable" principle mandate regarding desired state changes?
* A) Desired state changes can be done by SSH-ing into servers as long as we make a Git tag later.
* B) State store versions must be write-once, and any changes must result in a new version (e.g. new Git commit).
* C) The target cluster resources cannot be updated once deployed.
* D) Reconcilers must update the Git commit message every time they sync.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** The state store must enforce versioning and immutability. You cannot edit a historical commit in place. Any change to the system configuration must generate a new, distinct commit or artifact version.
* **Why others are incorrect:** 
  * *A* violates the single source of truth.
  * *C* is incorrect; the cluster resources can be updated, but they must be updated by the reconciler applying a new desired state.
  * *D* is incorrect; reconcilers pull from Git, they do not write commit logs back to Git.
</details>

---

### Q3. Which of the following behaviors violates the principle of "Continuously Reconciled"?
* A) The reconciliation agent checks the cluster status every 60 seconds even if there are no Git commits.
* B) An operator disables auto-sync on the reconciler, requiring a manual approval button in the UI to sync drift.
* C) The reconciler automatically deletes (prunes) an undeclared pod that someone created manually.
* D) The reconciler alerts Slack when it detects a replica count difference.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** GitOps systems must **continuously** attempt to reconcile live state with desired state. Disabling reconciliation so that the system stays in a drifted state until a human hits a button violates the requirement for automated reconciliation.
* **Why others are incorrect:** 
  * *A*, *C*, and *D* represent active, continuous monitoring and correction of drift.
</details>

---

### Q4. Why is a "Declarative Description" a prerequisite for GitOps?
* A) It allows the system to tell developers *how* to write their application code.
* B) It allows an automated agent to safely compare and align desired state and actual state without ordering scripts.
* C) It guarantees that the target cluster is running on bare metal.
* D) It enables the reconciler to write bash scripts for execution.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Declarative descriptions describe the *what*, allowing a reconciler to compare live status to target status and perform drift alignment safely. Imperative steps depend on order of execution, which makes automated reconciliation extremely fragile.
* **Why others are incorrect:** 
  * *A*, *C*, and *D* describe imperative actions or incorrect software layers.
</details>

---

### Q5. If an application manifest is deleted from the Git repository, what should a GitOps reconciler configured with "Prune" enabled do?
* A) Do nothing to avoid deleting production workloads.
* B) Re-create the manifest back in Git.
* C) Terminate the corresponding resources in the target system.
* D) Put the reconciliation loop on hold and send an email.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** Continuous reconciliation requires that `Actual State == Desired State`. If a declaration is deleted from Git (Desired State is null), then the reconciler must delete the resources in the cluster (pruning) to make actual state match desired state.
* **Why others are incorrect:** 
  * *A* leaves the system in a drifted state (resource leakage).
  * *B* is incorrect; the reconciler does not write changes to the State Store.
  * *D* is not an automated reconciliation action.
</details>

---

### Q6. A developer force-pushes a commit to a Git repository, overwriting a release tag. Which OpenGitOps principle was violated by this action?
* A) Declarative Description
* B) Versioned and Immutable
* C) Pulled Automatically
* D) Continuously Reconciled

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** The **Versioned and Immutable** principle requires that the state store retains a complete, unalterable version history. Force-pushing overwrites history, which violates the immutability of that history.
</details>

---

### Q7. A company is using Argo CD to deploy their services. An auditor asks: "Why do we use Argo CD inside the cluster instead of executing `kubectl apply` directly from GitHub Actions?" What is the best GitOps-compliant security answer?
* A) GitHub Actions is too slow to execute `kubectl apply` commands.
* B) By using Argo CD inside the cluster, we avoid exposing cluster administrative credentials to the external CI system.
* C) Argo CD automatically translates imperative shell commands to declarative YAML.
* D) Kubernetes API limits the number of connections from external runners like GitHub Actions.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Pulling configurations from within the cluster boundary (using an agent like Argo CD) means cluster access keys do not need to be stored in external pipelines. This adheres to the **Pulled Automatically** principle and ensures least privilege.
</details>

---

### Q8. A Kubernetes pod crashes due to a runtime Out-Of-Memory (OOM) error. The GitOps agent detects the crash and starts a new pod instance to match the declared manifest. Which principle is demonstrated here?
* A) Declarative Description
* B) Versioned and Immutable
* C) Pulled Automatically
* D) Continuously Reconciled

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: D**
* **Rationale:** The agent is continuously observing the actual state of the cluster, identifying that the running pod count has drifted from the desired state (due to the crash), and performing reconciliation to heal the system.
</details>
