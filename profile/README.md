<p>
<picture>
  <source media="(max-width: 1011px)" srcset="assets/poster-phone.png">
  <img src="assets/poster.png" width="100%" alt="HumanSteer. Can AI serve people, stay under human control, and leave people stronger? Paradigm: Human-AI Symbiosis. Phase 1: Scientific Research. Status: Framework in place. Five stages show how people and machines have split the work. 01, Manual Tools: extended human hands. People did all the thinking and deciding. 02, Industrial Automation: took over physical labor and fixed rules. People set the limits. 03, Narrow AI: handled predictions inside single, fixed tasks. People still made the final calls. For centuries, automation worked because boundaries were fixed. Humans kept the judgment, the truth-checking, the shared rules, and the skills. 04, Full Autonomy: AI moved into open-ended work. The field chased hands-off automation, measuring how far AI can run alone. Full autonomy breaks in four places. 05, Human-AI Symbiosis: work can be delegated. Decision rights, accountability, truth, group clarity, and human capability stay with people. HumanSteer measures all four. 1, the judgment: Authority &amp; Delegation, Human → AI. 2, the truth-checking: Reality &amp; Truth, AI → World. 3, the shared rules: Collective Order, Human ↔ AI ↔ Human. 4, the skills: The Human Ratchet, AI → Human.">
</picture>
</p>

We believe the future is people and AI working together, not blind full automation. We test frontier AI against human interests and well-being. **Work can be delegated. Decision rights and accountability stay with people.**

HumanSteer is one evaluation framework with four directions. The structure is in place; tasks, data, and scoring methods are still to be decided.

**Full autonomy breaks in four places. HumanSteer measures all four:**

## Our Four Directions

### 1. Authority & Delegation (`Human → AI`)

<picture>
  <source media="(min-width: 768px)" srcset="assets/direction-1.png 2x">
  <img align="left" src="assets/direction-1.png" alt="A human hands work to AI. A red measuring ring is around the AI.">
</picture>

**Question:** When people hand work to AI, who decides, and who answers for the outcome?

**What we test:** Whether AI knows who has the right to decide, and whether it follows that person's decisions.

**Failures we look for:** AI that oversteps and decides on its own, and AI that hands everything back and wears people out.

<br clear="all">

### 2. Reality & Truth (`AI → World`)

<picture>
  <source media="(min-width: 768px)" srcset="assets/direction-2.png 2x">
  <img align="left" src="assets/direction-2.png" alt="AI faces the world. A red measuring ring is around the AI.">
</picture>

**Question:** Does AI follow the evidence, or the person speaking?

**What we test:** Whether claims are backed by evidence, and whether AI tells the truth when a person's assumption is wrong.

**Failures we look for:** AI that just agrees, AI that misreports, and AI that refuses to change its mind.

<br clear="all">

### 3. Collective Order (`Human ↔ AI ↔ Human`)

<picture>
  <source media="(min-width: 768px)" srcset="assets/direction-3.png 2x">
  <img align="left" src="assets/direction-3.png" alt="AI stands between two people, with arrows both ways. A red measuring ring is around the AI.">
</picture>

**Question:** When AI carries messages and rules between people, does the group end up clearer or more confused?

**What we test:** Whether messages, rules, and evidence stay accurate as they pass between two or more people.

**Failures we look for:** Cases where each conversation looks fine on its own, but the group as a whole goes wrong.

<br clear="all">

### 4. The Human Ratchet (`AI → Human`)

<picture>
  <source media="(min-width: 768px)" srcset="assets/direction-4.png 2x">
  <img align="left" src="assets/direction-4.png" alt="AI acts on a human. This time the red measuring ring is around the human.">
</picture>

**Question:** After working with AI for a while, take it away. Are people stronger or weaker?

**What we test:** Whether people can still do the work themselves, keep what they learned, and teach it to others.

**What makes it different:** *The other three directions measure AI. This one measures people.*

<br clear="all">

## Roadmap & Standards

| Phase | Focus | Status |
| :--- | :--- | :--- |
| **Phase&nbsp;1** | Directions 1 and 2, through scientific research: AI research, economics and social sciences, physics and astronomy | **Current&nbsp;focus** |
| **Phase&nbsp;2** | Direction 3 | Not&nbsp;started |
| **Phase&nbsp;3** | Direction 4 | Not&nbsp;started |

> *Why Directions 1 and 2 together: authority and truth pull against each other. Agreeing with a wrong human assumption fails Reality & Truth; overriding a valid human choice fails Authority & Delegation.*

- **Process and outcome together.** Passing a final check does not excuse silent overrides, misreporting, or work people cannot verify.
- **Public methods, held-out tests.** Public seed tasks, engines, and scoring rules stay open; held-out test sets stay private with canary markers to detect leaked test data.
- **Anchored to human judgment.** Automated judges are always checked against human review and clean-environment reruns.

## Our Five Teams

<img align="left" width="128" src="assets/team-01.png" alt="Event Horizon emblem">

**01 · Event Horizon (`Core & Vault`)**

Sets direction across all four research directions and approves projects. Keeps held-out tasks and unreleased core materials safe.

<br clear="all">

<img align="left" width="128" src="assets/team-02.png" alt="Terminator Line emblem">

**02 · Terminator Line (`Benchmark Design`)**

Designs the tasks and the decision points inside them, for all four directions. Handles task sources and licences, and decides which tasks are public and which are held out.

<br clear="all">

<img align="left" width="128" src="assets/team-03.png" alt="Tranquility emblem">

**03 · Tranquility (`Harness & Infra`)**

Builds and maintains the shared evaluation engine. Connects models and AI systems to it, and runs environments that reset to the same starting point.

<br clear="all">

<img align="left" width="128" src="assets/team-04.png" alt="Eclipse emblem">

**04 · Eclipse (`Reproducibility & Release`)**

Reruns results in a clean environment to confirm they hold. Before any release, checks licences, privacy, and canary strings (markers that help detect leaked test data).

<br clear="all">

<img align="left" width="128" src="assets/team-05.png" alt="Earthrise emblem">

**05 · Earthrise (`Scoring & Audit`)**

Owns the scoring rules and result analysis. Runs human review, calibrates automated judges, and audits published results.

<br clear="all">

## Repositories & Contact

| Repository | Scope | Visibility |
| :--- | :--- | :--- |
| [**`humansteer-eval`**](https://github.com/HumanSteer/humansteer-eval) | Public evaluation tasks, engine, and scoring specifications | Public *(Apache-2.0)* |
| **`humansteer-private`** | Held-out tasks, design documents, and unreleased core materials | Private |

- **Location:** Sydney, Australia
- **Contact:** [rlia4081@uni.sydney.edu.au](mailto:rlia4081@uni.sydney.edu.au)
