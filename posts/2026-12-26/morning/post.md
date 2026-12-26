# Morning Post -- 2026-12-26

**Topic:** Cloud & DevOps Tips

---

Every developer has run a Docker container, but do you know how they actually stay isolated?
(with real examples you can use right now)

1. Process Namespace (PID)
 ↳ What: It isolates process IDs so a container thinks it is the only thing running on the machine.
 ↳ Command/Tool: docker run --name test-pid -d alpine sleep 1000
 Use Case: When you want to run a web server without it seeing or interfering with your database process.

2. Network Namespace (NET)
 ↳ What: It gives each container its own virtual network card, IP address, and routing table.
 ↳ Command/Tool: docker exec test-pid ip addr
 Use Case: When you need to run three different app containers all listening on port 80 without any conflicts.

3. Mount Namespace (MNT)
 ↳ What: It isolates the file system directories so a container only sees its own files and folders.
 ↳ Command/Tool: docker run -v /tmp:/data alpine ls /data
 Use Case: When you want to make sure your application cannot accidentally delete system files on your actual laptop.

4. Control Groups (cgroups) for CPU
 ↳ What: They limit how much processing power a container is allowed to use.
 ↳ Command/Tool: docker run --cpus=".5" ubuntu
 Use Case: When a buggy infinite loop in your app threatens to freeze your entire local machine.

5. Control Groups (cgroups) for Memory
 ↳ What: They restrict the maximum RAM a container can consume before being stopped.
 ↳ Command/Tool: docker run -m "512m" nginx
 Use Case: When your database starts consuming too much RAM and you need to protect other running apps.

6. User Namespace (USER)
 ↳ What: It maps the container's root user to a harmless non-root user on your host machine.
 ↳ Command/Tool: docker run --user 1000:1000 alpine whoami
 Use Case: When your security team asks you to ensure a compromised container can't take over the host system.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Use tools like 'docker stats' to watch resource usage in real-time.
 ↳ Don't run containers as the default root user in production environments.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Docker #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-26/morning/docker-namespaces-cgroups-how-containers-stay-isolated-cheatsheet.pdf

---

*PDF: [docker-namespaces-cgroups-how-containers-stay-isolated-cheatsheet.pdf](docker-namespaces-cgroups-how-containers-stay-isolated-cheatsheet.pdf)*
