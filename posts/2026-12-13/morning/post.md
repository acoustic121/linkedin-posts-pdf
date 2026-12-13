# Morning Post -- 2026-12-13

**Topic:** Cloud & DevOps Tips

---

Every Terraform beginner has accidentally saved an API key in a state file...
(with real examples you can use right now)

1. The State File Danger Zone
 ↳ What: Your `terraform.tfstate` file saves everything in plain text, making it a goldmine for hackers if shared.
 ↳ Command/Tool: `terraform show`
 Use Case: When your team lead asks why the database password is visible in git history.

2. Environment Variables
 ↳ What: Passing secrets safely from your terminal session without hardcoding them in your code.
 ↳ Command/Tool: `export TF_VAR_db_password="mysecret123"`
 Use Case: When you are running code locally and need to connect to a test database.

3. HashiCorp Vault Integration
 ↳ What: A secure digital safe that stores your passwords and hands them to Terraform only when needed.
 ↳ Command/Tool: `data "vault_generic_secret" "my_secret"`
 Use Case: When security at your company bans plain text passwords anywhere in the codebase.

4. Cloud Secret Managers
 ↳ What: Using AWS or Azure native secret vaults to keep keys completely out of your workspace.
 ↳ Command/Tool: `aws secretsmanager get-secret-value`
 Use Case: When your app crashes at 3am because an API key expired and you need a clean reload.

5. Marking Sensitive Variables
 ↳ What: Telling Terraform to hide secret values with asterisks in your terminal output.
 ↳ Command/Tool: `sensitive = true`
 Use Case: When you present your screen in a team meeting and don't want everyone seeing your API token.

6. Remote State Encryption
 ↳ What: Locking your state file away in an encrypted cloud bucket so no one can read it.
 ↳ Command/Tool: `backend "s3" { encrypt = true }`
 Use Case: When multiple people are working on the same project and need secure storage.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always add `terraform.tfstate` to your `.gitignore` file immediately.
 ↳ Never commit your `.tfvars` files containing passwords to GitHub.

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-13/morning/terraform-secrets-management-keep-api-keys-out-of-state-files-cheatsheet.pdf

---

*PDF: [terraform-secrets-management-keep-api-keys-out-of-state-files-cheatsheet.pdf](terraform-secrets-management-keep-api-keys-out-of-state-files-cheatsheet.pdf)*
