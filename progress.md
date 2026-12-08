Original prompt: I want to create a browser based remake of card wars using flat 2d pixel graphics. https://github.com/dann3wman/CardWars

Current rules follow-up: Use 40-card decks with up to four copies of each card. The player going first does not attack on the first turn. Flooping costs Energy, and every creature attacks whether or not it is Flooped.

Current prompt: Scrap the current cards and rebuild every card as a character with Cost, Power, Defense, a paid Floop ability, an optional keyworded ability slot, and attributes such as Blocker.

Current family follow-up: Give every card a Family separate from Theme/faction, and support effects that play a qualifying Family card into an adjacent empty terrain-legal lane.

## Character-card rules redesign brief

- Design read: four-lane tactical card battler for desktop and landscape mobile players, in the established flat pixel tabletop language, dial ENERGY 3 / RHYTHM 2 / MOTION 2.
- Scope: preserve the browser-only four-lane shell, terrain setup, 40-card deck workflow, library, keyboard, pointer, touch, fullscreen, and deterministic test hooks.
- Catalog purpose: replace the 105-card mixed catalog with 28 new character cards, four per Theme, so no retired definition remains playable and every Theme can support deck construction.
- Card anatomy: every card has Cost, Power, Defense, and a positive Floop Energy cost; the separate ability slot may be empty.
- Keyword model: ability timing uses Passive, On Opponent Attack, On Adjacent Attack, On Play, On Opponent Turn, Your Turn, and On KO. Turn keywords modify a trigger and contradictory turn modifiers are invalid.
- Attribute model: Blocker is separate from the ability slot. An unflooped Blocker automatically intercepts the nearest attack once per turn, with leftmost lane as the deterministic tie-break.
- Family model: every Character has one to three unique categories selected from Animal, Warrior, Mystic, Construct, and Spirit independently of Theme. Family-based plays match any printed category, can cross Themes, and never bypass destination terrain legality.
- Migration purpose: move active deck storage to a new schema key while retaining old saved values untouched; retired card IDs never leak into the new playable catalog.
- Presentation purpose: retain the established frames and browser-owned art, but relabel combat values as POW and DEF and print Floop, ability keywords, and attributes as distinct rules concepts.

## Character-card rules redesign progress

- 2026-11-11: Replaced the exported 105-card mixed catalog with 28 new character definitions, four per Theme. Every character has Cost, Power, Defense, a paid Floop, an optional keyworded ability slot, and a separate attributes list.
- 2026-11-11: Added catalog validation for Passive, On Opponent Attack, On Adjacent Attack, On Play, On Opponent Turn, Your Turn, and On KO. Contradictory turn modifiers, modifier-only abilities, and Passive combined with event triggers are invalid.
- 2026-11-11: Rebuilt combat state around Power and Defense, implemented active-turn ability gating and KO dispatch, and added deterministic nearest-lane Blocker interception with a leftmost tie-break, once-per-turn state, flooped denial, and ready reset.
- 2026-11-11: Moved active deck persistence to v4 and named decks to v2. Previous values remain under their old keys; retired cards never enter the current catalog or a playable deck.
- 2026-11-11: Removed the retired expansion definition modules and roster documents. Browser-owned artwork remains inert or is reused as presentation art; no Unity asset was touched.
- 2026-11-11: Updated card faces, library sorting, Help, accessible text state, README, mechanical contract, and delivery evidence to use Cost, Power, Defense, Character, Floop, ability keywords, attributes, and KO.
- 2026-11-11: Added a complete physical-play rulebook and aligned temporary Power/Defense cleanup with the printed "this turn" duration at the opposing turn boundary.
- 2026-11-11: Added required card Families, Family sorting and visible card metadata, plus Vine Caller's optional free Animal play into an adjacent empty terrain-legal lane. The Player chooses or skips; the Rival uses deterministic Cost, hand, and lane priority.
- 2026-11-11: Family implementation checks pass 18/18, including cross-Theme membership, adjacency, Cost limit, terrain enforcement, free play, and optional skip.
- 2026-11-11: Final Chromium runs verified pending selection, eligible-card dimming, adjacent-lane highlighting, free resolution, Space skip without ending the turn, Family library sorting, full Vine Caller text, Help fit, and the 844 x 390 title. Matching text state contained no console/page-error artifact.
- 2026-11-11: Expanded Family into a validated one-to-three-category list. Multi-Family cards qualify through any printed category; the first listed Family controls library grouping only. The rules suite includes a secondary-Family Animal call and passes 18/18.
- 2026-11-11: Fresh Chromium evidence verified dual- and triple-Family labels, first-category library grouping, updated Help, the complete free Family-play flow, `families` arrays in accessible state, and the 844 x 390 title. No game-client run captured a console or page error.
- 2026-11-11: `npm run check` passes 16/16 tests. Required Chromium runs visually verified the title, library, empty and keyworded full-card views, Help, paid Floop plus retained attack, cross-lane Blocker interception, KO to discard, continued turns, 844 x 390 landscape, and 390 x 844 rotate guidance. No required game-client run produced a console/page-error artifact.
- Character-card redesign TODOs: no known blockers. Future keyword additions should extend the catalog validator and shared event dispatcher instead of adding card-ID branches.

## Forty-card and Floop rule progress

- 2026-11-06: Replaced the 12-card, two-copy contract with 40 cards and four copies, upgraded saved decks to v3 while preserving v2/v1 values as recoverable legacy drafts, and expanded both default decks to legal 40-card lists.
- 2026-11-06: Added a 1-Energy base cost to every previously unpaid Floop ability and Floop reaction while retaining the existing printed 1- and 2-Energy costs. Floop now marks state and prevents repeat use but never spends the creature's attack action.
- 2026-11-06: Added the first-player attack lock, kept the rival's first attack legal, updated Help and rules references, and capped the visible deck ledger so high-variety 40-card decks cannot overlap its status row.
- 2026-11-06: `npm run check` passed 22/22 stored-code tests before the browser runtime pass.
- 2026-11-06: Chromium verified the valid 40-card default deck, four-copy counts, first-turn attack lock, 1-Energy Cinder Pup Floop, and its subsequent 4-damage attack while Flooped. The revised Help panel and 844 x 390 deck builder were visually reviewed with matching text state, no horizontal overflow, and zero captured console or page errors.
- Forty-card rule TODOs: none known. Older 12-card v2/v1 saves intentionally remain recoverable drafts rather than being expanded or deleted without the player's choice.

Current prompt: Redesign the deckbuilder.

Follow-up: Show every catalog card as a complete framed card and provide a full-size viewing window when a card is selected.

Typography follow-up: Repair the full-card text quality shown in the desktop screenshot.

## Deckbuilder redesign brief

- Design read: tactical deck-construction workspace for Card Wars players, using the established flat pixel-card language, dial ENERGY 2 / RHYTHM 2 / MOTION 1.
- Layout purpose: keep the collection as the focal point, enlarge the eight visible cards, and keep deck legality visible in a fixed right ledger.
- Filter purpose: labeled Theme controls reduce a 98-card catalog to decision-sized groups without relying on color alone.
- Typography purpose: retain the established arcade display face and compact monospace rules text so the redesign belongs to the existing game.
- Typography correction: keep Impact for names and combat numerals, but render rules in a sturdy screen-serif at a higher backing resolution so the card reads like printed game material instead of enlarged canvas pixels.
- Color purpose: parchment, ink, wood, and sun yellow remain the shell; Theme colors appear only where they identify real card ownership.
- Interaction purpose: preserve the large Add/Remove mode controls for touch while adding direct Theme shortcuts and a selected-card summary.
- Inspection purpose: selecting the framed card opens a large, unobstructed card view; the separate edit rail keeps viewing from changing the deck.
- Mobile purpose: all primary controls remain at least 66 canvas pixels tall so the height-constrained landscape layout retains 44px-equivalent targets.
- Motion purpose: the deckbuilder remains still except for existing hover, focus, and state-change feedback.

## Deckbuilder redesign progress

- 2026-11-06: Reworked the deckbuilder toward the supplied dense three-column reference. The collection now shows 18 complete framed cards in a six-by-three catalog, the center workbench shows a live Cost curve and miniature deck table, and the right copy ledger remains fixed. The full-card viewer is now the pointer-safe Add/Remove surface, while keyboard Space retains quick editing.
- 2026-11-06: The first browser pass confirmed the complete desktop workspace, real 40-card Cost curve, ten-card deck table, right-side ledger, and 98-card catalog in six pages. Pointer removal updated the large-card copy count and invalid-deck state with matching text output; Help remained collision-free. The 844 x 390 pass kept the complete workspace and large-card editor visible, measured a 664.875 x 374 canvas with no horizontal overflow, retained canvas focus, and reported zero console errors or warnings.
- 2026-11-06: Inspected the current canvas layout, deck validation and persistence, card catalog, keyboard/pointer handling, text-state output, existing browser evidence, and responsive shell before editing.
- 2026-11-06: Rebuilt the deck workspace around eight larger collection cards, labeled Theme filters with live counts, a cost-and-copy deck ledger, selected-card details, and a clearer save-to-terrain gate. Preserved Add/Remove modes, paging, persistence, keyboard flow, touch-sized controls, and the existing automated click paths.
- 2026-11-06: Fixed a Help-overlay collision found during screenshot review, then reran stored-code and browser checks. `npm run check` passes 20/20; desktop and mobile Chromium verified all deckbuilder controls, a 12-unique-card ledger, valid and incomplete states, keyboard and pointer filters, Add/Remove, Help, save-to-terrain, 44.73px mobile targets, no horizontal overflow, portrait rotation guidance, and zero console errors or warnings.
- 2026-11-06: Began the inspection follow-up after confirming the catalog renderer was cropping the illustration and omitting the reusable Theme frame. The correction reuses the live 5:7 card renderer and keeps view and deck-edit actions distinct.
- 2026-11-06: Replaced cropped catalog art with complete 5:7 framed cards and added a centered 300 x 420 full-card window with Previous, Next, Close, and mode-aware edit controls. A separate 65-unit side rail preserves rapid Add/Remove without making inspection destructive.
- 2026-11-06: `npm run check` passes 20/20. Fresh desktop Chromium verified pointer and keyboard selection, browsing, closing, modal editing, rapid rail editing, matching text state, and zero console errors. At 844 x 390 the window remained readable, edit controls stayed above 45 CSS pixels, focus remained on the canvas, and there was no horizontal overflow.
- 2026-11-06: Diagnosed the reported card-text problem from the supplied desktop screenshot. The 960 x 540 backing canvas was being enlarged more than two times with nearest-neighbor CSS scaling, magnifying letter pixels; the card also used a cramped monospace rules face.
- 2026-11-06: Added adaptive 2x/3x canvas backing resolution with smooth final scaling while preserving the 960 x 540 logical input system. Retained Impact for names and combat numerals, moved rules to a more readable printed-card serif with larger leading, and gave the Theme/type rail and selected-card metadata dedicated high-contrast colors.
- 2026-11-06: `npm run check` passes 20/20. The required game client produced a 1920 x 1080 card render with matching text state. A 3440 x 1440 screenshot match used a 2880 x 1620 backing canvas; 844 x 390 mobile used 1920 x 1080. Both retained focus, had no horizontal overflow, and reported zero console or page errors. Revised text pairs measured 11.05:1 to 14.82:1 contrast.
- Deckbuilder TODOs: none known. Future deck naming or collection unlocks should extend the saved-deck schema without weakening recoverable migration.

Current follow-up: Add a clear action for the current deck and named deck save/load.

## Named deck management progress

- Design read: compact deck-management extension for existing Card Wars players, using the established flat pixel tabletop language, dial ENERGY 2 / RHYTHM 1 / MOTION 1.
- Layout purpose: Clear and Decks use the open end of the existing top toolbar so the catalog remains the focal point and no workspace panel shrinks.
- Dialog purpose: a native text field provides real keyboard and mobile-keyboard naming while the canvas remains the game surface.
- Color and typography purpose: parchment, ink, sun yellow, the arcade display face, and the screen-readable rules face preserve the existing game identity without adding another visual system.
- Spacing and container purpose: the single compact dialog separates saved-deck management from card editing and scrolls at high zoom instead of clipping its controls.
- Motion purpose: no new animation was added; only focus, hover, disabled, save, empty, and error states change.
- 2026-11-06: Added a separate versioned named-deck library that saves complete decks or in-progress drafts without changing the active battle deck. Matching names update case-insensitively, malformed stored data remains untouched, and the existing v3/v2/v1 active-deck migration stays intact.
- 2026-11-06: Added visible Clear and Decks controls to the canvas deck builder. Clear is immediately reversible through Undo or Z. Decks opens a keyboard-friendly native dialog with loading, empty, error, save, update, and load states.
- 2026-11-06: `npm run check` passes 24/24. The required game client verified Clear, Undo, and the open manager in text state. Chromium verified save, case-insensitive update labeling, reload persistence, clear-to-zero, named load back to 40/40, Escape, keyboard-only save/load, 1280 x 720 and 844 x 390 layouts, 200% text reflow with vertical scrolling, zero horizontal overflow, and zero console errors or warnings.
- Named deck management TODOs: none known.

Current redesign prompt: Replace the browser edition's biome system with six terrain Themes plus terrainless Prismatic, distribute the existing 28-card scope evenly, add the requested data-driven mechanics and zones, preserve the established interaction surface, and verify both stored code and real browser matches. Keep Unity assets untouched.

## Seven-Theme redesign brief

- Design read: four-lane fantasy card battler for desktop and landscape mobile players, in a whimsical flat pixel tabletop language, dial ENERGY 3 / RHYTHM 2 / MOTION 2.
- Visual thesis: parchment cards and hard pixel geometry remain the shared shell; seven named frame motifs make rules identity readable without depending on hue alone.
- Palette purpose: each terrain color identifies deployment and mechanic ownership, while Prismatic keeps a neutral pearl frame with restrained spectrum marks for flexibility.
- Layout purpose: separate player and rival terrain bands resolve shared-terrain ambiguity while preserving the four-lane scan and existing hit areas.
- Typography purpose: the established arcade display face and compact monospace rules text preserve the current game's voice and card density.
- Motion purpose: movement remains limited to state-changing feedback such as play, Floop, attack, bounce, recovery, and turn changes.
- Mobile purpose: the full battle remains a landscape board with 44px-equivalent controls; portrait keeps an explicit orientation state instead of shrinking rule text below legibility.
- Art purpose: existing browser-owned illustrations are reassigned where their subjects fit the new Themes; no Unity texture is copied or extracted.

## Seven-Theme redesign progress

- 2026-11-04: Inspected the 28-card catalog, deck persistence and validation, battle engine, deterministic rival flow, canvas renderer, rule tests, action fixtures, README, delivery gate, and prior progress notes.
- 2026-11-04: Recorded the redesigned rules and zone invariants in `web/MECHANICAL_CONTRACT.md` before source edits.
- 2026-11-04: Replaced the catalog with four cards per Theme, added versioned four-Theme deck validation and recoverable migration, introduced player-specific terrain, and implemented reusable effects, events, discard, battlefield Cost, Floop action state, healing, fortification, Energy variants, bounce, mill, recursion, and conditional defeat.
- 2026-11-04: Expanded the Node suite to 17 rules tests. `npm run check` passed after the state-model implementation.
- 2026-11-04: Browser validation covered the title, Help, fullscreen, deck builder, Theme and Prismatic library pages, legal one-through-four-Theme terrain setups, Prismatic deployment, Floop denial and readying, Cosmic ramp and repeat, Gloom mill and recursion, Bubblegum healing and fortification, Health payment, rival turns, restart, keyboard, touch, and both mobile orientations with no game console errors.
- 2026-11-04: Final screenshot review confirmed separate player and rival terrain bands, visible Theme names and motifs, Theme-sorted library controls, readable Prismatic frames, explicit action states, and the portrait rotate treatment.
- 2026-11-05: Began the seven-frame visual pass. Retained the shared 1060 x 1484 card geometry, assigned a distinct structural motif to every Theme, and recorded a text-free transparent-overlay contract before generating or integrating assets.
- 2026-11-05: Generated, normalized, and integrated seven original browser-owned Theme frames with a procedural loading fallback. All frame URLs returned HTTP 200; live desktop and 844 x 390 match captures confirmed readable Wild, Ember, and Prismatic cards, legal Prismatic play, and zero final console errors or warnings. `npm run check` passes all 17 tests.
- 2026-11-05: Began a 70-creature expansion, ten new creatures per Theme with an exact 3 Common, 2 Uncommon, 2 Rare, 2 Super Rare, and 1 Secret Rare distribution. Recorded explicit expansion rarity, Floop Energy costs, shared effect usage, and Prismatic flexibility taxes in the mechanical contract before implementation.

## Design brief

- Design read: browser card battler for game players, in a flat tabletop pixel language, dial ENERGY 3 / RHYTHM 2 / MOTION 2.
- Visual thesis: a sun-faded tabletop world rendered as chunky, flat pixel tiles, with parchment cards and four sharply differentiated biomes.
- Content plan: title screen, one complete four-lane battle, result screen, restart loop.
- Interaction thesis: cards lift when selected, attacks travel lane by lane, and turn changes land with a short banner rather than constant ambient motion.
- Scope boundary: the existing remote is a Unity 2017 asset project. The browser prototype lives in `web/` and uses project-owned generated assets instead of copied Unity textures.

### Decision reasons

- Color: terrain and card hues identify biomes and creatures; sun yellow is reserved for selection, energy, and decisive actions.
- Rarity finish: surface gloss marks Rare and above, purple reinforcement separates Super Rare, and gold is reserved for Secret Rare so collection value reads without replacing faction color.
- Layout: the fixed 16:9 four-lane board keeps every combat decision visible at once; portrait phones get an explicit rotate state instead of a shrunken board.
- Typography: Impact supplies the loud arcade title voice, while Courier keeps compact card rules legible and pixel-adjacent.
- Spacing: the board follows a coarse eight-pixel rhythm so lanes, cards, and hit areas read as one low-resolution system.
- Cards: cards are the actual interaction, so each one carries cost, art, ability, and combat stats without a separate inspector.
- Collection layout: paged catalog and library views keep every card legible at the fixed canvas resolution; a right-side deck rail keeps copy counts visible during edits.
- Deck editing: explicit Add and Remove modes make the same large catalog tiles usable with mouse, touch, and keyboard without relying on tiny minus controls.
- Persistence: Save & Play writes only a valid 12-card deck, while an unavailable storage API still allows the current deck to enter battle.
- Illustration: each playable card uses a separate generated illustration beneath one reusable, text-free faction frame; game text and stats remain live canvas output.
- Motion: placement, floop, lane attacks, and turn banners move because they explain state changes; the board otherwise stays still.
- Rarity motion: premium shine stays static because material hierarchy is useful at all times, while an endless sweep would compete with combat feedback.
- Colorless frame: pearl, stone, and charcoal keep the frame neutral; an ordered spectrum appears only in border inlays and the prism emblem so the special identity reads without becoming a full rainbow wash.
- Terrain setup: four explicit lane choices appear between deck selection and battle so the board contract is visible before cards are dealt.
- Terrain availability: the picker lists only non-colorless factions represented in the active deck; colorless cards remain universally playable and do not create a terrain.
- Card inspection: a fixed left-side pane uses the existing full card renderer at a larger size so selection details stay readable without covering the four combat lanes.

## Progress

- 2026-11-03: Confirmed remote `main` is a Unity project. Direct checkout was blocked after the repository's invalid default branch left the local clone without files.
- 2026-11-03: Started a dependency-free browser edition under `web/`.
- 2026-11-03: Implemented the complete first battle loop: four lanes, eight original cards, energy, floop abilities, deterministic AI, combat resolution, keyboard/touch controls, fullscreen, help, restart, and win/lose states.
- 2026-11-03: `npm run check` passes for the game and local server.
- 2026-11-03: Browser checks verified the title, battle board, creature play, floop, help overlay, AI response, and next-turn reset with matching text state and no console errors.
- 2026-11-03: A full blind-play match reached a valid defeat on turn 8. Tuned both heroes from 20 to 16 health to reduce late-match lane stalls while preserving symmetric rules.
- 2026-11-03: Final browser run reached victory on turn 5, clamped text-state health to match the visible zero, and verified keyboard controls, Help, restart, fullscreen enter/exit, AA contrast, and both mobile orientations without console errors.
- 2026-11-03: Began the content-system milestone. Extracted a 24-card, four-biome catalog, persistent 12-card deck rules, and DOM-independent battle mutations from the canvas controller.
- 2026-11-03: Added a canvas-native two-page deck builder with pointer and keyboard editing, two-copy enforcement, browser storage, and Save & Play handoff into battle.
- 2026-11-03: Added five Node rule tests covering catalog balance, deck validation, creature play, floop, spells, attacks, and the seven-card hand limit. `npm run check` passes.
- 2026-11-03: Final browser passes verified both catalog pages, Add and Remove modes, incomplete-deck feedback, Save & Play, persistence after reload, custom-card battle draw, deck Help, floop damage, AI combat, fullscreen, and both mobile orientations with no console errors.
- 2026-11-03: The 844x390 landscape audit measured the smallest deck controls at 44.73px, with no horizontal overflow; the portrait rotate state remains intact.
- 2026-11-03: A post-refactor blind match reached a valid defeat on turn 12, rendered the zero-health result state, and restarted cleanly on the next interaction.
- 2026-11-04: Replaced procedural card faces with four transparent faction frames and 24 separate 3:2 illustrations. Added runtime rarity labels and strength-derived Common, Uncommon, Rare, Super Rare, and Secret Rare tiers. Six rule tests pass, and browser captures verified the title, both catalog pages, the battle hand, and a played/flooped creature with no game console errors.
- 2026-11-04: Added reusable rarity finishes without changing faction colors: Rare cards use a static diagonal gloss, Super Rare cards add a purple ornamental double frame, and Secret Rare cards add an ornamental gold double border. The shine is intentionally static so it communicates material without adding constant ambient motion.
- 2026-11-04: Final rarity regression verified Rare, Super Rare, and Secret Rare together in the catalog and at battle-card scale. The custom deck flow, two complete turn transitions, six rule tests, text-state output, and console check all passed.
- 2026-11-04: Added a fifth reusable Colorless faction frame asset with the standard 1060 x 1484 geometry and transparent art window. Colorless has no terrain of its own and does not add a fifth battle lane.
- 2026-11-04: Added the pre-battle four-lane terrain picker, derived its available choices from the non-colorless factions in the active deck, enforced matching terrain for every non-colorless creature and spell, and added a large selected-card viewing pane on the battle board.
- 2026-11-04: Added a canvas-native card library for the complete catalog with Faction, Rarity, Cost, Attack, and direct Damage sorting, ascending/descending order, automatic paging, pointer/touch selection, keyboard navigation, Help, accessible text state, and a title-screen entry point. Added reusable sort helpers and a sorting rule test; `npm run check` passes.
- 2026-11-04: Added four intentionally lower-power Colorless cards: Patchwork Squire, Roadside Relic, Prism Drifter, and Errant Spark. Generated and integrated separate artwork for each card. Browser runs rejected a terrain-faction card off-terrain, played Prism Drifter on another faction's terrain, and completed the rival turn without game console errors; all seventeen rule tests pass.
- 2026-11-05: Added a 70-creature expansion with ten creatures per Theme and an exact 3 Common, 2 Uncommon, 2 Rare, 2 Super Rare, 1 Secret Rare distribution. The catalog now contains 98 cards. All new cards use shared effects, costs, conditions, and triggers; Energy-paid Floop abilities and data-driven rival Floop evaluation replace card-ID exceptions.
- 2026-11-05: Generated and reviewed 70 original 1536 x 1024 browser-owned creature illustrations. Seven contact sheets confirm distinct Theme motifs, readable silhouettes, and no embedded frames, rules text, or Unity-derived textures.
- 2026-11-05: `npm run check` passes all 20 tests. Chromium verified the 98-card title, 13-page library, 9-page deck builder, a legal expansion deck, Meter Moth ramp, a paid Pulsar Pony Floop that retained its attack, legal rival expansion plays, Help, restart, fullscreen, keyboard, touch pointer input, and both mobile orientations with zero console errors or warnings.

## Gloom frame correction

- 2026-11-06: Recolored the Gloom production frame from muted plum to black, near-black, and cold charcoal while preserving its 1060 x 1484 alpha geometry, bone motif, and warm parchment wells. Updated the procedural fallback palette and frame contract to match.
- 2026-11-06: Added a regression assertion for the Gloom palette. `npm run check` passes all 22 tests.
- 2026-11-06: The required Chromium game client visually compared the first-page Cosmic and Gloom cards and opened each in the full-card viewer. Cosmic remains violet/orbital; Gloom now reads black/bone. Text state matched `STAR MOTH` and `COST LEECH`, and neither run produced a game console or page-error file.
- Gloom frame TODOs: none known.

## Legacy Echoes mini-set

- Current prompt: Use the supplied legacy Heroes, creatures, Spells, and Buildings list as inspiration for new cards.
- 2026-11-06: Mapped the legacy roles into the browser edition's established identities: attack pressure to Ember, durable action support to Wild, draw and retreat to Frost, Energy thresholds to Cosmic, mill and direct damage to Gloom, staged healing to Bubblegum, and taxed universal utility to Prismatic.
- 2026-11-06: Added `legacy-echoes` as a separate seven-card Rare mini-set with one original creature per Theme. The first 70-creature expansion and its exact rarity distribution remain unchanged.
- 2026-11-06: Generated and integrated seven original 1536 x 1024 browser-owned illustrations. No Unity texture, legacy character, card frame, rules text, or watermark was copied into the assets.
- 2026-11-08: `npm run check` passes all 26 tests. Seven stored Chromium fixtures opened each new card in the full-card viewer, confirming one 15-card page per Theme and a 105-card catalog.
- 2026-11-08: A live match played Echo Scholar, paid its Floop cost on turn three, returned it to a seven-card hand, and selected the exposed top card by pointer. The bounded hand fan keeps all seven cards clear of End Turn.
- 2026-11-08: The 844 x 390 follow-up retained an 844-pixel document width, a focused 664.875 x 374 canvas, complete seven-card hand visibility, and zero console errors or warnings.
- Legacy Echoes TODOs: none known.

## Future ideas

- More ability types, discard rules, and biome interactions.
- Collection unlocks and deck naming.
- Campaign map, audio, and local multiplayer.

Current baseline prompt: Set the 1-Cost vanilla baseline at 3 Power and 3 Defense, then add one no-Floop, no-Ability card in every Theme for comparison work.

## Vanilla baseline cycle

- 2026-11-12: Scoped the cycle to seven temporary Common Warrior cards, one per Theme including Prismatic. All use Cost 1, Power 3, Defense 3, no Floop, no Ability, and no Attributes so the current Animal-play effect does not add unequal value.
- 2026-11-12: Added first-class no-Floop catalog, rules-text, library, accessible-state, and legality handling. Deterministic tests cover all seven cards, terrain deployment, Floop rejection, and three-damage attacks.
- 2026-11-12: `npm run check` passes 19/19 after the cycle. Added the missing design bible, card-text guide, and playtest log with the cycle proposal, physical wording, comparison plan, and explicit no-balance-evidence boundary.
- 2026-11-12: The required game client verified the 35-card desktop library and selected Ember Cadet. The reviewed screenshots show Cost 1, Power 3, Defense 3, Warrior, Common, `FLOOP: NONE`, and `ABILITY: EMPTY`; matching text state uses `floopCost: null`.
- 2026-11-12: An isolated 844 x 390 Chromium pass retained the complete library grid without clipping or horizontal overflow, matched the same accessible state, and reported zero console errors and zero warnings. Port 4173 was unavailable because a prior Node/Chrome socket pair was still closing, so the same checkout was verified on 4174 without terminating the older session.
- Vanilla baseline TODOs: run the comparison matrix in `web/PLAYTEST_LOG.md`; balance, equivalent Floop/Ability value, match pacing, and launch suitability remain unverified.

## Separate premium rarity frames

- 2026-11-12: Added separate, additive 1060 x 1484 transparent frame overlays for Super Rare and Secret Rare cards. After receiving visual references, revised Super Rare to use a pale etched full-art-style perimeter and Secret Rare to use a denser antique-gold engraved perimeter. Both preserve all runtime text, artwork, type, rules, and stat safe zones without copying reference characters, branding, text, or exact motifs.
- 2026-11-12: Added first-class Secret Rare rarity metadata and wired premium overlays into the canvas renderer with the prior procedural border retained only as an image-load fallback. No card rarity, mechanic, or physical rule changed.
- 2026-11-12: `npm run check` passes 20/20, including separate premium-frame asset coverage. The required game client opened Last Cinder as a live Super Rare card and confirmed matching deck-view text state. Chromium also rendered a temporary Secret Rare substitution without changing source card data, verified the 1440 x 900 and 844 x 390 full-card views, matched `secretRare` in `render_game_to_text()`, measured 844-pixel document width at the mobile breakpoint, and reported zero console errors or warnings.
- Premium rarity frame TODO: the active 35-card roster has Super Rare cards but no Secret Rare card. The Secret Rare renderer and asset are ready; assigning that rarity to a launch card remains a separate card-design decision.


