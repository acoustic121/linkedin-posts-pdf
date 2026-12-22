# Morning Post -- 2026-12-22

**Topic:** Cloud & DevOps Tips

---

Ever had your web app crash on startup because your database took 5 seconds longer to boot?
(with real examples you can use right now)

1. Wait for a Database to Be Ready
 ↳ What: Pause your app container until the backend database is up and accepting network traffic.
 ↳ Command/Tool: busybox with nc -z -v -w30 db-service 5432
 Use Case: When your API crashes immediately on deployment because PostgreSQL takes 10 seconds to warm up.

2. Download Config Files Before App Boot
 ↳ What: Pull down configuration files or assets from a remote repo into a shared directory before your app starts.
 ↳ Command/Tool: alpine/git with git clone https://github.com/org/configs.git /shared-data
 Use Case: When you want to update web themes or configs without rebuilding the entire main application image.

3. Fix Storage Volume Permissions
 ↳ What: Run a root-level script to set proper directory ownership on a volume before your non-root app touches it.
 ↳ Command/Tool: busybox with chown -R 1000:1000 /data && chmod 755 /data
 Use Case: When your secure container crashes with a Permission Denied error while writing to a persistent volume.

4. Run Database Schema Migrations
 ↳ What: Automatically run migration scripts once before new app replicas start serving traffic.
 ↳ Command/Tool: python:3.11 with python manage.py migrate
 Use Case: When you deploy a feature and need new tables created before your web server receives requests.

5. Register Pod with an External Service
 ↳ What: Send an API call with the pod IP address to a firewall or registry before traffic routing begins.
 ↳ Command/Tool: curlimages/curl with curl -X POST -d "ip=$(hostname -i)" https://api.internal/whitelist
 Use Case: When internal security policies require dynamic pod IP whitelisting before any outbound traffic is allowed.

6. Run Multiple Init Containers in Strict Order
 ↳ What: Chain multiple setup tasks where step 2 executes only after step 1 finishes with exit code 0.
 ↳ Command/Tool: Define multiple items under spec.initContainers in your pod YAML
 Use Case: When you need to download secrets first, run migrations second, and only then launch the application.

7. Debug a Stuck Init Container
 ↳ What: View log output specifically for a setup container when a pod is stuck in Init:0/1 status.
 ↳ Command/Tool: kubectl logs <pod-name> -c <init-container-name>
 Use Case: When a deployment fails at 2 AM and the regular kubectl logs command says the app has not started yet.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Keep init container tasks idempotent so they can safely run again if a pod restarts.
 ↳ Never run long-lived server processes in an init container; it must exit with code 0 for the app to start.

- - - 


Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-22/morning/kubernetes-init-containers-run-setup-tasks-before-your-app-starts-cheatsheet.pdf

---

*PDF: [kubernetes-init-containers-run-setup-tasks-before-your-app-starts-cheatsheet.pdf](kubernetes-init-containers-run-setup-tasks-before-your-app-starts-cheatsheet.pdf)*
