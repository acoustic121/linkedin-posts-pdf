# Morning Post -- 2026-12-15

**Topic:** Cloud & DevOps Tips

---

Every Kubernetes beginner has stared at the screen watching a pod get stuck in an endless restart loop...
(with real examples you can use right now)

1. Check Pod Status
 ↳ What: See exactly how many times your container has crashed and failed.
 ↳ Command/Tool: kubectl get pods
 Use Case: When your app crashes at 3am and you need to figure out which pod is throwing a tantrum.

2. Inspect the Logs
 ↳ What: Read the error messages that your application printed right before it died.
 ↳ Command/Tool: kubectl logs <pod-name> --previous
 Use Case: When your boss asks you why the payment service is down and you need to blame a missing environment variable.

3. Describe the Pod
 ↳ What: Look under the hood at the exact lifecycle events and exit codes of the failed container.
 ↳ Command/Tool: kubectl describe pod <pod-name>
 Use Case: When normal logs are empty and you need to check if Kubernetes killed your app for eating too much memory.

4. Check Exit Codes
 ↳ What: Understand the secret numerical code that tells you *why* your app stopped running.
 ↳ Command/Tool: echo $?
 Use Case: When you see 'Exit Code 137' and need to know your app ran out of RAM.

5. Test Locally with Docker
 ↳ What: Run the exact same container image on your laptop to debug without Kubernetes in the way.
 ↳ Command/Tool: docker run -it <image-name> sh
 Use Case: When you want to test your startup script before pushing broken code to the cloud.

6. Fix and Reapply
 ↳ What: Update your configuration file and send the new version straight back to your cluster.
 ↳ Command/Tool: kubectl apply -f deployment.yaml
 Use Case: When you finally fix that typo in your database password and want to save the day.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always check the '--previous' logs because current logs are often empty for crashed pods.
 ↳ Don't just delete the pod and hope it fixes itself without reading the logs first.

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-15/morning/crashloopbackoff-explained-why-it-happens-and-how-to-fix-it-cheatsheet.pdf

---

*PDF: [crashloopbackoff-explained-why-it-happens-and-how-to-fix-it-cheatsheet.pdf](crashloopbackoff-explained-why-it-happens-and-how-to-fix-it-cheatsheet.pdf)*
