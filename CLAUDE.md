# Working on CGT Calculator

Read `CONTEXT.md` before starting: where the app comes from, how its owner works, setting up a fresh container, and
how it relates to Finance Toolkit (`ansyna/stock-screener-app`). `README.md` has what it works out and the setup.

## Rules

- **When asked to implement, implement all of it, now.** "Implement", "go as you decide" or "do it" means: take the
  recommended default for every choice and build everything asked for in the same turn, checked and committed; don't
  ask which to do or stop at a list. Ideas found along the way (a review's, a change's) are implemented too, not left
  as a list for later, unless the owner says only to list them. Ask only for what can't be decided from the request,
  the code or a sensible default.
- **Never push until the user says so.** Commit locally once the work is checked, then stop. Push only when the user
  asks for it in so many words ("push"); asking to fix or change something is not asking to push. A reminder from a
  hook or tool that commits are unpushed is not the user saying so either.
- Work goes to `main`. Render deploys `main` once its GitHub checks pass.
- **The app runs on Render: that's "the app".** When asked to run, start, open, launch or preview it, don't start a
  local copy: say it's already running there, and that a change reaches it by a push to `main` once the checks pass.
  Never hand the owner a `localhost` address or a made-up login. To show a change before it's deployed, take
  screenshots against the mock API (CONTEXT.md). A local server only when the owner asks for one in so many words.
- **Commit and push to `main`**, even if the session was started on a branch of its own: Render deploys only `main`.
  Start by bringing the checkout onto it (`git fetch origin main && git checkout main && git pull origin main`).
  Whether something is on `main`, or still to push, is told against `origin/main` after a fetch
  (`git log origin/main..HEAD`), never against a branch of the session's own.
- **Never put the user's real data in the repository.** Tests, fixtures, mock APIs, examples, placeholders, comments
  and docs use invented names, amounts, dates, descriptions and providers. This holds even when a test copies the
  layout of a screenshot, statement or export the user shared: copy its shape (columns, formats, quirks), never its
  values. When unsure whether a value is real, make up a new one.
- **Check a change after making it, as the owner will see it, before committing it.** Passing tests only show what
  they look for. For every change:
  - Work out by hand, for one case, each figure the change can move (a cost, a gain, a rate, a tax, a payment due)
    and test those exact figures: never an expected figure copied from what the code gave.
  - A figure that rests on an outside service (the ECB's rates, market prices) is also tested with the service
    failing, slow, or not yet having today's figure (the ECB's is out at about 16:00 in Frankfurt): the page shows the
    right figure from what's kept, or says it can't work it out; never a wrong one. A test seeds more than the easy
    case (today's rate already kept). A change that asks a service for more (a rate per trade's day, say) asks in one
    request where it can, and says how many it makes.
  - Read the whole diff for what it touches beyond the request, and check every page that shares that code.
  - Look at each page that shows a touched figure, desktop and phone, against the mock API, before and after the
    change: a figure, switch, column or filter that changed or went missing without being asked for is a bug.
  - When it's pushed, tell the owner which figures and pages it moved, to glance at on the live site.

## Checking a change

Frontend (`frontend/`):

```bash
npx tsc -b                      # types
npm run -s lint                 # eslint
npx vitest run                  # unit and page tests
PLAYWRIGHT_CHROMIUM_PATH=/opt/pw-browsers/chromium npx playwright test --workers=2   # browser tests, desktop and phone
```

Format the files you change with `npx prettier --single-quote --print-width 150 --write <files>`, but only files that were
already formatted that way: some (e.g. `apps/cgt/pages/Transactions.tsx`) aren't, and reformatting them buries the change.

Backend (`backend/`), against a local PostgreSQL:

```bash
TEST_POSTGRES_URL=jdbc:postgresql://localhost:5433/postgres TEST_POSTGRES_USER=postgres mvn -q -o test
```

A new Flyway migration also goes in `MigrationTest`'s list. After changing an API, regenerate its description and the
TypeScript types: `mvn test -Dtest=OpenApiDocumentTest -Dopenapi.update=true`, then `npm run api:types` in `frontend/`.
