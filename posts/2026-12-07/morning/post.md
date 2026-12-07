# Morning Post -- 2026-12-07

**Topic:** Cloud & DevOps Tips

---

Every DevOps engineer eventually faces the nightmare of manual 'click-ops' resources...
(with real examples you can use right now)

1. The Empty Resource Block
 ↳ What: Creating a placeholder block in your code so Terraform knows where to map the imported resource.
 ↳ Command/Tool: resource "aws_s3_bucket" "my_bucket" {}
 Use Case: When your team created a critical storage bucket manually and you need to bring it into your code.

2. The Classic Import Command
 ↳ What: The traditional command that links your real-world cloud resource to your Terraform state file.
 ↳ Command/Tool: terraform import aws_s3_bucket.my_bucket manually-created-bucket-name
 Use Case: When your boss asks you to quickly manage a single manual server using your existing Terraform setup.

3. The Modern Import Block
 ↳ What: A declarative, code-first way introduced in Terraform 1.5 to import resources without running dangerous CLI commands.
 ↳ Command/Tool: import { to = aws_s3_bucket.my_bucket id = "manually-created-bucket-name" }
 Use Case: When you want to review and plan your imports safely before modifying your infrastructure.

4. Configuration Generation
 ↳ What: Instructing Terraform to automatically write the resource block files for you during the import process.
 ↳ Command/Tool: terraform plan -generate-config-out=generated.tf
 Use Case: When you are importing a complex resource with 50 settings and you do not want to write them by hand.

5. Verifying with Plan
 ↳ What: Running a dry-run to ensure your newly written code perfectly matches the live resources in the cloud.
 ↳ Command/Tool: terraform plan
 Use Case: When you want to sleep peacefully knowing Terraform won't destroy and recreate your live database tomorrow.

6. The State List Check
 ↳ What: Double-checking that your manually created resource is now successfully tracked in Terraform's tracking list.
 ↳ Command/Tool: terraform state list
 Use Case: When you need to confirm to your lead that the manual resource is finally under proper IaC control.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by importing a simple, free resource like a single S3 bucket or a random provider string before touching live databases.
 ↳ Never run 'terraform apply' immediately after an import without running 'terraform plan' first to check for unintended recreation warnings.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-07/morning/terraform-import-bring-manually-created-infrastructure-under-iac-control-cheatsheet.pdf

---

*PDF: [terraform-import-bring-manually-created-infrastructure-under-iac-control-cheatsheet.pdf](terraform-import-bring-manually-created-infrastructure-under-iac-control-cheatsheet.pdf)*
