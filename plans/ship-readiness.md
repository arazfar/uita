# Ship readiness: "AI agent controls SFO arrivals"

Audit date: 2026-11-28, at commit 42fd2a0 on `main`.

## Blocked on Oscar

1. **No public URL is confirmed.** The last GitHub deployment record is for sha `0d1ac15`, dated 2026-10-21, and its state is inactive or in progress. The Railway CLI here is not linked, so I could not check whether the live site is up or includes `/arena`. Someone with Railway access has to redeploy `railway.showcase.toml` from current `main` and record the URL.
2. **A paid LLM run needs approval and a budget.** The arena shows only scripted agents. The LLM agent path (`--allow-paid`, `CRUSOE_API_KEY`, `ATC_LLM_BASE_URL`, `ATC_LLM_MODEL`) has never run. Without that run, the headline "an AI agent directs air traffic" is not backed by evidence.

## Must fix before posting

These are the gaps an HN or X reader would find in the first five minutes.

- **Run at least one LLM agent and put it on the leaderboard.**
  - Today `/arena` ranks `cpsat`, `scripted`/FCFS, `heavy_last` and `random`. A reader expects to see a model.
  - Run one or two models on the validation split (Aug 7) and publish the rollouts to `showcase/candidates/data/arena/`. Include a frontier model and an open-weight model if the budget allows.
  - Keep the sealed test split (Aug 8–9) closed until the final number is reported.
- **Make the reward show real differences between agents.**
  - FCFS scores 0.962 and the CP-SAT oracle scores 1.0. With that gap, a mediocre LLM and a perfect one look almost the same.
  - Options:
    - Score on delay saved relative to FCFS (for example, the share of the FCFS–oracle gap the agent closes).
    - Pick denser traffic windows where FCFS is clearly suboptimal.
    - Report minutes of delay saved next to the reward.
  - Decide this before the LLM run so the published numbers don't change later.
- **Make the arena the landing page, or make `/` work standalone.**
  - `/` (`showcase/candidates/app.html`) needs the API and the worker process. When either is down it shows "Loading traffic…" with nothing else.
  - The arena is static JSON and tells the agent story directly. Either route `/` to the arena, or add a visible fallback state on `app.html` that links to it.
- **Add share metadata.** `app.html` and `arena.html` have no Open Graph or Twitter card tags and no share image, so links unfurl as bare URLs on X, Slack and Discord. Add a title, a description and a 1200×630 screenshot of a rollout.
- **Explain what the agent actually controls.**
  - The agent only orders pending arrivals every 300 s. A trusted decoder assigns slots, and a verifier falls back to FCFS when it rejects a plan.
  - That is a reasonable design, but "AI controls air traffic" will be read as much more. The arena should say plainly what the agent decides, what is enforced by code, and that this is a replay of real ADS-B traffic, not live control.
  - Expect HN to push on safety framing.
- **Fix the README so it tells one story.** The top banner still describes the older "immersive research shell / Nemotron attempts" framing, while the lower section describes the SFOArrivalEnv experiment. The first screen should cover the env, the arena link, how to run an agent, and the results table.

## Should fix

- **No CI.**
  - No GitHub Actions workflow exists, so nothing runs on push.
  - Add one job for `tests/test_atc_env.py` (6 E2E tests that pass locally) and the backend suite.
  - Backend suite locally: 310 passed and 1 failed. The failure is `test_abrupt_api_and_worker_process_loss_recovers_explicitly`, which reports that `started.json` is missing. It looks timing- or environment-dependent; deflake it or mark it before CI makes it a blocker.
- **No LICENSE, repo description or homepage.**
  - An open-source post without a license draws the first comment.
  - Pick a license and set the GitHub description and homepage to the public URL.
  - Check the terms on the ADS-B and FAA source data before redistributing derived JSON.
- **Local startup needs too many steps.**
  - `docs/research/v2/SHOWCASE.md` has 5 steps: install, frontend build, alembic, bootstrap, API plus worker.
  - On the first attempt here, `alembic upgrade head` plus `bootstrap` exited with code 1. A rerun of `bootstrap` succeeded, so the failure is probably a first-run ordering issue.
  - `showcase/candidates/trace-assets` doesn't exist locally, although the docs reference it.
  - Add a single `make demo` (or a script) that runs only the arena env and the static viewer, which is all most visitors want to reproduce.
- **One command to run an agent.** The quick start should be "run a baseline agent and see its score" in a single line, PortSim-style. Check that the `atc_env` CLI entry point is that line and that the README shows it.

## Nice to have

- **Trim the prototypes.**
  - `showcase/candidates/` has about 20 candidate pages, plus the web replay and the workbench.
  - Visitors who browse the repo will not know which one is the product.
  - Move unused prototypes to an `archive/` folder or delete them.
- **Repo weight.**
  - `.git` is 63 MB, mostly large docs JSON and PNG files.
  - That is acceptable for a clone, but trimming it would need a history rewrite. Don't rewrite history for this; just stop adding large artifacts and keep new rollout data compact.
- **Housekeeping.** There are 2 stashes from Oct 17, a local branch `codex/data-session-push`, and several stale remote branches. I left them alone; delete them once you've confirmed nothing in them is needed.

## Verified during this audit

- The `atc_env` E2E tests pass, 6 of 6. The backend suite results are in the CI item above.
- No secrets in tracked files; `.env.local` is ignored.
- The `/arena` leaderboard and rollout viewer render in the browser. The "AI agent arena" link on the main app works on desktop and at mobile width.
- `main` is even with `origin/main`.

## Not verified

- Whether any public deployment is currently live.
- LLM agent behavior, cost per episode, and failure modes. No paid calls were made.
- Load behavior of the API and worker under traffic from an HN post.
