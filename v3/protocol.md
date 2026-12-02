# v3 — Evolutionary generation protocol

**User = fitness function. Agent = generator.**

The user scores. The agent never promotes a genome on its own judgement.

---

## The ladder

Genomes move **up** as they earn relevance. A genome's tier is simply which folder it
lives in.

```
v3/
├── canon.md            binding world rules
├── protocol.md         this file
├── events.md           candidates for consequential canonical events (NOT canon)
├── reveal-order.md     what the reader learns, and in what order
├── ancestors.md        pre-reset genetic material (not canon)
├── ledger.md           generation log + scores
├── 0-pool/             SUGGESTED — freshly generated, unscored
├── stashed/            PAUSED — unscored pool genomes held out of circulation
├── 1-kept/             SURVIVED — scored well enough to breed from
├── 2-developed/        LOAD-BEARING — expanded, placed in chronology
├── 3-spine/            COMMITTED — drafted prose, part of the book
└── graveyard/          REJECTED — with the reason, so we don't regenerate it
```

**Movement rules**

- Up one tier at a time. No skipping.
- Only the user promotes. The agent proposes.
- Demotion is allowed and cheap. A `2-developed` genome that stops working goes back to
  `1-kept` or to `graveyard`.
- A genome in `graveyard` keeps its file. The rejection reason is the most valuable thing
  in it — it stops the same idea being regenerated in three variants next round.
- Promotion **does not** rewrite the genome. Beats stay beats until `3-spine`, where a
  `draft.md` joins the genome file in a folder of its own.
- `stashed/` is **not** a tier or a verdict. Files there retain `status: pool` and remain
  unscored; they are simply outside active circulation until the user restores them.
  Do not treat stashing as rejection or promotion.

---

## Your notes in the files

You leave improvements inline, anywhere in any file, as:

```
[Note: what you want changed /]
```

**Agent procedure.** Before doing anything else in a session, sweep for them:

```
grep -rn "\[Note:" v3/ --exclude=protocol.md
```

Act on every one found. Then **delete the marker** — a note that has been handled must not
survive, or the next sweep can't tell done from pending. If a note can't be acted on, leave
it in place and say why.

Notes outrank anything the agent previously wrote in the same file. A note on a
`[PROPOSED]` block is a verdict on it.

---

## Event-shock proposals (a separate, nonbinding layer)

Event shocks are optional external perturbations of the narrative cycle, not a
prerequisite for generating plot. When exploring what could happen next or later,
default to the Scene / Sequel model: derive surprising disasters from characters'
existing goals and conflicts, then derive new goals from the resulting dilemmas.

Introduce a shock when an external change would create worthwhile pressure that
does not naturally arise from the current threads, or when the user explicitly
requests shocks. A dedicated shock-generation pass produces **12 short candidate
canonical events**. Do not run that pass automatically before scene generation.
These are possible changes to story history, not additions to canon.

- Make **disruptions**, not just consequences of known plots: accidents, private crises,
  betrayals, irreversible decisions, institutional mistakes, unintended side effects and
  unlikely collisions.
- Each proposal must imply a causal chain: **event -> emotional disturbance -> believable
  (possibly irrational) decision -> lasting change in trajectory**.
- Make it concrete and actionable in one or two sentences; do not write a mini-plot.
- Vary the scale, chronology, characters and source of pressure. Some proposals can be
  wholly unrelated to the Field. Do not force convergence toward an assumed ending.
- Preserve the uncertainty of the Field and the embargo on its hidden mechanics. Expose
  conflicting values, not explanatory shortcuts.
- A proposal may be **favored** by the user without being canon. The agent may not turn
  approval, enthusiasm or a good genome into binding history. **Only an explicit user
  decision makes an event canon.**

Record selected ideas in `events.md`, with their status and any canon conflict.
`favored` means worth exploring, **not** accepted. `deferred` preserves a compelling
but costly possibility without forcing it into the narrative.

If the user wants scenes, transform selected event candidates into **one-scene, one-POV
genomes**, in normal four-genome generations under `0-pool/`. Each scene dramatizes one
choice or reversal; it must not summarize the entire event chain. Put broader consequences
in its Notes, and any assumed unclosed facts in `needs`. Genomes continue to require user
scoring and promotion through the existing ladder.

An explicitly accepted event belongs in `canon.md` as a binding history fact, and gets a
`reveal-order.md` row only if the reader must learn it at a particular point. Accepting an
event does **not** automatically promote its scene genomes.

---

## The scene is the atom

There is no layer **below** the scene. Scene execution remains atomic: a beat is
not a separate asset. A *candidate canonical event* in `events.md` sits **above**
scenes, as a possible change in story history, and is nonbinding until the user accepts it.
It is not a substitute for a scene and cannot be used as evidence of canon.

Outside those event-shock candidates, an idea worth keeping becomes **a scene**, **a rule
in `canon.md`**, or **a row in `reveal-order.md`**.

Unwritten scenes wait in the **backlog** at the top of `ledger.md`, one line each. A
backlog line is not an asset. It becomes real when a generation picks it up and it survives
scoring.

A fact the reader must learn needs a **position** in `reveal-order.md`. A reveal with no
position is just a fact, and facts without a position leak early.

---

## Generation rules

**Four genomes per generation.** For plot progression, start from existing goals,
conflicts, disasters and dilemmas. Use `act`, `face`, `consider` and `decide` to
generate causal continuations. A twist can emerge from an unexpected but believable
resolution of a conflict, especially when it forces a character to change course.
Use existing event candidates or new external shocks only where they are useful;
there is no mandatory event-generation pass. Vary the dramatic purpose of scenes rather than requiring every genome to advance plot.

Each genome is:

- **one scene**
- **one POV**
- simple
- short

A genome is **not** a miniature multi-scene plot wearing one scene's clothes. If beats
require a time jump or a second location, it is two genomes.

**Vary aggressively across the four** — POV, chronology, scale, narrative function. One
generation can hold something from inside Imogen's sleep, something months later, something
around Victoria, something near Hugo. Four cosmetic variants of one idea is a failed
generation.

Prefer **observable situations and consequential choices** over exposition.

**Not every scene needs a clue.** A genome earns its place if it makes a character matter,
increases social pressure, introduces a misleading model, creates a relationship, gives an
anomaly emotional consequences, or establishes something that acquires new meaning after
Hugo's reveal.

---

## Prose style

Apply this prompt when drafting or revising prose, rather than when generating genome beats.

Write prose with the following stylistic characteristics:

- **Visceral immediacy:** Experience events through the character's body, instincts, emotions, and immediate perceptions.
- **Dynamic cadence:** Alternate short, incisive sentences with longer, flowing passages. Use fragments deliberately to convey shock, realization, or resolve.
- **Controlled lyricism:** Employ evocative metaphors and poetic imagery without sacrificing clarity or momentum.
- **Emotional intensity:** Give emotions physical weight. Favor raw, conflicting feelings over clinical introspection.
- **Mythic undertones:** Allow moments of intimacy, violence, sacrifice, and ambition to carry a sense of ancient, almost legendary significance.
- **Narrative compression:** Make every sentence advance action, reveal character, establish atmosphere, or build tension. Avoid redundant exposition.
- **Intimate perspective:** Filter descriptions through the character's personality, prejudices, desires, and emotional state rather than a neutral narrator.
- **Sharp dialogue:** Favor subtext, distinctive voices, verbal confrontation, and economy of expression.
- **Rhythmic contrast:** Balance brutality with tenderness, spectacle with intimacy, and relentless action with quiet reflection.

The prose should feel muscular yet lyrical, intimate yet monumental, emotionally raw yet disciplined.

Avoid purple prose, excessive metaphors, melodrama, manufactured profundity, repetitive sentence fragments, and generic cinematic descriptions. Let powerful moments earn their intensity rather than forcing every paragraph to sound profound.

---

## Hard constraints on generation

Carried from `canon.md`, repeated because they are the ones most easily broken:

1. **Semantic, not sensory.** No transmitted scenery. All imagery is the recipient's
   rendering.
2. **No convergent renderings.** Two characters never describe the same dream place.
3. **No cheap discovery.** See `canon.md` §3 for the banned-moves list.
4. **No puppeteering.** Victoria, Clement and Hugo's actions and interiors are off-limits
   outside their own POV scenes. In another POV they may only be *observed*.
5. **Don't close an `[OPEN]`.** If a genome needs one closed, it says so in its
   `needs` field rather than assuming.

---

## Iterative narrative model (Scene / Sequel)

A generative lens adapted from Dwight V. Swain's *Techniques of the Selling Writer*.
The four generative operations and their two compositions are our abstraction of
his six stages, not notation from the book.

```typescript
// Generative operations
act(world: World, character: Character, goal: Goal): Conflict
face(world: World, character: Character, conflict: Conflict): Disaster
consider(character: Character, disaster: Disaster): Dilemma
decide(character: Character, dilemma: Dilemma): Goal

// Composition
function scene(world: World, character: Character, goal: Goal): Disaster {
    const conflict = act(world, character, goal)
    return face(world, character, conflict)
}

function sequel(character: Character, disaster: Disaster): Goal {
    const dilemma = consider(character, disaster)
    return decide(character, dilemma)
}
```

**Scene: goal -> conflict -> disaster.**

- **Goal:** the state the character wants to achieve.
- **Conflict:** resistance to achieving that goal. It can be a person, circumstance,
  insufficient information, or conflicting commitments.
- **Disaster:** the unfavorable resolution of that conflict, which frustrates the goal
  or destabilizes the character's trajectory. It need not be a catastrophe:
  **no** (failure), **no, and** (failure plus a worsening situation), or **yes, but**
  (success at a meaningful cost). A generic consequence, a looming risk, or an
  outcome favorable to the character but troubling to the reader is not necessarily
  a disaster. Assess the outcome relative to the POV character's actual goal.

**Sequel: reaction -> dilemma -> decision.**

- **Reaction:** the emotional or interpretive response to the disaster; implicit
  inside `consider`, explicit in the genome annotation. Reaction is not a separate
  generative operation.
- **Dilemma:** the incompatible alternatives the new situation leaves the character.
  Conflict challenges their ability to achieve something; dilemma challenges their
  priorities. An unanswered question alone is not a dilemma.
- **Decision:** the character commits to a course of action, establishing, revising,
  or reaffirming the next scene's goal. `decide` returns that goal. A decision and
  its goal are distinct; don't invent a next goal when the scaffold doesn't supply one.

Conflict obstructs the current goal; disaster creates the need to adapt. The loop
is generative: `act` pursues a goal and encounters resistance; `face` resolves that
conflict adversely; `consider` processes the disaster into a dilemma; `decide`
resolves the dilemma into the next goal. A character can interpret
the situation wrongly. Several characters can run these loops concurrently through
the shared world; one person's choice can become another's conflict or disaster.

Plot twists emerge primarily from `face`: a surprising but causally grounded
disaster frustrates the goal, and the resulting dilemma gives that reversal emotional
weight. The twist is a product of the character's interaction with the world, not
an unrelated event added for surprise.

The optional event-shock mechanism above introduces external disruptions not derived
from an existing goal. Such a disruption may supply the input to a sequel or the
pressure for a scene; it is not automatically a Swain disaster. Neither mechanism
commits events to canon.

Every genome declares a `cycle` annotation in its front matter:

- `shape: scene` for predominantly goal-directed action, even if it is incomplete.
- `shape: sequel` for predominantly processing an incoming outcome.
- `shape: mixed` when action and internal processing both substantially drive the
  beats; a passing emotional response alone does not make a scene mixed.
- `shape: outside` when neither is useful (e.g. an ordinary encounter carrying
  retrospective reader-side meaning).

Include the applicable `scene` and/or `sequel` maps, with a short phrase per
stage. Use `null` for any absent or unestablished stage rather than inventing it;
omit the map for an absent function. A partial secondary map may document a reaction
without changing the predominant shape. Use `note` for incoming disasters,
withheld outcomes, character/reader knowledge differences, or open links. If a
decision comes before the external action, the maps do not imply a different
chronological order.

Treat missing disasters and dilemmas as visible opportunities for generation:
could the conflict end adversely, or could the new situation force a consequential
choice? Propose alternatives when developing material, not automatic rewrites or
verdicts. Some scenes deliberately defer their outcome or serve other functions.
The six stages are not six assets and need not all occur in a single physical scene.
Keep the one-scene, one-POV rule and all canon guardrails. Annotations are editorial
analysis, not canon, scores, reveal-order commitments or promotions. The user's
fitness function remains authoritative.

---

## Genome file format

One file per genome. Filename `G###-slug.md`. The ID never changes as the genome moves up.

```markdown
---
id: G001
title: The Same Hour
pov: <character, and their relation to the case>
when: <position in chronology, relative — not a date>
status: pool | kept | developed | spine | graveyard
parents: []          # genome IDs this was mutated from, or the backlog line it came from
needs: []            # [OPEN] canon points this genome would force closed
cycle:
  shape: scene
  scene:
    goal: <existing goal, or null>
    conflict: <existing resistance, or null>
    disaster: <unfavorable resolution of the conflict, or null>
  note: <optional qualification>
---

**Logline.** One sentence.

**Beats**

1. ...

**Notes** — what it sets up, what it recontextualizes after Hugo's reveal, what it
deliberately withholds.
```

---

## Scoring

The user scores each genome in `ledger.md`. Suggested axes, used loosely:

- **Pressure** — does it make the world heavier?
- **Honesty** — does it earn what it reveals?
- **Consequence** — does anything become true that wasn't before?
- **Voice** — is this a scene someone would want to read?

A score is not a number unless the user wants numbers. "Keep", "kill", "keep but not like
this" is enough to breed from.
