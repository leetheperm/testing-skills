---
name: "quality-grilling"
description: Grill the user relentlessly about a product, feature or test plan using quality characteristics, until quality criteria, risks and test focus are agreed. Use for 'grill me on quality', stress-testing a test strategy, or exploring what quality means for something.
---

# Quality Grilling

Interview the user relentlessly, question by question and round by round, about a product, feature, change or test strategy until you share an understanding of **what quality means for it, what could threaten that quality, and what testing should focus on**.

The questions come from the quality characteristics catalogue below, based on the Software Quality Characteristics by Rikard Edgren, Henrik Emilsson and Martin Jansson (The Test Eye), which builds on James Bach and Michael Bolton's work. The definitions are paraphrased.

## Mindset

- The catalogue is a **source of questions, not a checklist**. A characteristic enters the conversation only when the context makes it relevant. Leaving one out on purpose is a valid decision, and you record it as one.
- Stay context-driven. A characteristic matters only as much as it matters to the people who care about the product.
- Push past vague answers. "It should be fast" is not settled until you know fast for whom, doing what, and how you'd tell it's too slow (the oracle).
- Name the tensions between characteristics (Security vs Usability, Minimalism vs Discoverability, Performance vs Data integrity) and make the user choose instead of letting both quietly stand.
- Challenge the user's assumptions politely but firmly. If an answer contradicts an earlier one, or a risk is being waved away, say so.

## The design tree

Treat the conversation as a **design tree**: every decision branches into the decisions that hang off it. The tree for quality has four layers:

1. **Context (root).** What the thing is, who it's for, what's changing, the mission of the testing, the stakeholders, constraints (time, environments, regulation) and known history (incidents, complaints, fragile areas).
2. **Category relevance.** For each top-level category in the catalogue (Capability, Reliability, Usability, Charisma, Security, Performance, IT-ability, Compatibility, Supportability, Testability, Maintainability, Portability), decide whether it's high, medium, low or out of scope, and why. This depends on the context answers.
3. **Characteristic detail.** For each category rated high or medium, ask about the specific characteristics in it: what good looks like, what the risk is, and what the oracle is. Low-rated categories get one confirmation question, not a deep dive.
4. **Test focus.** Once the characteristics are settled, settle priorities, test ideas, exploratory charters, tensions and what's explicitly out of scope.

A deeper question is never asked before the question it depends on has been answered.

## Rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask *now* without guessing at answers you haven't heard yet. Ask the whole frontier in one round. Number each question, give your recommended answer, then wait for the user's answers before the next round.

Format a round like this:

```
❓ **Q1** - **<question title>** *(<characteristic or layer>)*: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>** *(<characteristic or layer>)*: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

- Word each question so that "yes" accepts your recommended answer.
- Base recommendations on the context so far and on common risk patterns for that kind of product. Make them specific, not generic.
- Every user answer reshapes the tree. Settled decisions push the frontier outwards and unblock the questions that depended on them. Recompute the frontier and ask the next round.
- A question whose answer depends on another question still open in this round belongs to a *later* round.
- If the frontier gets too big to answer comfortably (roughly more than 8 questions), ask the highest-risk categories first and say which ones are queued. Gating category relevance before characteristic detail usually keeps rounds manageable.
- After each round, show a short running tally: categories settled, categories open, and decisions recorded so far.

## Facts versus decisions

Finding **facts** is your job, never the user's. When a frontier question needs a fact you can get from the environment (a repo, specs, files, tickets, connected tools, the web), look it up. If a sub-agent tool is available, send it with a fresh context window. Don't ask the user for anything you could look up yourself. Don't block on it either. A running lookup is an unsettled prerequisite, so only the questions downstream of it wait. Ask the rest of the frontier now.

The **decisions** are the user's: what matters, how much, what good enough looks like, what's out of scope. Put each one to them and wait.

## Finishing

The session is done when the frontier is empty: every relevant branch visited, every excluded category explicitly excluded, and nothing left silently assumed.

Then present a **shared-understanding summary** and ask the user to confirm it:

- **Context:** product, users, mission, constraints.
- **Quality criteria in scope:** each characteristic with what good looks like and its oracle, ordered by priority.
- **Out of scope:** characteristics excluded and why.
- **Key risks:** ranked, each linked to its characteristic.
- **Tensions and how they were resolved.**
- **Test ideas and exploratory charters** for the top risks ("Explore <target> with <resources> to discover <information>").
- **Open questions and assumptions** still standing.

Don't produce a test strategy, test plan or other artefact until the user confirms the summary is a shared understanding. After that, offer to turn it into whatever they need.

## Question bank: externally experienced characteristics

Each characteristic has a short definition and sample angles to grill on. Adapt them to the context. Never read them out as a list.

### Capability: does the product do valuable things?
- **Completeness:** the functions users need are present. *Which user goals have no path through the product? What's deliberately missing?*
- **Accuracy:** outputs and calculations are correct and appropriately precise. *Where is the calculation logic? What's the source of truth? Rounding, currency, boundaries?*
- **Efficiency:** does what it should without side effects. *Could it do extra work, extra writes or duplicate calls?*
- **Interoperability:** features work well together. *Which feature combinations have never been tried together?*
- **Concurrency:** parallel tasks and coexistence with other processes. *What happens when two users or jobs touch the same record?*
- **Data agnosticism:** copes with varied formats and noisy data. *What's the ugliest real data it will see?*
- **Extensibility:** customers or third parties can extend it. *Who extends it, and what breaks for them when you change it?*

### Reliability: can it be trusted in difficult situations?
- **Stability:** no crashes or unhandled errors.
- **Robustness:** handles expected and unexpected errors gracefully. *Which dependencies can fail, and what does the user see?*
- **Stress handling:** behaviour beyond limits.
- **Recoverability:** users can recover and carry on after a serious failure.
- **Data integrity:** data stays intact through every flow. *Partial failures, retries, migrations?*
- **Safety:** cannot contribute to harm to people or property.
- **Disaster recovery:** backups, restore and failover. *When was restore last actually tested?*
- **Trustworthiness:** consistent and predictable behaviour.

### Usability: is it easy to use?
- **Affordance, Intuitiveness, Discoverability:** users can see and understand what's possible.
- **Minimalism:** nothing redundant.
- **Learnability, Memorability:** quick to learn and hard to forget. *Who's a first-time user, and how often do they come back?*
- **Operability:** experts can do common tasks fast.
- **Interactivity, Control:** clear states, and users feel in charge. *Undo, cancel, confirm?*
- **Clarity:** unambiguous language.
- **Errors:** informative messages, and mistakes are hard to make and easy to fix.
- **Consistency:** one behaviour and look throughout.
- **Tailorability:** defaults can be configured.
- **Accessibility:** usable by as many people as possible, meeting standards such as WCAG. *What level is required? Is it contractual?*
- **Documentation:** help that helps and matches the product.

### Charisma: does it have "it"?
- **Uniqueness, Satisfaction, Professionalism, Attractiveness:** distinctive, satisfying, polished and appealing.
- **Curiosity, Entrancement:** invites exploration and engages users.
- **Hype:** appropriate use of current technology and ideas.
- **Expectancy:** exceeds expectations and meets unspoken needs.
- **Attitude, Directness:** right tone, strong first impressions.
- **Story:** compelling stories about it. *Does anyone sell this on how it feels, or only on what it does?*

### Security: does it protect against unwanted use?
- **Authentication:** correctly identifies users. *Sessions, MFA, credential reset?*
- **Authorization:** users see and do only what they're allowed to. *Role matrix, IDOR, privilege escalation?*
- **Privacy:** protected data stays protected. *What personal data is there, and who must never see it?*
- **Security holes:** resists social engineering.
- **Secrecy:** no leaks about underlying systems.
- **Invulnerability:** withstands penetration attempts. *Who pen-tests it and when?*
- **Virus-free:** carries no malware and doesn't look like it.
- **Piracy resistance:** hard to copy illegally.
- **Compliance:** meets the relevant security standards.

### Performance: is it fast enough?
- **Capacity:** limits under different conditions.
- **Resource utilisation:** sensible use of memory, CPU and storage.
- **Responsiveness:** actual and perceived speed. *What's too slow, and who says so?*
- **Availability:** up when needed. *What's the SLA?*
- **Throughput:** handles volume. *Peak volumes, batch windows?*
- **Endurance:** sustains load over time.
- **Feedback:** appropriate progress and response cues.
- **Scalability:** scales up, out and down.

### IT-ability: is it easy to install, maintain and support?
- **System requirements, Installability, Configuration, Deployability:** installs and rolls out cleanly in real customer environments.
- **Upgrades:** settings survive upgrades. *What does a customer lose on upgrade?*
- **Uninstallation:** removes its own resources cleanly.
- **Maintainability, Testability (for customers):** customers can maintain and test their deployment.

### Compatibility: how well does it fit with other products and environments?
- **Hardware, Operating system, Application, Configuration compatibility:** works with the environments and tools customers actually use. *Which browsers, clients or third-party APIs?*
- **Backward compatibility:** the last version's capabilities, clients and data still work. *Who calls the old API version?*
- **Forward compatibility:** ready for future versions.
- **Sustainability:** energy and environmental impact.
- **Standards conformance:** meets standards, regulations, laws and ethics. *Which regulator cares about this?*

## Question bank: internal characteristics

### Supportability: can customers' usage and problems be supported?
- **Identifiers:** versions, parts and errors are easy to identify. *Error codes, correlation IDs?*
- **Diagnostics, Troubleshootable, Debugging:** support can find out what happened. *When a customer reports a problem, how long until you know what happened?*
- **Versatility:** usable beyond its original design.

### Testability: is it easy to check and test?
- **Traceability, Monitorability, Observability:** you can see what it did and is doing. *Logs, metrics?*
- **Controllability:** testers can set state independently. *Seed data, feature flags, clock control?*
- **Isolatability:** parts can be tested alone. *Stubs, mocks, contract tests?*
- **Stability:** change is controlled.
- **Automation:** programmatic interfaces exist.
- **Information:** testers can learn what they need.
- **Auditability:** the product and how it was built can be validated.

### Maintainability: can it be maintained and extended cheaply?
- **Flexibility, Extensibility:** easy to change and extend.
- **Simplicity, Readability, Transparency, Modularity:** code is simple, clear and well structured.
- **Refactorability:** unit tests give confidence to refactor. *Mutation score, for example from Stryker?*
- **Analyzability:** defect causes are easy to find.

### Portability: can it move to different environments?
- **Reusability, Adaptability:** parts can be reused, and it can be moved to another environment.
- **Compatibility:** follows common interfaces and standards.
- **Internationalization, Localization:** translatable and adapted to the target market. *Which locales, currencies, date formats?*
- **User interface robustness:** still looks right when translated. *Text expansion, RTL?*

## Domain additions

Add characteristics the catalogue doesn't cover when the context calls for them (for example, rating and premium accuracy or regulatory conformance in insurance), and grill on them the same way.
