# Morning Post -- 2026-12-19

**Topic:** Cloud & DevOps Tips

---

Every time you update a live app, you hold your breath hoping it doesn't crash.
(with real examples you can use right now)

1. The Safety Switch (Rolling Update)
 ↳ What: Kubernetes replaces your old app versions with new ones slowly, one by one, so users never notice a single second of downtime.
 ↳ Command/Tool: kubectl set image deployment/myapp web=myapp:v2
 Use Case: When your boss asks you to update the homepage while thousands of people are actively shopping.

2. The Instant Undo Button (Rollback)
 ↳ What: Instantly undoes your last change and brings back the stable version if your new update is broken.
 ↳ Command/Tool: kubectl rollout undo deployment/myapp
 Use Case: When the app crashes at 3 AM because of a sneaky bug in your new code.

3. Checking the Health (Rollout Status)
 ↳ What: A live progress bar that tells you if your update is working or stuck halfway through.
 ↳ Command/Tool: kubectl rollout status deployment/myapp
 Use Case: When you want to watch the update finish safely before you close your laptop and go to sleep.

4. Looking Back in Time (Rollout History)
 ↳ What: A changelog of all your past deployments so you know which version you are running.
 ↳ Command/Tool: kubectl rollout history deployment/myapp
 Use Case: When QA asks which exact version number fixed the login bug last Tuesday.

5. Traveling to a Specific Past (Revision Rollback)
 ↳ What: Jumping straight back to an older, specific version instead of just the immediate previous one.
 ↳ Command/Tool: kubectl rollout undo deployment/myapp --to-revision=2
 Use Case: When version 4 is buggy, version 3 was worse, but version 2 was rock solid.

6. Hitting the Pause Button (Pause Rollout)
 ↳ What: Freezes an ongoing update midway so you can test if the new pods are behaving before finishing the rest.
 ↳ Command/Tool: kubectl rollout pause deployment/myapp
 Use Case: When you want to test the waters with just one new pod before updating the whole fleet.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always check your rollout status before walking away from your keyboard.
 ↳ Never delete your old pods manually; let Kubernetes handle the cleanup.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Kubernetes #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-19/morning/kubernetes-rolling-updates-rollbacks-deploy-safely-without-downtime-cheatsheet.pdf

---

*PDF: [kubernetes-rolling-updates-rollbacks-deploy-safely-without-downtime-cheatsheet.pdf](kubernetes-rolling-updates-rollbacks-deploy-safely-without-downtime-cheatsheet.pdf)*
