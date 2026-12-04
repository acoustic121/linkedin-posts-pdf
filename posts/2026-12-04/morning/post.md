# Morning Post -- 2026-12-04

**Topic:** Cloud & DevOps Tips

---

Every time a company moves to the cloud, building the infrastructure feels like trying to build a house without a blueprint.
(with real examples you can use right now)

1. Management Groups
 ↳ What: A container to organize your Azure subscriptions like company departments.
 ↳ Command/Tool: New-AzManagementGroup
 Use Case: When your boss asks you to separate the Finance team's cloud bill from the Engineering team.

2. Hub and Spoke Network
 ↳ What: A central network hub that connects all your separate app networks securely.
 ↳ Command/Tool: New-AzVirtualNetworkPeering
 Use Case: When you need your production database to safely talk to your web app without exposing it to the public internet.

3. Azure Policy
 ↳ What: Guardrails that stop people from creating expensive or insecure servers.
 ↳ Command/Tool: New-AzPolicyAssignment
 Use Case: When you want to stop junior devs from accidentally launching the most expensive virtual machine available.

4. Role-Based Access Control (RBAC)
 ↳ What: Giving people only the keys they need to do their specific job.
 ↳ Command/Tool: New-AzRoleAssignment
 Use Case: When a new intern joins and you need to give them read-only access so they cannot accidentally delete the database.

5. Shared Services Subscriptions
 ↳ What: A dedicated space for common tools like security scanners and logging.
 ↳ Command/Tool: New-AzSubscription
 Use Case: When you need a central place to store logs for auditing when the app crashes at 3am.

6. Resource Groups
 ↳ What: A folder that holds all the parts of a single application together.
 ↳ Command/Tool: New-AzResourceGroup
 Use Case: When you want to delete a test app and all its 20 related pieces with just one single click.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start small with a single resource group before building a massive enterprise network.
 ↳ Avoid putting all your production and testing servers into the exact same subscription.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Azure #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-04/morning/azure-landing-zone-set-up-a-production-ready-azure-environment-cheatsheet.pdf

---

*PDF: [azure-landing-zone-set-up-a-production-ready-azure-environment-cheatsheet.pdf](azure-landing-zone-set-up-a-production-ready-azure-environment-cheatsheet.pdf)*
