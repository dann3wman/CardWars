# CardWars Project Instructions

## Scope

These instructions apply to the entire CardWars repository. A deeper `AGENTS.md` overrides this file within its subtree.

The active implementation is the standalone browser game under `web/`.

Unless the user explicitly requests Unity work:

- Modify only `web/`.
- Do not modify `Assets/`, `ProjectSettings/`, or `UnityPackageManager/`.
- Do not copy, extract, or repurpose Unity textures, code, or other assets.
- Treat legacy game material as inspiration only. Newly authored cards, rules text, names, and artwork must be original.

## Required First Steps

Before planning or editing:

1. Read this file and check for a deeper applicable `AGENTS.md`.
2. Inspect `git status` and preserve all unrelated tracked and untracked work.
3. Read the files governing the requested area:
   - `web/MECHANICAL_CONTRACT.md` for programmed gameplay behavior.
   - `web/RULEBOOK.md` for physical-game rules, when it exists.
   - `web/DESIGN_BIBLE.md` for design pillars and Theme identities, when it exists.
   - `web/CARD_TEXT_STYLE.md` for card-text templates, when it exists.
   - `web/PLAYTEST_LOG.md` for balance evidence and unresolved questions, when it exists.
   - `web/README.md` for setup, controls, and project structure.
   - Nearby source, tests, and feature documentation.
4. Identify which source file owns the behavior before changing it.
5. State the intended scope and verification approach.

Re-check for a deeper `AGENTS.md` whenever work moves into another subtree.

Do not convert a review, diagnosis, rules discussion, or design suggestion into implementation unless the user requests changes.

## Workspace Safety

- Keep changes minimal and limited to the requested behavior.
- Preserve unrelated edits, untracked files, assets, screenshots, and browser evidence.
- Do not run cleanup, reset, bulk formatting, or destructive commands.
- Do not add dependencies, frameworks, build systems, or package-lock files without approval.
- Do not commit, push, publish, or deploy unless explicitly requested.
- Do not treat files under `web/output/` or `.playwright-cli/` as source code.
- Do not replace working project conventions with generic architecture or broad refactors.

## Source Ownership

Keep responsibilities separated:

- `web/src/catalog.js`: card definitions, Themes, Families, keywords, card validation, display text, and sorting.
- `web/src/deck.js`: deck legality, terrain distribution, persistence, migration, and named decks.
- `web/src/engine.js`: game state, action legality, effects, timing, combat, Floop, Energy, and rival decisions.
- `web/src/game.js`: rendering, screen flow, input, accessibility output, animation timing, and browser integration.
- `web/test/rules.test.mjs`: deterministic mechanics, catalog, deck, migration, and regression tests.
- `web/test-actions/`: repeatable browser interaction fixtures.

The engine is the source of truth for gameplay legality and resolution. Do not implement mechanical rules only in rendering or input code.

Use shared, data-driven effects, triggers, keywords, targets, and events. Extend the common vocabulary when necessary instead of adding card-ID-specific engine branches.

Preserve deterministic rival behavior and deterministic test hooks unless the user approves a deliberate design change.

## Required Design Records

Keep changing design decisions out of this instruction file. Maintain them in:

- `web/DESIGN_BIBLE.md`: design pillars, intended match experience, pacing, Theme identities, Family roles, and acceptable mechanic boundaries.
- `web/CARD_TEXT_STYLE.md`: canonical terminology, capitalization, effect templates, targeting language, and duration wording.
- `web/PLAYTEST_LOG.md`: structured human or simulated playtest evidence, balance observations, and unresolved design questions.
- `web/MECHANICAL_CONTRACT.md`: the technical contract for programmed behavior.
- `web/RULEBOOK.md`: the complete rules for playing the same game physically.

Do not create these files during an unrelated task merely to satisfy a checklist. When new card, mechanic, balance, templating, or physical-rules work requires a missing record, create the smallest useful version in the same change or obtain user direction before proceeding.

Do not hard-code changeable facts such as catalog size or storage schema versions in `AGENTS.md`. The current source, tests, README, and governing design records are authoritative for those facts.

## TCG Design Governance

### Design Pillars

Before introducing a new mechanic, keyword, Family interaction, card cycle, or major rules change, define:

- The player experience it is intended to create.
- Which Theme and strategic archetype it supports.
- What decisions it gives each player.
- How the opponent can recognize and answer it.
- Why it belongs in this game rather than merely being mechanically possible.

Do not add a mechanic solely because the engine can support it.

The design bible should define:

- The intended match length and pacing.
- The roles of lanes, terrain, Energy, combat, Floop, Families, and card advantage.
- Each Theme's primary strengths, secondary strengths, and deliberate weaknesses.
- The acceptable amount of randomness, hidden information, denial, and direct Hero damage.
- The intended difference between beginner cards and expert-level cards.

Theme and Family are separate design axes. Family support must not erase Theme identity or allow every Theme to access every strategic tool without a meaningful cost.

### Card Design Proposal

Before implementing a new card, record a concise design proposal containing:

- Theme, Family, rarity, Cost, Power, Defense, and intended deck role.
- Floop ability and optional triggered ability.
- Intended play pattern and ideal use case.
- Best-case and worst-case outcomes.
- Comparable existing cards used as balance benchmarks.
- Expected counterplay and vulnerable states.
- Required physical markers or memory tracking.
- New engine, keyword, rules, or interface requirements.
- Deterministic tests and playtest scenarios.

Do not implement a card whose role, counterplay, wording, or physical resolution is unclear.

### Gameplay and Card Changes

Before adding or changing a card or mechanic:

- Inspect the existing catalog schema, effect vocabulary, legality checks, and timing flow.
- Define the trigger, legal targets, costs, resolution order, zones affected, and failure conditions.
- Reuse existing systems when they express the mechanic correctly.
- Keep card text, accessible text, engine behavior, tests, and rules terminology consistent.
- Test both successful use and rejection when requirements are not met.
- Check interactions with Floop state, action-spent state, Energy, KO, Blocker, terrain, turn ownership, Family effects, and ready refresh when relevant.

Do not silently change core invariants such as deck construction, terrain assignment, turn order, combat timing, hand limits, or win conditions. Intentional changes require corresponding design, contract, rulebook, Help, and test updates.

### Rules Timing and Resolution

Every new effect must define:

- When legality is checked.
- When costs are paid.
- When targets or choices are selected.
- What happens if a target becomes invalid.
- Whether the effect is optional or mandatory.
- The exact duration of temporary changes.
- The ordering of simultaneous effects.
- Whether the source must remain in play.
- Which triggered abilities the effect can cause.
- Which state-based checks occur after resolution.

Do not resolve timing disputes with card-specific code. Define the general rule in the mechanical contract and physical rulebook first.

Card text may override a general rule only when the exception is explicit, physically resolvable, implemented consistently, and covered by tests.

### Rules Text and Templating

Use one consistent vocabulary for programmed behavior, card faces, accessible text, Help, and the physical rulebook.

- Use `may` or `up to` for optional effects.
- Name the affected player, character, lane, zone, or card explicitly.
- State targeting restrictions before the effect.
- State durations explicitly, such as `this turn` or `until this character readies`.
- Distinguish paying a cost from suffering damage.
- Distinguish playing, placing, drawing, discarding, KO, and returning to hand.
- Avoid pronouns when multiple cards or characters could be referenced.
- Capitalize established game terms consistently.

Do not introduce a keyword until its reminder text, complete rule, timing behavior, physical procedure, and tests exist.

### Balance and Power Budget

Treat automated rules tests as correctness evidence, not balance evidence.

Evaluate every card against existing cards with the same:

- Cost.
- Theme.
- Family or tribal role.
- Strategic purpose.
- Activation frequency.
- Target flexibility.
- Immediate board impact.

Account for the full value of:

- Free deployment.
- Energy acceleration or discounts.
- Card draw and card selection.
- Repeatable Floop abilities.
- Triggered effects that require no action.
- Effects that generate multiple bodies or actions.
- Universal terrain legality.
- Flexible targeting.
- Effects that both advance the player and disrupt the opponent.

Flexible or broadly useful cards must pay for that flexibility through lower stats, higher costs, narrower timing, or another visible limitation.

Do not use a single mathematical formula as proof of balance. Use benchmark comparisons, deterministic scenarios, and playtest evidence together.

### Counterplay and Degenerate-Combo Review

Every meaningful threat must have at least one understandable answer or vulnerable window.

Before accepting a mechanic or card, check for:

- Infinite or unbounded loops.
- Zero-cost or Energy-positive action chains.
- Repeated free deployment.
- Family chains that recursively trigger On Play or Passive abilities.
- Repeatable Floop and ready loops.
- Trigger multiplication.
- Permanent action denial or unavoidable locks.
- Unanswerable stat growth.
- Excessive first-player or snowball advantage.
- Board states where a player has no meaningful decisions.
- Effects that are technically legal but physically tedious to resolve.

A combo may be powerful, but its setup, payoff, disruption points, and failure risk must be visible.

### Set and Roster Structure

Before adding a batch of cards, define a roster skeleton covering:

- Cost distribution.
- Theme distribution.
- Family distribution.
- Threats, answers, support cards, and build-around cards.
- Simple cards and high-complexity cards.
- Early-game, mid-game, and late-game roles.
- Interaction with current keywords and mechanics.
- Cards intended to teach the game's core systems.

Do not fill every Theme with equivalent versions of the same effect. Preserve distinct strengths, weaknesses, and play patterns.

Limit complexity at the card level. A card should not combine several unrelated mechanics merely to appear rare or exciting. When rarity is used as a complexity signal, keep lower-rarity cards easier to parse and resolve.

### Physical Playability

Every programmed mechanic must be playable without hidden software calculations.

For each mechanic, specify:

- Required cards, tokens, counters, markers, or reference aids.
- What information must remain visible.
- How shuffled, searched, revealed, and hidden cards are handled.
- How temporary Power and Defense changes are tracked.
- How Flooped, action-spent, Blocker-used, and other status states are marked.
- How simultaneous or chained effects are resolved manually.
- How ties and deterministic rival choices translate to human opponents.

Reject or redesign effects that require excessive memory, repetitive bookkeeping, concealed calculations, or impractical component counts.

Physical components must not rely on color alone. Theme, Family, status, and legality should also be identifiable through text, symbols, or shape. Review card text and icons at the intended physical print size before calling a printable design complete.

### Playtesting and Balance Evidence

Maintain structured playtest notes for meaningful card, mechanic, or rules changes.

Record at minimum:

- Rules and card version.
- Deck lists and terrain assignments.
- Starting player.
- Match result and turn count.
- Cards drawn, played, Flooped, stranded, or consistently dominant.
- Energy use and unused Energy.
- Important trigger chains or rules questions.
- Non-games, lockouts, stalled boards, and early concessions.
- Tester observations and proposed follow-up.

Track recurring signals such as first-player advantage, Theme matchup problems, card inclusion rates, cards that remain dead in hand, and effects that routinely exceed their intended ceiling.

Do not rebalance from a single match unless it exposes a correctness issue, infinite loop, hard lock, or clearly broken interaction. Label balance conclusions with the amount and type of evidence supporting them.

Do not fabricate playtest results. If human or simulated playtesting was not performed, state that balance and fun remain unverified.

## Mechanical Contract and Physical Rulebook

Maintain two synchronized rules documents:

- `web/MECHANICAL_CONTRACT.md` is the technical contract for programmed behavior.
- `web/RULEBOOK.md` is the complete human-readable rulebook for playing the same game physically.

The physical rulebook must describe:

- Required components and setup.
- Deck construction and terrain selection.
- Zones and ownership.
- Turn sequence and legal actions.
- Energy, deployment, Floop, combat, damage, KO, and readying.
- Ability, Family, and attribute timing.
- Trigger ordering, simultaneous effects, ties, and invalid actions.
- Hidden information and deterministic choices.
- Win and loss conditions.
- Physical procedures for resolutions automated by the software.

Do not describe interface controls, animation, browser storage, or implementation details as physical rules.

Every gameplay or card-behavior change must update, in the same change:

1. The implementation.
2. Deterministic tests.
3. `web/MECHANICAL_CONTRACT.md`.
4. `web/RULEBOOK.md`.
5. User-facing Help or README text when affected.
6. The design bible, text style guide, or playtest log when the change affects those records.

If `web/RULEBOOK.md` is missing, gameplay work is not complete until it is created.

If implementation, tests, mechanical contract, and rulebook disagree, report the conflict and reconcile it before completion. Do not silently select one interpretation when the difference changes strategy, legality, timing, or balance.

If a programmed mechanic cannot be represented faithfully in physical play, document the mismatch and obtain user direction before changing either version.

## Persistence and Compatibility

- Preserve versioned active-deck and named-deck storage contracts.
- Keep active and named deck schemas separate.
- Preserve older storage values unless the user explicitly authorizes removal.
- Migrate compatible data without silently deleting the original value.
- Handle retired card IDs, malformed data, unavailable storage, and incomplete named-deck drafts explicitly.
- Add migration and failure-state tests when persistence behavior changes.
- Use the current source and README as the authority for schema versions and storage keys.

## Interface and Accessibility

Preserve the established flat, canvas-rendered pixel tabletop unless a redesign is requested.

For interface changes:

- Preserve mouse, touch, and keyboard paths.
- Keep visible focus and accessible announcements.
- Keep Help and `render_game_to_text()` aligned with current behavior.
- Avoid dead controls or controls whose appearance does not match their action.
- Verify text, cards, overlays, dialogs, and controls do not clip or overlap.
- Preserve desktop, portrait, and mobile-landscape behavior.
- Use original browser-owned artwork only.
- Do not add decorative techniques without a specific hierarchy, readability, or identity purpose.

## Skills To Use

Use the most specific installed skill that matches the task:

- `develop-web-game` for gameplay implementation, iteration, and browser-game validation.
- `playwright` for real browser interaction, screenshots, and console inspection.
- `antislop` for every interface task, plus `antislop-ui`, `antislop-human`, or `antislop-layoutmobile` when their concerns are in scope.
- `antislop-code` when adding or revising source comments.
- `imagegen` only when the user requests new original bitmap artwork. Never use it to recreate or derive Unity or legacy assets.
- Security skills only when the user requests a security review or threat model.

Do not use generic landing-page styling skills as a substitute for the established game presentation.

## Verification

Use verification proportional to the change.

For JavaScript, card, deck, persistence, or mechanics changes, run from `web/`:

`npm run check`

Add or update deterministic tests for changed behavior. Cover legal actions, rejected actions, state transitions, timing, interactions, and regressions.

For runtime or interface changes:

- Start from `web/` with `npm start`.
- Use `http://127.0.0.1:4173`.
- If port 4173 is occupied, verify the existing listener before starting another server.
- Exercise the affected flow in Chromium.
- Check desktop and 844x390 mobile landscape when layout or interaction changes.
- Check keyboard behavior and pointer or touch behavior as applicable.
- Inspect `render_game_to_text()` for state and legality accuracy.
- Confirm the browser console has no new errors or warnings.
- Capture screenshots of every materially changed screen.

For dense deck-builder changes, also verify 200% text scaling, focus retention, and absence of horizontal overflow.

Report evidence separately:

- Stored-code and deterministic test results.
- Browser-runtime interaction results.
- Visual screenshot review.
- Human or simulated playtest evidence.
- Anything not verified.

Passing `npm run check` is not browser-runtime proof. Browser-runtime correctness is not balance evidence. A screenshot alone is not interaction, mechanics, accessibility, or playtest proof.

## Design Acceptance Gate

A card or mechanic is not complete until every applicable question can be answered:

- Does it support a stated design pillar?
- Does it preserve Theme identity and the separation between Theme and Family?
- Is its rules text unambiguous and consistent with the text style guide?
- Are its legality, costs, targets, timing, duration, and failure cases fully defined?
- Is it physically resolvable with reasonable components and bookkeeping?
- Does it have visible counterplay or a vulnerable window?
- Has it been checked for recursive chains, loops, lockouts, and snowball behavior?
- Is its power justified against relevant existing benchmarks?
- Are deterministic correctness tests present?
- Has available human or simulated playtest evidence been recorded without overstating confidence?
- Do implementation, tests, accessible text, Help, mechanical contract, and rulebook agree?

If an applicable answer is unknown, the work is not design-complete. Report the unresolved question rather than inventing an answer.

## Completion Standard

Before reporting completion:

- Re-read every changed file.
- Confirm no unrelated files were modified.
- Confirm implementation, tests, mechanical contract, rulebook, Help, README, and relevant design records agree.
- Report changed files, checks run, results, playtest evidence, and remaining limitations.
- Distinguish correctness, runtime behavior, visual quality, accessibility, physical playability, and balance evidence.
- Do not claim behavior, balance, or fun that was not exercised or supported by evidence.

<!-- brain-pointers:start -->
## Brain pointers

- Cross-repo brain (personal): `C:\Users\dnewman\Documents\Projects\brain-personal` - read `CONVENTIONS.md` and this repo's row (`CardWars`) in `INDEX.md` at session start. Do not read or write `brain-fst`.
- Project brain: none yet; record repo-specific state in this repo's docs.
<!-- brain-pointers:end -->
