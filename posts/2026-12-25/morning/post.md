# Morning Post -- 2026-12-25

**Topic:** Cloud & DevOps Tips

---

Every developer has experienced that moment when a Docker container simply refuses to start...
(with real examples you can use right now)

1. Docker Logs
 ↳ What: This shows you the outputs and error messages printed by your running or crashed application.
 ↳ Command/Tool: docker logs --tail 50 <container_name>
 Use Case: When your web app suddenly stops responding and you need to see the latest errors.

2. Live Resource Stats
 ↳ What: A real-time dashboard that shows how much RAM and CPU your containers are eating up.
 ↳ Command/Tool: docker stats
 Use Case: When your computer fan starts screaming because a container is freezing your machine.

3. Peeking Inside (Interactive Shell)
 ↳ What: A way to jump inside your running container and look around its files like a normal computer.
 ↳ Command/Tool: docker exec -it <container_name> sh
 Use Case: When you want to check if a configuration file actually exists inside the container.

4. Container Inspection
 ↳ What: A tool to read the hidden settings, IP addresses, and configuration of your container.
 ↳ Command/Tool: docker inspect <container_name>
 Use Case: When your frontend container cannot connect to the backend because you forgot the correct port number.

5. Event Monitoring
 ↳ What: A live feed that tells you every action your Docker engine is taking, like starting or stopping a container.
 ↳ Command/Tool: docker events --since 10m
 Use Case: When a container keeps restarting silently and you want to catch the exact moment it dies.

6. Checking File Changes
 ↳ What: A quick check to see which files have been modified, created, or deleted inside your container since it started.
 ↳ Command/Tool: docker diff <container_name>
 Use Case: When your app is supposed to generate a log file but you are not sure if it actually wrote anything.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by checking the logs first before trying anything more complicated.
 ↳ Avoid deleting a crashed container before you run a quick inspect to see what went wrong.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Docker #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-25/morning/docker-container-stuck-or-failing-here-is-how-to-debug-it-live-cheatsheet.pdf

---

*PDF: [docker-container-stuck-or-failing-here-is-how-to-debug-it-live-cheatsheet.pdf](docker-container-stuck-or-failing-here-is-how-to-debug-it-live-cheatsheet.pdf)*
