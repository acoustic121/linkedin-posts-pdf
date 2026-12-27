# Morning Post -- 2026-12-27

**Topic:** Cloud & DevOps Tips

---

We've all been there: you deploy a tiny code change, and the entire app goes down for 10 minutes.
(with real examples you can use right now)

1. Docker Containers for Blue & Green
 ↳ What: Running two identical environments side-by-side using isolated containers.
 ↳ Command/Tool: docker run -d --name app-green -p 8081:80 my-app:v2
 Use Case: When you want to run the new version on your local machine without stopping the old one on port 8080.

2. Nginx as the Traffic Switch
 ↳ What: A reverse proxy that points users to either the blue or the green version.
 ↳ Command/Tool: nginx -s reload
 Use Case: When your boss gives the green light to route everyone to the new version instantly.

3. Kubernetes Service Selector
 ↳ What: Switching traffic by updating a single label in your service configuration.
 ↳ Command/Tool: kubectl patch service my-app-service -p '{"spec":{"selector":{"version":"v2"}}}'
 Use Case: When you want to redirect production traffic in a single second with zero downtime.

4. Route 53 DNS Switch
 ↳ What: Shifting traffic gradually at the DNS level to test the new version safely.
 ↳ Command/Tool: aws route53 change-resource-record-sets
 Use Case: When you want to send just 10% of real users to the new version to make sure it doesn't crash.

5. Automated Health Checks
 ↳ What: Automated pings to ensure the green environment is actually healthy before switching traffic.
 ↳ Command/Tool: curl -f http://localhost:8081/health
 Use Case: When the app crashes at 3am, and you want to prevent users from ever seeing the error page.

6. The Rollback Safety Net
 ↳ What: Reverting back to the old, stable environment instantly if something goes wrong.
 ↳ Command/Tool: kubectl rollout undo deployment/my-app
 Use Case: When the new version starts throwing errors in production and you need to go back immediately.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Run automated health checks on the new version before routing any real traffic.
 ↳ Don't delete the old (Blue) version immediately after switching; keep it running for a few hours just in case.

-

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #CICD #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-27/morning/blue-green-deployment-ship-new-versions-with-zero-downtime-cheatsheet.pdf

---

*PDF: [blue-green-deployment-ship-new-versions-with-zero-downtime-cheatsheet.pdf](blue-green-deployment-ship-new-versions-with-zero-downtime-cheatsheet.pdf)*
