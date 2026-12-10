# Morning Post -- 2026-12-10

**Topic:** Cloud & DevOps Tips

---

Every DevOps engineer has had a mini heart attack after accidentally deleting their Terraform state file.
(with real examples you can use right now)

1. Check Remote Version Control
 ↳ What: Finding a backup of your state file if you store it in S3 or GitLab.
 ↳ Command/Tool: aws s3api list-object-versions --bucket my-tf-state-bucket
 Use Case: When your teammate asks how the state disappeared and you need to check if versioning saved you.

2. Import Existing Resources Back
 ↳ What: Telling Terraform to reconnect with the real cloud infrastructure that is still running.
 ↳ Command/Tool: terraform import aws_instance.my_server i-1234567890abcdef0
 Use Case: When your virtual machine is running fine in AWS, but Terraform acts like it doesn't exist.

3. Use State Pull Command
 ↳ What: Downloading a remote state file directly to your local computer to inspect it.
 ↳ Command/Tool: terraform state pull > recovered_state.tfstate
 Use Case: When you need to grab the last known good state from a remote backend to debug a weird error.

4. Remove Missing Resources
 ↳ What: Clearing out broken references from your state so Terraform stops getting confused.
 ↳ Command/Tool: terraform state rm aws_instance.old_server
 Use Case: When Terraform keeps trying to delete a server that you already deleted manually last week.

5. Refresh State Manually
 ↳ What: Updating your local state file to match whatever is currently built in the cloud.
 ↳ Command/Tool: terraform refresh
 Use Case: When your cloud environment and your configuration file are out of sync.

6. Rebuild Using Target Flag
 ↳ What: Re-creating only the specific parts of your infrastructure that are missing.
 ↳ Command/Tool: terraform apply -target=aws_s3_bucket.data
 Use Case: When you need to fix a broken database bucket without messing up the rest of your app.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always enable versioning on your S3 bucket where you keep state files.
 ↳ Never manually edit the state JSON file with a text editor unless you enjoy pain.

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-10/morning/lost-your-terraform-state-file-here-is-how-you-recover-from-it-cheatsheet.pdf

---

*PDF: [lost-your-terraform-state-file-here-is-how-you-recover-from-it-cheatsheet.pdf](lost-your-terraform-state-file-here-is-how-you-recover-from-it-cheatsheet.pdf)*
