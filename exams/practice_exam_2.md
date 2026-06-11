# CGOA Practice Exam 2

This exam simulates the Certified GitOps Associate (CGOA) test structure with **30 questions** distributed across the five syllabus domains matching their official weightings. 

Answer the questions first, then scroll to the end of the file to check the **Answer Key & Rationales** section.

---

## 📘 Domain 1: GitOps Terminology (Questions 1 - 6)

### Q1. Which term describes the process of altering the actual live state of a system to resolve differences from its declared desired state?
* A) Drift Identification
* B) State Reconciliation
* C) Git Log Revert
* D) Feedback Webhook

---

### Q2. A developer deletes a ConfigMap manifest from the Git environment repository, but the ConfigMap remains active inside the target Kubernetes namespace. What does this indicate?
* A) Pruning is disabled in the reconciler sync policy.
* B) The desired state has not been updated.
* C) The cluster API has crashed.
* D) Immutability was breached in Git.

---

### Q3. Which of the following states is defined as the current runtime state of the resources running inside a managed Kubernetes cluster?
* A) Desired State
* B) Declared State
* C) Actual State (or Live State)
* D) Reconciled State

---

### Q4. An operations team sets up alerts that message Slack whenever Argo CD fails to connect to GitHub. Which terminology concept does this alert channel represent?
* A) State Store
* B) Desired State
* C) Feedback Loop
* D) Rollback Path

---

### Q5. A system is described as having "automatic drift correction." What does this imply?
* A) Developers do not need to use Git.
* B) The reconciler automatically overwrites unauthorized manual changes in the cluster to restore the desired state.
* C) The cluster automatically commits manual changes back to Git.
* D) The cluster API rotates its security keys automatically.

---

### Q6. If a GitOps system does not have version control, which term's requirement is violated?
* A) State Store
* B) Actual State
* C) Feedback Loop
* D) Declarative Description

---

## 📙 Domain 2: GitOps Principles (Questions 7 - 15)

### Q7. If you use `kubectl apply -f manifest.yaml` from your local command line to deploy an application, why does this violate GitOps principles?
* A) It is not automated or pulled by an in-cluster agent.
* B) The configuration file is in YAML format.
* C) It requires an internet connection.
* D) The manifest describes the desired state.

---

### Q8. What is the main benefit of the "Versioned and Immutable" principle during a post-incident review?
* A) It allows developers to delete old code.
* B) It provides an exact, unalterable historical timeline of all system configuration changes.
* C) It speeds up the database queries.
* D) It allows the cluster to run without liveness probes.

---

### Q9. A team commits changes to Git but notices the cluster does not sync because the reconciler agent container has crashed. Which principle is currently inactive?
* A) Declarative Description
* B) Versioned and Immutable
* C) Pulled Automatically
* D) Continuously Reconciled

---

### Q10. Which statement aligns with the "Versioned and Immutable" principle of OpenGitOps?
* A) We can edit Git tags at any time to modify releases.
* B) The history of configurations must be preserved, and past releases must be unchangeable.
* C) The target cluster's live pods must never be restarted.
* D) Only code files are versioned; configuration YAML files are excluded.

---

### Q11. Why does GitOps exclude imperative shell commands (like `run container`) from configuration templates?
* A) Shell commands are too fast.
* B) They specify *how* to transition states rather than declaring *what* the target state must be, making drift detection impossible.
* C) Shell commands cannot be read by developers.
* D) Git is unable to store text files containing shell scripts.

---

### Q12. In a secure GitOps setup, which component has the authorization to apply changes directly to the Kubernetes API?
* A) The developer's personal laptop
* B) The external GitHub Actions runner
* C) The in-cluster reconciler agent
* D) The public Docker registry

---

### Q13. What happens if a resource is modified in the live cluster via an ad-hoc CLI command, but the GitOps agent has "Self-Healing" disabled?
* A) The agent will automatically commit the change to Git.
* B) The system remains in a drifted state until a manual sync or next commit occurs.
* C) The cluster will automatically reboot.
* D) The Git repository will lock down.

---

### Q14. Under the "Declarative Description" principle, what must the State Store represent?
* A) A historical log of database transactions.
* B) The entire target system's desired configuration state.
* C) The source code of the build compiler.
* D) The email addresses of the administrators.

---

### Q15. If a developer uses Git to commit an updated deployment file, but the agent fails to pull it because the Git server is offline, which principle's implementation is blocked?
* A) Declarative Description
* B) Pulled Automatically
* C) Actual State Storage
* D) Manual Reconciliation

---

## 📗 Domain 3: Related Practices (Questions 16 - 20)

### Q16. How does GitOps separate duties (SoD) between developers and operators?
* A) Developers write code, and operators manually run deployments.
* B) Developers commit code, which triggers CI to build artifacts; operators review and approve Pull Requests to merge manifests into production branches.
* C) Developers are blocked from using Git.
* D) Operators are responsible for compiling the Java code.

---

### Q17. In a GitOps workflow, where is Policy as Code (e.g. validating resources against security standards) evaluated?
* A) Post-deployment, in cluster audit logs.
* B) During the Git PR review pipeline, before merging config changes.
* C) Manually on a developer's workstation.
* D) In the Docker container registry.

---

### Q18. Why does GitOps enhance DevOps feedback loops compared to classic CI-driven deployments?
* A) It provides real-time visibility into whether live resources match Git declarations.
* B) It automatically fixes bugs in the application source code.
* C) It runs tests faster.
* D) It allows the cluster to bypass Docker registries.

---

### Q19. Which statement is correct regarding Configuration as Code (CaC) in a GitOps architecture?
* A) CaC means application parameters are hardcoded into container images.
* B) CaC separates environmental parameters (like ports, domain selectors) into Git manifests, managing them separately from code binaries.
* C) CaC only applies to virtual machine bios settings.
* D) CaC bypasses version control.

---

### Q20. What is a core tenet of DevOps that GitOps implements in a highly opinionated manner?
* A) Infrastructure automation and treating everything as code.
* B) Manual approval logs.
* C) Disabling container orchestrators.
* D) Using a single server for all operations.

---

## 📕 Domain 4: GitOps Patterns (Questions 21 - 26)

### Q21. In a multi-repo GitOps pattern, why do teams maintain separate repositories for application code and environment configurations?
* A) Git does not support multi-folder repositories.
* B) To allow developers to deploy to production without approval.
* C) To avoid infinite build loops and restrict production configuration access to authorized operators.
* D) To satisfy container registry requirements.

---

### Q22. An engineer is configuring GitOps for a Kubernetes cluster and wants the sync to occur immediately when changes are committed to Git. What pattern should they implement?
* A) Decreasing the agent polling interval to 1 second.
* B) Setting up Git webhooks to send sync notifications to the reconciler.
* C) Switching the reconciler to a push-based runner.
* D) Adding resources directly inside the etcd database.

---

### Q23. What is the security advantage of the "In-Cluster Reconciler" pattern over the "Hub-and-Spoke" pattern?
* A) In-Cluster reconcilers do not require access to Git.
* B) No credentials to access the cluster API need to be stored outside of the cluster boundary.
* C) It runs without using Kubernetes namespaces.
* D) It allows the cluster to bypass the container registry.

---

### Q24. A team uses Blue/Green deployments under GitOps. How is the routing switch from Blue to Green triggered?
* A) By executing a routing script from a developer laptop.
* B) By modifying and committing the ingress or service router YAML manifest in Git.
* C) By restarting the target load balancer.
* D) By deleting the Blue pods.

---

### Q25. Which deployment pattern routes traffic to a new version based on user headers or geography, separate from infrastructure metrics?
* A) Blue/Green Deployment
* B) Canary Deployment
* C) A/B Testing (or Feature Flagging)
* D) Rolling Update

---

### Q26. What does "Progressive Delivery" automate in a GitOps pipeline?
* A) The compilation of container images.
* B) The incremental rollout of traffic to a new version, monitoring of telemetry metrics, and automatic rollbacks if metrics degrade.
* C) The archiving of old Git repositories.
* D) The rotation of cluster encryption secrets.

---

## 📓 Domain 5: Tooling (Questions 27 - 30)

### Q27. Which of the following describes Kustomize's templating approach?
* A) It utilizes variables and interpolation templates (`{{ .Values }}`).
* B) It is template-free, utilizing overlays and patches on top of base configurations.
* C) It runs bash scripts inside the container to build YAML.
* D) It writes configuration state directly to etcd.

---

### Q28. Which Flux controller is responsible for reconciling resources defined by Kustomize files or raw YAML files?
* A) source-controller
* B) kustomize-controller
* C) helm-controller
* D) notification-controller

---

### Q29. What is a key feature of Argo CD's application management?
* A) It compiles application code inside the cluster.
* B) It provides a rich Web UI to visualize application sync status, drift, and relationship hierarchies.
* C) It replaces the Kubernetes API server.
* D) It runs only on virtual machines without container support.

---

### Q30. In GitOps tooling, what represents the role of an OCI Registry as a State Store?
* A) Storing docker images only.
* B) Storing versioned Helm charts or Kustomize manifests packaged as OCI artifacts.
* C) Storing the database backups.
* D) Running the reconciler loop inside its registry server.

---
---

# 🔑 Answer Key & Rationales

<details>
<summary><b>Q1 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** State Reconciliation is the operational phase where the reconciler acts upon detected drift to align the live cluster state with the declared target configuration.
</details>

<details>
<summary><b>Q2 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** Pruning is the garbage collection process that deletes cluster resources that are no longer declared in the desired state store. If a file is deleted from Git but remains in the cluster, pruning is likely turned off.
</details>

<details>
<summary><b>Q3 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** The Actual/Live State is the real-time configuration of the systems running in the target environment.
</details>

<details>
<summary><b>Q4 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** Sending operational alerts, status, and connection health metrics to operators represents the Feedback Loop.
</details>

<details>
<summary><b>Q5 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Automatic drift correction (or self-healing) means the reconciler fixes cluster resources in real time to match Git, reverting any manual ad-hoc modifications.
</details>

<details>
<summary><b>Q6 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** By definition, a GitOps State Store *must* be versioned and immutable. Lacking version control means it is not a valid State Store.
</details>

<details>
<summary><b>Q7 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** Direct manual interventions bypass the version-controlled State Store and violate the "Pulled Automatically" and "Continuously Reconciled" principles.
</details>

<details>
<summary><b>Q8 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Since all changes require a version/commit, you have a complete audit log of what was configured, when, and by whom.
</details>

<details>
<summary><b>Q9 Answer</b></summary>

**Correct Answer: D**
* **Rationale:** Continuous reconciliation requires an active software agent running to align the actual and desired states. If the agent crashes, reconciliation stops.
</details>

<details>
<summary><b>Q10 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Immutability dictates that once a version of desired state is written, it cannot be modified. Changes require creating a new commit/version.
</details>

<details>
<summary><b>Q11 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Imperative steps don't represent a static desired state, preventing a reconciler from performing mathematical comparisons against the live state.
</details>

<details>
<summary><b>Q12 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** GitOps mandates a pull-based agent running inside the cluster boundary. Only this agent needs authorization to call Kubernetes API resources.
</details>

<details>
<summary><b>Q13 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** If self-healing is disabled, the agent detects drift but does not overwrite it automatically. The drift remains until a trigger forces a reconciliation.
</details>

<details>
<summary><b>Q14 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The State Store must contain the declarative files defining the system configurations and topology.
</details>

<details>
<summary><b>Q15 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The agent cannot execute "Pulled Automatically" if the source State Store is unreachable, causing sync processes to stall.
</details>

<details>
<summary><b>Q16 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** By using Git Pull Requests as the control mechanism, teams can implement reviews, approvals, and checks before configurations deploy.
</details>

<details>
<summary><b>Q17 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Running policy checks during the Git commit/PR pipeline is the most secure way to catch violations before resources are deployed to target clusters.
</details>

<details>
<summary><b>Q18 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** GitOps continuously monitors states, allowing the system to immediately report drift or health issues back to developers.
</details>

<details>
<summary><b>Q19 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** CaC ensures application-level parameters are defined declaratively in version control separate from the source code, enabling configuration updates without code rebuilds.
</details>

<details>
<summary><b>Q20 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** DevOps advocates for automation and treating infrastructure/configurations as code. GitOps realizes this by mandating that versioned Git files serve as the target system source of truth.
</details>

<details>
<summary><b>Q21 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** Separate repos prevent automated CI tag updates from triggering code compilation loops and provide clean security separation between app developers and release operators.
</details>

<details>
<summary><b>Q22 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Webhook events allow the reconciler to fetch updates immediately on commit, bypassing standard polling delays.
</details>

<details>
<summary><b>Q23 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Since the reconciler runs inside the target cluster, all credentials remain local, eliminating the risk of a central hub compromise leaking keys to multiple clusters.
</details>

<details>
<summary><b>Q24 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** In GitOps, all actions must be triggered via the State Store. Changing traffic routing requires committing a change to the configuration files (e.g. changing service label selectors).
</details>

<details>
<summary><b>Q25 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** A/B testing or feature flags expose versions to specific user segments based on application logic or headers, rather than standard fractional traffic splitting.
</details>

<details>
<summary><b>Q26 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Progressive delivery is an extension of CD that automates canary or blue/green rollouts by validating live metrics and self-healing rollbacks.
</details>

<details>
<summary><b>Q27 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Kustomize is template-free, executing overlays to patch standard declarative Kubernetes manifests.
</details>

<details>
<summary><b>Q28 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The `kustomize-controller` is responsible for applying raw manifests and Kustomize overlays fetched by the `source-controller`.
</details>

<details>
<summary><b>Q29 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Argo CD provides a powerful dashboard highlighting resources, health, drift, and relationship links.
</details>

<details>
<summary><b>Q30 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Modern GitOps engines can pull packaged manifests (like Helm charts) directly from OCI registries, which act as versioned, immutable State Stores.
</details>
