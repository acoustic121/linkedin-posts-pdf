# Morning Post -- 2026-12-17

**Topic:** Cloud & DevOps Tips

---

Every developer has stared at an error screen wondering why their app suddenly died in the middle of the night...
(with real examples you can use right now)

1. What is OOMKilled
 ↳ What: This simply means your app used more memory than Kubernetes allowed it to have, so the system shut it down like an over-budget project.
 ↳ Command/Tool: kubectl get pods
 Use Case: When your app mysteriously restarts at 3am and you need to check if the exit code is 137.

2. Checking the Exit Code
 ↳ What: Exit code 137 is the universal code that tells you the system forcefully killed your process for being too greedy with memory.
 ↳ Command/Tool: kubectl describe pod <pod-name>
 Use Case: When your boss asks why the customer portal went down and you need to prove it ran out of RAM.

3. Setting Memory Requests
 ↳ What: This tells Kubernetes how much RAM your app needs just to start up safely every single day.
 ↳ Command/Tool: resources.requests.memory: "128Mi"
 Use Case: When you want to make sure your app gets scheduled on a healthy server with enough breathing room.

4. Setting Memory Limits
 ↳ What: This acts as a strict guardrail that cuts off your app the exact second it tries to cross the memory line you drew.
 ↳ Command/Tool: resources.limits.memory: "256Mi"
 Use Case: When a rogue database query tries to load the entire table into memory and you want to stop it before it crashes the whole cluster.

5. Reading Memory Metrics
 ↳ What: This tool shows you how much actual RAM your containers are eating up in real time right now.
 ↳ Command/Tool: kubectl top pod <pod-name>
 Use Case: When you want to see if your app is quietly leaking memory over a few hours.

6. Monitoring with Logs
 ↳ What: Sometimes your app leaves a tiny breadcrumb message right before it gets terminated by the system.
 ↳ Command/Tool: kubectl logs <pod-name> --previous
 Use Case: When you need to read the last words your container spoke before it was shut down.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always set both requests and limits so Kubernetes knows how to treat your apps fairly.
 ↳ Never set your limits too close to your average usage, or normal traffic spikes will kill your app.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-17/morning/oomkilled-in-kubernetes-what-it-means-and-how-to-prevent-it-cheatsheet.pdf

---

*PDF: [oomkilled-in-kubernetes-what-it-means-and-how-to-prevent-it-cheatsheet.pdf](oomkilled-in-kubernetes-what-it-means-and-how-to-prevent-it-cheatsheet.pdf)*
