# Mission Impromptable — ARCHITECTURE (W1 verdict)

**Programme:** Mission Impromptable — Rivet × Flue × Lynx Super Intelligence Harness
**Wave:** W1 — documentation review & architecture verdict · 2026-12-25
**Evidence base:** `work/rivet-review.md` (rivet.dev primary sources, cited per claim) · `work/flue-review.md` (canonical repo `withastro/flue` @ `d5a8bd9`, source-level read; clone at `work/flue/`) · `work/lynx-review.md` (lynxjs.org, cited). Game design: `~/workspace/mission-impossible-game/DESIGN-NOTE.md`.
**Reading rule:** claims marked **[docs]** are stated by the vendor's own documentation; **[inference]** follows from documented architecture; **[gap]** could not be verified from primary sources.

---

## 0. Verdict summary

| Question | Verdict |
|---|---|
| BEAM on the agentOS machine? | **No — not on hosted agentOS, ever.** Split placement (§2, option c) is the architecture. This deviates from the commission's stated shape; the deviation is forced by Rivet's documented runtime model, not by preference. |
| Sessions runtime | Hosted agentOS VMs on Rivet Cloud (free tier first, D1 confirmed viable), one VM per player session, Flue+Pi inside |
| Flue line | **Flue 2.3.1 (stable)** for W2; Flue 3 (beta, Pi-Durable rebuild) is the migration horizon — no 2→3 data migration path exists |
| Streams | Pi Durable = session-internal durability (Flue 3) / Flue 2 wire = session log; **Durable Streams = spectating + transcript-replay edge (adopted directly, not via Flue)**; **JetStream = estate bus**; bridge at the Cosmo edge (D3 stands, premise corrected in §4) |
| Ledger | Texas Databend first (D4 stands) |
| Frontend | ReactLynx, mobile first (iOS/Android); desktop via **Lynxtron** as a W4 fast-follow (young: macOS/Windows, Linux windowed not yet); `@flue/react` does **not** port — a ReactLynx `useFlueAgent` port over `@flue/sdk`'s protocol is W4 scope |
| Rivet startup deal | **Does not apply to us on its documented terms** (YC / a16z Speedrun only, incl. alumni, new customers). W6 pivots: sales/custom quote + Aethir grant |
| Repo | `swcstudiospace/mission-impromptable` — created 2026-12-25 (D7 confirmed) |

---

## 1. What each piece actually is (evidence-corrected)

### 1.1 Rivet agentOS
- A lightweight VM on **WebAssembly + V8 isolates** with a virtual POSIX kernel — "Linux-compatible, not a Linux kernel" [docs: rivet.dev/agentos/docs/, /versus-sandbox/]. Guest runtimes are a **closed list: JavaScript, Python (CPython 3.13 in WASM), WASM** — all inside V8; guest processes are kernel-table entries, never host processes [docs: /agentos/docs/security-model/, /processes/].
- Two forms: **library** (`@rivet-dev/agentos-core`, embedded in your Node.js backend; ~5 ms cold start, ~22 MB/VM) and **hosted** (prebuilt `agentOS` Actor on Rivet Cloud or your own control plane; create-by-key, typed HTTP actions, scoped single-VM JWTs for browsers, expiring preview URLs; ~400 ms cold start) [docs: /agentos/docs/, /hosted-api/; changelog 2026-10-12].
- Persistence is opt-in: default root FS is an in-memory overlay, discarded on dispose; hosted VMs need a `durable` root; **processes/terminals/language contexts never survive sleep** [docs: /agentos/docs/persistence/].
- Security: boundary deny-by-default (host files/env/processes unreachable; egress allowlist = 4 model-provider APIs only) [docs: /agentos/docs/security-model/]. **agentOS is in beta and still undergoing security review** [docs, same page] — a fact W2 planning must carry.
- Multiplayer is real: many clients stream one VM's process/terminal output live, with replay cursors [docs: /agentos/docs/hosted-api/, /processes/] — this is the spectating substrate for W4.
- Software inside the VM ships only as digest-verified `.aospkg` packages (default bundle: sh/coreutils/sed/grep/gawk/findutils/diffutils/tar/gzip) [docs: /agentos/docs/software/].

### 1.2 Flue (canonical repo: github.com/withastro/flue, Apache-2.0)
- **Version reality:** the live site documents **Flue 2.x** (latest stable **v2.3.1**, 2026-11-18); repo `main` is **Flue 3.0.0-beta.4**, a rebuild on Pi Durable. The two lines' APIs are not interchangeable and **Flue 2 data does not migrate to Flue 3** [repo: CHANGELOG.md, apps/docs migration guide].
- Pi integration is direct and pinned (Pi 1.10.0): `@earendil-works/pi-ai` (models), `pi-durable` (Flue 3 engine), `pi-mcp`, `pi-schema`, `chord` [repo: packages/runtime/package.json].
- **Premise correction #1 — "workflows as actions" does not exist.** Workflows *and* the pre-2.0 Actions surface (`defineAction`) were both **deleted in Flue 2.0** [repo: CHANGELOG 2.0.0]. Successors: **tools** (`defineTool`/`useTool`; `harness: true` → a tool that prompts the harness in a scratch conversation) and **external programs/engines** (scripts, Cloudflare Workflows, Inngest, Temporal) driving agents via `flue run` / `dispatch()` / `@flue/sdk`. Our "workflows" in W2/W3 are therefore: game-flow logic as tools + an external driver program — not a Flue workflow API.
- **Channels are blueprints, not packages** (Flue 3; 2.x had `@flue/<provider>` packages): `flue add channel <name>` generates a Hono route in our source that verifies the provider signature and calls `dispatch()`. 17 providers incl. **Discord** and **Stripe** (both read in full: Ed25519 / HMAC-SHA256 verification) [repo: blueprints/, docs]. W5's Discord community and pay-to-replay Stripe leg ride this pattern.
- Sandboxes: `useSandbox()` → Pi `ExecutionEnv`. Built-in: virtual (just-bash, in-memory) and `local()` (host, **no isolation**). Remote providers are project-owned blueprint adapters: Boxd, Cloudflare, Daytona, E2B, exe.dev, Islo, Mirage, Modal, Vercel [repo: packages/runtime/src/sandbox.ts, blueprints/sandbox--*].
- **Premise correction #2 — Flue has no agentOS sandbox in the current repo.** No file read mentions agentOS. **But** Rivet's changelog (2026-07-23) announces "Flue supports agentOS" — in the Flue 2.x era [rivet.dev/changelog/2026-07-23-flue-now-supports-agentos/, seen as search excerpt; page not opened in full — gap]. W2's first spike resolves which line carries the agentOS sandbox adapter and how.
- Model keys are **env vars only**, never visible to agent code; per-provider names in Pi's docs (e.g. `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`) [repo: docs/guide/models.md]. HuggingFace is a Pi provider question for W2 (custom provider via Pi `createProvider()` is the documented escape hatch).

### 1.3 Lynx / ReactLynx
- Dual-thread: **main thread** (PrimJS/QuickJS) owns layout/rendering and Main Thread Scripts; **background thread** (PrimJS Android / JavaScriptCore iOS) runs the full React runtime, state, reconciliation and **all side effects** — `fetch`, timers, `NativeModules` are background-only [docs: lynxjs.org]. No DOM, no `document`/`window`, native elements only, no `localStorage` (persistence = DIY native module).
- Desktop: **yes, but young.** Lynx 3.7 declares macOS + Windows first-class via the Clay renderer; **Lynxtron** (Electron-model desktop framework) at 0.0.34 runs macOS + Windows x64 and is in production for Douyin's Windows app; **Linux is headless-only**, windowed support promised; the 2026 roadmap still lists desktop production-readiness as in progress [docs: lynxjs.org, per work/lynx-review.md].
- No core WebSocket; background thread has `fetch` + `EventSource` (SSE) [docs]. Flue's client traffic is HTTP + SSE — compatible.

---

## 2. THE BEAM VERDICT

**Question:** Ove's stated shape — *"we'd be able to kinda setup the BEAM on the AgentOS machine and then launch the Super Intelligence."* Can Cosmo (Elixir/Phoenix + Erlang/OTP, Rust core) launch on an agentOS machine?

### (a) Inside an agentOS isolate — **NO**
The guest-runtime list is closed (JS / Python-in-WASM / WASM, all in V8); the BEAM is a native binary runtime and is not on it; native binary support is explicitly what *sandboxes*, not the VM, provide [docs: rivet.dev/agentos/docs/security-model/, /versus-sandbox/, /software/]. No rivet.dev page mentions Erlang/Elixir/BEAM as a runtime at all (dedicated search: zero hits) [gap-turned-finding: work/rivet-review.md §8].

### (b) Inside the hybrid sandbox — **NOT on hosted VMs; on library VMs only, and it isn't agentOS running the BEAM**
What the launch post called "hybrid sandboxes" the current docs call **External Sandboxes (Beta)**: an *external* full-Linux sandbox (Docker in the documented example; providers in `@rivet-dev/agentos-sandbox`) attached to a **library** VM, mounted at `/mnt/sandbox`, commands via `agentos-sandbox` host functions. Docs state plainly: **"not available on hosted VMs"** [docs: rivet.dev/agentos/docs/sandboxes/]. A BEAM would run inside that Docker container like any native binary [inference] — but then agentOS is a filesystem mount next to a container; the sandbox's lifecycle, persistence and limits are the external provider's, are undocumented on rivet.dev, and the feature is Beta. On Rivet Cloud hosted VMs — the D1 starting point — this path **does not exist**.

### (c) Split placement — **RECOMMENDED, and adopted as the architecture**
- **Per-player sessions on hosted agentOS** (Rivet Cloud): Flue + Pi in one VM per session — cheap (~22 MB, sleeps when idle), multiplayer streaming for spectating, scoped JWTs for the Lynx client. This is what agentOS is *for*.
- **Cosmo stays on Texas**, where it already lives (Phoenix/OTP + Rust crates, Databend ledger, JetStream bus — all live today). The continuum layer reaches sessions across the bridge in §4; sessions never carry the BEAM.
- **Cost accounting:** latency — one network hop between session edge (Rivet Cloud) and continuum (Texas), on the order of tens of ms per bridged event, against per-transmission game turns that already wait on model inference (seconds): immaterial to gameplay. Complexity — one bridge contract (Cosmo edge ↔ session events), versus (b)'s second runtime to babysit (a Docker BEAM whose lifecycle Rivet doesn't own) for zero capability gain. Deviation — real, and recorded below.

### Design finding DF-1 (for the main seat)
> **Ove's stated shape — "setup the BEAM on the AgentOS machine and then launch the Super Intelligence" — cannot be executed as stated on hosted agentOS.** Rivet's own docs close the isolate's runtime list and exclude external sandboxes from hosted VMs. The nearest faithful reading is (c): the Super Intelligence *launches the sessions* on agentOS machines and *meets them at the bridge* — Cosmo's BEAM runs where BEAMs run (Texas today; an Aethir node tomorrow), and every player-facing machine on agentOS is a Cosmo-launched session. Option (b) remains available later in library mode on our own hardware (agentOS library + Docker sandbox on Texas) if physical co-location is ever worth a Beta dependency. **Recommendation: adopt (c); W3 builds the bridge, not a sandbox BEAM.**

### Corollary DF-2 — self-hosted Rivet actor nodes are not a BEAM home either
Nodes are processes running an app with the Rivet SDK; guides require **Node.js 22+** (Bun also; Rust via the `rivetkit` crate is the one documented non-JS actor runtime). SDK list: TypeScript, React, Rust, Swift — **no Elixir SDK** [docs: rivet.dev/docs/deploy/self-host/nodes/, /docs/sdks/]. The homepage FAQ's "or anything else" (a node process connecting over WebSocket) names no protocol or SDK to implement it in BEAM [gap]. So "Cosmo on our own Rivet actor nodes" is not a documented path; Texas-direct (c) is.

---

## 3. Runtime shape (adopted)

```
Lynx app (mobile; desktop via Lynxtron later)
  │  scoped single-VM JWT            ┌─────────────────────────────┐
  ▼                                  │ TEXAS                       │
Rivet Cloud — hosted agentOS VM      │  Cosmo (Phoenix/OTP + Rust) │
per player session                   │   · continuum state         │
  · Flue 2.3.1 + Pi agent            │   · mission/verifier policy │
  · vintage model via HF (W2)        │   · $MIP ledger (W5)        │
  · Pi Durable / Flue session log    │  Databend (ledger)          │
  · tools: harness modules (§5)      │  JetStream (estate bus)     │
  └─ session events ──bridge (§4)──▶ │                             │
Durable Streams: spectate + replay   └─────────────────────────────┘
```

- **Why hosted-first (D1 verified):** Rivet Cloud Free = $0 control plane + up to 1 Actor Node (R-5/R-10) free [docs: rivet.dev/pricing/]. Self-hosting is genuinely free and complete (single Rust binary control plane, Apache 2.0, no usage limits; `rivetdev/services` container provides agentOS + Durable Streams) [docs: /pricing/, /docs/deploy/self-host/] — so Cloud is a starting point, not a lock-in; the Texas self-host evaluation rides W3 when the bridge lands there anyway.
- **Plan B pricing (if we outgrow free):** Hobby $18/mo CP (≤3 nodes); Team $156/mo CP (≤10 nodes); actor nodes R-5 $18 → R-160 $327/mo; **BYO nodes cost nothing beyond the control plane** [docs: /pricing/].

---

## 4. Streams + ledger mapping

**Premise correction #3:** the uplift assumed "Flue already speaks Durable Streams." That was true of Flue 2's wire protocol (durable-stream offsets, removed in 3) as a *style*; **current Flue is not a Durable Streams client** — Flue 3 durability is Pi Durable per-instance storage + SSE view streaming, with no offset/resume token [repo: migration guide, packages/sdk]. D3's *shape* survives; its mechanism is corrected:

| Layer | Technology | Role |
|---|---|---|
| Session-internal | Pi Durable storage (Flue) | Conversation/submission durability, resume after crash — inside the session, Flue's own concern |
| Game edge | **Durable Streams** (adopted directly) | Spectating feeds and **signed transcript replay** (design note §6/§9: the log is the trophy). Plain HTTP append-only logs, opaque offsets, SSE/long-poll live reads, idempotent producers, each stream one Rivet Actor, self-hostable via `rivetdev/services` [docs: rivet.dev/ecosystem/durable-streams/] |
| Estate bus | **NATS JetStream** (unchanged) | Cosmo/estate events, as today |
| Bridge | Cosmo edge (W3) | Session events (mission start/transmission/verdict) published to Durable Streams for spectators + mirrored into JetStream for the estate; transcripts ledgered to Databend |

**Ledger (D4 stands):** Texas Databend first — it is live and already Cosmo's ledger. Databend Cloud is a config move when the game needs its own plane; nothing in W1's evidence argues for paying that move now.

**Identity seam (D8):** session JWTs are Rivet-scoped today; the Identity & Capability Fabric's capability model is the estate pattern when it lands — noted as a seam in W3's bridge contract, not a W1/W2 blocker.

---

## 5. Game systems mapping (design note → this stack)

- **Harness modules** (Standing Orders, Context Pins, Few-Shot Armoury, Decomposition Desk, Output Discipline, Memory Ledger) become **Flue tools + agent instruction composition**: modules are loadout state the player configures; the agent's instruction string re-renders from loadout (Flue agents re-render instructions before model calls — a native fit) [repo: docs/guide/building-agents.md]. Module *policy* (budgets, what a module may never do) lives in code, per the design note's Forge-discipline ruling (§12).
- **Missions are data** (JSON packs: brief, verifier, par, per-agent solution path) — unchanged; the verifier is a tool with `harness: false`, deterministic, code not prompts.
- **Scoring** (transmissions primary, tokens secondary, style/handicap) computed from the session log; the log's Durable Streams copy is the public, replayable proof.
- **Vintage roster serving (D6):** HuggingFace Inference API first via a Pi custom provider (W2 spike); Aethir GPU deployment after the grant (W6). **Egress warning:** hosted agentOS's default egress allowlist is only 4 model-provider APIs (Anthropic, OpenAI, Google, OpenRouter) [docs: security-model] — HuggingFace endpoints need the `network` permission scope widened per VM config; W2 must prove this, it is not a default.
- **Economy (D5):** $MIP = in-game ledger currency in Databend (earn on win, spend on stronger models + replays); pay-to-replay via the Stripe channel blueprint pattern (W5); $ATH is Aethir's token — earned/applied via their ecosystem, never issued by us.

---

## 6. Wave consequences (PRDs in Plane project MIP carry the detail)

- **W2** — target **Flue 2.3.1**; first spike: which line carries the agentOS sandbox adapter (Rivet changelog says Flue 2-era); prove HF egress from a hosted VM; one vintage model, one mission, end-to-end. HF key via secure flow only.
- **W3** — bridge per §4 + DF-1(c); Pi tool-call polish list from W2's friction log; loops→continuums at the session layer (session lifecycle as Cosmo continuum state, not Flue-internal loops); Texas self-host evaluation for Rivet control plane as the bridge's home ground.
- **W4** — ReactLynx mobile shell; **`useFlueAgent` port** (the hook is one function over `useSyncExternalStore` + the SDK store — the port re-implements the store binding on Lynx's background thread and consumes `@flue/sdk`'s HTTP/SSE protocol; no WebSocket needed, which Lynx lacks in core); spectating via agentOS multiplayer streams + Durable Streams replay; desktop = Lynxtron fast-follow, explicitly not a W4 blocker.
- **W5** — $MIP ledger, Stripe blueprint channel for pay-to-replay, Discord blueprint channel for community, $ATH-funded inference pool design, signed transcripts → leaderboard.
- **W6** — **Rivet startup deal: ineligible on documented terms** (YC/a16z Speedrun + new customer only [docs: /pricing/ FAQ]) — pivot to a sales/custom-quote conversation *only on Ove's switch*; Aethir grant: eligibility + draft (the game's grant fit is unchanged — decentralised GPU serving vintage models is exactly their workload). Both drafted, neither submitted without the owner's switch.
- **WZ** — Plane reconciliation, end-to-end drill (one mission, spectated, ledgered, scored), docs, learnings.

## 7. Open gaps carried forward (honest list)

1. Rivet startup-deal "Claim the deal" destination not fetched — immaterial given documented ineligibility, listed for completeness.
2. External-sandbox provider list/limits/GA date — not on rivet.dev; only matters if DF-1 is ever revisited.
3. Flue↔agentOS changelog page (2026-07-23) seen as search excerpt only — W2 spike reads it in full.
4. Flue clone was read, never executed (runtime execution-risk flag on the clone; findings are source-level). W2 executes in the new repo under the estate's normal gates.
5. Lynx desktop (Lynxtron) maturity — 0.0.34, roadmap-listed as in progress; W4 re-verifies before committing desktop scope.
6. Pi's HuggingFace provider shape — Pi's own docs (pi.dev) not fetched in W1; W2 spike material.
