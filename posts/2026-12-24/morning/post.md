# Morning Post -- 2026-12-24

**Topic:** Cloud & DevOps Tips

---

Every developer has had to manually restart a crashed database or run tedious backup scripts...
(with real examples you can use right now)

1. Custom Resource Definitions (CRDs)
 ↳ What: Custom blueprints you add to Kubernetes to teach it about new, complex resources.
 ↳ Command/Tool: kubectl get crds
 Use Case: When you need Kubernetes to understand what a "Database" is instead of just a generic container.

2. The Operator SDK
 ↳ What: A development kit that gives you the scaffolding to write your own operator easily.
 ↳ Command/Tool: operator-sdk init --domain my.domain --plugins go/v3
 Use Case: When your team needs to automate a unique, repetitive database backup workflow.

3. Helm-based Operators
 ↳ What: A quick way to build an operator using your existing Helm charts without writing complex code.
 ↳ Command/Tool: operator-sdk init --plugins helm --helm-chart my-chart
 Use Case: When your boss wants to turn an existing packaged app into a self-managing operator by Friday.

4. Monitoring Operator Logs
 ↳ What: Checking the operator controller's logs to see how it resolves differences between actual and desired states.
 ↳ Command/Tool: kubectl logs -f deployment/controller-manager -n operators
 Use Case: When your newly deployed database refuses to spin up and you need to see what the operator is doing.

5. Deleting custom resources safely
 ↳ What: Removing the custom resource instance while letting the operator clean up associated storage and network rules.
 ↳ Command/Tool: kubectl delete postgresql my-db
 Use Case: When a test database is no longer needed and you want to clean up everything without leaving orphan disks behind.

6. Inspecting the Operator Lifecycle Manager (OLM)
 ↳ What: A tool that manages the installation, upgrade, and role-based access of operators in your cluster.
 ↳ Command/Tool: kubectl get subscription -n operators
 Use Case: When you need to upgrade your Prometheus operator to the latest version automatically without breaking dashboards.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start with Helm-based operators before trying to write complex Go-based operators.
 ↳ Do not manually delete resources that are managed by an operator, as it will automatically recreate them!

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-24/morning/kubernetes-operators-automate-day-2-operations-for-complex-apps-cheatsheet.pdf

---

*PDF: [kubernetes-operators-automate-day-2-operations-for-complex-apps-cheatsheet.pdf](kubernetes-operators-automate-day-2-operations-for-complex-apps-cheatsheet.pdf)*
