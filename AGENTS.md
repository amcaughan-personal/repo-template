# Instructions for agents

Read `README.md` first: it says what this project is and how to run it. Keep it current.

- Generated files go in `out/`, private or very large ones in `private/`, and credentials in
  `.env`. All are gitignored; everything the project can't run without is committed.
- Never commit secrets or personal details, even in a private repo: history keeps them.
- Pin dependency versions.
- Pin GitHub Actions to a full commit SHA. Reuse the org's `shared-workflows` before writing CI.
- Keep it simple: don't add tooling, CI jobs or structure the project doesn't need yet.

Add what's specific to this project below: commands to test it, conventions, things to avoid.
