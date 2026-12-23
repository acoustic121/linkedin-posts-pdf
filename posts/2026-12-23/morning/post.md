# Morning Post -- 2026-12-23

**Topic:** Cloud & DevOps Tips

---

Have you ever wished an application would automatically run on every new server you add to your cluster?
(with real examples you can use right now)

1. Checking Existing DaemonSets
 ↳ What: See which background services are already running across your cluster nodes.
 ↳ Command/Tool: kubectl get daemonsets -n kube-system
 Use Case: When your team lead asks if the monitoring agent is installed on all nodes.

2. Creating a Basic DaemonSet
 ↳ What: Tell Kubernetes to start a specific helper container on every single node.
 ↳ Command/Tool: kubectl apply -f https://raw.githubusercontent.com/kubernetes/website/main/content/en/examples/controllers/daemonset.yaml
 Use Case: When you need to gather logs from every single node automatically.

3. Describing a DaemonSet
 ↳ What: Inspect a DaemonSet to see how many nodes it is running on and if any are failing.
 ↳ Command/Tool: kubectl describe ds fluentd-elasticsearch -n kube-system
 Use Case: When your central dashboard is missing logs from a specific server.

4. Updating Your DaemonSets
 ↳ What: Change the container image or configuration across all your nodes smoothly.
 ↳ Command/Tool: kubectl rollout status ds/fluentd-elasticsearch -n kube-system
 Use Case: When the security team mandates a patch for the logging agent at 2 AM.

5. Deleting a DaemonSet
 ↳ What: Cleanly remove the background container from every single node in one go.
 ↳ Command/Tool: kubectl delete ds fluentd-elasticsearch -n kube-system
 Use Case: When you shift to a new monitoring tool and need to uninstall the old one.

6. Checking Node Schedules
 ↳ What: Verify which nodes have the daemon pods assigned and running.
 ↳ Command/Tool: kubectl get pods -o wide -n kube-system -l k8s-app=fluentd-logging
 Use Case: When you add two new servers and want to make sure they got the agent.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always test DaemonSets in a development namespace before deploying them cluster-wide.
 ↳ Don't forget to set resource limits, or a DaemonSet might consume all memory on every single node.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-23/morning/kubernetes-daemonsets-run-a-pod-on-every-node-in-your-cluster-cheatsheet.pdf

---

*PDF: [kubernetes-daemonsets-run-a-pod-on-every-node-in-your-cluster-cheatsheet.pdf](kubernetes-daemonsets-run-a-pod-on-every-node-in-your-cluster-cheatsheet.pdf)*
