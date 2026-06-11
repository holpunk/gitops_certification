# CGOA Mock Exam: Practice Questions & Rationales

Use this mock exam to test your readiness. It contains **25 questions** structured across the five exam domains. Review the explanations at the end of each question to understand the core reasoning.

---

## 📘 Domain 1: GitOps Terminology (20%)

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

## 📙 Domain 2: GitOps Principles (30%)

### Q6. A team uses a Jenkins pipeline that runs on every commit, builds a container image, logs into the production Kubernetes cluster, and executes `helm install`. Does this comply with the "Pulled Automatically" principle of GitOps?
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

### Q7. What does the "Versioned and Immutable" principle mandate regarding desired state changes?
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

### Q8. Which of the following behaviors violates the principle of "Continuously Reconciled"?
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

### Q9. Why is a "Declarative Description" a prerequisite for GitOps?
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

### Q10. If an application manifest is deleted from the Git repository, what should a GitOps reconciler configured with "Prune" enabled do?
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

## 📗 Domain 3: Related Practices (16%)

### Q11. How does GitOps decouple Continuous Integration (CI) from Continuous Delivery/Deployment (CD)?
* A) By using the same bash script for both building and applying YAML.
* B) CI builds, tests, and publishes artifacts and updates the Git manifests; the CD agent in the cluster pulls and reconciles those manifests.
* C) By running the CI pipeline inside the target cluster alongside the CD reconciler.
* D) GitOps merges CI and CD into a single application-run process.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** In GitOps, CI handles building and testing code, publishing images to registries, and committing the updated manifests to Git. The CD phase is separated and executed by the pull-based reconciler running inside the cluster.
* **Why others are incorrect:** 
  * *A* couples the two processes.
  * *C* is unnecessary and insecure (compilers and build tools shouldn't run in production).
  * *D* is the opposite of decoupling.
</details>

---

### Q12. From a security perspective, what is a primary benefit of GitOps compared to traditional push-based CD?
* A) It allows developers to log into production clusters with root access.
* B) It eliminates the need to store sensitive cluster administrative credentials in external CI systems.
* C) It encrypts all network traffic automatically.
* D) It prevents developers from writing YAML configurations.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Because the reconciler agent runs *inside* the cluster and *pulls* from Git, there is no need to pass Kubernetes admin tokens or credentials to external CI platforms (like GitHub Actions, GitLab CI, or Jenkins).
* **Why others are incorrect:** 
  * *A* is a security violation.
  * *C* is handled by network protocols, not GitOps itself.
  * *D* is false; GitOps requires developers or operators to write YAML configs.
</details>

---

### Q13. How does GitOps support DevSecOps "Shift Left" practices?
* A) Reconcilers run vulnerability scans on running containers at midnight.
* B) Security and compliance policies can be evaluated against the declarative configurations (in Git) before they are applied to the cluster.
* C) By running all security tools on the developer's local workstation.
* D) By hiding the git repository from external auditing tools.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** "Shift Left" means testing earlier in the lifecycle. Because configurations are declared in Git as code, you can run static analysis tools (e.g. Trivy, Checkov, OPA policies) on pull requests to identify security errors before the changes ever reach the cluster.
* **Why others are incorrect:** 
  * *A* is a runtime check, not a shift-left practice.
  * *C* and *D* are insecure and do not provide automated governance.
</details>

---

### Q14. What is a key difference between Configuration as Code (CaC) and Infrastructure as Code (IaC)?
* A) IaC deals with application-level parameters like environment variables, while CaC manages networking.
* B) IaC focuses on provisioning systems and infrastructure resources, while CaC focuses on application-level configurations and settings.
* C) CaC requires Git, while IaC is only done via command-line arguments.
* D) There is no difference; they are identical terms.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** IaC defines resources like servers, networks, and databases. CaC defines application configuration parameters (e.g., ports, feature flags, application environment properties).
* **Why others are incorrect:** 
  * *A* swap the definitions.
  * *C* is false; both can use Git.
  * *D* is incorrect as they target different layers.
</details>

---

### Q15. In a DevSecOps GitOps pipeline, who or what holds write access to the production environment's Git branch?
* A) Every developer in the organization.
* B) Only the automated CI pipeline or authorized release managers (via pull request approval rules).
* C) The target cluster's Kubelet daemon.
* D) The public docker registry.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** To enforce security, access to the production Git repository/branch is heavily protected using branch protection rules, RBAC, and PR approval workflows. Only trusted users or the CI tool can write to it.
* **Why others are incorrect:** 
  * *A* violates security boundaries.
  * *C* and *D* are read-only clients.
</details>

---

## 📕 Domain 4: GitOps Patterns (20%)

### Q16. Which progressive delivery pattern routes a tiny percentage of live user traffic to a new deployment version to observe health before rolling it out fully?
* A) Blue/Green Deployment
* B) Canary Deployment
* C) Shadow Deployment
* D) Rolling Update

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** A **Canary Deployment** releases changes to a small fraction of pods/traffic, verifying stability before expanding the rollout.
* **Why others are incorrect:** 
  * *A* switches 100% of traffic from one static group (Blue) to another (Green).
  * *C* mirrors traffic but does not route real user requests to influence production behavior.
  * *D* replaces pods sequentially but does not perform traffic routing based on metrics.
</details>

---

### Q17. A team wants to implement GitOps but is worried about the latency introduced by pulling from Git every 5 minutes. What optimization pattern resolves this?
* A) Switching to a Push-based model.
* B) Implementing Event-Driven GitOps using Webhooks to notify the reconciler of commits.
* C) Reducing the replica count to 1 pod.
* D) Running the reconciler on a developer's machine.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Webhooks sent from Git to the reconciler notify it immediately when a commit is pushed, forcing an instant pull. This combines the security of Pull with the latency performance of Push.
* **Why others are incorrect:** 
  * *A* compromises security (credentials in CI).
  * *C* and *D* do not affect sync performance or violate principles.
</details>

---

### Q18. In a Hub-and-Spoke (External Reconciler) GitOps architecture, where does the reconciliation engine run?
* A) Inside every target cluster (spoke).
* B) In a central management cluster (hub) which remotely connects to target clusters.
* C) On the Git host server (e.g. GitHub).
* D) Within the application's Docker container.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** In a Hub-and-Spoke architecture, the reconciler is centralized in a single Management Cluster (Hub) and manages multiple target clusters (Spokes) remotely.
* **Why others are incorrect:** 
  * *A* is the "In-Cluster" architecture pattern.
  * *C* and *D* do not match reconciliation engine locations.
</details>

---

### Q19. Why is it recommended to separate application source code from deployment manifest configurations into two different Git repositories?
* A) Git does not support storing code and YAML in the same repository.
* B) It prevents an infinite build loop where a CI commit to manifest files triggers a new application build.
* C) It speeds up the git cloning process on local machines.
* D) It allows the reconciler to compile the code.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** If application code and manifests are in the same repo, the CI pipeline builds code -> writes new image tag to manifest -> commits back to repo. This commit triggers the CI pipeline again, starting an infinite loop. Separation prevents this.
* **Why others are incorrect:** 
  * *A* is false.
  * *C* is a minor benefit but not the architectural design reason.
  * *D* is incorrect (reconcilers do not compile code).
</details>

---

### Q20. Which tool is commonly used to automate progressive delivery Canary rollouts in a GitOps environment by routing traffic and analyzing Prometheus metrics?
* A) Kustomize
* B) Helm
* C) Flagger or Argo Rollouts
* D) Jenkins

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** Argo Rollouts and Flux Flagger are the standard controllers that automate canary releases, traffic shifting, and metrics analysis.
* **Why others are incorrect:** 
  * *A* and *B* are manifest packaging/formatting tools.
  * *D* is a CI tool.
</details>

---

## 📓 Domain 5: Tooling (14%)

### Q21. Which Flux controller is responsible for fetching files from a Git repository, Helm repository, or S3 bucket and exposing them as cluster artifacts?
* A) Kustomize Controller
* B) Source Controller
* C) Helm Controller
* D) Notification Controller

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** The **Source Controller** is the Flux component responsible for getting desired state data from various sources (Git, Helm, OCI, S3) and packaging it as an artifact for other controllers to consume.
* **Why others are incorrect:** 
  * *A* applies Kustomize overlays.
  * *C* deploys Helm charts.
  * *D* handles alerts and incoming webhooks.
</details>

---

### Q22. How does Kustomize define overrides for different environments (e.g. dev, prod) without using templates?
* A) By using inline bash scripts.
* B) By configuring different values file variables in a base template.
* C) By using a common base resource and applying patches via overlays.
* D) By executing separate Docker containers for each environment.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** Kustomize is template-free. It uses a **Base** directory for common definitions and **Overlays** containing patches to override or add environment-specific values.
* **Why others are incorrect:** 
  * *A* is imperative.
  * *B* describes Helm's template mechanism.
  * *D* is unrelated.
</details>

---

### Q23. In Argo CD, which Custom Resource Definition (CRD) groups multiple applications together and defines which clusters and namespaces they are allowed to deploy to?
* A) Application
* B) AppProject
* C) GitRepository
* D) Kustomization

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** The **AppProject** CRD provides logical grouping, tenant isolation, and RBAC control (e.g., restricting which target clusters, namespaces, and resource types a set of Applications can manage).
* **Why others are incorrect:** 
  * *A* defines a single deployment source/destination.
  * *C* and *D* are Flux CRDs, not Argo CD resources.
</details>

---

### Q24. How do GitOps reconciliation engines export information to observability systems like Prometheus?
* A) By printing logs to the terminal.
* B) By writing data files directly to S3 buckets.
* C) By exposing a `/metrics` HTTP endpoint containing metric data (such as sync status and sync duration).
* D) By automatically modifying Grafana configuration files.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** Argo CD and Flux controllers expose standard Prometheus metric endpoints (`/metrics`). Prometheus scrapes this data to track metrics like sync status, drift, and run times.
* **Why others are incorrect:** 
  * *A* and *B* are logs and storage, not telemetry metrics.
  * *D* is not an export mechanism.
</details>

---

### Q25. A team wants to automatically update their Git repository's deployment manifests whenever a new Docker image is pushed to their OCI registry. Which tool provides this capability out-of-the-box?
* A) Kustomize-controller
* B) Flux Image Automation Controllers (image-reflector-controller & image-automation-controller)
* C) Helm-controller
* D) OCI-controller

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Flux includes the **Image Reflector Controller** (which scans registries for updates) and the **Image Automation Controller** (which commits these changes back to the Git manifest repository).
* **Why others are incorrect:** 
  * *A* and *C* apply manifests and Helm releases, they do not scan registries or commit to Git.
  * *D* does not exist.
</details>
