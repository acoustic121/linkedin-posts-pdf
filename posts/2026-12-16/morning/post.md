# Morning Post -- 2026-12-16

**Topic:** Cloud & DevOps Tips

---

Every developer has run into a Kubernetes Pod stuck in "Pending"...
(with real examples you can use right now)

1. Resource Starvation
 ↳ What: Your cluster does not have enough CPU or memory left to run your new app.
 ↳ Command/Tool: kubectl describe nodes
 Use Case: When your team deploys a new service and it hangs because the servers are full.

2. Unbound Storage Claims
 ↳ What: Your app is waiting for a virtual hard drive that hasn't been created or attached yet.
 ↳ Command/Tool: kubectl get pvc
 Use Case: When you launch a database but forgot to set up the persistent storage disk first.

3. Missing Node Selectors
 ↳ What: Your app is asking to run on a specific server that does not exist or has a different label.
 ↳ Command/Tool: kubectl get nodes --show-labels
 Use Case: When your app needs a GPU server but you made a typo in the server label.

4. Image Pull Failures
 ↳ What: Kubernetes can't download your code because of a typo or private credentials issues.
 ↳ Command/Tool: kubectl describe pod <pod-name>
 Use Case: When your app refuses to start at 3 AM because of a misspelled version tag.

5. Namespace Quota Reached
 ↳ What: Your team's folder has a strict resource limit and you have used up your allowance.
 ↳ Command/Tool: kubectl get resourcequota
 Use Case: When your manager limits your test environment to 4GB of RAM and you try to use more.

6. Port Conflicts on Nodes
 ↳ What: Two separate apps are trying to use the exact same network port on the same server.
 ↳ Command/Tool: kubectl get services
 Use Case: When you accidentally launch two identical web servers on the same machine.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always check the "Events" section at the bottom of the output first.
 ↳ Avoid setting massive CPU requests for simple testing pods.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-16/morning/kubernetes-pod-stuck-in-pending-5-root-causes-and-how-to-debug-cheatsheet.pdf

---

*PDF: [kubernetes-pod-stuck-in-pending-5-root-causes-and-how-to-debug-cheatsheet.pdf](kubernetes-pod-stuck-in-pending-5-root-causes-and-how-to-debug-cheatsheet.pdf)*
