# CGOA 1-Day Express Pass Plan (For Experienced Engineers)

Since you already have hands-on experience and understand GitOps terminology, your main goal is to **calibrate your knowledge to the specific OpenGitOps standards** and **avoid test-trap questions**.

Follow this **2.5-hour express checklist** today to secure a pass tomorrow.

---

## 🕒 Express Timeline (Total: 150 Minutes)

```
[30 Mins: Gotchas & Tips] ➔ [30 Mins: Tool Architectures] ➔ [90 Mins: Speed Mock Exams]
```

### 🎯 Step 1: Master the Exam Trap Gotchas (30 Minutes)
Even with experience, developers fail because they choose answers that sound like "good DevOps" but violate formal GitOps principles.
* **Action:** Read the **[Exam Details & Strategies Guide](file:///Users/mr.ak/Documents/projects/gitops_certification/exam_details.md)**.
* **Key Focus Areas:**
  * **The "Pull-Only" Rule:** Eliminate any answer that pushes code to the cluster from a CI server (e.g., Jenkins or GitHub Actions running `kubectl apply` using secret keys).
  * **Rollbacks:** Must *always* originate in Git (reverting a commit). Reject answers suggesting `kubectl rollout undo` or live editing.
  * **Pruning:** Understand that deleting a manifest in Git requires the agent to prune (delete) the resource in the cluster to prevent drift.
  * **Principles over Tech:** Remember that Git is *not* the only allowed State Store (OCI registries or S3 versioned buckets are also valid).

---

### ⚙️ Step 2: Argo CD vs. Flux CD Architecture Review (30 Minutes)
Experienced engineers often know one tool (usually Argo CD) but not the other (Flux CD). The exam tests both.
* **Action:** Read **[Domain 5: Tooling Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/5_tooling.md)** and **[Domain 4: Patterns Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/4_gitops_patterns.md)**.
* **Key Focus Areas:**
  * **Flux Controllers:** Memorize exactly what each Flux controller does:
    * `source-controller`: Downloads files from Git/Helm/OCI/S3.
    * `kustomize-controller`: Applies Kustomize files or raw YAML manifests.
    * `helm-controller`: Installs and upgrades Helm Charts.
    * `notification-controller`: Handles incoming webhooks and outgoing Slack alerts.
    * `image-automation-controller`: Watches OCI registries and automatically commits new tag edits back to Git.
  * **Argo CD Project Rules:** Know that an `AppProject` CRD groups applications and defines security restrictions (such as destination namespaces or blocked resource kinds).
  * **Topologies:** Differentiate In-Cluster reconciliation (most secure, local keys) from Hub-and-Spoke (central management, keys stored in hub).

---

### ✍️ Step 3: Speed-Run Mock Exams (90 Minutes)
Practice is the best way to verify your readiness. Run through three mock exams.
* **Action:** Complete these three practice tests. Answer them in your head, then check the Answer Key at the end of the files:
  1. **[Practice Exam 1](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_1.md)** (30 Questions)
  2. **[Practice Exam 3](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_3.md)** (30 Questions)
  3. **[Practice Exam 5](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_5.md)** (30 Questions)
* **Goal:** If you score **80% or higher** on these, you are ready to pass. Focus only on reviewing the rationales of the questions you get wrong.

---

## 💡 Quick Recall for Tomorrow Morning
1. **The 4 Principles:** Declarative, Versioned & Immutable, Pulled Automatically, Continuously Reconciled.
2. **GitOps CD separates from CI:** CI builds and writes to Git; CD (in-cluster agent) pulls and reconciles.
3. **Drift Detection:** Desired State (Git) $\neq$ Actual State (Cluster).
4. **Webhooks:** Do not violate pull-based GitOps; they are just wake-up alarms telling the agent to pull now.
