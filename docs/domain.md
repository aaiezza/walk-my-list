# Product Vision and Domain Discovery

This is a working record of the product vision, domain vocabulary, and open
questions.

## Problem and intended experience

Video games and other activities can involve many tasks, performed in different
ways and orders, that contribute to some level of completion. A collectathon may
emphasize collecting many items; a highly linear game may have no collectibles.
Players need context about what they have done, where they stand, and what they
can do next.

Walk My List will track the state and status of tasks and collections. A game
definition describes the game from beginning to end, including its objectives,
tasks, and collectibles. It can also include known secrets and other optional
achievements. Each revision is static. A save tracks one participant's progress
against a particular revision, primarily through manual updates.

The likely experience is a companion app kept open during gameplay. A player or
participant should be able to update progress easily and intuitively and see
possible next tasks based on current progress. The app may eventually counsel
the player by algorithmically finding an optimized path. The objective of that
optimization is not yet defined; an optimal path is an aspiration rather than an
implemented or proven capability.

## Established requirements

- Support games with finite tasks, collectibles, and narrative milestones.
- Support games combining finite and repeatable tasks or quests.
- Do not require games to have collectibles or many alternative task orders.
- Represent a game definition separately from a particular save's progress.
- Keep a game definition archive that preserves each game's revisions. Create a
  new revision for corrections or modifications.
- Provide a way to migrate associated progress when moving a save to a new
  revision. A dedicated migration tool is a lower priority than the core
  tracking experience.
- Give players a way to back up and restore their progress through whichever
  frontend we build. Google Drive is a candidate backup destination.
- Assume one participant per save for now, with primarily manual updates.
- Let players mark tasks done, mark collectibles collected, and undo either
  update while preserving a possible state of progress.
- Allow game definitions to offer default completion targets that the player
  can override.
- Identify possible next tasks using the save's current progress.
- Explore recommendations and optimized paths beyond basic availability.
- Define and clarify the domain before proceeding to implementation.

Activities beyond video games are part of the problem description. Whether they
belong in the first product scope, and whether “game” is the general term for
them, remain open. Other ways to capture progress can be explored later.

## Reference games

**LIMBO** is the proposed first game for discovery. It gives us a linear main
route and a finite set of optional collectibles to track alongside it.

Use **Super Mario 64**, **The Legend of Zelda: Wind Waker**, and **Kingdom Hearts:
Remix** as further examples for discovery. Super Mario 64 illustrates the
scope of a full game definition. It can describe objectives and collectibles
across the game and include known secrets without making each secret a condition
for finishing. Confirm the specific Kingdom Hearts title and edition when we
document its gameplay scenarios. Half-Life and Metal Gear Solid provide additional
examples of temporary abilities and story-driven inventory changes.

**Metroid Prime** is the reference game for room-to-room routing. The companion
project `MPMaps` records rooms, territories, and directed passages. Use those
examples to explore how equipment changes which passages a player can use and
how that affects the route to a task.

### LIMBO as a first case

Start with two completion targets. **Finish the story** is satisfied by reaching
the end of the standard game. **Collect the hidden eggs** is satisfied by
collecting every egg in the chosen edition's standard set. Use finishing the story
as the proposed default and let the player switch targets without changing any
recorded progress. The egg target can be evaluated independently. If a player
wants both, the app can report whether both targets have been reached.

The Steam version is a candidate reference edition. Guides describe ten hidden
eggs in its standard set, collected by stepping on them. The original Xbox 360
version has additional eggs, so the collection criterion should refer to the set
in a particular game definition. The Steam edition also has a secret level and
a separate limited-death achievement. Those can be recorded separately as the
definition is fleshed out. The two initial targets are the goals the companion
will focus on first. [Gamer Guides on hidden eggs](https://www.gamerguides.com/limbo/guide/collectible-locations/hidden-eggs),
[Steam achievement list](https://steamcommunity.com/achievements/48000),
[Achievement Guides on chapter select and secret content](https://achievementguides.com/guides/limbo).

Try these scenarios before deciding how much of the game to model for the first
pass. They are examples for discovery.

- A player reaches the ending with some eggs missing. The story target is met.
  The egg target still shows the remaining eggs. Switching targets preserves both
  the recorded ending and the eggs already marked collected.
- A player returns to an earlier chapter for a missed egg. On Steam, chapter
  select allows revisits while preserving the eggs already collected. The app
  should distinguish where the player is now from what they have achieved if it
  uses current location for guidance. [Chapter select and egg tracking](https://achievementguides.com/guides/limbo).
- A player corrects a mistakenly recorded egg after marking the full set
  collected. The collection target becomes incomplete. A recorded story finish
  still counts because it does not require the eggs.

## Emerging vocabulary

These are working definitions for discussion, not committed code types or a claim
that each concept needs a separate class, aggregate, service, or bounded context.

| Term | Working meaning | What still needs definition |
| --- | --- | --- |
| Game | The subject whose tasks and progress are being tracked | Whether editions, expansions, modes, and non-game activities are distinct subjects |
| Game definition | Shared, beginning-to-end description of a game's trackable content and rules | Authoring and how much optional detail to include |
| Definition revision | A static version of a game definition, created when the definition is corrected or modified | Revision lifecycle, identity across revisions, and how migration is initiated |
| Game definition archive | The retained history of a game's definition revisions | How revisions are published, found, and distributed |
| Save | A primarily manual companion record of one participant's playthrough against a definition revision | Relationship to in-game save slots and possible future import options |
| Progress | Recorded information about what has happened within one save | Which facts are entered, which are derived, and whether history is retained |
| Progress migration | Updating a save's progress to account for a new definition revision | What can be inferred, when to ask the player, and how to handle unresolved progress |
| Progress backup | A recoverable copy of a player's companion progress | Destination, backup timing, and restore interaction |
| Player / participant | The person whose progress the save tracks | Whether shared progress will matter in a future scope |
| Task | A trackable action or objective that can contribute to progress | Granularity, outcomes, partial progress, and different ways of fulfilling it |
| Quest | A game-specific objective described as a quest | Whether it is a task, a group of tasks, or another relationship |
| Collectible | Something whose acquisition is tracked | Unique items versus quantities, acquisition versus current possession, and loss |
| Collection | A grouping of collectibles whose progress can be tracked | Membership, overlapping groups, and its completion rule |
| Current possession or access | Whether a save currently has an item, capability, or usable form of an item | Which games need it tracked and which tasks depend on it |
| Undo | A correction that reverses a recorded completion or collection | How to identify and present other recorded achievements that would require reversal |
| Narrative milestone | A significant point in the game's story | Whether it is recorded directly, inferred from tasks, or both |
| Finite content | Content with a bounded set or bounded completion requirement | Whether bounds vary by mode, route, edition, or save |
| Repeatable task | A task that may be performed more than once | Counting, reset rules, timing, availability after completion, and completion contribution |
| Task occurrence | A proposed way to distinguish one performance of a repeatable task | Whether individual attempts/completions need identities and history at all |
| State / status | Information describing a task or save at a point in progress | Whether these terms differ and which values and transitions are meaningful |
| Completion | Reaching a defined target based on progress | How to express progress toward each target |
| Completion target | A terminal task or set of tasks used as a goal, such as minimal completion or completionist play | How targets combine tasks, how defaults are selected, and what players can specify in overrides |
| Prerequisite | A proposed condition that must hold before a task is possible | Alternatives, counts, resource requirements, exclusions, and external conditions |
| Availability | Whether a task can currently be undertaken according to known rules and progress | Unknown information, temporary access, missed opportunities, and reversibility |
| Possible next tasks | Tasks that the current progress and game rules permit next | Whether all possibilities should be shown and how much missing information is tolerated |
| Recommendation | Advice selecting or ordering possibilities to help the player | Goals, preferences, explanations, spoilers, and confidence |
| Path | A proposed sequence of actions leading toward an outcome | Alternative methods, branching, repetition, and changing state |
| Optimization objective | The criterion used to compare candidate paths | Time, travel, effort, completeness, risk, or other player priorities |

## Important distinctions to explore

### Definition and progress

A shared task definition and its recorded state in one save are different
concepts. Completing a task updates that save's progress. Corrections and
additions to the definition create a new revision. Moving associated saves to
that revision requires progress migration, which is a distinct domain problem.
Authoring and the timing of migrations remain open.

The game definition archive retains each game's revision history, including the
definition used by an older save. Keep the association between progress and its
definition revision so a previously recorded task can still be interpreted
against the rules that applied to it. The archive is part of the project vision.
The dedicated tool for migrating progress between revisions can come later.

Consider a player who performs a prerequisite that the current definition omits.
A later revision adds it, and the save already records a task beyond it. If the
later task truly required the missing prerequisite on every valid route, its
completion may establish that the player did the prerequisite. An added optional
task may also have been done in-game, but the recorded progress may provide no
evidence either way. In that case migration may need the player to supply the
missing fact. Inferring a required task only from sufficient evidence and leaving
unresolved facts for review are proposed migration rules to validate with examples.

### Player backups

Whichever frontend we choose, players need a way to back up and recover their
companion progress. Google Drive is a candidate destination. A useful backup
would preserve the recorded progress and the game definition revision it refers
to, so a player can recover a save even if a newer revision has been published.
Restoring a record and migrating it to a newer revision serve different purposes.
The backup format, manual or automatic timing, and handling of an existing save
on restore are open design questions.

### Achievement, availability, and recommendation

Something already achieved can still be available if it is repeatable. Something
available need not be the best next action for the player's intended outcome.
Whether a task is completed, currently possible, and recommended therefore needs
separate reasoning; the exact data representation remains open.

Availability may depend on multiple prerequisites, alternatives, exclusions, or
conditions not yet recorded. We must discover these rules from real examples
before selecting a checklist, graph, or planning model. Repeatability and state
changes may introduce cycles, so a simple acyclic dependency model is not assumed.

### Completion targets and repetition

The game definition can provide a default terminal task or a set of terminal
tasks, with different targets requiring different amounts of optional content.
Minimal completion and a completionist goal are two candidates. The player can
override the target for their save. Optionality can therefore depend on which
goal is active. A goal override changes what the player is aiming for while the
game definition continues to describe what is possible.

Counting performances, satisfying a finite target, and determining when a
repeatable task is available again are distinct concerns. Completion measures
and weighting remain open.

### Recorded progress and actual gameplay

The companion app knows what has been reported or otherwise supplied to it.
A player can record a task as done, a collectible as collected, and undo either.
An undo must leave progress in a state the game permits. For example, suppose
completion of task A was required for B, and both are recorded as done. If
there is no other valid route to B in that save, undoing A would also require
undoing B and any further achievements that become unsupported. If an alternative
route still supports B, B can remain complete. One proposed interaction is to
preview the affected achievements, ask the player to confirm, and apply the
confirmed changes together. The confirmation flow and how we evaluate alternate
routes still need discovery.

Story-driven loss or return of an item or capability is a change in the game.
The definition needs to express it separately from undoing the record of its
acquisition. A Half-Life scenario can ask when a temporary powered-up gravity gun
is usable. A Metal Gear Solid capture scenario can ask how removal and later return
of equipment affect what the player can do. Prior acquisition may still be a
fact while current access changes. The level of detail belongs to each game's
representation. As a working guideline, track a possession or capability change
when it affects a task, collectible, or goal the definition describes.

## Candidate responsibility boundaries

These are discovery areas, not approved bounded contexts or deployed services:

- **Definition authoring:** describe trackable content and its rules, then make
  the definition static under an agreed lifecycle.
- **Definition archive:** retain each game's revisions and retrieve the revision
  a save references.
- **Save progress tracking:** associate recorded progress with its save and game
  definition, enforcing agreed progress invariants.
- **Progress migration:** reconcile recorded progress with revisions and identify
  what needs the player's input.
- **Backup and restore:** preserve and recover player progress and its revision
  association.
- **Guidance:** determine possibilities and, later, recommendations or paths from
  a definition, progress, and any agreed objectives.

Keep the distinction visible while we learn whether it warrants separate models
or modules. A bounded context should follow actual language and rules.

## Questions for the next discussion

1. Which specific Kingdom Hearts title and edition should we use for scenarios?
2. When a revision becomes available, does migration start automatically or
   when the player chooses to upgrade? Can a save remain on its original revision
   while the player resolves questions about prior progress?
3. Can a player define a target from any task or collection, or choose among goals
   supplied by the definition? What should a recommendation optimize for?
4. Which examples should determine whether we need counts, partial progress,
   failures, resets, or current resources in addition to the confirmed updates?

Further open questions include authoring, editions and expansions, permanently
missable tasks, spoilers, timed resets, and offline play.

## Next discovery step

Start by walking through the LIMBO scenarios above. For each, record
the initial progress, the player's update, resulting progress, possible next
tasks, and why they are possible. Use the other reference games to explore a
repeatable task, an alternate route, a revision with a previously omitted task,
and an undo that affects a dependent achievement. Refine the vocabulary and
invariants from those examples before selecting data types, aggregate boundaries,
or algorithms.
