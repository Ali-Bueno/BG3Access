# Outside PRs, GitHub issues and the Script Extender fork's branches

Moved word for word from NOTEBOOK.md on 2026-12-16 (the notebook split); the dates in the lines are when each was written. The summary and the index of notes are in NOTEBOOK.md; design docs for players and developers stay in docs/.

- 2026-12-09, outside PRs to blindadventurer/BG3Access: JeanStiletto #16-#21 (a chain: small
  fixes, German, then the pad on every screen, in the world, in a fight, Shift+I object menu;
  #18+ need his glos-access/bg3se #2 and #3) and mojsior #14 (ZDSR without braille, needs
  glos-access/bg3se#1) and #15 (say the steered character). The player chose: merge all into
  ours for a live test, then hand everything to Alex. All eight were merged in branch
  `test/incoming-prs`; #15 conflicted with #20 in the combat modules (both kept); the SE
  submodule points at merge commit f81e454d (JeanStiletto's 132d743 + mojsior's c4d38a01),
  pushed to glos-access/bg3se as branch `bg3access-main` (Alex's SE main and SE PRs #1-#3
  left for him). The player's live test 2026-12-09 (keyboard and pad): all works, no crash;
  logs clean. Merged into our main on the player's word the same day. Next: hand to Alex.
  Later (the player's "потом"): pad chords for the quest guide (Delete), stop, follow quest
  and plain move (Backspace), e.g. on the triggers under B / Back.
  Our fix on top: a German handle BG3AccessWorldchanges with no English twin broke check-lang
  from #18 on (tell JeanStiletto). Pre-existing, not fixed by #16: the installer (setup.cpp)
  still writes inputconfig_p1.json from keyboard_1.json only, so a tester's pad can lose A, B
  and the d-pad. 41 tests pass; installed with `just install`.
  JeanStiletto force-pushed #18-#21 during our test (2026-12-08 22:00 UTC): the rewrite adds
  the pad's spellbook and bag/dialogue follow changes (5 files, +218). Only that delta was
  applied, as merge 77ab377 with his tip as a parent, so GitHub shows all eight merged. That
  delta passed the offline tests and is installed but was NOT in the player's live test.
- 2026-12-11, review of new outside PRs (nothing merged, nothing posted): mojsior #23 (Polish),
  #24 (world closed during the opening film), #25 (Polish key list); JeanStiletto stack #26-#31
  (each on the previous; #29 needs bg3se#5, #30 bg3se#4, #31 bg3se#6; se#6 contains #4 and #5).
  All nine merge cleanly together; 32 Lua tests pass on the merge (guide-coverage needs
  build/native to exist, it does not fail on main). SE at se#6 (b6ecc190) compiles (msbuild 0
  errors); submodule restored to f81e454d, but external/bg3se/x64 holds that se#6 build until the
  next build. check-lang on everything merged fails: Polish keeps 3 handles #31 deletes
  (BG3AccessCombatBaseChance, CombatDamage, CombatDamageExact) and lacks 77 new ones.
  Confirmed bugs: #26 calls h.clock() which only #27 defines (world tick error in "changes" mode
  if #26 lands alone); #27 a11y-world-host.lua:1066 `not character` (undefined) gives creatures
  object states; #31 a11y-combat-host.lua finishRest clicks "where it lies" when RestCursor is
  refused (may click the action bar). Open player decisions: hidden enemies in #30's threat key
  and safe tock, enemy spell-book reach, "From there" hit chance; #27 furniture hidden by default
  and StoryUse objects moved to furniture; #28 room numbers change every rebuild, log never
  pruned; #29 ledges under 2.1 m silent, one sound for fire and cliffs; #30 combat cues cut from
  Larian's banks committed as wav; #31 bar choice the game did not ready now refused out of a
  fight (the cage case). bg3se#4: unchecked layouts (EntityWorld offsets, GetLaunchPosition row,
  SightAt structs) can crash the game; patterns all match once in the installed exes.
- 2026-12-11, the player chose to take everything and fix afterwards: branch
  `test/incoming-prs-2` = main + #31 (whole stack #26-#31) + #23 + #24 + #25, SE submodule at our
  58c10d92 (bg3se#6 b6ecc190 + a raw input range check in BoundInput and a 0x40 launchOut in
  ProjectilePathFrom; branch bg3access-test2 in the submodule, not pushed). Our fixes on top:
  a click is no longer sent "where it lies" when RestCursor is refused (says CombatPointerCovered),
  a FireInputEvent that was not dispatched says CombatActionRefused instead of "Attacking";
  Polish drops the 3 deleted combat handles and gets the 2 film lines (75 still English); logs
  cycle 30 session numbers and parts are 128 KB. The #27 `not character` bug is already fixed
  later in the stack. Hidden enemies in the threat key, reach sounds and burst list are KEPT
  (player 2026-12-11: comfort first, judge after play). The Larian-cut combat wavs are kept for
  now (cutting at install needs Divine, wwiser and vgmstream); decide before a release.
  32 Lua tests, check-lua (79) and check-lang pass; SE builds (0 errors); installed with
  `just install` (SE dll hash matches the build, pak 02:59). Not yet played. Not pushed. Short notes posted
  on the player's word: #26 (to JeanStiletto: our fixes, #29/#31/bg3se#4 points) and #23 (to
  mojsior: Polish edits, 75 handles to translate). The installed game holds this test build.
- 2026-12-11, JeanStiletto's #32 (the whole party's sight + the people on the minimap, as
  seen) and #33 (U: who is around in groups, out of a fight too; Shift+U a list in the
  navigation menu; module a11y-world-field.lua) merged into `test/incoming-prs-2` (#33 holds
  #32, both on #31; no SE change). Our fixes: Polish drops CombatCounts/Nearest/Round and the
  stale "fight summary" label; keys.ru.md and README.ru.md say the new U; h.party() gives nil
  on an empty read, so U falls back to the scanner's party mark. 44 tests, check-lua (80),
  check-lang pass (Polish lacks 102); installed with `just install`. Not yet played. #32's question
  (minimap people also count as "seen ever", so the quest helper may name a character only ever
  seen as a minimap dot): KEPT as the author made it (player 2026-12-11: see in play first). Russian U line reads "2 Гоблин близко
  север" (compass word as is), judge by ear.
- 2026-12-11, on the player's word `test/incoming-prs-2` (796bb4e) pushed to glos-access/BG3Access
  as a branch, and the SE submodule's `bg3access-test2` (58c10d92) to glos-access/bg3se, so Alex
  can build it; main untouched on both (4386d8b), nothing on origin. glos-access/BG3Access has
  no PRs of its own; all come to origin. New and not yet reviewed: JeanStiletto #36 (installer
  updates itself, safer downloads, switches on SE logs and crash dumps, gathers them in a zip).
- 2026-12-11, on the player's word #36 reviewed and merged into `test/incoming-prs-2` (merge
  91735a7, clean; installer only, no Lua, nothing to `just install`). Read all of it: minidump
  offsets in StripDump match the format, the bundle's session parse fits our log names
  (log-%03d-<name>-<part>.txt), SE writes "Extender Runtime *.log" under %LOCALAPPDATA%\Larian
  Studios\Baldur's Gate 3\Script Extender Logs as the bundle expects. No bug found. Our fix: the
  self-update check in test-setup.ps1 matched only the English message (fails on Russian
  Windows). `just test-setup` (pwsh): 65 checks pass; Windows PowerShell 5 reads that file as
  cp1251 and fails the Cyrillic check at line 117, a matter of the shell, not the code. Not
  checked on a real machine: UAC, HKLM dump keys, a real swap of the exe. Points for later:
  LogRuntime makes SE write a log every session that nothing prunes; setup.txt names the hash of
  the Setup.exe built by `just release`, so a release must publish that very exe (rebuilding it
  changes the hash and every older installer then refuses the update). Pushed to glos only.
- 2026-12-11, JeanStiletto rebased #29-#33 (no new PR numbers; SE PRs unchanged, all in our
  submodule). Eight new commits: #29 c1f5169 ("Still on the way" only during a walk, answers our
  review); #31 4a16d83 ("The game has not readied X" instead of "refused", the cage case from our
  review), 793b594/312252a/0430c40/fd89866 (I on a breakable object with nothing readied attacks
  it, in or out of a fight; out of a fight "too far" says the distance and I again walks to the
  game's firing spot), fabcc98 (the party's own damage and misses read out of a fight),
  507a6a5 ("Nothing happened" after an accepted click that neither walks nor strikes).
  "Breakable" is only an item with Health and CanBeTargeted and no UseAction, CanInteract or
  CanMove, so crates and barrels that open stay the world's interaction. A plain merge of his
  rebased tip conflicts everywhere (new SHAs for the same changes): applied as cherry-picks (one
  conflict, FILM_AFTER beside WALK_RECENT in a11y-world-host.lua, both kept) plus a `-s ours`
  merge of his tip 630d4d7 so GitHub sees the stack merged. 44 tests, check-lua (80), check-lang
  pass (Polish lacks 106); installed with `just install`. Not yet played. New tester issues the
  same day: #34 (map layer active from the opening film to character creation), #35 (race and
  class details missing in CC), #37 (crash in CC and speech going silent), #38 (settings in the
  game's Accessibility menu).
- 2026-12-12, PR 40 (JeanStiletto, character creation) merged with bg3se#7: glos-access/bg3se
  bg3access-test2 = 6680aca (our surface weighting fix 4e6b5d9 had never been pushed; it is
  now, under the merge). main e64f0d7 pushed to both repos.
- 2026-12-12, bg3se#8 (JeanStiletto) merged on the player's word: the spell checks' world view,
  level table and level members read by name, with static_asserts pinning the old offsets
  (0x198/0x210/0x308, Levels 0x98, AiGrid 0x80, CoverManager 0x88), so no change at run time.
  bg3access-test2 = 469c29d0; built (Game Release 19:25) and installed. Plan: one live pass
  (Delete walks, cave entrance, a fight, via the Trials of Tav shortcut), then v0.9.1.
- 2026-12-14, merged PR #44 (JeanStiletto: the dialogue history reads again; a text block bound to
  a plain string no longer raises in the extender's __eq) and PR #46 (mojsior: Polish for the
  0.12 lines, keys.pl.md) as merges a7470ff and 4ecc570 on main, after installer 1.7. 48 tests,
  check-lang OK, `just install` done. Not pushed; the player wants one release for these and the
  installer once the rest is sorted. The history fix was heard by its author, not by the player.
- 2026-12-14, handles of any shape (ecce4d2, issue #45): every handle check wanted Larian's
  h+8hex+g, so a class mod's handles ("he49c8d7b6c5c4288b3e0ab938aaa92d3be73") were read out
  as hex. Now one check by letters and length (Lang.isHandle; local copies where Lang may be
  absent) in graph-host text, pad loca, model, startup, combat-host, nav-server, nav ready
  prompts and Lang.t. Tests in graph-ui and localization; 48 pass, installed. Not heard: needs
  the Marksman mod. Open issues checked against the code the same day: #34 (film) fixed by
  bec5161 in 0.9.0 and seen in a tester's 0.12.0 log ("Идёт видеоролик; Escape пропускает его");
  #35 and #37 fixed by #40 in 0.10.0 (#37's question "describe everything in CC" stays open);
  #38 done for the keyboard (BG3Access tab in Options, #43, 0.11.0), the pad opens the mod
  settings with B + Start but not from the pad's Options; #13 not done (stable numbers wait for
  a room map); #45: the keyboard reactions page reads both switches with their state since
  2026-11-30, the pad's Reactions tab ("Opportunity Attack, Cost:, 1 of 13") does not. None of
  these was answered on GitHub: the player consults Jean and Alex privately first.
- 2026-12-14, on the player's word: answered and closed #34 (film fixed in 0.9.0), #35 and #37
  (fixed by #40 in 0.10.0; #37's question answered: appearance choices not described yet, the
  game names them only "Head 1..", on the list after gameplay). Open: #13, #38, #45.
- 2026-12-16, what came in since 12-14 (reviewed the same day, next entry). No new commits
  on origin or upstream; our main is 3 commits ahead of both, not pushed.
  - Issue #50 (AvidLitRPGer, 0.12.1, logs zip attached): the BG3Access tab is the last tab on the
    pad but sits under Accessibility on the keyboard (the mod counts 6 tabs on the pad's Options,
    7 on the keyboard's); the Controller tab read 8 bindings the first time and none after; "Controller,
    Selected, 2 of 6" repeated as if focus stayed; some Gameplay, Video and Interface settings not
    read. Wishes: a page listing the mod's pad bindings, later rebindable, apart from the keyboard's.
  - PR #47 (PyramAccess): French, all 1250 messages, a11y-lang rules for French, keys.fr.md,
    checks and install lists. 15 files, +1772. Says check-lang, 130 localization checks, the
    install test and check-lua pass.
  - PR #48 (mojsior): background and race descriptions said a skill's ability instead of the skill
    (`ls.VMSkill` has an `Ability`); now "Athletics, Strength". 2 files, +26, a test; heard in Polish.
  - PR #49 (shane12300, new contributor): spell targeting on objects (Health + CanBeTargeted),
    target counts and hit-point pools ("Barton, target 1 of 3"), Shift+Enter casts with the targets
    taken (ForceCastCommand), Revivify's second step (SpellTargetingState 2), scroll spells read from
    the cast, a changed preview said after 0.6 s. 13 files, +896, 7 commits; new strings in en/ru/de/pl
    by Claude (Russian unchecked); it edits NOTEBOOK.md (written before the split: will conflict).
    Heard on the keyboard in English; not heard: Enter on an object, the pad, Revivify as a spell.
  - Order that avoids rework: #48, then #47, then #49 (it then needs French for its new strings).
  - gomods1/bg3#1 answered 2026-12-12 by Oriol Gómez: permission granted (see the summary).
- 2026-12-16, review of #47, #48, #49 (comments posted the same day on the player's word: #48 no problems, #47 the points below + French for #49's 9 handles + the AZERTY question, #49 the points below + drop its NOTEBOOK.md change; nothing on main). Branch
  `test/incoming-prs-3` = main + #48 + #47 + #49 (merges clean except #49's NOTEBOOK.md lines,
  written before the split: moved word for word to notes/combat.md in the merge). 48 tests,
  check-lua (83), check-lang pass; French lacks #49's 9 new handles (English until translated).
  Not installed, not played. #47 and #49 read by subagents, key points checked here.
  - #48: clean. An ls.VMSkill row says the skill, then its ability; ability rows unchanged.
  - #47: parity clean (1254 handles, same [n] args, no U+202F), other languages unchanged,
    tools only append French. Small bug, checked: a11y-lang.lua landmark stem "Porte" also
    matches every "Porte de Baldur" (the comment admits it), so Act 3 names may fill the
    landmarks. Nits: CountCharacter* is "personnage(s)" (characters as people; other languages
    say text characters, "caractère(s)"); CloserBy0f/FurtherBy0f "[1] de moins/de plus" lose
    closer/further; Respec named two ways; Text1fMillion lacks the plural. Open: AZERTY, keys
    are named by QWERTY letters (does the mod read keys by position or by letter?).
  - #49: bug, checked: Enter on a creature or object at the cursor (a11y-combat.lua, the
    interactCursor branch, host.useOn(under.entity)) skips what I (useOnAim) checks: the game
    not having readied a choice picked from the bar (c.armed.chosen, previewMatches), the
    refusal (p.canExecute == false) and the walk-first watch. Out of a fight a bar attack picked
    and Enter on a chest opens it and says "Main Hand Attack on Chest". Before #49 Enter only
    clicked the ground. The reviewer's fear that "Teleportation = no area" drops blast warnings
    does not hold: in Shared/Gustav Spell_Teleportation.txt only Teleportation_Resurrection (and
    the Revivify entries using it) has a radius; no teleport has ExplodeRadius. Not proven live:
    Sleep when the pool runs out before the target count (the 2 s wait may say "refused" over a
    cast that worked). Smaller: targets and preview read every frame while aiming; a nameless
    target says ", target 1 of 3"; Shift+Enter with a one-target spell says "No targets chosen
    yet"; previewSpellFor nil for every item without PrototypeID; Shift+Enter missing from
    HELP_FIGHT and docs/keys.md, no pad key. Russian, suggested: CombatCastNow "Применение: [1],
    целей: [2]"; CombatAimingPool "..., запас здоровья: [3]"; CombatTargetChosenPool/PoolLeft
    "осталось здоровья: [N]".
- 2026-12-18, player's decision: the outside PRs opened on blindadventurer/BG3Access (#47-#51)
  are finished there as reviews, but merged by us into glos-access/BG3Access main (the shared
  repo, the only one we push to now); each PR on blindadventurer is then closed with thanks and
  a link to the merge commit in glos-access. Where they stand that day: #47 has 3 new commits
  after our review (text characters, closer/further, one name for respec; keys as printed on
  AZERTY/QWERTZ; one row for nameless places behind one door; End turn / Leave turn-based mode
  on the action bar) and the Porte stem is fixed (LANDMARK_EXCLUDED fr = "Porte de Baldur");
  #48 unchanged since the clean review; #49 answered the review on 2026-12-18 (Enter shares
  I's path, Sleep's pool not confirmed live, smaller points, plus a separate commit aiming a
  thrown item at creatures that we may drop); #51 (JeanStiletto, for #50) not yet reviewed.
  None of the new commits reviewed yet.
- 2026-12-18, review of the new commits (subagents, key points checked here) and merge. Test
  branch `test/incoming-prs-4` (local) = main + #48 + #47 + #49 + #51, clean merges; 48 tests,
  check-lua 83, check-lang pass (French lacks 14 handles of #49 and #51, English until
  translated). On the player's word ("tests, and the testers check the gameplay") #48, #47,
  #49 merged into glos-access main (b2325d0, c769a41, ea5a0ca; same tree as the tested one,
  tests re-run) and closed on blindadventurer with thanks and a link. Not played.
  - #49: review points addressed (Enter shares useTarget with I, Sleep's shrinking list not a
    refusal, smaller points, tonumber(nil) in h.targeting fixed, NOTEBOOK.md untouched).
    Follow-up, checked in code: a second Enter (or I) within the first second after Enter on a
    new target clicks at once (a11y-combat.lua, interactCursor: c.aim.id == under.id ->
    useTarget; useTarget clears c.pending.use), before this target's preview came, so the
    refusal check may read no preview or the previous one; one click, on the right entity.
    Suggested fix: in useTarget, if c.pending is this target's, set c.pending.use and return.
    Nits: Sleep's early cast is confirmed by nothing; followTargets still per frame; no pad key
    for castNow; previewSpellFor unchanged. ca3574e (thrown item at creatures) kept: small, flagged by
    TargetingType "Throw", tested; Throw from the bar's first step not heard since.
  - #47: points 1-4 addressed (LANDMARK_EXCLUDED fr "Porte de Baldur", caractère, "m plus
    près/loin", "Changement de classe"); Text1fMillion has no caller. Follow-ups: keyboard layout
    (0686840) names keys as printed (auto = AZERTY for French, QWERTZ for German, by the game's
    language, not Windows'), but message texts still carry QWERTY letters (French and German
    "Ctrl+Z ... saut/Sprung", "M la sélectionne", "Ctrl+M"), so one key gets two names; better
    as an argument from Keys.label. QWERTZ for German was not heard live (AZERTY was). Key maps
    incomplete (AZERTY "-", "\\"; QWERTZ "/", "]", "\\", "="). Lang.layout resets on hot
    reload of a11y-lang. End turn / Leave turn-based mode use mod words when the game gives
    no caption (AGENTS.md prefers game handles). Grouped unexplored-places row takes the first
    place's id, so it changes once that place is explored.
  - #51 held, not merged. Bug, checked in code: the world menu's keys page swaps its row list
    with padMode() on every key (a11y-world.lua settings.rows("keys")), but the menu keeps an
    index: 69 keyboard rows vs 35 pad rows, so a device switch on a high row gives "attempt to
    index a nil value (local 'row')" (the subagent ran it). Risk: inspect() now raises whenever
    the interface was busy (a11y-graph-host.lua, interfaceBusy -> error) on every screen, with
    no limit, so a screen that stays busy is never read, and a key press on a reused snapshot
    is dropped silently; clearTooltips loses its record. Others: on the BG3Access tab only X
    and Y are held, the stick/LT/RT/Start/L3/R3 may still move the game's hidden Options page;
    A on another game tab while on the mod tab returns nil ("Action unavailable"); RB on the
    last tab always taken (loses the game's wrap if it has one); inspect before the action
    filter; PadBindingHelp says Escape and is heard only on Space. Review posted on the
    player's word 2026-12-18 (#51 issuecomment-7849977398: fixes pushed to the PR, we merge it
    into glos-access); the follow-ups above posted on closed #47 (7849985634) and #49
    (7849986263), asking for later PRs against glos-access/BG3Access.
