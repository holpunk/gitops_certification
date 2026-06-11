# Domain 2: GitOps Principles (30% of Exam)

This is the most heavily weighted domain of the exam (30%). It is based entirely on the **OpenGitOps Standards** (v1.0.0) developed by the CNCF GitOps Working Group.

---

## 🏛️ The 4 Core Principles of OpenGitOps

```mermaid
flowchart LR
    P1[1. Declarative] --> P2[2. Versioned & Immutable]
    P2 --> P3[3. Pulled Automatically]
    P3 --> P4[4. Continuously Reconciled]
```

### 1. Declarative Description
> *"A system managed by GitOps must have its desired state expressed declaratively."*

* **Core Requirement:** The desired state of the system must be described in a declarative format (e.g. YAML, JSON, Kustomize, Helm).
* **Key Benefits:**
  * Avoids order-of-execution dependency (imperative scripts can fail halfway, leaving systems in undefined states).
  * Simplifies drift detection (we compare a static description to live state, rather than parsing execution logs).
  * Validatable before deployment (e.g., using `kube-linter` or policy engines like OPA/Kyverno).
* **Exam Scenario:** A question might describe a team writing bash scripts that execute a sequence of `docker run` commands and ask if this is GitOps-compliant. The answer is **No, because it is imperative, not declarative.**

---

### 2. Versioned and Immutable
> *"Desired state is stored in a way that enforces immutability and versioning and retains a complete version history."*

* **Core Requirement:** The State Store (Git, OCI, S3) must maintain a historical log of all changes. Once a release or commit is published, it cannot be modified in-place (immutable). Changes require a new commit or version.
* **Key Benefits:**
  * **Single Source of Truth:** Everything in Git reflects what should be in the cluster.
  * **Complete Audit Trail:** You can trace exactly *who* made a change, *when*, and *why* (via git commit history, signatures, and pull requests).
  * **Guaranteed Rollbacks:** You can confidently roll back to any previous commit because that commit is immutable and guaranteed to work the same way as before.
* **Exam Tip:** Git tags are versioned, but they can technically be deleted or force-pushed. To maintain immutability, best practices recommend using **commit SHA-1/SHA-256 hashes** or cryptographic signatures to reference desired state.

---

### 3. Pulled Automatically
> *"Software agents automatically pull the desired state declarations from the source."*

* **Core Requirement:** The target system must have an active agent (a reconciler) running inside its boundary that regularly fetches the state from the State Store.
* **Pull-Based vs. Push-Based (Crucial Exam Concept):**
  * **Pull-Based (GitOps Compliant):** An agent (e.g. Argo CD, Flux) running inside Kubernetes pulls declarations from Git. Credentials to modify Kubernetes remain inside Kubernetes.
  * **Push-Based (Traditional CI/CD):** An external runner (e.g. GitHub Actions, Jenkins) connects to the cluster and executes `kubectl apply`. This requires storing cluster admin keys in the external runner.
* **Exam Tip:** Even if Git triggers a webhook to tell the agent to sync immediately, the agent is still *pulling* the state. Webhook triggers do not violate this principle as long as the agent is pulling, not the CI pipeline pushing.

---

### 4. Continuously Reconciled
> *"Software agents continuously observe actual system state and attempt to reconcile it with the desired state."*

* **Core Requirement:** Reconciliation is a perpetual loop. The agent is constantly comparing:
  $$\text{Live State} \longleftrightarrow \text{Desired State}$$
* **Pruning (Garbage Collection):** If a resource is deleted from Git (Desired State), the agent must delete (prune) that resource from the Kubernetes cluster (Actual State) to prevent resource leakage.
* **Self-Healing:** If someone manually scales a deployment in the cluster, the agent must detect the drift and automatically scale it back to the desired replica count.
* **Exam Tip:** Watch out for answers that suggest reconciliation only happens when code is committed. GitOps requires **continuous** reconciliation, meaning it checks the cluster even if no new code is written (to detect drift caused by manual cluster actions).

---

## ⚠️ Pitfall Alert: Common Misconceptions

| Myth | Reality | Why it matters for the exam |
| :--- | :--- | :--- |
| **Git is the only State Store allowed.** | **False.** Any versioned, immutable system (like OCI registries, Helm repos, or S3 buckets) can act as a State Store. | The exam tests if you understand GitOps conceptually, not just Git commands. |
| **Webhooks violate Principle 3 (Pulled Automatically).** | **False.** Webhooks are just optimization signals. They tell the agent "Hey, Git updated, pull now!" instead of waiting for a 3-minute poll. The agent still pulls. | The source of execution and control remains inside the cluster. |
| **CI/CD pipelines with `kubectl apply` are GitOps.** | **False.** This is a Push-based model. While it uses Git, it lacks a continuous reconciler agent in the cluster to detect and fix drift automatically. | Passing credentials to external tools is a security risk that GitOps resolves. |
| **GitOps only works with Kubernetes.** | **False.** Kubernetes is the most common target due to its native declarative nature, but GitOps applies to any system with a declarative interface (e.g., bare-metal via Cluster API, cloud infrastructure via Crossplane). | Focus on the conceptual definitions. |

---

## 🎯 Exam Patterns: Domain 2

When answering questions in this domain, keep in mind:
1. **The 4 Principles Rule:** Every compliant GitOps workflow *must* satisfy all 4 principles (Declarative, Versioned/Immutable, Pulled Automatically, Continuously Reconciled). If a scenario lacks even one (e.g. it is triggered manually from a CLI, or uses push credentials), it is not GitOps.
2. **Push vs. Pull Security:** The exam favors the **Pull-based** model because it removes administrative credentials from the CI server.
3. **Drift Self-Healing:** The reconciler is active and running 24/7. It does not go to sleep after a deployment is successful; it is continuously comparing actual and desired state.

---

## 📝 Domain 2 Practice Questions

### Q2.1. A developer force-pushes a commit to a Git repository, overwriting a release tag. Which OpenGitOps principle was violated by this action?
* A) Declarative Description
* B) Versioned and Immutable
* C) Pulled Automatically
* D) Continuously Reconciled

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: B**
* **Rationale:** The **Versioned and Immutable** principle requires that the state store retains a complete, unalterable version history. Force-pushing overwrites history, which violates the immutability of that history.
</details>

---

### Q2.2. A company is using Argo CD to deploy their services. An auditor asks: "Why do we use Argo CD inside the cluster instead of executing `kubectl apply` directly from GitHub Actions?" What is the best GitOps-compliant security answer?
* A) GitHub Actions is too slow to execute `kubectl apply` commands.
* B) By using Argo CD inside the cluster, we avoid exposing cluster administrative credentials to the external CI system.
* C) Argo CD automatically translates imperative shell commands to declarative YAML.
* D) Kubernetes API limits the number of connections from external runners like GitHub Actions.

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: B**
* **Rationale:** Pulling configurations from within the cluster boundary (using an agent like Argo CD) means cluster access keys do not need to be stored in external pipelines. This adheres to the **Pulled Automatically** principle and ensures least privilege.
</details>

---

### Q2.3. A Kubernetes pod crashes due to a runtime Out-Of-Memory (OOM) error. The GitOps agent detects the crash and starts a new pod instance to match the declared manifest. Which principle is demonstrated here?
* A) Declarative Description
* B) Versioned and Immutable
* C) Pulled Automatically
* D) Continuously Reconciled

<details>
<summary><b>Answer & Rationale</b></summary>

**Correct Answer: D**
* **Rationale:** The agent is continuously observing the actual state of the cluster, identifying that the running pod count has drifted from the desired state (due to the crash), and performing reconciliation to heal the system.
</details>

