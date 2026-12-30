# Morning Post -- 2026-12-30

**Topic:** Cloud & DevOps Tips

---

Ever waited 20 minutes for a pipeline to finish, only for it to fail randomly on a test that passed yesterday?
(with real examples you can use right now)

1. Retry Flaky Tests
 ↳ What: Automatically running a failed test a second time to see if it passes.
 ↳ Command/Tool: pytest --reruns 2
 Use Case: When your automated test fails because the test server was slow for a split second.

2. Isolate Network Calls
 ↳ What: Stopping your tests from calling the real internet so they never fail due to bad Wi-Fi.
 ↳ Command/Tool: Responses (Python library) or Nock (Node.js)
 Use Case: When your CI pipeline fails just because GitHub's API took too long to reply.

3. Add Explicit Wait Times
 ↳ What: Telling your test script to pause and wait for a button to load instead of guessing.
 ↳ Command/Tool: Selenium/Playwright waitForSelector()
 Use Case: When your UI test clicks a button before the page has even finished loading.

4. Reset Test Database
 ↳ What: Clearing out old test data so every run starts with a clean slate.
 ↳ Command/Tool: Docker Compose down && docker compose up
 Use Case: When your test fails because the previous test left behind duplicate user accounts.

5. Fix Time Zones
 ↳ What: Forcing your test environment to use UTC time so date checks never fail globally.
 ↳ Command/Tool: TZ=UTC npm test
 Use Case: When your time-based test passes on your laptop but fails in the cloud server.

6. Run Tests in Parallel Safely
 ↳ What: Running multiple tests at once without them stepping on each other's toes.
 ↳ Command/Tool: pytest -n auto
 Use Case: When you need your test suite to finish in 2 minutes instead of 20.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Fix the root cause of flaky tests instead of just adding endless retries.
 ↳ Avoid writing tests that depend on the exact current time or live internet data.

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #CICD #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-30/morning/flaky-tests-in-cicd-what-they-are-and-how-to-eliminate-them-cheatsheet.pdf

---

*PDF: [flaky-tests-in-cicd-what-they-are-and-how-to-eliminate-them-cheatsheet.pdf](flaky-tests-in-cicd-what-they-are-and-how-to-eliminate-them-cheatsheet.pdf)*
