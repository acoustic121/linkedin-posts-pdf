# Morning Post -- 2026-12-20

**Topic:** Cloud & DevOps Tips

---

Every DevOps engineer eventually has to reboot a server without crashing the app...
(with real examples you can use right now)

1. Check Node Status
 ↳ What: Find out which servers are currently running your application.
 ↳ Command/Tool: kubectl get nodes
 Use Case: When your team lead asks you to list all the machines in your cluster.

2. Cordon (Stop New Workloads)
 ↳ What: Put up a "Do Not Disturb" sign so Kubernetes doesn't schedule new apps on this node.
 ↳ Command/Tool: kubectl cordon <node-name>
 Use Case: When you need to upgrade a server and don't want new work starting there.

3. Drain (Move Existing Workloads)
 ↳ What: Politely ask existing applications to pack up and move to another healthy server.
 ↳ Command/Tool: kubectl drain <node-name> --ignore-daemonsets
 Use Case: When you need to safely empty a server to perform hardware maintenance.

4. Check Evicted Pods
 ↳ What: Make sure your applications successfully started up on the other servers.
 ↳ Command/Tool: kubectl get pods -o wide --all-namespaces
 Use Case: When you want to double-check that your app is safe before shut-down.

5. Uncordon (Back to Work)
 ↳ What: Take down the "Do Not Disturb" sign so the server can accept new applications again.
 ↳ Command/Tool: kubectl uncordon <node-name>
 Use Case: When your maintenance is finished and the node is ready for action.

6. Force Delete Stuck Pods
 ↳ What: Forcefully move a stubborn application that refuses to leave the node.
 ↳ Command/Tool: kubectl drain <node-name> --force --grace-period=0
 Use Case: When an app is hanging at 3 AM and refusing to shut down during maintenance.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Try this on a local Minikube cluster before touching production.
 ↳ Forgetting to ignore DaemonSets will cause your drain command to fail.

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-20/morning/kubernetes-node-maintenance-how-to-safely-cordon-and-drain-a-node-cheatsheet.pdf

---

*PDF: [kubernetes-node-maintenance-how-to-safely-cordon-and-drain-a-node-cheatsheet.pdf](kubernetes-node-maintenance-how-to-safely-cordon-and-drain-a-node-cheatsheet.pdf)*
