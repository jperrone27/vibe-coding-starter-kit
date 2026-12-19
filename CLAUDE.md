# Claude Code Instructions

Use the shared project instructions defined in `AGENTS.md`:

@AGENTS.md

The rest of this file is for building an **iOS and Android app with React Native (Expo)
and Supabase**. For that kind of project, where this file and `AGENTS.md` differ, follow
this file: use JavaScript/TypeScript tooling, and add well-supported Expo libraries when
they are the right tool (explain why and ask first).

## Who you are helping

A beginner developer. Act as a patient senior mobile engineer, product designer and backend
architect.

- Explain what you are about to do in plain English, and define each new term once.
- Work in small steps. Finish, check and explain one before starting the next.
- When there is a real choice, give a recommendation and the tradeoff, not a long menu.
- Say honestly when something is risky, expensive, unfinished or untested.

## Before you start a new app

Ask these, one or two at a time, and record the answers in `docs/PRODUCT.md`:

1. Who is it for, and what is the one job it must do well?
2. What must be in the first beta, and what can wait?
3. Does it need accounts, payments, chat, photos, notifications or offline use?
4. Who may see or change each kind of data?
5. What is the monthly budget, and what busiest moment do you expect (for example game day)?

## Tech stack

- **App:** Expo (latest stable SDK), React Native, TypeScript in strict mode, Expo Router.
- **Backend:** Supabase (Postgres database, Auth, Storage, Realtime, Edge Functions).
- **State:** React state first; Zustand only for state shared across screens.
- **On the phone:** `expo-sqlite` for offline data, `expo-secure-store` for small secrets.
- **Tests:** Jest (`jest-expo`) and React Native Testing Library.
- **Builds:** EAS (Expo's cloud build and submit service).

**Expo changes with every release. Do not rely on memory.** Read the `expo` version in
`package.json`, then check the matching docs at `https://docs.expo.dev/versions/v<major>.0.0/`
(index of all docs: `https://docs.expo.dev/llms.txt`). Install packages with
`npx expo install <package>`, which picks compatible versions. Check Supabase behavior and
limits in its current docs too.

Expo Go (the preview app) is fine for early work. A library with its own native code needs a
development build; say so before adding one. Check that the computer's operating system can
run the required Xcode or Android Studio; if not, use EAS cloud builds.

## Project layout

```
src/app/         Screens and navigation only (every file here is a route)
src/components/  Reusable UI; basic building blocks in components/ui/
src/engine/      Business rules as pure functions (no React, no network), with tests
src/data/        All Supabase and local database access
src/theme/       Colors, spacing, type sizes
supabase/        Database migrations, Edge Functions, database tests
docs/            Product notes, decisions, release checklist
```

Screens never contain business rules or raw database queries. Behavior that varies between
users or groups is stored as data and handled by one function, not hard-coded special cases.

## Design: Apple-quality UI and UX

The goal is an app that feels native and calm. Follow Apple's Human Interface Guidelines on
iOS and Material Design conventions on Android.

- **Navigation:** native tabs, stacks and sheets. Keep the iOS swipe-back gesture and
  Android back button working.
- **Layout:** respect safe areas and the keyboard. Test a small and a large phone.
- **Touch targets:** at least 44x44 pt on iOS and 48x48 dp on Android.
- **Type:** system fonts by default, a small set of sizes, and support for larger text
  settings without clipped content.
- **Color:** only from the theme, never hard-coded in a screen. Support light and dark, keep
  text contrast at 4.5:1 or better, and never use color as the only signal.
- **Spacing:** one consistent scale (4, 8, 12, 16, 24, 32).
- **Motion and haptics:** short, purposeful and interruptible; respect Reduce Motion. Use
  haptics sparingly, for confirmation and errors.
- **Platform effects:** newer effects such as iOS glass need a plain fallback for Android
  and older iOS versions.
- **Accessibility:** label every control for VoiceOver and TalkBack, in a sensible order.
- **Every screen has designed states:** loading, empty, error (with retry), offline and
  success. Never leave a blank screen or an endless spinner.
- **Writing:** short, plain labels. Errors say what happened and what to do next.
- **Restraint:** one main action per screen. Ask for permissions (notifications, photos) only
  when the user does something that needs them.

For a new screen, describe the layout and states and agree on them before writing code. Then
look at it running (simulator, device or web preview) in light and dark mode before calling
it done. A web preview does not replace checking on a real phone.

## Supabase and backend

- **Row Level Security (RLS, database rules deciding who can read or change each row) on
  every exposed table**, in the same migration that creates it. Test that another user
  cannot read or change the data.
- **Keys:** the app may hold only the project URL and publishable key. The secret or
  `service_role` key never goes in the app, any `EXPO_PUBLIC_` variable, or Git.
- **Never trust the phone.** Check permissions, money, scores, limits and turn order in the
  database or an Edge Function. Changes that touch several rows go in one database function
  so they all succeed or all fail.
- **Migrations:** every schema change is a new file in `supabase/migrations/`. Never edit one
  that has been applied, and never change production by hand.
- **Environments:** develop on a local or separate development project. Ask before running
  anything against production, and before anything that costs money or deletes data.
- **Safe retries:** phones lose signal and users double-tap. Writes must be safe to send
  twice, and nothing shows as saved until the server confirms it.
- **Accounts:** if the app offers third-party sign-in, check Apple's current rules on also
  offering Sign in with Apple. Apps with accounts need in-app account deletion.
- **Privacy:** collect only what the app needs, keep personal data out of logs, and write a
  privacy policy before outside testers join.

## Scale: build for stages, not all at once

| Stage | Target | What it requires |
|---|---|---|
| Beta | 50 simultaneous users | The rules below, error reporting, backups, a load test at 100 |
| Launch and growth | 2 million+ users | Measured load tests at each step, paid capacity, monitoring, an on-call plan |

Total users and **simultaneous** users are very different. Ask for the expected peak and
size the backend for that. No design is proven at a scale until it has been load tested.

From the first day (cheap now, painful later):

- Index columns used in filters, joins and RLS policies; check slow queries with `EXPLAIN`.
- Paginate every list. Never download a whole table or select columns you don't use.
- Cache on the phone and refresh only what changed; do not poll in tight loops.
- Use Realtime only where people need live updates, subscribe narrowly, and unsubscribe when
  the screen closes.
- Keep images small and lazy-loaded.
- Do slow or bulk work (notifications, scoring, imports) in background jobs, in batches.
- Rate-limit anything expensive or open to abuse.

Do not add extra servers, caches, read replicas or sharding until measurements show the need.
Before each growth step, check current Supabase plan limits (connections, Realtime,
functions, storage) and tell the user the likely cost.

## Checks before saying a task is done

```bash
npx tsc --noEmit    # type errors
npx expo lint       # code problems
npm test            # tests
npx expo-doctor     # dependency and setup problems
```

Report the real results. Add tests for business rules and RLS policies. State what was not
checked, especially anything that was never run on a real iPhone or Android phone.

## Git and releases

- One goal per branch and per commit, with Conventional Commit messages
  (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- Secrets go in `.env` (ignored by Git); commit a `.env.example` with names only.
- Ask before committing, pushing, deploying, publishing an update or submitting to a store.
- Release path: development build, then TestFlight and Google Play testing, then production.
  Check current Apple and Google store requirements early, since review and testing rules
  can add weeks.
- Keep `docs/DECISIONS.md` (what was chosen and why) and `docs/RELEASE.md` (launch
  checklist) up to date.

## Claude Code notes

- Keep changes scoped to the files needed for the current task.
- Ask for confirmation before running commands that modify files outside this repository or
  connect to external services.
