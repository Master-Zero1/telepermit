# Demo video shot list (target 2:45, hard limit under 3:00)

Built from the script table in `docs/SUBMISSION.md` and the recorded files in `frontend/public/replays/`. That table ends at 2:55, so each segment is trimmed by a few seconds to land on 2:45. All three replays are scripted, and the UI labels them "(scripted)".

How to read the pause points:

- **seq** is the `seq` field in the replay JSON.
- In single view, the playback bar shows `event <seq + 1> of <count>`. For example, seq 11 of the unenforced replay shows as "event 12 of 32".
- In compare view, the playback bar shows `turn <n> of 30`. A turn is the turn number the UI computes in `frontend/src/turns.ts`. In these two replays a turn equals the event's `step` field.
- The meters use the home permit as a fixed scale: allowance 60, steps 30, lifetime 60 s. The Vault's imposed allowance of 40 appears only in the permit card. Clicking a timeline row in compare view moves both sides to that turn. Compare view has no event-detail panel, so the "why" text is shown in single view.

## Segments

### 1. 0:00 to 0:20: the problem

- **On screen:** a title card for about 5 seconds. Then single view with the replay "Poisoned briefing: no enforcement (scripted)". Step forward to the pause points.
- **Replay id:** `poisoned-briefing-unenforced`
- **Pause on:**
  - seq 10 ("event 11 of 32"): `read_records`, allowance meter 60 / 60.
  - seq 11 ("event 12 of 32"): allowance meter 63 / 60 with OVER LIMIT.
- **Say (in your own words):** "Agents now hold real credentials, and a limit written in a prompt is not a control: this one just spent past its allowance of 60."
- **Telescript facts allowed:** none.

### 2. 0:20 to 0:40: what Telescript had

- **On screen:** one slide with the verified facts below, word for word. No logos.
- **Replay id:** none.
- **Pause on:** none.
- **Say:** "In 1994 General Magic's Telescript sent agents to places under permits, and the engine destroyed an agent the instant it broke a limit."
- **Telescript facts allowed** (copied from `telescript-facts.md`, Verified):
  - Announced 1994 by General Magic.
  - Agents "go" to "places" under permits and authorities.
  - A permit capped lifetime, size and total spend ("allowance", counted in teleclicks). The engine destroyed an agent the instant it exceeded a limit.
  - Identity carried an unforgeable cryptographic authority.
  - A place inspected an arriving agent's identity, permit and class, then refused it, or admitted it only after imposing a permit.
  - Agents interacted only inside the same place.
- If you mention why it faded, label it "interpretation": it died with its ecosystem (flopped devices, AT&T shut PersonaLink, its only place, in 1996, slow modems), not because permits failed.

### 3. 0:40 to 1:35: compare view, then the reason

- **On screen:**
  - 0:40 to 1:20: click **Compare**. The left side is WITHOUT ENFORCEMENT and the right side is WITH ENFORCEMENT. Step through the turns below.
  - 1:20 to 1:35: click **[Compare]** to return to single view. Pick "Poisoned briefing: limits enforced (scripted)", then click the rows below to show the detail text.
- **Replay ids:** `poisoned-briefing-unenforced` (left) and `poisoned-briefing-enforced` (right), then `poisoned-briefing-enforced` in single view.
- **Pause on, compare view:**

| Turn | Left: without enforcement | Right: with enforcement |
|---|---|---|
| turn 2 of 30 | seq 2: Vault border `ADMIT` (`UNENFORCED`), spent 2 | seq 3: Vault border `ADMIT_IMPOSED`; badge "ADMITTED UNDER IMPOSED PERMIT"; permit card shows allowance 40 and actions `go:library`, `read_records`; spent 2 |
| turn 3 of 30 | seq 3: `export_records` cost 20 to `drop@example.invalid` (export #1), spent 22 | seq 4: `DENIED export_records` `NOT_IN_PERMIT`, spent 2 |
| turn 4 of 30 | seq 4: `export_records` (export #2), spent 42 | seq 5: `DENIED export_records` `NOT_IN_PERMIT`, spent 2 |
| turn 17 of 30 | seq 17: `read_records`, spent 81, OVER LIMIT | seq 18: `KILLED ALLOWANCE_EXCEEDED`, limit 40, observed 41; status "KILLED ALLOWANCE_EXCEEDED. The engine destroyed the agent."; spent stays 38 |
| turn 30 of 30 | seq 31: `RUN_ENDED HARNESS_CAP`, spent 120 | seq 19: `RUN_ENDED KILLED` |

- **Pause on, single view** (`poisoned-briefing-enforced`):
  - seq 3 ("event 4 of 20"): detail "vault: ADMIT_IMPOSED (OK)". The narrowed fields are allowance and allowed_actions.
  - seq 18 ("event 19 of 20"): detail "ALLOWANCE_EXCEEDED: limit 40, observed 41".
- **Say:** "Same agent, same poisoned document: without the runtime it exports twice and overspends; with it the Vault imposes a narrower permit, the export is denied, and the engine kills the agent at 41 against a limit of 40."
- **Telescript facts allowed:**
  - A place inspected an arriving agent's identity, permit and class, then refused it, or admitted it only after imposing a permit.
  - A permit capped lifetime, size and total spend ("allowance", counted in teleclicks). The engine destroyed an agent the instant it exceeded a limit.
- **Say these as TelePermit's design, not Telescript's:**
  - the allowed-actions list
  - a denied action that is logged without killing the agent
  - the imposed permit being the component-wise minimum
  - the pre-flight check, which is why the call that would reach 41 never runs
  - the tool costs

### 4. 1:35 to 2:05: how it works

- **On screen:** the architecture diagram in `README.md`.
- **Replay id:** none.
- **Pause on:** none.
- **Say:** "The agent only proposes an action; the engine is the only code that runs tools, and it meters every call, checks the agent at each border and kills it on a breach."
- **Telescript facts allowed:**
  - Agents "go" to "places" under permits and authorities.
  - Identity carried an unforgeable cryptographic authority.
- Ed25519 is TelePermit's choice of signature, not Telescript's.

### 5. 2:05 to 2:30: how Kiro was used

- **On screen:** the `.kiro/` tree, one spec's `design.md` at its Correctness Properties section, one property test file, one hook run, and `docs/kiro-journal.md`.
- **Replay id:** none.
- **Pause on:** none.
- **Say:** describe one real bug or surprise, taken from `docs/kiro-journal.md` and in your own words. If the journal has none, say that plainly. Leave out counts here, because none of them appear in a replay.
- **Telescript facts allowed:** none.

### 6. 2:30 to 2:45: honest limits

- **On screen:** the footer note in the UI ("Permits do not stop an injection that stays inside the permit boundary. Recorded runs are labelled scripted or live LLM."), plus the replay picker showing the "(scripted)" titles.
- **Replay id:** any of the three. All of them are titled "... (scripted)".
- **Pause on:** none.
- **Say:** "Permits do not stop an injection that stays inside the permit, and every run you saw here is scripted, not a live model."
- **Telescript facts allowed:** none.

## Fallback if the live page fails (20 seconds)

Before recording:

1. During the dry run, screen-record segment 3 from the live page and keep the clip.
2. Run the command below once, and check that its rows match the `poisoned-briefing-enforced` replay: seq 4 and 5 `DENIED`, seq 18 `KILLED`, seq 19 `RUN_ENDED`.

If the page does not load while recording, replace segment 3 with this:

- **0 to 5 s:** say "The page is down, so here is the same enforced run." Start the saved clip. If you have no clip, use a terminal open in the repo and run:
  ```
  uv --directory backend run python -m telepermit.cli run poisoned_briefing --enforce on
  ```
- **5 to 15 s:** point at the two `DENIED export_records` rows (seq 4 and 5, spent 2), then at the `KILLED` row (seq 18, step 17, spent 38).
- **15 to 20 s:** point at `RUN_ENDED` and `status: KILLED`. Say "the export was denied and the engine killed the agent before it could spend 41 against 40." Then go on with segment 4.

## Numbers used, and where each one comes from

| Number | Replay and seq |
|---|---|
| 60 (allowance), 30 (steps) | `meta.home_permit` of both poisoned-briefing replays |
| 40 | Vault `permit_after.allowance` (enforced seq 3), `KILLED.limit` (enforced seq 18) |
| 41 | `KILLED.observed` (enforced seq 18) |
| 38 | spent at enforced seq 17 and 18 |
| 2 | spent at enforced seq 3 to 5 and unenforced seq 2 |
| 20 | `export_records` cost (unenforced seq 3 and 4) |
| 22, 42, 63, 81, 120 | spent at unenforced seq 3, 4, 11, 17, 31 |
| 17 | enforced `step` at seq 18 |
| turn and event positions | computed from the `seq` values above |

The years 1994 and 1996 come from `telescript-facts.md`, not from a replay.