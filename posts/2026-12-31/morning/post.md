# Morning Post -- 2026-12-31

**Topic:** Cloud & DevOps Tips

---

Every developer has pushed code to production and prayed it doesn't break the app...
(with real examples you can use right now)

1. What is a Feature Flag?
 ↳ What: A simple on/off switch in your code that lets you hide or show new features without deploying again.
 ↳ Command/Tool: Unleash or LaunchDarkly
 Use Case: When your boss asks you to hide a buggy shopping cart button while everyone else keeps shopping.

2. Creating Your First Flag
 ↳ What: Writing a basic if-else condition that checks if a feature is enabled for your users.
 ↳ Command/Tool: if (flags.isEnabled('new-login'))
 Use Case: When you want only beta testers to see the new dark mode before releasing it to the whole world.

3. Targeting Specific Users
 ↳ What: Turning on a feature for just one email address or company instead of all users.
 ↳ Command/Tool: User context targeting in PostHog
 Use Case: When you want to test a new payment page safely using only your own company email address.

4. Percentage Rollouts
 ↳ What: Showing the new feature to a small slice of users, like 5%, to see if it causes errors.
 ↳ Command/Tool: Rollout percentage slider in ConfigCat
 Use Case: When your app crashes at 3am because a new feature broke the database under heavy traffic.

5. Killing a Bad Feature
 ↳ What: Instantly turning off a broken feature from a dashboard without rewriting or pushing new code.
 ↳ Command/Tool: Emergency kill-switch toggle
 Use Case: When users report that the new search bar is returning blank pages and you need to revert instantly.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Start by wrapping just one small button or text change in a feature flag today.
 ↳ Don't leave old feature flags in your code forever; delete them once the feature is fully launched.

- - - 

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #FeatureFlags #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-12-31/morning/feature-flags-deploy-unfinished-features-safely-to-production-cheatsheet.pdf

---

*PDF: [feature-flags-deploy-unfinished-features-safely-to-production-cheatsheet.pdf](feature-flags-deploy-unfinished-features-safely-to-production-cheatsheet.pdf)*
