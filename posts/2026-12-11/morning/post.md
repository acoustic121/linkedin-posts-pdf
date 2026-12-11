# Morning Post -- 2026-12-11

**Topic:** Cloud & DevOps Tips

---

Every cloud engineer has struggled with managing separate Terraform folders for dev, staging, and prod...
(with real examples you can use right now)

1. Create a Workspace
 ↳ What: Create a new virtual environment that keeps its own separate state file.
 ↳ Command/Tool: terraform workspace new dev
 Use Case: When your manager asks you to quickly spin up a brand new development sandbox.

2. List All Workspaces
 ↳ What: Get a quick bird's-eye view of all the active environments you have created.
 ↳ Command/Tool: terraform workspace list
 Use Case: When you start your shift and need to check which environments already exist.

3. Switch Environments
 ↳ What: Instantly jump from one workspace to another to change your active context.
 ↳ Command/Tool: terraform workspace select staging
 Use Case: When the QA team needs a configuration update applied to the staging environment right now.

4. Verify Your Location
 ↳ What: Display the name of the workspace you are currently standing in.
 ↳ Command/Tool: terraform workspace show
 Use Case: When you are about to run a plan and want to be absolutely sure you aren't in production.

5. Dynamic Resource Naming
 ↳ What: A built-in variable that inserts the active workspace's name directly into your code.
 ↳ Command/Tool: terraform.workspace
 Use Case: When you want your S3 bucket to automatically be named 'my-app-bucket-dev' or 'my-app-bucket-prod'.

6. Clean Up Workspaces
 ↳ What: Delete a workspace you no longer need once its environment is destroyed.
 ↳ Command/Tool: terraform workspace delete dev
 Use Case: When a temporary testing phase is finished and you want to clean up your workspace list.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always run 'terraform workspace show' before running 'terraform apply' to avoid expensive mistakes.
 ↳ Do not use workspaces as a hard security boundary between entirely different AWS or Azure accounts.

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-11/morning/terraform-workspaces-manage-dev-staging-prod-with-one-codebase-cheatsheet.pdf

---

*PDF: [terraform-workspaces-manage-dev-staging-prod-with-one-codebase-cheatsheet.pdf](terraform-workspaces-manage-dev-staging-prod-with-one-codebase-cheatsheet.pdf)*
