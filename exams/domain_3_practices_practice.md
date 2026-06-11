# Domain 3 Practice Exam: Related Practices

This practice test contains **8 questions** focusing on Domain 3: Related Practices (IaC, CaC, DevOps, DevSecOps, and CI/CD decoupling).

---

### Q1. How does GitOps decouple Continuous Integration (CI) from Continuous Delivery/Deployment (CD)?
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

### Q2. From a security perspective, what is a primary benefit of GitOps compared to traditional push-based CD?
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

### Q3. How does GitOps support DevSecOps "Shift Left" practices?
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

### Q4. What is a key difference between Configuration as Code (CaC) and Infrastructure as Code (IaC)?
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

### Q5. In a DevSecOps GitOps pipeline, who or what holds write access to the production environment's Git branch?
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

### Q6. A security auditor is reviewing a new GitOps implementation and asks: "If our CI runner gets hacked, how does GitOps protect our production Kubernetes cluster from unauthorized access?" What is the correct response?
* A) The cluster's firewall automatically blocks the CI runner's IP address.
* B) The CI runner only has write access to the Git repository, not access credentials (like kubeconfig tokens) to the production cluster.
* C) GitOps automatically generates a new root password for the cluster every hour.
* D) Reconcilers run a decryption algorithm that makes hacked containers fail to run.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** In GitOps, the CI runner has **zero credentials** for the target cluster. It only has access to write manifests to Git. Therefore, if the CI runner is compromised, the attacker cannot access the cluster directly. They can only try to write files to Git, which can be mitigated via Git PR approval and branch protection rules.
</details>

---

### Q7. A developer wants to run a static code scanner to check that no Kubernetes containers are running in privileged mode. At what stage of the GitOps pipeline should this scanner be run to maximize DevSecOps efficiency?
* A) Inside the Kubernetes cluster, after the pod starts running.
* B) As a pre-receive hook or pull-request check in the Git repository before changes are merged.
* C) On the reconciler's local config files.
* D) After a rollback has been initiated.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: B**
* **Rationale:** Running static security checks on the declarative configuration files during the Git pull-request phase allows teams to identify and block security violations before they ever reach the live cluster. This is the definition of "Shifting Left" in DevSecOps.
</details>

---

### Q8. In a GitOps workflow, which of the following is considered a Continuous Integration (CI) task?
* A) Reconciling a deployment that has drifted in production.
* B) Pruning resources that were deleted from the config repo.
* C) Building a container image from source code and pushing it to a registry.
* D) Running an active self-healing check on a web server pod.

<details>
<summary><b>Click to reveal Answer & Explanation</b></summary>

**Correct Answer: C**
* **Rationale:** Continuous Integration focuses on the build, test, and packaging phases (compiling code, running unit tests, building Docker images, and publishing them). CD and reconciliation handle cluster deployment and runtime observation.
</details>
