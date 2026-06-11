# CGOA 7-Day Pass & Study Plan

This study plan is designed to help you prepare for and pass the **Certified GitOps Associate (CGOA)** exam in **7 days**, dedicating approximately **1 hour per day**.

---

## 📅 Day-by-Day Study Schedule

```mermaid
gantt
    title CGOA 7-Day Study Schedule
    dateFormat  D
    axisFormat Day %d
    section Study Guides
    Day 1: Terminology (Domain 1)       :active, d1, 1, 1d
    Day 2: Principles (Domain 2)        :active, d2, after d1, 1d
    Day 3: Related Practices (Domain 3) :active, d3, after d2, 1d
    Day 4: GitOps Patterns (Domain 4)   :active, d4, after d3, 1d
    Day 5: Tooling & Engines (Domain 5) :active, d5, after d4, 1d
    section Assessment
    Day 6: Practice Exams 1 - 3         :crit, ex1, after d5, 1d
    Day 7: Practice Exams 4 & 5 + Review:crit, ex2, after ex1, 1d
```

### 📆 Day 1: GitOps Terminology (20% Weight)
* **Topic Focus:** Understanding the basic vocabulary of GitOps.
* **Tasks:**
  1. Read the **[Domain 1: Terminology Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/1_gitops_terminology.md)** in detail.
  2. Memorize the difference between Desired State, Actual State, and State Drift.
  3. Understand how GitOps rollbacks are triggered via revert commits.
  4. Spend 15 minutes reviewing the **[OpenGitOps Glossary](https://opengitops.dev/)** definitions.

---

### 📆 Day 2: The 4 Core Principles (30% Weight)
* **Topic Focus:** Mastering the four pillars of OpenGitOps.
* **Tasks:**
  1. Read the **[Domain 2: Principles Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/2_gitops_principles.md)**.
  2. Memorize the four principles word-for-word:
     * *Declarative Description*
     * *Versioned and Immutable*
     * *Pulled Automatically*
     * *Continuously Reconciled*
  3. Review the security reasons behind the pull-based model (keeping cluster credentials local).
  4. Read the **[OpenGitOps Principles Specification](https://opengitops.dev/)** v1.0.0.

---

### 📆 Day 3: Related Practices (16% Weight)
* **Topic Focus:** Connecting GitOps to other DevOps methodologies.
* **Tasks:**
  1. Read the **[Domain 3: Related Practices Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/3_related_practices.md)**.
  2. Understand the differences and overlaps between Configuration as Code (CaC) and Infrastructure as Code (IaC).
  3. Master the decoupling boundary between CI (Continuous Integration) and CD (Continuous Delivery).
  4. Study how GitOps aids DevSecOps compliance and enables "Shift Left" policy checking (using PR checks).

---

### 📆 Day 4: GitOps Patterns (20% Weight)
* **Topic Focus:** Architectural structures and progressive delivery deployment.
* **Tasks:**
  1. Read the **[Domain 4: Patterns Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/4_gitops_patterns.md)**.
  2. Study deployment strategies: Rolling Update, Blue/Green, and Canary releases.
  3. Understand "Progressive Delivery" (automating canaries via live Prometheus metrics).
  4. Compare In-Cluster reconciler architectures with Hub-and-Spoke configurations.
  5. Review why we separate application code repositories from environment manifest repositories.

---

### 📆 Day 5: Tooling & Integrations (14% Weight)
* **Topic Focus:** Real-world tools, CRDs, and controllers.
* **Tasks:**
  1. Read the **[Domain 5: Tooling Cheatsheet](file:///Users/mr.ak/Documents/projects/gitops_certification/domains/5_tooling.md)**.
  2. Differentiate between Kustomize (template-free patching overlays) and Helm (template parameters and variables).
  3. Understand Argo CD's custom resource definitions: `Application` and `AppProject`.
  4. Study Flux's modular architecture: the specific roles of the `source-controller`, `kustomize-controller`, `helm-controller`, and `notification-controller`.
  5. Review how reconciliation telemetry is scraped by Prometheus using HTTP `/metrics` endpoints.

---

### 📆 Day 6: Self-Assessment (Part 1)
* **Topic Focus:** Testing your knowledge under exam pressure.
* **Tasks:**
  1. Read the **[CGOA Exam Details Guide](file:///Users/mr.ak/Documents/projects/gitops_certification/exam_details.md)** to review test-taking strategies.
  2. Take **[Practice Exam 1](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_1.md)**. Grade your score.
  3. Take **[Practice Exam 2](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_2.md)**.
  4. Take **[Practice Exam 3](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_3.md)**.
  5. Review the **Answer Key & Rationales** section at the end of each exam for every question you answered incorrectly.

---

### 📆 Day 7: Final Simulation & Review
* **Topic Focus:** Final prep before the real test.
* **Tasks:**
  1. Take **[Practice Exam 4](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_4.md)**.
  2. Take **[Practice Exam 5](file:///Users/mr.ak/Documents/projects/gitops_certification/exams/practice_exam_5.md)**.
  3. Re-read sections of cheatsheets where you scored below 80% on practice questions.
  4. Review **[Study Resources](file:///Users/mr.ak/Documents/projects/gitops_certification/resources.md)** links if you want additional visual context.
  5. **Exam Day:** Relax, remember the "Pull-Only" rule, and take your proctored exam!
