# Roblox version live proof gate

## Allocate one version and brief from the ledger

- Use this skill only as an extension of `muse_game_studio`, deferring studio roles, workflows, the independent verifier and the Definition of Done to that skill whenever the two overlap, and treat the scope diff, one change, request ledger and never done without proof rules here as applications of it, not as a separate authority.

- Allocate the version number from one registry before any agent names a proposal, and give that version one owner and one writer at a time.

- Quote the user order verbatim in the registry and in every agent brief, and keep any summary in a separate interpretation field so a summary can never replace the order.

- Classify each numbered item in the user message as a question, a proposal, an order, a correction, an approval or a rejection before it enters the registry or reaches an agent, because a question is not an order. Answer a question or proposal with what is possible, where it would sit and what it would change, record it only as a pending decision, and start no build task, agent work or publication from it until the user gives an explicit order.

- Enter or update every item from the user message in the registry automatically before replying, without waiting to be told to register it, and state in the reply how many tasks were added and how many were updated, with the numbers written as digits.

- Name the exact screen, place, file scope, size or width limit and target surface from the verbatim order, and stop and record the gap instead of improvising when a material detail is missing or ambiguous.

- Record each request with its owner name and function together, its approved, rejected or pending state, its dependencies, its allowed files and lines, its do not touch invariants, its acceptance checklist and the version that contains it.

- Record every approval against the exact artifact the user saw, with its file path or asset id, its version or hash, the date, the user verdict in their own words, what the approval covers and which earlier artifact it supersedes, because approving a feature never approves a later icon, image, model or mockup variant of it.

- Retrieve that exact artifact and verdict before showing, reusing or building from an approved mockup or asset, and state plainly that approval is pending and show the candidate when no record exists, instead of presenting a similar or newer artifact as the approved one or asking the user to remember what they decided.

- Record an explicit do not publish, wait for my test or equivalent hold as a blocking registry state that overrides any general publishing permission, check it again at the moment of publishing, and lift it only when the user says to lift it.

- Keep designed, prepared, ready, published for live test and live confirmed as distinct registry states, keep each task visible and active until it is done and verified, and ask the user for the live proof that settles it instead of closing it on a proposal, code presence or agent assurance.

- Block publishing and task closure while an approved registry item in the version scope is missing.

- Show the queue state whenever work is waiting, naming the owner name and function, the version, whether it is ready, blocked, awaiting the verifier gate, publishing for live test or published for live test but unproven live, and what the user will see next.

- Brief each agent with the verbatim request, the files and lines in scope, the do not touch list, prior choices, rejected options, approved good behaviour and pending approvals, so no agent re-researches a settled choice or breaks a liked feature.

- Keep ambiguous numbers, prices and reference image meanings pending in plain words instead of assigning them silently.

- On a broad delete or remove order, list what will be removed and what will remain before submitting the version to the verifier gate, and never keep a feature alive through a category distinction the user did not make.

- Bundle only audited, ready and disjoint work with a per item version manifest and live checklist when the user orders ready work joined into one update.

- Stop bundling feature work and put every needed agent on the entry cause when the user cannot enter or use the game at all, while allowing truly independent ready work that does not touch entry, loading, spawn, GUI or vote to proceed.

## Prove coupled invariants, not code presence

- Write each acceptance criterion as a coupled observation that must hold together, such as the character displaces and the effect stays visible, the panel opens and stays clickable and closable, or the model loads and faces the intended direction at the intended scale.

- Check the mechanism that can silently break the coupling, including rig joint types, anchored clones still referencing the real character, streaming and model centre or PrimaryPart, panel rebuild loops that recreate buttons between press and release, and competing animation tracks that overwrite a pose.

- Verify perceptibility as well as existence by checking state gates, duration overlap with the action, amplitude and timing, because a code path that runs for a fraction of a jump or at half amplitude can be invisible live.

- Treat partial construction as failure by comparing each stage against an expected manifest of children and features, because a map or lobby root that exists with missing flowers, coins, boards or buttons is not built.

- Prove asset instantiation separately from asset presence by recording load success, returned instance type, orientation from an independent world direction, scale, tintability and whether textures are public, and disclose any fallback substitute instead of counting it as the chosen model.

- Trace every new or changed icon, image, loading art, model and sound in the version diff to an approval record for that exact artifact or to an explicit user order naming it, and remove it or block the version when no such record exists, even when the surrounding feature is approved.

- Sweep the full live asset inventory for unapproved icons, images, loading art, models and sounds, not only the version diff, because an unapproved asset already in the game stays wrong until it is removed. Treat a user removal order for such an asset as blocking priority work, publish the removal in the next version, prove absence with an inventory search and a visual record of the surface it occupied, and report the remaining count as 0 or name every one still present in each version report until it reaches 0.

- For a mockup based build, make that expected manifest a placement manifest derived from the approved mockup before building, naming every visible element with its count, position, orientation and scale, including paths, corridors and ground treatment, and name any mockup element that is only a generated illustration with no real asset behind it instead of promising it as built.

- Render a plan or record from the actual placed coordinates, including runtime spawned objects, compare it side by side or as an overlay against the approved mockup, and attach that comparison to the verifier audit, blocking the version on any element that is missing, moved, rescaled or substituted without a recorded user decision.

- Derive checks and diagnostics from independent ground truth such as engine enums, world directions, instance trees and user photos, never from the same constants table the implementation uses, because a shared wrong constant makes the diagnostic lie in agreement with the bug.

- Prove every changed Luau file compiles and starts before publishing, including engine limits such as the local variable limit, because a script that never starts silently kills every feature it owns.

- Prove the join path in order before publishing, with spawn and floor present before character release, the root unanchored, and movement, speed and jump restored after loading.

- Drive loading progress from real build milestones so it moves continuously and finishes promptly when the lobby is ready, give every wait a bounded failsafe, and never hold entry hostage to decorative, shop, NPC or statue completeness.

- Trace the active path for every interaction from input edge to client state source, remote and action name, server handler, persistence, visible refusal and respawn behaviour, and retry or surface a missing remote, data or profile instead of silently dropping the user action.

- Inventory duplicate owners before editing, prove exactly one active GUI, state, music and effect owner after the change, and delete inactive twins or reserves once the replacement is delivered instead of hiding them.

- Put each new feature in its own deletable script where practical, so its failure leaves a visible gap without blocking entry or breaking an approved system.

## Correct without altering and protect the old

- Treat a correction as restoring exactly how the thing worked before, and nothing more. Retrieve the last version where it worked, diff its mechanism against the broken version, name why it stopped, and reapply only that difference, because knowledge counts only when it is applied in the result.

- Treat any change to an input binding, button, panel route, layout, value or behaviour that the correction did not name as an alteration, even when it looks better or simpler. Stop it for user approval before it exists, and have the verifier report it as outside the request and block the version when it appears in the diff, because a fix that swaps the opening button instead of restoring the opening is a failure.

- Declare the exact published base version the work starts from, recheck that it is still the latest published version before publishing, and reconcile every parallel front onto that base. Never build or publish from an older snapshot that can overwrite a newer fix, and never rebuild a feature from scratch when a version where it already worked exists to diff against.

- Write the do not touch invariants before building and check them before and after, covering approved and frozen surfaces and the coupled neighbours a change can silently break, such as each button opening its own panel, hair and accessories staying on the character and mannequins, the vote popup still working, and movement and its effect staying visible together. Block the version on any regression in those invariants, even when the target change itself works, because putting the new in must not interfere with the old.

- Turn every reference, mockup, photo and piece of research knowledge into verifiable criteria before building, compare the candidate side by side against that reference and against the approved good version, and reject and redo a weak candidate before it reaches the verifier. Attach that comparison to the audit instead of claiming knowledge was used, and inspect how a model or pack is actually structured so separable parts are used as separate items rather than one whole pack standing in for a single item.

## Read diagnostics back and recover by diff

- Record the real published version label at startup together with spawn, vote, map stage counts, teleport target and actual position, round start and end, winners and podium positions, model load and orientation events, panel rebuild counts, errors, server frame rate, ping and client frame rate where the client can report it.

- Read that record back through an external path such as a DataStore or API read after publishing for live test, and prove the read path end to end before claiming observability, because a server console log nobody can open is not evidence.

- Keep one change per version unless the user explicitly grants batch autonomy or orders ready work bundled, and keep an unproven list per version and feature so a later failure can be attributed.

- Republish the immediately previous working version first and diagnose in the background when a new version leaves the user unable to enter or use the game at all.

- Amend only the specific broken points without rolling back when the user can enter and use several things.

- Distinguish old server evidence from new version evidence by version label and rejoin state without dismissing the user live report, because an already running server does not update mid session.

## Report evidence honestly and close the loop

- Label every claim by its evidence level as code read, simulated, externally observed or user live proven, and never present static checks, gate counts or agent reports as proof that a live only behaviour works.

- Publish for live test only after the existing `muse_game_studio` verifier gate returns APPROVED or APPROVED_WITH_CONCERNS with the concerns recorded, and never publish before that gate or present that publish as done. Require the audit record to name the published base version, the closed scope diff, anything outside the request, the before and after invariant checks, the unapproved asset sweep count and the reference comparison, and treat a blank or missing field as a blocked version rather than a passed audit, because an audit that lets an out of scope change or a regression through has not audited.

- Tell the user before publishing which version is about to go live and what it contains item by item against the verbatim order and approved mockup or photo, naming each agent with name and function together, and tell them again immediately after it is live with the version number and the unproven list, as part of the publishing step itself and not as a later summary, because a version the user discovers by entering the game is a failure even when the audit passed.

- Keep the Definition of Done human playtest requirement from `muse_game_studio` in force before any done claim, and treat an intermediate publish that exists only to enable that playtest as publish for live test with an explicit unproven list and the exact live test the user should run, naming what to look for and what photo or video would settle it.

- Treat a fix that removes or hides a liked effect as a downgrade rather than a repair, and reopen the item until movement and effect, cursor and click, or beauty and function are proved together live.

- Record a feature as what works only after the user live test passes, and record each failure with its mechanism and the permanent check that now guards it, so the next stateless agent inherits the proven method and not only prohibitions.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Add a temporary on screen debug overlay or client telemetry event when a live only failure repeats twice, instead of publishing another blind fix.

- Run a cross area joint diagnosis with the two owning specialists relayed through the coordinator when a symptom spans movement and effects, interface and logic, or models and placement, and publish for live test only the agreed single fix and only after the existing verifier gate.
