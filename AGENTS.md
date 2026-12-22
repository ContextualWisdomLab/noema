# AGENTS.md

Cross-agent conventions for the `noema` repo, readable by any coding agent
(Claude, Codex, Cursor, opencode, …). `noema` is a TypeScript Cloudflare
Worker (npm + `wrangler.toml`); tests run under Vitest.

<!-- BEGIN cwl-agent-guidance -->
## Agent guidance (CWL governance)

### Security & review gate
- The live inherited required-workflow ruleset `18794436` targets `~DEFAULT_BRANCH` and
  requires `.github/workflows/security-scan.yml@refs/heads/main`. A pull request whose base
  is protected `main` must receive that central **Security Scan** and pass it on the unchanged
  exact head before merge. It runs `osv-scan` + `dependency-review` (diff-scoped) and
  `trivy-fs` (repo-wide, fixable `MEDIUM/HIGH/CRITICAL`). A deliberately stacked PR whose base
  is another feature branch is outside this ruleset condition until it is retargeted to
  protected `main`; an absent scan there is neither scanner success nor, by itself, a routing
  defect. Keep stacks in dependency order, then non-force restack/retarget each dependent PR
  after its prerequisite integrates. Once retargeted to protected `main`, an absent, queued,
  skipped, cancelled, stale, or failed Security Scan is non-passing evidence and must be
  investigated rather than treated as merge authority.
- A failing **`trivy-fs` is a REAL finding, not a flake.** Read the job log — it
  prints each finding's rule id / severity / file — or the run's SARIF results,
  then **remediate**:
  - Vulnerable npm dependencies belong in `package.json`/`package-lock.json`;
    refresh the lockfile with the smallest compatible fixed dependency.
    Dockerfile/IaC findings, including the patch-validator image definition,
    must be fixed at the source rather than hidden behind scanner changes.
  - Only for a genuine false positive, add a narrow, **documented**
    `.trivyignore` (or `.trivyignore.yaml`) entry. Never weaken or disable the gate.
- A local scan with a stale DB misses findings. Refresh scanner data before
  local diagnosis and keep local evidence separate from the required central
  exact-head run; local success never substitutes for the protected workflow.
- The org `code_scanning` ruleset is intentionally **CodeQL-only** (multiple
  code-scanning tools can't converge on one PR ref). Gating is by the Security
  Scan **job result**, not the `code_scanning` rule — do **not** add tools to
  that rule.

### Code exploration
- There is no `.codegraph/` index in this repo today, so use normal search
  (grep/find, ripgrep) to locate and understand code. If a `.codegraph/`
  directory is later added at the repo root, prefer CodeGraph first
  (`codegraph explore "<query>"`, or the code-review-graph MCP tools) before
  grep/find — it surfaces callers/callees/impact that text search misses.

### Config & secrets (KV, not env)
- Org rule: do **not** read config/secrets via `os.getenv()` / raw environment
  variables at runtime. Read them from a KV / credential registry. Org Actions
  secrets flow **into** the KV via a bootstrap/CI step; runtime reads **from**
  the KV — env is only transport into the KV, never the runtime source.
- Reference implementation: xtrmLLMBatchPython's pgcrypto-encrypted Postgres
  credential registry (`get_credential(name)`). Reuse that pattern (a DB-backed
  KV is fine) unless a dedicated KV is adopted.
- This repo is a Cloudflare Worker, so the runtime already honors the rule: its
  secrets (`GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY_PEM`,
  `GITHUB_APP_INSTALLATION_ID`) reach `src/` only through the typed `Env`
  binding, provisioned by `wrangler secret put` (or a Cloudflare Secrets
  Store / KV binding) — never `process.env` / `os.getenv`. The Worker secret
  binding **is** the KV-equivalent here. Keep it that way: add new secrets with
  `wrangler secret put` and read them off `env`; do **not** introduce
  `process.env` / `os.getenv` secret reads in `src/`. If a dedicated KV registry
  is later adopted, resolve secrets through it at startup rather than widening
  the raw `Env` surface.
- The `scripts/*.mjs` audit/CI tooling may read `process.env` only for non-secret
  build-time configuration such as file paths and thresholds. A real script
  credential must come from an explicit credential capability, not from a raw
  `process.env.GH_TOKEN` or equivalent secret read.
- Narrow GitHub Actions bootstrap exception: a **short-lived GitHub App installation token**
  produced by the pinned App-token action may exist in one credential-bootstrap
  step environment as **bootstrap transport** only. That step must create a fresh
  private directory under `umask 077`, write the token to an **owner-only capability file**,
  unset the secret environment value, and remove the directory on exit. Runtime scripts normally
  read only the general capability-file path (`NOEMA_MAINTAINER_TOKEN_PATH`) and load the bearer
  through the shared bounded/no-follow reader. The read-only private-vulnerability-reporting audit
  may instead use the dedicated capability-file path
  (`NOEMA_PRIVATE_VULNERABILITY_REPORTING_TOKEN_PATH`) only when the pinned App-token producer
  scopes the installation token to this repository with **`Metadata: read`** and no App write or
  Administration permission. The same owner-only file, raw-environment unset, shared reader, and
  prompt cleanup requirements apply. These capability files are the ephemeral Actions
  credential-registry boundary; this exception is not permission to pass long-lived provider keys,
  App private keys, PATs, model credentials, or arbitrary secrets through runtime script environments.

### LLM gateway (all Noema LLM jobs, reusable by naruon)
- Noema is a multi-purpose bot, not only a review bot. It also runs as a
  separate agent program inside `ContextualWisdomLab/naruon` for judgments and
  decisions. naruon is a **first-class consumer** of this contract; naruon
  wiring is a separate repository PR.
- Every LLM job — production review, hourly product development, naruon
  judgments/decisions, and any later job — calls
  `ContextualWisdomLab/contextual-orchestrator` through the same contract:
  `NOEMA_LLM_API_URL` is an HTTPS OpenAI-compatible base ending in `/v1`,
  `NOEMA_LLM_MODEL` is the canonical routing alias `orchestrator/free`
  (fail-closed zero-cost pool, ZDR-first), and `NOEMA_LLM_API_KEY` is a
  dedicated gateway inference token.
- The reusable, secret-free copy is `contracts/orchestrator-gateway.json`
  (`node scripts/verify-orchestrator-gateway.mjs --print-contract`). Narrative:
  `docs/orchestrator-gateway-consumer-contract.md`. Validation helpers live in
  `scripts/lib/orchestrator-gateway.mjs`. Do not copy the OpenCode config writer
  into naruon.
- Upstream provider keys (`NVIDIA_NIM_API_KEY`, `NVIDIA_NIM_API_KEY_SUB`,
  `BYTEZ_API_KEY`, `OPENROUTER_API_KEY`, `OPENAI_API_KEY`) belong in the
  orchestrator credential KV, not in Noema or naruon runtime, workflows, or
  this repository. Never `COPILOT_GITHUB_TOKEN`.
- Do **not** sequentially try the next model or agent inside Noema or naruon.
  Routing is pinned to `orchestrator/free`, the fail-closed zero-cost pool,
  ZDR-first — not the paid-inclusive full pool. Do not configure a
  direct-provider fallback. Shared preflight lives in
  `scripts/verify-orchestrator-gateway.mjs`.
- Keep the OIDC token-broker, GitHub App identities, and sandbox/runner
  isolation boundaries intact. Do not clone an OpenCode sidecar or copy
  OpenCode bot model-candidate lists.
<!-- END cwl-agent-guidance -->

## Code-owner review gates — disabled (on hold)

As of 2026-08-04, code-owner review requirements (`require_code_owner_reviews` in branch
protection, `require_code_owner_review` in rulesets) are disabled across the ContextualWisdomLab
org: there is a single maintainer (solo developer), so a code-owner approval gate can never be
satisfied. This is ON HOLD until the org has multiple maintainers — do NOT re-enable these
settings or add CODEOWNERS-based merge gates before then.

## Cross-session coordination

- Independently-scheduled agent sessions across the ContextualWisdomLab org share this GitHub
  account, share no memory, and have no live channel between them (a `ListAgents`-style lookup
  from inside a session finds no other reachable session): the repo's own PR/issue/branch history
  is the only coordination layer that persists across sessions. `ContextualWisdomLab/.github`'s
  `AGENTS.md` "Verification discipline" section (present as of this checkout) covers the same root
  condition from the angle of not under-claiming another session's progress — "I have not touched
  X" is not evidence X is untouched. The practical complement for this repo: before starting work
  that could overlap another session's, check for an existing claim (open PR, issue, or
  in-progress branch); record reusable operational know-how in a repo's own
  `AGENTS.md`/`CLAUDE.md` rather than only in a PR comment.
- This repo holds no upstream LLM provider keys and calls `contextual-orchestrator` exclusively
  for every LLM path it participates in — already documented above in this file's "LLM gateway"
  section and in `CLAUDE.md`'s "What noema is" section. That makes this repo architecturally out
  of scope for the central review sidecar/egress gap tracked in
  `ContextualWisdomLab/.github#1759` (open as of this checkout): that issue is about migrating four
  `.github`-side review-pipeline workflow consumers (`noema-review.yml`, `strix.yml`,
  `opencode-review-dispatch.yml`, `pr-review-autofix.yml`) — confirmed on `.github`'s `main` to
  still call `scripts/ci/contextual_orchestrator_review_sidecar.sh` directly — onto the shared
  `orchestrator-free-sidecar` composite action (`.github/actions/orchestrator-free-sidecar/action.yml`,
  present on `.github`'s `main`), not this repo's own OIDC-broker `/exchange` path.
- Session handoff protocol, verified 2026-09-09 on PR #564 and strengthened on PR #567: before pushing a resumed branch,
  compare the local tip and working tree against the live PR head and protected `main` — a
  successor closes a stale predecessor only after verified complete inheritance of the predecessor's valid
  delta, test, fixture, contract, and evidence; until that inheritance is verified, keep both lanes open
  and do not push the stale delta over the successor. Fetch before every push; on a rejection, converge with a non-force
  merge that keeps the test-passing side, then re-verify the lane-scoped tests before pushing
  again. RED/GREEN handoffs between sessions work as sequential commits on the shared branch
  (RED test first, GREEN fix second). `gh pr list` can lag a just-merged PR, so re-read the PR
  directly (`gh pr view`) before merge/close decisions.
- Local full-suite evidence is platform-sensitive: on macOS, Linux-isolation tests
  (`O_NOFOLLOW` directory checks, Unix-socket output guards, npm-CLI wiring) may fail while the
  same exact head is GREEN on `ubuntu-24.04` CI. Before treating such failures as platform-only,
  reproduce or isolate the platform-specific cause and do not dismiss an unexplained local failure as platform divergence:
  verify the lane-scoped tests plus `typecheck` locally and let exact-head CI
  carry the full suite.
- Restack queue discipline, verified 2026-09-09 while integrating PRs #567/#565/#559/#562:
  `patch-validator-image` can be the slowest exact-head lane, so a burst of ordinary restacks can
  create avoidable queue pressure. Stagger independent restacks when practical, but keep each PR's
  merge authority exact: a waiting image result blocks only that PR lane, while path-isolated work
  that consumes no mutable authority from it may continue. Do not merge the waiting lane until its
  unchanged exact head has application CI, reviewer-ci, Security Scan, and patch-validator-image
  GREEN. An early application-CI failure should be diagnosed from its actual failed step rather than
  elapsed time alone. If a branch is stale, start from the live PR head and current protected base,
  then ordinary/non-force reconverge and re-run the lane evidence; do not use destructive reset,
  destructive rebase, or force-push to make history appear current.
- Dependency-bump lanes must re-prove transitive platform bindings, verified 2026-09-09 on PR #569:
  a minor bump can drop a platform package from `optionalDependencies` while the registry still
  publishes it (rolldown 1.2 dropped `@rolldown/binding-wasm32-wasi`, breaking the WASI-only
  patch-validator materialize step). Reproduce the image materialize battery locally, pin the
  binding explicitly with a lock-version-alignment regression test when the package remains
  published, and regenerate the lock plus the lockfile change policy in the same lane.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
