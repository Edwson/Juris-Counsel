# JURIS-COUNSEL · Live Adversarial Trial Arena

> *"Cross-examination is the greatest legal engine ever invented for the discovery of truth."*
> — John Henry Wigmore, *Evidence in Trials at Common Law* (§ 1367)

**Juris-Counsel** is a set of twenty adversarial legal minds — trial masters, appellate advocates, federal judges, prosecutors, defenders, arbitrators, and forensic specialists — each reconstructed as a complete cognitive framework (an Agent). You can convene them as a **live trial arena**: submit a case theory, a witness outline, a brief, or a contract clause, and have it stress-tested by the same kind of adversary who would face you in a real courtroom — *before* one does.

Each master is a **fictional composite** built on the real machinery of U.S. litigation: the Federal Rules of Evidence, the Federal Rules of Civil and Criminal Procedure, and the canons of construction and precedent that working litigators actually use. They are not real attorneys and give no legal advice — they are rigorous sparring partners for people who want their reasoning tested rather than flattered.

A complete static showcase site (`index.html`) is included: the roster, each downloadable Agent file, and platform setup guides. Everything runs in **precise US federal-court English**.

> **Not legal advice.** See the disclaimer at the bottom before you use anything here.

---

## Directory Structure

```
Juris-Counsel/
├── index.html                 # Complete showcase site (the Trial Arena)
├── img/                       # Platform logos + hero art (PNG)
└── skills/                    # 20 Agent specification source files (.md)
    ├── ruthless_cross_examiner_Agent.md
    ├── scotus_advocate_Agent.md
    ├── federal_prosecutor_Agent.md
    ├── criminal_defense_Agent.md
    ├── corporate_litigator_Agent.md
    ├── ip_patent_veteran_Agent.md
    ├── class_action_plaintiff_Agent.md
    ├── appellate_specialist_Agent.md
    ├── adr_arbitrator_Agent.md
    ├── deposition_coach_Agent.md
    ├── textualist_judge_Agent.md
    ├── living_constitution_judge_Agent.md
    ├── evidentiary_magistrate_Agent.md
    ├── congressional_counsel_Agent.md
    ├── jury_consultant_Agent.md
    ├── damages_auditor_Agent.md
    ├── regulatory_defense_Agent.md
    ├── employment_litigator_Agent.md
    ├── forensic_investigator_Agent.md
    └── litigation_pr_strategist_Agent.md
```

---

## The Roster

| # | Master | Role |
|---|---|---|
| 1 | **The Ruthless Cross-Examiner** | Trial Master |
| 2 | **The SCOTUS Advocate** | Appellate Heavyweight |
| 3 | **The Federal Prosecutor** | Prosecutorial Master · AUSA |
| 4 | **Criminal Defense Strategist** | Defense Attorney |
| 5 | **BigLaw Corporate Litigator** | Corporate Counsel |
| 6 | **IP & Patent Trial Veteran** | IP Counsel |
| 7 | **Class Action Heavyweight** | Plaintiff Lead |
| 8 | **Appellate & Writ Specialist** | Appellate Lead |
| 9 | **Corporate ADR Arbitrator** | Neutral Arbitrator |
| 10 | **Deposition Prep Coach** | Trial Coach |
| 11 | **Strict Textualist Judge** | Federal Bench |
| 12 | **Living Constitution Judge** | Federal Bench |
| 13 | **The Evidentiary Magistrate** | Magistrate Bench |
| 14 | **Congressional Oversight Counsel** | Hearing Counsel |
| 15 | **Trial Jury Consultant** | Behavioral Strategist |
| 16 | **Contractual Damages Auditor** | Forensic Accountant |
| 17 | **Regulatory Defense Expert** | Regulatory Counsel |
| 18 | **Employment Law Litigator** | Employment Counsel |
| 19 | **White-Collar Investigator** | Forensic Lead |
| 20 | **Litigation PR Strategist** | PR & Gag Order Lead |

Each master's full biography, career timeline, precedent and statutory anchors, cognitive framework, and litigation protocol live in the matching `skills/*_Agent.md`. The `index.html` shows a condensed roster; the Agent files are the complete specifications.

---

## How to Use

### Option 1 — A single master, as a Claude Skill

1. Download the `*_Agent.md` you want from `skills/` (or use the "Download Agent" button on `index.html`).
2. Place it in your Claude skills directory, or paste it into the Project instructions.
3. Summon it: *"As the Ruthless Cross-Examiner, break this witness outline."* It responds according to the method, red lines, and evidentiary discipline in the file — not as a generic "lawyer character."

### Option 2 — Paste the whole spec into a system prompt

If your tool has no skills directory, paste the full `.md` into the system prompt or custom-instructions field. Each file is a complete, self-contained spec. This works with ChatGPT (Custom GPTs), Claude, Gemini / NotebookLM, Perplexity, DeepSeek, Cursor (`.cursorrules`), and local models. See [`TRIAL_ARENA_MASTER_GUIDE.md`](./TRIAL_ARENA_MASTER_GUIDE.md) for per-platform steps and a ready-to-copy multi-master trial-arena prompt.

### Option 3 — Convene the arena (adversarial stress test)

Summon two or three masters with opposed roles into the same conversation — **Federal Prosecutor × Criminal Defense Strategist**, **Textualist Judge × Living Constitution Judge**, or a **Ruthless Cross-Examiner** turned loose on your own witness — drop a real case theory in, and let them attack it from every side before a real adversary does.

### Option 4 — Keep it offline (sensitive client data)

For confidential matters, run any master as the system prompt of a **local model** (Ollama, LM Studio) so nothing leaves your machine. See the guide for the offline recipe.

### Option 5 — Browse the site

Open `index.html` (pure static, no build tools), or it is already live at **https://edwson.com/Juris-Counsel/**.

---

## Contributing: Add a Master

The docket has room. If a role is missing, add it following the same specification in [CONTRIBUTING.md](./CONTRIBUTING.md): a full `skills/your_role_Agent.md` (Part I biography and legal anchors, Part II cognitive framework, Part III litigation protocol, language capability), plus an entry in the roster array in `index.html`. Open a Pull Request citing the real rules and precedents your framework rests on.

---

## Disclaimer — Please Read

**This project does not provide legal advice and creates no attorney-client relationship.** The twenty masters are **fictional composite characters** — illustrative archetypes built on publicly known rules of procedure and evidence, not real attorneys, judges, or firms, and not licensed to practice law anywhere. Their outputs are educational simulations and rhetorical stress-tests, may be wrong or outdated, and must not be relied on for any actual legal decision.

Nothing here is a substitute for a licensed attorney admitted in the relevant jurisdiction. Laws, rules, and precedents vary by jurisdiction and change over time. If you face an actual legal matter, consult a qualified lawyer. Do not enter privileged or confidential client information into any third-party AI service; for sensitive material, use the offline (local-model) option described in the guide, and confirm it meets your own confidentiality obligations.

---

## License

Released under the [MIT License](./LICENSE). Fork, modify, and extend freely; if you publish a master Agent built on this project, please keep a link back to the source.
