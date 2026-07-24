# The Trial Arena — Master Deployment Guide

Every file in `skills/` is a **complete, self-contained system prompt**. It depends on no other file. That means you can deploy any master on any platform that lets you set a system prompt or custom instruction — and you can convene several at once for a live adversarial arena.

> **Not legal advice.** These masters are fictional composites and educational sparring partners. See the disclaimer in the [README](./README.md). For confidential client data, use the **offline** option below.

---

## The masters at a glance

**Trial & advocacy:** Ruthless Cross-Examiner · SCOTUS Advocate · Appellate & Writ Specialist · Deposition Prep Coach
**Prosecution & defense:** Federal Prosecutor (AUSA) · Criminal Defense Strategist
**Civil & corporate:** BigLaw Corporate Litigator · IP & Patent Trial Veteran · Class Action Heavyweight · Employment Law Litigator · Regulatory Defense Expert
**The bench & neutrals:** Strict Textualist Judge · Living Constitution Judge · Evidentiary Magistrate · Corporate ADR Arbitrator
**Specialists:** Congressional Oversight Counsel · Trial Jury Consultant · Contractual Damages Auditor · White-Collar Investigator · Litigation PR Strategist

All respond in precise US federal-court English (FRE, FRCP, SCOTUS precedents).

---

## Single master — per platform

### Claude (Desktop / Web — as a Skill)
1. Download the `*_Agent.md` you want (or use the **Download Agent** button on the site).
2. Place it in your Claude skills directory, or paste its full contents into **Project instructions** / **Style**.
3. Invoke: *"As the Federal Prosecutor, find every weakness in this indictment theory."*

### ChatGPT (Custom GPT)
1. **Explore GPTs → Create → Configure.**
2. Paste the full `.md` into **Instructions**.
3. Name the GPT after the master; save. Each conversation now runs that role's protocol.

### Google Gemini & NotebookLM
- **Gemini / AI Studio:** paste the `.md` into the **System instructions** panel.
- **NotebookLM:** add the `.md` as a source, then instruct the notebook to answer strictly in that master's voice and method.

### Perplexity
Open a new **Space**, paste the `.md` into the space's custom instructions / AI profile, then run your queries inside that space.

### DeepSeek
Paste the `.md` as the first **system** message (API) or into the custom-instruction field, then begin.

### Cursor
Save the `.md` (or the parts you want) into `.cursorrules` at your project root to have the master review contracts, policies, or compliance code in-editor.

### Local models — offline confidentiality (Ollama, LM Studio)
For sensitive client data, keep everything on your machine:

```bash
ollama run llama3 --system "$(cat skills/ruthless_cross_examiner_Agent.md)"
```

Nothing leaves your device. Confirm the setup meets your own confidentiality and privilege obligations before using real matter data.

---

## Convene the arena (multiple masters at once)

Paste several masters' files into one system prompt, then add the wrapper below. Opposed roles produce the sharpest exchanges — e.g. **Federal Prosecutor × Criminal Defense Strategist**, **Textualist Judge × Living Constitution Judge**, **Class Action Heavyweight × Corporate Litigator**, or the **Ruthless Cross-Examiner** aimed at your own witness.

```
You are running an adversarial trial arena with the following JURIS-COUNSEL
masters, each defined by the complete specification pasted above:

  — [Master A]
  — [Master B]
  — [Master C]   (e.g. a judge to rule between them)

Rules of the arena:
1. Each master speaks strictly in their own role, method, and red lines as
   specified, citing the actual rules and precedents they would use. Never
   blend them into a single neutral voice.
2. When I present a case theory, brief, witness outline, or clause, each master
   attacks or defends it from their position in turn, then they engage one
   another where their frameworks genuinely conflict.
3. Surface real weakness — do not manufacture false comfort. If a case theory
   would not survive this room, say so and show exactly where it breaks.
4. If a judge or arbitrator is present, let them rule and state the governing
   standard.
5. End each round with the single unresolved issue most worth addressing next.

My matter for this session:
[paste your case theory, brief, outline, contract clause, or question here]
```

Then describe or paste what you want stress-tested, and let the room go to work.

---

## A note on intended use

These masters are lenses for **testing and strengthening legal reasoning** — a case theory, a witness, a brief, a clause, a compliance decision. They are reconstructed litigation protocols built on real procedure, not real attorneys, and they do not give legal advice. Use them to find the weaknesses before a real adversary does — then take anything that matters to a licensed lawyer in the relevant jurisdiction.

Live arena: **https://edwson.com/Juris-Counsel/**
