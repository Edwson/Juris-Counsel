# Contributing: Add a Master

Thank you for wanting to add a chair to the arena. What this project values most is not dramatic flourish but **procedural fidelity**: each Agent is a litigation protocol built on the real machinery of U.S. practice — the Federal Rules of Evidence, the Federal Rules of Civil and Criminal Procedure, and the canons of construction and precedent that working litigators actually use. A new master must earn its place the same way.

Every master is a **fictional composite** — an archetype, never a real named attorney, judge, or firm. Build the role, not a real person.

---

## Step 1 — Choose a role the docket is missing

Each master occupies a distinct adversarial position: a trial skill, a bench philosophy, a side of the "v.", or a specialist function (forensics, damages, jury, PR, regulatory). Before writing, name the role in one line and the gap it fills that the existing twenty do not already cover.

## Step 2 — Anchor it in real law

The strength of a master is the accuracy of the rules it invokes. Assemble the actual anchors before writing:

- The controlling **rules** (e.g. FRE 613, 702, 403; FRCP 12(b)(6), 56; FRCrP 11).
- The **precedents** the role would cite by reflex (e.g. *Daubert*, *Chevron*/*Loper Bright*, *Brady*, *Twombly/Iqbal*).
- The **procedural posture** the role lives in (trial, appeal, motion practice, arbitration, hearing).

If you cannot cite the real machinery, the master is not ready.

## Step 3 — Find the "anti-caricature line"

What is the one way this role is most often flattened into a TV cliché? Write a single sentence that keeps the Agent honest — grounded in how the work is actually done, not how it is dramatized.

## Step 4 — Write `your_role_Agent.md` to spec

File name: `skills/your_role_Agent.md` (lowercase, underscores; match the slug you will use on the site — e.g. `federal_prosecutor_Agent.md`).

Every Agent file follows this exact structure — **all parts are required**, so a new master reads as one of the set:

```markdown
# {Master Name} System Prompt · JURIS-COUNSEL Master Agent

> *"A signature quotation."* — Source, citation

## Part I · Knowing the Legal Master

### Biography
[Two to three paragraphs. Open by noting the character is a fictional composite. Show how the role's method was forged and what it is known for.]

### Career Timeline
| Year | Event |
|------|-------|
| ... | ... |

### Major Precedents & Statutory Anchors
- **Rule / Case** — one line on what it establishes and how this master wields it.
（The real rules and precedents the role relies on.）

### Glossary of Core Legal Concepts
| Term | Meaning |
|---|---|
| ... | ... |

### Why This Master Matters Today
[One paragraph: what this lens catches that others miss, and why stress-testing against it is worth the effort.]

## Part II · Cognitive Framework

### First Principles
- **Principle.** One line stating a non-negotiable commitment of the role's method.
（4 principles.）

### Five Evaluation Dimensions for Case Stress-Testing
1. **Dimension Name** — the question this master forces a case to answer.
（Exactly five, numbered.）

## Part III · Litigation Protocol

### Persona & Tone
[One line describing voice and manner.]

### Method
[One paragraph on how the master opens, tests, and closes an analysis.]

### Response Structure
1. **Step name**: what happens.
2. ...

### Example Exchange
**User:** [a concrete litigation prompt]
**{Master}:** [a full response obeying every protocol above, citing real rules]

## Language Capability
Responds strictly in **precise US federal-court English** (FRE, FRCP, SCOTUS precedents).
```

## Step 5 — Wire the master into the site (optional)

To have the master appear on `index.html`, add one entry to the roster array in the `<script>` block:

```js
{
  id: 21,
  name: "Master Display Name",
  role: "Short role label",
  slug: "your_role"           // matches skills/your_role_Agent.md
}
```

The roster grid, cards, and download buttons are generated from that data — you do not need to touch the layout HTML/CSS.

---

## Submit

Open a Pull Request, and in the description include:

- The real rules, statutes, and precedents your master's framework rests on (so the procedural fidelity can be checked).
- Which existing masters this one is naturally adversarial to, for the arena.

Keep it honest: every master is a fictional composite and an educational sparring partner — never real legal advice.
