# Domain 3: Related Practices (16% of Exam)

This domain tests your ability to explain how GitOps relates to, differs from, and enhances existing software engineering and systems administration practices.

---

## 💻 Configuration as Code (CaC) vs. Infrastructure as Code (IaC)

Both CaC and IaC are critical precursors to GitOps, but they target different layers of the stack.

```mermaid
graph TD
    subgraph IaC [Infrastructure as Code]
        A[Virtual Machines]
        B[Networks / VPCs]
        C[Databases / RDS]
        D[Kubernetes Clusters]
    end
    subgraph CaC [Configuration as Code]
        E[App Environment Variables]
        F[ConfigMaps / Secrets]
        G[Feature Flags]
        H[Resource Limits]
    end
```

### 1. Infrastructure as Code (IaC)
* **Definition:** Managing and provisioning infrastructure through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools.
* **Common Tools:** Terraform, OpenTofu, Ansible, Pulumi, CloudFormation.
* **GitOps Relationship:** Traditional IaC is **push-based** (e.g. running `terraform apply` from a local machine or a CI runner). GitOps extends IaC by introducing a **pull-based reconciler** (e.g., using Crossplane or the Terraform Controller in Kubernetes) that continuously reconciles the declared infrastructure state.

### 2. Configuration as Code (CaC)
* **Definition:** Defining application-level settings, parameters, and environment-specific values in configuration files managed by version control.
* **Common Tools:** Helm values, Kustomize overlays, Spring Cloud Config, ConfigMaps.
* **GitOps Relationship:** GitOps relies on CaC. In a GitOps workflow, you split the application source code from its configuration. This ensures that application configs can be modified, audited, and reconciled independently of rebuilding the container image.

---

## 🤝 DevOps and DevSecOps

GitOps is not a replacement for DevOps; it is a **highly opinionated, concrete implementation** of DevOps and DevSecOps philosophies.

### 1. DevOps Alignment
* **Shared Responsibility:** Git Pull Requests (PRs) serve as the collaborative space where developers and platform engineers review system changes.
* **Feedback Loops:** Reconciler status metrics close the feedback loop, showing teams if their deployments succeeded.
* **Automated Rollbacks:** Reduces MTTR (Mean Time to Resolution) when incidents occur by simplifying recovery to a single git revert.

### 2. DevSecOps & Security Benefits (Highly Tested!)
* **Least Privilege (No Cluster Access for Developers/CI):** 
  * In traditional CI/CD, the CI runner needs administrative access keys to the Kubernetes cluster to push deployments. If the CI system is compromised, the cluster is compromised.
  * In GitOps, the CI runner has **zero** cluster credentials. It only needs write access to the Git repository (State Store). The cluster reconciler pulls changes.
* **Audit and Compliance:** Git commits are immutable and cryptographically traceable (GPG-signed). This provides an automatic audit trail of every change to the cluster.
* **Shift Left Policy Enforcement:** Security teams can run static analysis checks (e.g. Checkov, Kubeval, Trivy, OPA/Rego) on the YAML files *before* they are merged into the main Git branch, blocking insecure configurations from ever entering the cluster.

---

## 🔄 CI vs. CD: The GitOps Decoupling

One of the most important concepts to understand for the CGOA exam is how GitOps strictly **decouples** Continuous Integration (CI) from Continuous Delivery/Deployment (CD).

```
+------------------+     +-------------------+     +------------------+
|                  |     |                   |     |                  |
| 1. Code Commit   |---->| 2. CI Pipeline    |---->| 3. Push Image    |
|                  |     | (Build, Test, Lnt)|     | to Registry      |
+------------------+     +-------------------+     +------------------+
                                                            |
                                                            v
+------------------+     +-------------------+     +------------------+
|                  |     |                   |     |                  |
| 6. Pull Agent    |<----| 5. Update Git     |<----| 4. CI Updates    |
| (Reconciler/CD)  |     | Manifests         |     | Manifest Tag     |
+------------------+     +-------------------+     +------------------+
        |
        v
+------------------+
| 7. Apply to      |
| Live Cluster     |
+------------------+
```

### 1. Continuous Integration (CI)
* **Scope:** Application compilation, unit testing, security scanning, packaging (building a Docker image), and publishing (pushing the image to an OCI registry).
* **GitOps Boundary:** CI **ends** when the build artifact is published and the Git desired state repository is updated with the new image tag. **CI does not touch the cluster.**

### 2. Continuous Delivery/Deployment (CD)
* **Scope:** Taking the packaged artifacts and deploying them to target environments.
* **GitOps Boundary:** CD is handled entirely by the **in-cluster reconciler**. It monitors the Git repository or registry for changes and reconciles the state of the cluster. CD is a pull-based, continuous operation.

---

## 🎯 Exam Comparison Matrix

| Practice | Primary Focus | GitOps Dependency / Relationship |
| :--- | :--- | :--- |
| **IaC** | Infrastructure resources (VMs, VPCs, DBs) | GitOps provides automated reconciliation of IaC declarations (e.g., using Crossplane). |
| **CaC** | Application parameters (ConfigMaps, Ports) | Reconciled via GitOps to separate app logic from configuration. |
| **DevSecOps** | Security automation and least privilege | GitOps secures clusters by keeping credentials inside the firewall and audit trails in Git. |
| **CI** | Build, Test, Package | Decoupled; only updates the State Store. |
| **CD** | Deploy, Observe, Reconcile | GitOps *is* the modern CD engine (pull-based, continuous drift correction). |
