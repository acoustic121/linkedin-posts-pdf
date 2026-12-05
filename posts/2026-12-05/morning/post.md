# Morning Post -- 2026-12-05

**Topic:** Cloud & DevOps Tips

---

Every cloud engineer has heard of "Zero Trust", but few actually know how to build it.
(with real examples you can use right now)

1. Least Privilege Access
 ↳ What: Give users and services only the exact permissions they need to do their job, nothing more.
 ↳ Command/Tool: az role assignment create --assignee "intern@company.com" --role "Reader" --scope "/subscriptions/sub-id"
 Use Case: When a new team member joins and needs to view resources without accidentally deleting them.

2. Secure Secrets Storage
 ↳ What: Stop hardcoding passwords in your code and fetch them securely at runtime instead.
 ↳ Command/Tool: az keyvault secret show --name "DbPassword" --vault-name "MySecureVault" --query "value"
 Use Case: When your web app needs to connect to the database without exposing credentials in GitHub.

3. Passwordless Authentication
 ↳ What: Let your Azure services talk to each other securely without managing any credentials.
 ↳ Command/Tool: az webapp identity assign --name "MyWebApp" --resource-group "MyRG"
 Use Case: When your web app needs to read files from a storage account without using access keys.

4. Network Isolation
 ↳ What: Block all public internet traffic to your resources and only allow trusted connections.
 ↳ Command/Tool: az network nsg rule create --resource-group "MyRG" --nsg-name "MyNSG" --name "DenyInternet" --priority 1000 --direction Inbound --access Deny --source-address-prefix "*"
 Use Case: When your boss asks you to make sure the backend database cannot be accessed from the public internet.

5. Just-In-Time (JIT) Access
 ↳ What: Keep management ports closed by default and open them only when you need to do maintenance.
 ↳ Command/Tool: az security jit-policy request start --resource-group "MyRG" --name "default" --vm-name "ProdVM"
 Use Case: When you need to temporarily SSH into a production server to debug an urgent issue.

6. Activity Auditing
 ↳ What: Track every action taken in your cloud environment to investigate unexpected changes.
 ↳ Command/Tool: az monitor activity-log list --offset 1h --caller "admin@company.com"
 Use Case: When the application crashes at 3 AM and you need to see who made the last deployment.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by disabling all public access to your development databases today.
 ↳ Avoid using the "Owner" or "Contributor" roles for automated application scripts.

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Azure #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-05/morning/zero-trust-architecture-in-azure-trust-nobody-verify-everything-cheatsheet.pdf

---

*PDF: [zero-trust-architecture-in-azure-trust-nobody-verify-everything-cheatsheet.pdf](zero-trust-architecture-in-azure-trust-nobody-verify-everything-cheatsheet.pdf)*
