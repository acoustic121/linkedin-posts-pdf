# Morning Post -- 2026-11-30

**Topic:** Cloud & DevOps Tips

---

Every junior cloud engineer gets confused choosing between Azure load balancers...
(with real examples you can use right now)

1. Global Traffic Routing
 ↳ What: It routes your global users to the nearest healthy server across the world for ultra-fast load times.
 ↳ Command/Tool: az network front-door create
 Use Case: When your app has users in both New York and Tokyo, and you want fast loading speeds for everyone.

2. Regional Web Routing
 ↳ What: It manages and balances web traffic inside a single, specific Azure region directly to your backend VMs.
 ↳ Command/Tool: az network application-gateway create
 Use Case: When your backend servers are sitting in the same data center in East US and need secure routing.

3. URL-Based Routing
 ↳ What: It sends users to different backend servers depending on the path they type, like /images or /api.
 ↳ Command/Tool: az network application-gateway url-path-map create
 Use Case: When your boss asks you to host the company static blog and the dynamic backend API on the exact same domain name.

4. SSL Offloading
 ↳ What: It decrypts secure traffic at the gateway entry point so your backend servers don't waste CPU power doing it.
 ↳ Command/Tool: curl -Iv https://your-configured-app-domain.com
 Use Case: When your backend VMs are running at 90% CPU because they are constantly decrypting secure HTTPS requests.

5. Session Affinity
 ↳ What: It locks a user's session to the exact same backend server so they don't get randomly logged out.
 ↳ Command/Tool: curl -i -c cookies.txt http://your-gateway-ip
 Use Case: When you run a legacy shopping app where the cart data is stored directly on the server instead of a shared database.

6. Web Application Firewall (WAF)
 ↳ What: It blocks common hacker attacks like SQL injection and cross-site scripting before they reach your app.
 ↳ Command/Tool: az network waf-policy create
 Use Case: When your security team demands immediate protection against OWASP Top 10 vulnerabilities.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by deploying Application Gateway for single-region apps before moving to global Front Door setups.
 ↳ Avoid turning on both for a simple, low-traffic test project as it will quickly multiply your Azure bill.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Azure #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-11-30/morning/azure-front-door-vs-application-gateway-global-vs-regional-load-balancing-cheatsheet.pdf

---

*PDF: [azure-front-door-vs-application-gateway-global-vs-regional-load-balancing-cheatsheet.pdf](azure-front-door-vs-application-gateway-global-vs-regional-load-balancing-cheatsheet.pdf)*
