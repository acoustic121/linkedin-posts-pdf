# Morning Post -- 2026-12-21

**Topic:** Cloud & DevOps Tips

---

By default, every single pod in Kubernetes can talk to every other pod—which is a massive security risk!
(with real examples you can use right now)

1. Deny All Traffic
 ↳ What: A safety net policy that blocks all incoming traffic to your pods by default.
 ↳ Command/Tool: kubectl apply -f deny-all.yaml
 Use Case: When your team launches a new app and you want to start with a secure, zero-trust setup.

2. Allow Frontend to Backend Only
 ↳ What: A policy that only lets traffic from your user-facing frontend reach your backend services.
 ↳ Command/Tool: kubectl apply -f allow-frontend-to-backend.yaml
 Use Case: When you want to stop database-level pods from talking directly to the public-facing frontend.

3. Allow Traffic from a Namespace
 ↳ What: A rule that allows pods from a trusted team's namespace to communicate with your namespace.
 ↳ Command/Tool: kubectl get netpol -n my-namespace
 Use Case: When the analytics team needs to pull report data from your production app's pods safely.

4. Restrict Outbound (Egress) Traffic
 ↳ What: A policy that controls which external websites or external services your pods can connect to.
 ↳ Command/Tool: kubectl describe netpol limit-egress
 Use Case: When your boss asks you to make sure compromised pods can't send sensitive data to random external servers.

5. Label-Based Traffic Control
 ↳ What: Using Kubernetes labels to dynamically allow traffic between matching groups of pods.
 ↳ Command/Tool: kubectl label pods app=secure-backend role=backend
 Use Case: When you need to scale your services up and down without manually updating IP addresses or firewall rules.

6. Test Network Policies with Connectivity Checks
 ↳ What: A fast way to spin up a temporary pod and verify if your network blocking is actually working.
 ↳ Command/Tool: kubectl run tmp-shell --rm -i --tty --image=busybox -- wget -qO- http://backend-service
 Use Case: When your app crashes or can't connect, and you need to see if a NetworkPolicy is blocking it.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by applying a default-deny policy in your dev cluster before writing specific allows.
 ↳ Avoid assuming your cloud provider supports NetworkPolicies out of the box without a CNI plugin like Calico.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-21/morning/kubernetes-network-policies-control-traffic-between-pods-cheatsheet.pdf

---

*PDF: [kubernetes-network-policies-control-traffic-between-pods-cheatsheet.pdf](kubernetes-network-policies-control-traffic-between-pods-cheatsheet.pdf)*
