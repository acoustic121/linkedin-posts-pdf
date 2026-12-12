# Morning Post -- 2026-12-12

**Topic:** Cloud & DevOps Tips

---

Every cloud engineer has had a mini-heart attack before running terraform apply...
(with real examples you can use right now)

1. create_before_destroy
 ↳ What: It builds your new resource first before deleting the old one to avoid downtime.
 ↳ Command/Tool: lifecycle { create_before_destroy = true }
 Use Case: When your boss asks you to update a live web server without taking the website offline.

2. prevent_destroy
 ↳ What: It acts like a safety lock that stops Terraform from accidentally deleting critical resources.
 ↳ Command/Tool: lifecycle { prevent_destroy = true }
 Use Case: When you want to make sure no one accidentally deletes your production database.

3. ignore_changes
 ↳ What: It tells Terraform to ignore specific manual changes made directly in the cloud console.
 ↳ Command/Tool: lifecycle { ignore_changes = [tags] }
 Use Case: When an autoscaler keeps changing your VM size and you don't want Terraform to fight it.

4. replace_triggered_by
 ↳ What: It forces a resource to recreate itself whenever another specific resource changes.
 ↳ Command/Tool: lifecycle { replace_triggered_by = [aws_subnet.main] }
 Use Case: When you want to automatically rebuild your EC2 instance if its subnet configuration changes.

5. terraform apply -replace
 ↳ What: A quick command to force Terraform to recreate a specific, broken resource without changing others.
 ↳ Command/Tool: terraform apply -replace="aws_instance.web"
 Use Case: When your app server gets corrupted and you need a clean redeployment right away.

6. terraform plan -out
 ↳ What: Saves your deployment plan to a file so you can apply the exact same changes safely.
 ↳ Command/Tool: terraform plan -out=tfplan
 Use Case: When you want to review the planned changes carefully before running them in production.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by using prevent_destroy on your databases today.
 ↳ Never run terraform apply in production without checking the plan output first.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-12/morning/terraform-lifecycle-block-create_before_destroy-prevent_destroy-more-cheatsheet.pdf

---

*PDF: [terraform-lifecycle-block-create_before_destroy-prevent_destroy-more-cheatsheet.pdf](terraform-lifecycle-block-create_before_destroy-prevent_destroy-more-cheatsheet.pdf)*
