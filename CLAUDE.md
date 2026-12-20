# trip-trainer

Trip phrasebook app → github.com/ahare63/trip-trainer (public, MIT), GitHub Pages from `main` at
https://ahare63.github.io/trip-trainer/. This repo is public: never commit personal notes or real booking data.
Personal, machine-specific notes live in `CLAUDE.local.md` (not committed). Sessions run on the owner's laptop or in
Claude Code cloud sessions (the Claude app).

## Commits
- Commit only as `Adam Hare <25418796+ahare63@users.noreply.github.com>`. Never change git config; pass the identity
  per commit: `git -c user.name="Adam Hare" -c user.email=25418796+ahare63@users.noreply.github.com commit ...`.
  Never force-push.

## Workflow
- Specs live in `docs/specs/`. The user pre-approved merging PRs once CI and review pass. No
  linter, by choice.
- Tests are dependency-free Node scripts: CI (`validate.yml`) runs `node tools/validate.js`, each `tools/test-*.js`
  and `tools/bundle.js`. Run the same before a PR.
- Screenshot checks need Playwright. jsdelivr 503s after ~45 rapid fetches; unpkg serves the same npm files.

## Cloud sessions (Claude app)
- No setup or extra network access is needed: the app's network calls happen in the user's browser.
- `gh pr` and `gh issue` fail there (the GitHub proxy rejects GraphQL); use `gh api` with REST endpoints, e.g.
  `gh api repos/ahare63/trip-trainer/pulls -f title=... -f head=<branch> -f base=main -f body=...`, and
  `gh api -X PUT repos/ahare63/trip-trainer/pulls/<n>/merge -f merge_method=merge` to merge.

## Preferences
- Cards are what a local actually says, not textbook forms ("Sorry" = the casual bump-into-someone word,
  "No" = "No, thanks", JP 違います not いいえ).
- OpenMoji outline icons only (Fluent and OpenMoji colour rejected as off-style). No characters on
  production-card fronts: he doesn't read hanzi, and it would turn recall into reading.
- He adds bookings one at a time with the single-card forms; generator dedup was declined.
