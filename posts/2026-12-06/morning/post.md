# Morning Post -- 2026-12-06

**Topic:** Cloud & DevOps Tips

---

Every time you run Terraform, it remembers what it built using one secret file...
(with real examples you can use right now)

1. The Terraform State File
 ↳ What: A JSON record book that matches your cloud resources to your code.
 ↳ Command/Tool: terraform.tfstate
 Use Case: When your boss asks you to check what servers are currently running in AWS.

2. Local State Storage
 ↳ What: Saving the record book right on your laptop in your project folder.
 ↳ Command/Tool: terraform apply
 Use Case: When you are just practicing a new script by yourself on a Saturday afternoon.

3. Remote Backend Storage
 ↳ What: Storing the record book safely in the cloud instead of your personal computer.
 ↳ Command/Tool: bucket = "my-terraform-state"
 Use Case: When your teammates need to deploy code without accidentally deleting your servers.

4. State Locking
 ↳ What: A digital lock that stops two people from editing the cloud at the exact same time.
 ↳ Command/Tool: dynamodb_table = "state-locks"
 Use Case: When you and your coworker hit 'enter' on terraform apply at the exact same second.

5. Checking State Resources
 ↳ What: A quick command to list every single item Terraform is currently tracking.
 ↳ Command/Tool: terraform state list
 Use Case: When you forgot the exact name of the S3 bucket you created yesterday.

6. Refreshing the State
 ↳ What: Asking the cloud 'are you still there?' to update your record book.
 ↳ Command/Tool: terraform refresh
 Use Case: When someone deleted a virtual machine manually in the AWS console and you need to sync up.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always back up your state file before running big updates.
 ↳ Never manually edit the state file with a text editor.

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-06/morning/terraform-state-file-explained-what-it-is-where-it-lives-why-it-matters-cheatsheet.pdf

---

*PDF: [terraform-state-file-explained-what-it-is-where-it-lives-why-it-matters-cheatsheet.pdf](terraform-state-file-explained-what-it-is-where-it-lives-why-it-matters-cheatsheet.pdf)*
