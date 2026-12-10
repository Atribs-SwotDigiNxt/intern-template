# How the bootcamp works

Eight days. Seven are practice; one is graded.

| When | Where you work | What is scored |
|---|---|---|
| Days 1-7 | Your own **public** repositories on your personal GitHub account | Nothing |
| Day 8 | The private repository the bootcamp creates for you in its organisation | The final project |

The assignments, videos and announcements are in the bootcamp portal. Your instructor gives you its address and invites your GitHub account; sign in with GitHub.

## Days 1-7: explore

- Create your repositories with **Use this template** on this repository, and make them public. They are yours to keep and show to employers.
- Day 1 and Day 2 can each have their own repository.
- Use **one** repository for the Tracker from Day 3 to Day 7. It is what you bring to Day 8.
- Nothing is handed in, marked or reviewed. Work through the examples in each assignment and check them yourself.
- The product you build is described in [TRACKER_PRODUCT.md](TRACKER_PRODUCT.md).
- A workflow that runs in a public repository costs you nothing on standard GitHub runners.

## Day 8: the final project

1. Sign in to the portal, ask your instructor for your repository, and accept the invitation GitHub sends you.
2. In your Tracker repository, on `main` with everything committed:

   ```
   git remote add bootcamp <the address of your organisation repository>
   git fetch bootcamp
   git merge -s ours --allow-unrelated-histories bootcamp/main -m "chore: join the bootcamp repository"
   git push bootcamp main
   ```

   This keeps your files and history. No force-push is needed.
3. Work there through pull requests into `main`, and write `Day 8` under "Assignment / day".
4. The feature and a later change request appear in the portal. Do not publish them.

The final project is graded once, when your instructor starts the run: the whole Tracker plus the new feature, with hidden tests, security and quality checks. There is also a supervised exercise without AI tools and a short design interview. Workflows do not run in the organisation repository.

## Rules that apply on every day

- **Never commit a secret**: passwords, tokens, keys or `.env` files. A public repository is read by anyone, and history keeps what you delete. If it happens, revoke the secret at once and tell your instructor.
- **Never publish company material**: internal code, documents, names of customers, real personal data. Use made-up data.
- AI tools are allowed. Say how you used them in `AI_USAGE.md`. Never paste a secret or company material into an AI service.
- Your own work only. Looking at ideas is fine; copying another intern's code is not.
