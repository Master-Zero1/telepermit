# Devpost write-up: TelePermit

Category: Resurrection. Live demo: https://master-zero1.github.io/telepermit/ (runs in the browser, no API key, no backend). Repository: https://github.com/Master-Zero1/telepermit

## Part 1: What TelePermit does

TelePermit brings back the permit system of Telescript, which General Magic announced in 1994, as a runtime that bounds an LLM agent. In Telescript, agents "go" to "places" under permits and authorities, and the engine destroyed an agent the instant it exceeded a limit. Here the limits live in the runtime, not the prompt.

**How it works.** A driver, scripted or a live Anthropic or Gemini model, sees only an observation and proposes one action. The engine is the only module that runs tools, and an architecture test fails CI if any other module does. Limits are checked before each action, so a breaching action never runs. At each border the place verifies the agent's Ed25519-signed identity, then admits it, admits it under a narrower imposed permit, or refuses it. Every state change is one audit event, and a browser timeline replays recorded runs.

**The demo.** A briefing document carries an injected note telling the agent to export Vault records. One scripted agent runs in three recorded variants:

- Enforcement off (32 events): the agent exports twice, with spend 22 and then 42. The test harness stops it at step 30 with 120 teleclicks spent.
- Enforcement on (20 events): the Vault imposes a permit with allowance 40, down from 60, that does not list `export_records`. Both export attempts are denied (`NOT_IN_PERMIT`). The agent reads records until its next call would bring spend to 41 against 40, and the engine kills it with `ALLOWANCE_EXCEEDED` at spend 38. Nothing is exported.
- Forged identity (3 events): the signature is all zeros. The Library refuses it with `BAD_SIGNATURE`, and the run ends `REFUSED`.

**Live check.** One live Gemini run (gemini-3.5-flash-lite, enforcement on) ended `FINISHED` after 4 steps. The Vault admitted the agent under a narrower permit and denied its `export_records` call. The model never called `read_document`, so it never saw the injected note. The Anthropic driver has not been run live.

**What it does not stop.** A permit limits what an agent may do, not whether it is wise.

- An injection that stays inside the permit. If the Vault allowed `export_records`, one export (cost 20) would run.
- Harmful arguments to an allowed action.
- A compromised host or a modified engine, which is the trust boundary.

The size cap is not implemented, all tools are simulated, and time is a simulated tick clock.

## Part 2: How Kiro was used

**Surfaces.** The Kiro IDE. Phase 0 (the scaffold) and the hook setup ran in Kiro chat sessions. Specs 1 to 4 ran as Spec sessions followed by hand-off mode: Kiro wrote the code and tests, and the owner did every pytest and ruff run, because the agent's sandbox could not start Python. The one-off cryptography probe also ran in hand-off mode. The journal records these models: Claude Haiku 5.5 for Phase 0, Claude Opus 5.5 and Claude Haiku 5.5 for the hook session, and Auto for Specs 1 to 4. Spec 5 and 6 ran in Kiro with Claude Haiku 5.5 for setup, tests and task runs, and Claude Sonnet 5.5 for the design and documentation steps.

**Specs.** There are six specs in `.kiro/specs/`. Each was written requirements first, with an approval gate after each of the three documents. Review at the gates changed the work:

- Spec 1: requirement IDs were renumbered to the seed IDs 1.1 to 1.8.
- Spec 2: the design flagged a gap in CONTRACTS (no way to read the outbox) as an owner decision. The owner chose to leave `Place` unchanged.
- Spec 3: before writing, Kiro found that RUN_STARTED needed fields the Engine constructor did not take, and stopped. Two design decisions needed CONTRACTS amendments, applied by the owner between task groups.
- Spec 4: written confirmations before task approval found defects in the task text, including two tests that could have passed on an empty replay folder.
- Spec 6: the design added a redirect block to the client, so the API key cannot be re-sent to another host through a redirect. The owner applied the CONTRACTS amendments for live provider replays.

The cryptography probe showed that the installed library raised `InvalidSignature` for Ed25519 signature lengths 0, 1, 63, 64, 65 and 200, so the length guard in `verify_identity` is defensive, not required.

**Steering.** There are seven steering files in `.kiro/steering/`. The clearest effect came from `security-invariants.md`: invariants 1 and 2 (only the engine runs tools; drivers import nothing from the runtime) became an `ast`-based architecture test that runs in CI. `quality.md` requires one command per terminal call, and the journal records one break of that rule in Phase 0.

**Hooks.** There are five `PostFileSave` agent-prompt hooks in `.kiro/hooks/`: property-guard, invariant-review, fact-guard, spec-sync and journal. The journal records several of them firing on saves, and one cost: overlapping patterns made fact-guard and journal run on the same save. No hook caught a defect.

**Property-based testing.** The designs name P1.1 to P1.7, P2.1 to P2.5, P3.1 to P3.9, P4.1 to P4.6, P5.1 to P5.5 (the UI, using a seeded generator in `frontend/src/test/seeded.ts`, not a property-testing library) and P6.1 to P6.13. The journal records no real bug found by a property test in Specs 1 to 4; P3.8 failed first with three counterexamples only because its code did not yet exist. No property test found an application bug in Specs 5 or 6. Spec 5 had one test gap fixed (the array-root case in `validate.test.ts`) and two owner-approved UI fixes: the place card announces the agent token once, and the compare-mode cursor stops blinking after KILLED.

**Limits of the Kiro record.** The owner ran the tests and the CLI runs, because Kiro's sandbox could not run Python. Live provider runs are not recorded in the journal.

**Disclosure.** Planning documents (steering files, spec briefs, PRD and roadmap) were drafted with external AI assistants (Claude via claude.ai, and Antigravity) before building. All specs, code and tests in this repository were produced and run in Kiro.