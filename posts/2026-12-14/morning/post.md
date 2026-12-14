# Morning Post -- 2026-12-14

**Topic:** Cloud & DevOps Tips

---

Every cloud engineer has wished they could manage AWS and Azure from the exact same screen...
(with real examples you can use right now)

1. Install Terraform
 ↳ What: The command-line tool that reads your code and builds your cloud infrastructure.
 ↳ Command/Tool: `terraform version`
 Use Case: When you want to check if Terraform is installed properly on your laptop before writing any code.

2. Initialize Providers
 ↳ What: The command that downloads the plugins needed to talk to both AWS and Azure.
 ↳ Command/Tool: `terraform init`
 Use Case: When you just created a new project folder and need to download the AWS and Azure connection tools.

3. Define AWS Provider
 ↳ What: A block of code telling Terraform which region to use in Amazon Web Services.
 ↳ Command/Tool: `provider "aws" { region = "us-east-1" }`
 Use Case: When your boss asks you to spin up a virtual server in AWS.

4. Define Azure Provider
 ↳ What: A block of code telling Terraform to connect to your Microsoft Azure account.
 ↳ Command/Tool: `provider "azurerm" { features {} }`
 Use Case: When your team needs to create a storage bucket in Azure right next to your AWS database.

5. Plan Your Changes
 ↳ What: A dry-run command that shows you what Terraform is going to build before it actually does it.
 ↳ Command/Tool: `terraform plan`
 Use Case: When you want to double-check your work so you don't accidentally delete production servers.

6. Apply Your Code
 ↳ What: The command that actually talks to AWS and Azure to create your real resources.
 ↳ Command/Tool: `terraform apply`
 Use Case: When you are ready to deploy your multi-cloud app for your company demo.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always start with a small test script before building a huge multi-cloud setup
 ↳ Never hardcode your cloud passwords directly into your Terraform files

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Terraform #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-14/morning/terraform-multi-cloud-manage-aws-azure-resources-in-one-codebase-cheatsheet.pdf

---

*PDF: [terraform-multi-cloud-manage-aws-azure-resources-in-one-codebase-cheatsheet.pdf](terraform-multi-cloud-manage-aws-azure-resources-in-one-codebase-cheatsheet.pdf)*
