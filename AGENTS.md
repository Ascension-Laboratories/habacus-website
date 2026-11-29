<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Habacus website: agent instructions

Next.js marketing site (also serves the iOS/Android app-link files in `public/.well-known/`). This file is the
single source of truth for coding agents and humans working in this repo (`CLAUDE.md` only points here). Keep
it short, link to deeper docs instead of copying them, and update it in the same PR when the workflow changes.

## Branches and PRs

- Every feature branch is squash-merged into `staging` through a PR whose base is `staging`, never `main`.
- `main` is production (Vercel deploys it) and equals the latest release. It is fast-forwarded from `staging`
  by the manual **Promote** workflow (`.github/workflows/promote.yml`, Actions tab, `workflow_dispatch`),
  which fails if a fast-forward isn't possible. Never push to `main` directly. The site is not versioned: no
  tags and no release PRs.
- Never merge `main` or `staging` into a feature branch. Rebase, then `git push --force-with-lease` (never plain
  `--force`). No merge commits on PR branches.
- Other agents work in this repo at the same time. Use a separate git worktree per task and never switch
  branches in a shared checkout. Don't touch other people's open PRs or branches.
- Never commit `.env` files or secrets.
- Titles use Conventional Commits (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `perf`; `!` for
  breaking) and end with the Linear ticket: `fix(nav): keep menu open on resize (HAB-179)`.

## Linear

Work is tracked in the Linear team HAB (Habacus Engineering).

- Every PR references its ticket. Put the ticket id in the branch name (use Linear's suggested git branch name,
  e.g. `hardivhk/hab-123-short-title`), in the PR title, and write `Closes HAB-123` (or `Part of HAB-123` for
  partial work) in the PR body. Linear then links the PR and moves the ticket itself. The PR template asks for it.
- No ticket yet? Search with `list_issues` for a duplicate first, then create one in the right project. Label it
  `agent` if an agent can do it, `human` if it needs a person (accounts, portals, deploys, real-device
  checks, decisions).
- Projects: Habacus Beta Launch, Server Rollout (v0.1.0), Audit Fixes, Post-launch (ASO and Android).
  Labels: `human`/`agent`, `blocked`, `decision`, `audit`, `social`, `analytics`, `ci`, `beta`, `v3`, plus
  Bug/Feature/Improvement.
- Priority is urgency only: Urgent is a critical-path blocker, High is must-have for beta.
- Don't mark tickets Done by hand when a merged PR will do it. Never cancel or delete tickets.
- Put findings, device-check results and blockers in ticket comments. Use sub-issues for pieces of larger work.
- Write ticket text in short sentences with consistent terms. Long implementation detail goes in a collapsible
  `+++ Agent notes` section at the end.

## Verify

There is no test suite. Run these locally before opening a PR:

```bash
npm run lint
npm run build
```

GitHub Actions may be unavailable (billing), so run them locally and say so in the PR test plan. For changes
you need to see in a browser, follow `.claude/skills/verify/SKILL.md`.

## Key docs

- `README.md`: running the site and the branch flow
- `.github/workflows/promote.yml`: the release (promote) workflow

## TODOs

### Replace the placeholder Android signing fingerprint (blocks Android password autofill)

`public/.well-known/assetlinks.json` is the Android counterpart of the iOS
`apple-app-site-association` file. It currently contains the placeholder
`REPLACE_ME_WITH_SHA256_CERT_FINGERPRINT`, so **Android autofill/credential
saving for `com.habacus.app` will not work until it is replaced.** Agents: tell
the user about this whenever you touch the website, auth, or Android release
work, until it is done.

What to do (needs the user, since the fingerprint comes from their signing keys):

1. Get the SHA-256 fingerprint of each certificate Android builds are signed with:
   - **EAS / internal (APK) builds:** run `npx eas-cli credentials -p android`
     in `habacus-app`, pick the build profile, then Keystore, and copy the
     `SHA256 Fingerprint`. The keystore is created by the first
     `eas build -p android`.
   - **Google Play builds:** Play Console → Release → Setup → App signing →
     "App signing key certificate" → SHA-256. Google re-signs store installs
     with this key, so the EAS key alone is not enough for the store. (There is
     no Play Console account yet.)
2. Replace the placeholder in `sha256_cert_fingerprints` with the real value(s),
   colon-separated uppercase hex (`AA:BB:...:FF`). The array accepts several
   fingerprints, so list the EAS and Play keys together.
3. Commit, push and deploy, then confirm `https://habacus.co/.well-known/assetlinks.json`
   returns 200 as `application/json` with no redirect (apex must not redirect to `www`).
4. Verify with
   `https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://habacus.co&relation=delegate_permission/common.get_login_creds`
   and check the package name and fingerprint come back.
5. Delete this TODO.

The app side needs no change: `android.package` is already `com.habacus.app`
and the login/signup fields already set `autoComplete`, which Android maps to
autofill hints.
