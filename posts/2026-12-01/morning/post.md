# Morning Post -- 2026-12-01

**Topic:** Cloud & DevOps Tips

---

Every junior engineer struggles with cloud security until they learn this one concept...
(with real examples you can use right now)

1. Private Endpoint
 ↳ What: A secure virtual network interface that gives an Azure service a local, private IP address.
 ↳ Command/Tool: az network private-endpoint create
 Use Case: When your security lead tells you to stop exposing the production SQL database to the public web.

2. Private Link Service
 ↳ What: A service configuration that lets you share your own backend application privately with other virtual networks.
 ↳ Command/Tool: az network private-link-service create
 Use Case: When you build an internal payment API and want another team's Azure subscription to access it securely.

3. Private DNS Zone
 ↳ What: A local domain registry inside your network that translates service names to private IPs.
 ↳ Command/Tool: az network private-dns zone create
 Use Case: When your app needs to find the database using its domain name without going out to public DNS servers.

4. VNet Link
 ↳ What: A bridge that connects your private address book to your virtual network so resources can talk to each other.
 ↳ Command/Tool: az network private-dns link vnet create
 Use Case: When your virtual machines are throwing "host not found" errors while trying to connect to a private endpoint.

5. Connection Approval
 ↳ What: A handshake workflow where the resource owner must approve your connection request before traffic can flow.
 ↳ Command/Tool: az network private-endpoint-connection approve
 Use Case: When a partner team wants to connect to your service and you need to verify their request first.

6. Routing Verification
 ↳ What: A simple lookup tool to verify if your network traffic is staying local instead of going public.
 ↳ Command/Tool: nslookup
 Use Case: When you need to prove to your team at 3 AM that your database traffic is actually private.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by disabling public access on a test storage account and try accessing it through a private endpoint!
 ↳ Never forget to link your Private DNS Zone to your VNet, otherwise, your apps will still try to find the public route!

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Azure #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-01/morning/azure-private-link-keep-traffic-off-the-public-internet-cheatsheet.pdf

---

*PDF: [azure-private-link-keep-traffic-off-the-public-internet-cheatsheet.pdf](azure-private-link-keep-traffic-off-the-public-internet-cheatsheet.pdf)*
