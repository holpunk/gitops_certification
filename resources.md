# CGOA Study Resources & Learning Materials

To pass the Certified GitOps Associate (CGOA) exam, you should review a mix of vendor-neutral conceptual documentation and hands-on tool guides. Below is a curated list of study materials.

---

## 🌐 Official Specifications & Standards (Must Read)

These links contain the precise vendor-neutral definitions upon which the exam questions are written:

* **[OpenGitOps Specification v1.0.0](https://opengitops.dev/):** Read the documents describing the GitOps Principles and the GitOps Glossary. This is the single most important resource.
* **[CNCF GitOps Working Group GitHub](https://github.com/open-gitops/project):** The home of OpenGitOps standards and discussions.
* **[CDF (Continuous Delivery Foundation) GitOps Section](https://cd.foundation/):** Resource for articles about progressive delivery and CI/CD separation.

---

## 🏫 Courses & Training

If you prefer structured video learning, these are the best courses available:

* **[Linux Foundation LFS269: Introduction to GitOps](https://training.linuxfoundation.org/training/introduction-to-gitops-lfs269/):** The official, free, self-paced course by the Linux Foundation. Highly recommended to establish the baseline knowledge.
* **[Linux Foundation LFS201: DevOps Culture and Practice](https://training.linuxfoundation.org/training/devops-culture-and-practice-lfs201/):** Good background on related practices (Domain 3).
* **[Codefresh GitOps Certification (Argo CD)](https://codefresh.io/lp/gitops-certification-argo/):** An excellent multi-level certification course. Level 1 (Fundamentals) and Level 2 (Edge/Scale) are highly visual and cover patterns (Domain 4) and tooling (Domain 5) in depth.

---

## 📖 Books

For deep-dive readers, these books offer comprehensive coverage of GitOps design patterns:

1. **"GitOps Cookbook"** by Alex Soto and Sébastien Blanc (O'Reilly)
   * *Best for:* Practical recipes for Argo CD, Flux, Tekton, and Helm/Kustomize patterns.
2. **"GitOps: Cloud-native Continuous Deployment"** by Billy Yuen, Alexander Matyushentsev, Todd Ekenstam, and Jesse Suen
   * *Best for:* Understanding the core concepts directly from the creators/maintainers of Argo CD.

---

## 🛠️ Official Tooling Documentation

Spend some time browsing the introductory pages and architectural overviews of the major reconciliation engines:

* **[Argo CD Architectural Overview](https://argo-cd.readthedocs.io/en/stable/understanding_components/):** Understand the roles of the API Server, Repository Server, and Application Controller.
* **[Flux CD Core Concepts](https://fluxcd.io/flux/components/):** Understand the GitOps Toolkit and how the Source Controller, Kustomize Controller, and Helm Controller collaborate.
* **[Helm Introduction](https://helm.sh/docs/intro/quickstart/):** Understand charts, releases, repositories, and values files.
* **[Kustomize Core Concepts](https://kustomize.io/):** Understand templates vs overlay structure.

---

## 🧪 Interactive Hands-on Labs (Free)

Even though the exam does not contain lab environments, hands-on practice is the fastest way to solidify your conceptual understanding of how reconciliation, drift, and sync function:

* **[Killercoda Argo CD Scenarios](https://killercoda.com/argo):** Free interactive playground to practice creating applications, observing drift, and running syncs.
* **[Killercoda Flux CD Scenarios](https://killercoda.com/flux):** Interactive labs to practice bootstrapping Flux, adding git repositories, and working with Helm/Kustomize controllers.
