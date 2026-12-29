# Morning Post -- 2026-12-29

**Topic:** Cloud & DevOps Tips

---

Every developer has pushed code that they secretly hoped nobody would scan for security issues...
(with real examples you can use right now)

1. Secret Scanning
 ↳ What: Scanning your code to make sure you didn't accidentally leave passwords or API keys in it.
 ↳ Command/Tool: trufflehog github --repo https://github.com/your/repo
 Use Case: When you are about to push your code to GitHub and want to be sure you didn't accidentally commit your AWS keys.

2. Static Application Security Testing (SAST)
 ↳ What: Analyzing your source code for security weaknesses before it even runs.
 ↳ Command/Tool: semgrep --config auto
 Use Case: When you want to find common Python or JavaScript bugs before your code gets merged.

3. Software Composition Analysis (SCA)
 ↳ What: Checking your project's third-party packages for known security vulnerabilities.
 ↳ Command/Tool: npm audit
 Use Case: When your team uses dozens of open-source libraries and you need to make sure none of them are compromised.

4. Container Image Scanning
 ↳ What: Checking your Docker images for security issues before they are sent to production.
 ↳ Command/Tool: trivy image python:3.9-slim
 Use Case: When your lead asks you to build a Dockerfile and you want to choose the safest base image.

5. Infrastructure as Code (IaC) Scanning
 ↳ What: Checking your cloud configuration files for misconfigurations before deploying them.
 ↳ Command/Tool: tfsec .
 Use Case: When you're setting up an S3 bucket and want to make sure it's not accidentally public to the world.

6. Linting for Dockerfiles
 ↳ What: Analyzing your Dockerfile for security best practices, like not running as the root user.
 ↳ Command/Tool: hadolint Dockerfile
 Use Case: When you want to make sure your container is built securely before it reaches the CI/CD pipeline.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by adding just one scanner to your local git hook before automating everything.
 ↳ Avoid ignoring "low" severity warnings because they can add up to a major breach later.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Security #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-29/morning/cicd-security-shift-left-catch-vulnerabilities-before-they-hit-prod-cheatsheet.pdf

---

*PDF: [cicd-security-shift-left-catch-vulnerabilities-before-they-hit-prod-cheatsheet.pdf](cicd-security-shift-left-catch-vulnerabilities-before-they-hit-prod-cheatsheet.pdf)*
