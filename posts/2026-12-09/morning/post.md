# Morning Post -- 2026-12-09

**Topic:** Cloud & DevOps Tips

---

Every DevOps engineer remembers the disaster of overwriting a teammate's infrastructure...
(with real examples you can use right now)

1. Remote Backend Setup
 ↳ What: Storing your Terraform state file safely in the cloud instead of your local laptop.
 ↳ Command/Tool: terraform init
 Use Case: When you want your team to collaborate on the same infrastructure without sharing files over Slack.

2. S3 State Storage
 ↳ What: An AWS service used to keep your Terraform state file secure and centralized.
 ↳ Command/Tool: backend "s3" block
 Use Case: When your manager asks where the master list of our cloud servers is kept.

3. State Locking with DynamoDB
 ↳ What: A lock mechanism that stops two people from changing infrastructure at the exact same time.
 ↳ Command/Tool: dynamodb_table attribute
 Use Case: When you and your teammate both run 'apply' at 2 PM and need to avoid breaking the database.

4. State List Inspection
 ↳ What: A safe way to see what resources Terraform is currently tracking without making changes.
 ↳ Command/Tool: terraform state list
 Use Case: When you need to check if a specific server is managed by Terraform before manually deleting it.

5. Terraform Workspaces
 ↳ What: Separate environments like dev and prod managed by the same configuration file.
 ↳ Command/Tool: terraform workspace new dev
 Use Case: When you need to test a risky network change in Dev before touching Production.

6. State Pull for Debugging
 ↳ What: Downloading the remote state to your local machine for safe, read-only inspection.
 ↳ Command/Tool: terraform state pull
 Use Case: When the build fails at 3 AM and you need to inspect the state metadata locally.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start with a local state first to understand how it works, then migrate it to S3.
 ↳ Never manually edit the terraform.tfstate file directly as it will corrupt your setup.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-09/morning/terraform-remote-backend-why-you-should-never-use-local-state-in-teams-cheatsheet.pdf

---

*PDF: [terraform-remote-backend-why-you-should-never-use-local-state-in-teams-cheatsheet.pdf](terraform-remote-backend-why-you-should-never-use-local-state-in-teams-cheatsheet.pdf)*
