# Morning Post -- 2027-01-02

**Topic:** Cloud & DevOps Tips

---

Every developer has had that mini-heart attack when deploying database changes to production.
(with real examples you can use right now)

1. Local Migration Testing
 ↳ What: Running your database changes in a safe, isolated container before pushing to Git.
 ↳ Command/Tool: docker run --name pg-test -e POSTGRES_PASSWORD=secret -d postgres:15
 Use Case: When you want to see if your SQL script actually works without messing up your computer.

2. Auto-Generating Schema Changes
 ↳ What: Letting your framework automatically write the safe SQL change files for you.
 ↳ Command/Tool: npx prisma migrate dev --name init
 Use Case: When your boss asks you to add a new "profile_picture" column to the users table by EOD.

3. Dry-Run SQL Checks
 ↳ What: Testing your migration script to see exactly what queries it will run without changing data.
 ↳ Command/Tool: npx prisma migrate diff --from-empty --to-schema-datamodel ./prisma/schema.prisma --script
 Use Case: When you want to double-check that your migration won't accidentally wipe out your tables.

4. Automating CI/CD Run
 ↳ What: Running your database updates automatically during your GitHub actions build process.
 ↳ Command/Tool: migrate -path ./migrations -database "postgres://localhost:5432/db" up
 Use Case: When you want the database to update itself right before your new app version goes live.

5. Safe Schema Rollbacks
 ↳ What: Instantly reverting the last applied database change if something goes wrong.
 ↳ Command/Tool: npx sequelize-cli db:migrate:undo
 Use Case: When the app crashes at 3 AM and you need to safely return to the previous database version.

6. Restricting Direct DB Access
 ↳ What: Forbidding direct manual SQL changes to the production database by using read-only backups.
 ↳ Command/Tool: pg_dump -U read_only_user -d production_db > backup.sql
 Use Case: When you need to stop team members from making risky "quick hotfixes" directly on live servers.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Always test your rollbacks locally before you run your main migration on production.
 ↳ Never manually edit a migration file after it has already been committed to Git.

- - -

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Database #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2027-01-02/morning/database-migrations-in-cicd-how-to-schema-change-without-breaking-prod-cheatsheet.pdf

---

*PDF: [database-migrations-in-cicd-how-to-schema-change-without-breaking-prod-cheatsheet.pdf](database-migrations-in-cicd-how-to-schema-change-without-breaking-prod-cheatsheet.pdf)*
