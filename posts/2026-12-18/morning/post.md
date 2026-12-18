# Morning Post -- 2026-12-18

**Topic:** Cloud & DevOps Tips

---

Every developer has stood there staring at a "Connection Refused" error on their first Kubernetes deployment...
(with real examples you can use right now)

1. Check Pod Status
 ↳ What: Verify if your application pods are actually running and healthy.
 ↳ Command/Tool: kubectl get pods -l app=my-web-app
 Use Case: When your app is completely offline and you need to check if it crashed.

2. Inspect Service Labels
 ↳ What: Read the service configuration to see what labels it is looking for.
 ↳ Command/Tool: kubectl describe svc my-service
 Use Case: When you want to see the target port and selector label that the service uses.

3. Check Endpoint Generation
 ↳ What: See if Kubernetes has successfully linked your Service to the correct Pod IP addresses.
 ↳ Command/Tool: kubectl get endpoints my-service
 Use Case: When your service exists but its routing table is completely empty.

4. Port-Forward for Direct Testing
 ↳ What: Bypass the service entirely and connect to your pod from your local laptop.
 ↳ Command/Tool: kubectl port-forward pod/my-pod-xyz 8080:80
 Use Case: When you want to prove the app itself works before blaming the network.

5. Run a Network Test Pod
 ↳ What: Spin up a temporary test pod inside the cluster to ping your service directly.
 ↳ Command/Tool: kubectl run curl-test --image=radial/busyboxplus:curl -i --tty --rm
 Use Case: When you want to test if internal DNS is resolving your service name.

6. View Live App Logs
 ↳ What: Check the stdout logs of your pod to see if it is rejecting incoming requests.
 ↳ Command/Tool: kubectl logs my-pod-xyz --tail=50
 Use Case: When the connection hits the pod but the application throws a 500 internal error.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always check the "Endpoints" first because it instantly tells you if your labels match.
 ↳ Don't assume the app starts up perfectly just because the pod status says "Running".

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-18/morning/how-to-debug-a-kubernetes-service-that-is-not-reaching-its-pods-cheatsheet.pdf

---

*PDF: [how-to-debug-a-kubernetes-service-that-is-not-reaching-its-pods-cheatsheet.pdf](how-to-debug-a-kubernetes-service-that-is-not-reaching-its-pods-cheatsheet.pdf)*
