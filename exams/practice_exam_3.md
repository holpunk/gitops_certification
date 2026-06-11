# CGOA Practice Exam 3

This exam simulates the Certified GitOps Associate (CGOA) test structure with **30 questions** distributed across the five syllabus domains matching their official weightings. 

Answer the questions first, then scroll to the end of the file to check the **Answer Key & Rationales** section.

---

## 📘 Domain 1: GitOps Terminology (Questions 1 - 6)

### Q1. When an agent updates a target system's resources to match the State Store, what process is occurring?
* A) Drift Triggering
* B) State Reconciliation
* C) Git Push Automation
* D) Observability Scrape

---

### Q2. A platform engineer modifies a deployment YAML file in Git, changing the CPU limit from 500m to 1000m. What does the change in the Git repository represent?
* A) An update to the Desired State
* B) An update to the Actual State
* C) A State Drift incident
* D) A Feedback Loop response

---

### Q3. If a Kubernetes service fails to run because a configuration typo points to a non-existent port, but the reconciler applied the configuration successfully, how are the sync and health states categorized?
* A) Out of Sync and Healthy
* B) Synced and Degraded (or Unhealthy)
* C) Out of Sync and Degraded
* D) Synced and Healthy

---

### Q4. What does the "State Store" provide in a GitOps architecture?
* A) The runtime compute nodes for applications.
* B) A versioned, immutable storage repository hosting declarative configurations.
* C) A key-value database for tracking container network traffic.
* D) The compile pipeline for application binaries.

---

### Q5. A company sets up Grafana dashboards displaying how long it takes for a Git commit to apply to their clusters. What GitOps concept does this data dashboard close?
* A) The State Store
* B) The Feedback Loop
* C) State Drift Identification
* D) Rollback Logic

---

### Q6. What term describes the mismatch when actual cluster resources differ from their desired settings in version control?
* A) Reconciliation
* B) State Drift
* C) Progressive Delivery
* D) Git Rollout

---

## 📙 Domain 2: GitOps Principles (Questions 7 - 15)

### Q7. Which of the following conforms to the "Declarative Description" principle?
* A) A script containing a sequence of `kubectl create namespace` commands.
* B) A YAML file defining a namespace resource in detail.
* C) A set of Docker CLI instructions.
* D) An interactive cloud console menu.

---

### Q8. Why does GitOps require that the State Store be "Immutable"?
* A) To prevent developers from writing code.
* B) To ensure configuration history is unalterable, enabling reliable rollbacks and auditing.
* C) To speed up the target server memory.
* D) To force the cluster to run without database backends.

---

### Q9. Under GitOps principles, what is the trigger for the reconciler to synchronize changes?
* A) A manual ssh login by the administrator.
* B) The agent automatically pulling configurations from the State Store.
* C) An application container crashing.
* D) A change in database schemas.

---

### Q10. An engineer modifies a live Kubernetes deployment's replica count via CLI. A few minutes later, the replica count is restored to its original value. Which principle is active here?
* A) Declarative Description
* B) Versioned and Immutable
* C) Pulled Automatically
* D) Continuously Reconciled

---

### Q11. If a CI pipeline pushes a new container image tag to a registry, but the configuration repo is not updated, why does the new version not deploy?
* A) The target cluster has no internet access.
* B) The desired state in the State Store has not changed.
* C) Container registries violate the "Pulled Automatically" principle.
* D) The cluster API blocks container registries.

---

### Q12. Which of the following state stores does NOT meet the versioning requirement of GitOps?
* A) A GitHub repository.
* B) An AWS S3 bucket with versioning enabled.
* C) A shared NFS folder without history tracking.
* D) An OCI container registry.

---

### Q13. What security control is enabled by the "Pulled Automatically" principle?
* A) It allows the cluster to bypass TLS certificates.
* B) It allows the cluster to run without firewalls.
* C) It prevents the need to pass target cluster write credentials to external pipelines.
* D) It encrypts developer laptops.

---

### Q14. Under the "Continuously Reconciled" principle, how does the agent respond when a resource is deleted from the live cluster?
* A) It deletes the file from Git.
* B) It alerts the developer but does not recreate it.
* C) It detects the difference and automatically regenerates the resource in the cluster.
* D) It shuts down the Kubernetes API server.

---

### Q15. If your desired state describes a deployment with 4 replicas, but the cluster shows only 2 running pods due to lack of cluster node capacity, what is the state of the GitOps synchronization?
* A) Synced, but the live resource is degraded/unhealthy.
* B) Out of Sync, because the pod counts differ.
* C) In reconciled state.
* D) Git store has drifted.

---

## 📗 Domain 3: Related Practices (Questions 16 - 20)

### Q16. What is the relation between GitOps and Infrastructure as Code (IaC)?
* A) GitOps replaces IaC completely.
* B) GitOps extends IaC by adding a pull-based, continuous reconciliation engine to manage the declared infrastructure resources.
* C) IaC is imperative, while GitOps is declarative.
* D) GitOps is only used for databases, while IaC is used for networks.

---

### Q17. In a GitOps DevSecOps model, what is the role of pull request approvals?
* A) They compile the Docker image.
* B) They act as the governance and security gate where configurations are reviewed before deployment.
* C) They run network performance tests.
* D) They change developer local system permissions.

---

### Q18. Why does GitOps decrease the MTTR (Mean Time to Resolution) during a production incident?
* A) It automatically updates documentation.
* B) It allows operators to restore the system to a previous stable state by reverting a commit in Git.
* C) It shuts down failing nodes.
* D) It compiles code faster.

---

### Q19. Which phase of a deployment pipeline is managed by Continuous Integration (CI) in a GitOps architecture?
* A) Scanning running pods for security threats.
* B) Building, testing, and packaging code, and committing manifest modifications to Git.
* C) Reconciling drift.
* D) Allocating cluster node networks.

---

### Q20. What is a key difference between Configuration as Code (CaC) and Infrastructure as Code (IaC)?
* A) IaC deals with application-level parameters like environment variables, while CaC manages networking.
* B) IaC focuses on provisioning systems and infrastructure resources, while CaC focuses on application-level configurations and settings.
* C) CaC requires Git, while IaC is only done via command-line arguments.
* D) There is no difference.

---

## 📕 Domain 4: GitOps Patterns (Questions 21 - 26)

### Q21. In a multi-repo pattern, what represents the "manifest repository"?
* A) The repository containing application source code (Java/Go).
* B) The repository containing declarative environment configs (YAML/Helm charts) representing the desired state of the target system.
* C) The repository containing compiler logs.
* D) The database backup folder.

---

### Q22. What characterizes the "In-Cluster Reconciler" architecture pattern?
* A) The reconciler runs outside the Kubernetes cluster on a dedicated server.
* B) The reconciler runs inside the same cluster that it configures, keeping credentials local.
* C) Reconcilers run only on developer workstations.
* D) The reconciler resides inside the GitHub Actions runner.

---

### Q23. A team wants to implement Canary rollouts but does not want to manually adjust traffic. What tooling combination supports this under progressive delivery patterns?
* A) Argo CD and a manual script.
* B) Argo CD paired with Argo Rollouts or Flux paired with Flagger, monitoring metrics (Prometheus) to automate traffic shifting and rollback decisions.
* C) Jenkins and Docker CLI.
* D) Git and an NFS share.

---

### Q24. What is the benefit of using Git webhooks in a GitOps setup?
* A) They compile the application docker images.
* B) They notify the reconciler agent of commits, reducing the latency to apply changes to near-instant.
* C) They act as the primary database storage.
* D) They authenticate developers at login.

---

### Q25. Which pattern is defined by keeping a central management hub that connects to multiple target spoke clusters to apply configurations?
* A) In-Cluster Reconciler
* B) Hub-and-Spoke (or External Reconciler)
* C) Monolithic database layout
* D) Direct CI Push

---

### Q26. What occurs during a "Prune" event in a reconciliation loop?
* A) The agent deletes the Git history.
* B) The agent deletes resources in the live cluster that are no longer declared in the desired state store.
* C) The agent compresses application logs.
* D) The database is rebooted.

---

## 📓 Domain 5: Tooling (Questions 27 - 30)

### Q27. In the Flux CD architecture, which controller applies Kustomize overlays or raw YAML manifests to the cluster?
* A) source-controller
* B) kustomize-controller
* C) helm-controller
* D) image-reflector-controller

---

### Q28. Which component is template-free and built directly into `kubectl`?
* A) Helm
* B) Kustomize
* C) Jenkins
* D) Argo CD

---

### Q29. What is the role of an `Application` CRD in Argo CD?
* A) It registers developers on the system.
* B) It links a source repository containing manifests to a destination cluster and namespace, defining the sync policy.
* C) It compiles Java source code.
* D) It acts as a database firewall.

---

### Q30. In GitOps observability, what is represented by the `gitops_sync_status` metric?
* A) The number of lines of code in the Git repo.
* B) A telemetry indicator showing if the live cluster state is in sync, progressing, or degraded relative to Git.
* C) The CPU usage of the Git server.
* D) The network port speed of the load balancer.

---
---

# 🔑 Answer Key & Rationales

<details>
<summary><b>Q1 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** State Reconciliation is the active alignment process where the reconciler updates cluster resources to match the desired state described in Git.
</details>

<details>
<summary><b>Q2 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** The version-controlled files in the Git repo represent the Desired State. Modifying these files updates the system's target desired state.
</details>

<details>
<summary><b>Q3 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The system configuration is in sync with Git (Desired State == Declared State in cluster), but the runtime resource is failing health checks (Unhealthy/Degraded).
</details>

<details>
<summary><b>Q4 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The State Store (Git, OCI registry, S3 bucket) holds the declarative configurations representing the desired state.
</details>

<details>
<summary><b>Q5 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Observability dashboards showing sync times, drift alerts, and reconciliation statistics are key components of the Feedback Loop.
</details>

<details>
<summary><b>Q6 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** State Drift is the divergence between desired state and actual system state.
</details>

<details>
<summary><b>Q7 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** A YAML file declares the target resource, not the sequence of API commands to make it, satisfying the Declarative Description principle.
</details>

<details>
<summary><b>Q8 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Immutability guarantees that history is preserved and past configuration states remain consistent, enabling secure rollbacks.
</details>

<details>
<summary><b>Q9 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The "Pulled Automatically" principle dictates that software agents pull the configurations from the State Store automatically.
</details>

<details>
<summary><b>Q10 Answer</b></summary>

**Correct Answer: D**
* **Rationale:** Continuously Reconciled dictates that software agents constantly observe the system and correct drift back to the desired state.
</details>

<details>
<summary><b>Q11 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** GitOps systems deploy based on desired state changes in the State Store. Pushing a Docker image updates the registry, but the configuration manifests must reference it in the State Store to trigger a sync.
</details>

<details>
<summary><b>Q12 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** A folder without history tracking violates the "Versioned and Immutable" principle since past configurations are overwritten and lost.
</details>

<details>
<summary><b>Q13 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** By pulling manifests from within the cluster, credentials remain local, eliminating external exposure risks.
</details>

<details>
<summary><b>Q14 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** Continuous reconciliation dictates that the agent corrects drift, which includes recreating missing declared resources.
</details>

<details>
<summary><b>Q15 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** The reconciler applied the configuration successfully (Synced), but the physical infrastructure lacks the capacity to run all pods (Degraded/Unhealthy).
</details>

<details>
<summary><b>Q16 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** GitOps applies its core principles (pull-based, continuously reconciled) to IaC declarations, using controllers to maintain infrastructure state.
</details>

<details>
<summary><b>Q17 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** PR approvals serve as a review mechanism where security, operations, and leads approve changes before they merge and synchronize to target systems.
</details>

<details>
<summary><b>Q18 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Reverting the commit in Git triggers the reconciler to restore the previous stable configuration, accelerating recovery.
</details>

<details>
<summary><b>Q19 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** CI focuses on code build, testing, packaging, and updating configuration definitions in the State Store.
</details>

<details>
<summary><b>Q20 Answer</b></summary>

**Correct Answer: A**
* **Rationale:** CaC ensures all configuration values are version-controlled, traceable, and audited.
</details>

<details>
<summary><b>Q21 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Splitting repositories separates access rights (RBAC) and limits blast radiuses, allowing developers to manage application settings without altering core cluster infrastructure configurations.
</details>

<details>
<summary><b>Q22 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Self-healing means the agent continuously aligns the live cluster state with the declared desired state, correcting manual ad-hoc overrides.
</details>

<details>
<summary><b>Q23 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** In-Cluster reconcilers isolate access. Compromising one cluster does not compromise others, unlike central hub architectures which store keys for all managed clusters.
</details>

<details>
<summary><b>Q24 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Blue/Green maintains two separate versions, switching routing completely once the staged environment is verified.
</details>

<details>
<summary><b>Q25 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Since Git is the source of truth, routing configurations must be defined declaratively in Git and synchronized by the agent.
</details>

<details>
<summary><b>Q26 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Event-Driven Pull allows immediate reconciliation via webhook notifications while retaining secure, pull-based agent boundaries.
</details>

<details>
<summary><b>Q27 Answer</b></summary>

**Correct Answer: C**
* **Rationale:** The `source-controller` downloads code from Git/Helm/OCI/S3 sources, exposing them as cluster-local artifacts.
</details>

<details>
<summary><b>Q28 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Helm packages manifests as Charts, substituting template placeholders with parameter values defined in `values.yaml` files.
</details>

<details>
<summary><b>Q29 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** The `Application` resource defines where manifests are pulled from (source Git/OCI), where they deploy (destination cluster/namespace), and the sync behavior (auto-sync, self-heal, prune).
</details>

<details>
<summary><b>Q30 Answer</b></summary>

**Correct Answer: B**
* **Rationale:** Prometheus scrapes HTTP metrics endpoints exposed by controllers to capture deployment statistics and feed dashboards/alert channels.
</details>
