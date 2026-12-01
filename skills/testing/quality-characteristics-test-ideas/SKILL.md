---
name: "quality-characteristics-test-ideas"
description: "Use when generating test ideas, risk lists, exploratory charters or a test strategy for a product or feature, or when checking test coverage against quality characteristics."
---

# Quality Characteristics Test Ideas

A heuristic for thinking about what "quality" might mean for a product, so testing looks beyond functional correctness. Based on the Software Quality Characteristics catalogue by Rikard Edgren, Henrik Emilsson and Martin Jansson (The Test Eye), which builds on James Bach and Michael Bolton's work. The definitions below are paraphrased and paired with probing questions.

## Mindset (context-driven)

- This is a **thinking aid, not a checklist**. Never march through every item to show you were thorough.
- Relevance depends on context: product, users, risks, constraints, stakeholders. Say which characteristics you are leaving out and why.
- The list is meant to be adapted. Add characteristics specific to the domain (for example, regulatory rules for insurance or rating accuracy for pricing engines) and drop ones that don't apply.
- Treat characteristics as sources of **questions and risks**, not pass/fail criteria. A finding is information for a stakeholder, not a verdict.
- Characteristics overlap and conflict (for example, Security vs Usability, Minimalism vs Discoverability). Point out tensions instead of resolving them quietly.

## Workflow

1. **Establish context.** Work out what the product or feature is, who uses it and why, what is changing, and what is known about risk, constraints and the mission of the testing. If these are unknown and matter, ask briefly or state assumptions.
2. **Pick the relevant categories.** Skim the catalogue below. Mark each top-level category as high, medium, low or not relevant for this context, with a one-line reason.
3. **Generate test ideas.** For each relevant characteristic, write concrete, product-specific test ideas or risk questions. Make them specific ("Upload a 2 GB CSV with mixed line endings to the import endpoint"), not restatements of the definition ("Test data agnosticism").
4. **Prioritise.** Rank by risk (likelihood × impact to whoever matters) and by how cheap the information is to get.
5. **Shape the output** in the format requested. Defaults:
   - **Test ideas or risk list:** grouped by characteristic, each idea one line, with priority.
   - **Exploratory charters:** "Explore <target> with <resources/techniques> to discover <information about characteristic>", timeboxed.
   - **Test strategy:** quality criteria in scope and out of scope (with reasons), key risks, approach per area, oracles, and what would change the plan.
   - **Coverage review:** a table mapping characteristics to existing tests or charters, highlighting gaps and blind spots.
6. **Name the oracles.** For the important ideas, say how you would recognise a problem: a spec, a comparable product, user expectations, history, standards, internal consistency.

## Catalogue: externally experienced characteristics

### Capability: does the product do valuable things?
- **Completeness:** the functions users actually need are present. *Which user goals have no path through the product?*
- **Accuracy:** outputs and calculations are correct and shown with appropriate precision. *Rounding, currency, boundary values, cumulative errors.*
- **Efficiency:** does what it should without side effects or wasted work. *Duplicate calls, unintended writes.*
- **Interoperability:** features work well together. *Combine features in unusual orders.*
- **Concurrency:** parallel tasks and coexistence with other processes. *Race conditions, two users editing the same record.*
- **Data agnosticism:** copes with varied formats and noisy data. *Encodings, empty or huge fields, malformed input.*
- **Extensibility:** customers or third parties can extend or change behaviour. *Plugins, config, webhooks, APIs.*

### Reliability: can it be trusted in difficult situations?
- **Stability:** no crashes, unhandled exceptions or script errors.
- **Robustness:** handles expected and unexpected errors gracefully. *Network drops, bad dependencies.*
- **Stress handling:** behaviour when limits are exceeded.
- **Recoverability:** users can recover and continue after a serious failure.
- **Data integrity:** data stays intact through every flow. *Round-trips, migrations, partial failures.*
- **Safety:** cannot contribute to harm to people or property.
- **Disaster recovery:** what happens after a catastrophic event. *Backups, restore, failover.*
- **Trustworthiness:** behaviour is consistent and predictable.

### Usability: is it easy to use?
- **Affordance:** invites users to discover what is possible.
- **Intuitiveness:** easy to understand and explain what it does.
- **Minimalism:** nothing redundant in content or appearance.
- **Learnability:** quick to learn.
- **Memorability:** once learned, not forgotten.
- **Discoverability:** capabilities can be found by exploring.
- **Operability:** experienced users can do common tasks fast. *Shortcuts, bulk actions.*
- **Interactivity:** states and interaction options (GUI or API) are clear.
- **Control:** users feel in charge. *Undo, cancel, confirmations.*
- **Clarity:** explicit, understandable language with no room for doubt.
- **Errors:** messages are informative, mistakes are hard to make and easy to fix.
- **Consistency:** same behaviour and look and feel throughout.
- **Tailorability:** defaults and behaviour can be configured.
- **Accessibility:** usable by as many people as possible and meets accessibility standards (for example, WCAG). *Keyboard-only, screen reader, contrast, zoom.*
- **Documentation:** help that actually helps and matches the product.

### Charisma: does it have "it"?
- **Uniqueness:** something distinctive that competitors lack.
- **Satisfaction:** how users feel afterwards.
- **Professionalism:** the right level of polish for its purpose.
- **Attractiveness:** appealing to the senses.
- **Curiosity:** makes users want to explore.
- **Entrancement:** engaging, fun, gets users into flow.
- **Hype:** appropriate use of current technologies and ideas.
- **Expectancy:** exceeds expectations and meets needs users hadn't put into words.
- **Attitude:** speaks to users in the right tone and style.
- **Directness:** strong first impressions.
- **Story:** compelling stories about how it was made or is used.

### Security: does it protect against unwanted use?
- **Authentication:** correctly identifies users. *Session expiry, MFA, credential reset.*
- **Authorization:** users see and do only what they're allowed to. *Horizontal and vertical privilege escalation, IDOR.*
- **Privacy:** protected data isn't disclosed to unauthorised parties.
- **Security holes:** resists social engineering.
- **Secrecy:** doesn't leak details of underlying systems. *Stack traces, version headers.*
- **Invulnerability:** withstands penetration attempts.
- **Virus-free:** doesn't carry malware or look like it.
- **Piracy resistance:** hard to copy or distribute illegally.
- **Compliance:** meets the relevant security standards.

### Performance: is it fast enough?
- **Capacity:** limits under different conditions, such as a slow network.
- **Resource utilisation:** sensible use of memory, storage, CPU and so on.
- **Responsiveness:** actual and perceived speed of actions.
- **Availability:** up when it should be.
- **Throughput:** handles large volumes of items.
- **Endurance:** sustains load over long periods. *Leaks, degradation.*
- **Feedback:** appropriate system feedback on user actions. *Progress, loading states.*
- **Scalability:** scales up, out and down.

### IT-ability: is it easy to install, maintain and support?
- **System requirements:** runs on supported configurations and copes with missing components.
- **Installability:** installs on intended platforms with a sensible footprint.
- **Upgrades:** upgrading keeps configuration and settings.
- **Uninstallation:** removes its own files and resources cleanly and leaves user data alone.
- **Configuration:** installation can be configured to suit customers.
- **Deployability:** IT can roll it out to varied, restricted users and environments.
- **Maintainability:** product and artefacts are easy for customers to maintain.
- **Testability:** customers can test the deployed product.

### Compatibility: how well does it fit with other products and environments?
- **Hardware compatibility:** works with relevant hardware configurations.
- **Operating system compatibility:** runs on target OS versions and follows platform conventions.
- **Application compatibility:** product and data work with applications customers are likely to use. *Browsers, Excel, third-party APIs.*
- **Configuration compatibility:** blends in with the environment's configuration.
- **Backward compatibility:** can still do everything the previous version could. *Old API clients, old data.*
- **Forward compatibility:** can handle future versions' artefacts and interfaces.
- **Sustainability:** environmental impact. *Energy use, power-saving.*
- **Standards conformance:** meets relevant standards, regulations, laws and ethics.

## Catalogue: internal characteristics

Not directly experienced by end users, but often decisive for long-term success.

### Supportability: can customers' usage and problems be supported?
- **Identifiers:** parts, versions and specific errors are easy to identify. *Error codes, correlation IDs.*
- **Diagnostics:** details of customer situations can be gathered.
- **Troubleshootable:** errors are easy to pinpoint. *Logs.*
- **Debugging:** internal state can be observed when needed.
- **Versatility:** usable in ways beyond the original design.

### Testability: is it easy to check and test?
- **Traceability:** actions are logged at the right level in a usable format.
- **Controllability:** testers can set states, objects and variables independently. *Seed data, feature flags, clock control.*
- **Observability:** testers can see what needs to be tested.
- **Monitorability:** the product reports on what it is doing and how.
- **Isolatability:** parts can be tested on their own. *Stubs, mocks, contract tests.*
- **Stability:** changes are controlled and not too frequent.
- **Automation:** public or hidden programmatic interfaces exist for automation.
- **Information:** testers can learn what they need to learn.
- **Auditability:** the product and how it was built can be validated.

### Maintainability: can it be maintained and extended cheaply?
- **Flexibility:** can be changed as customers require.
- **Extensibility:** future features are easy to add.
- **Simplicity:** code is no more complex than necessary and doesn't obscure testing.
- **Readability:** code is adequately documented and easy to follow.
- **Transparency:** underlying structures are easy to understand.
- **Modularity:** code is split into manageable pieces.
- **Refactorability:** unit tests give enough confidence to refactor. *Mutation testing (for example, Stryker) can measure this.*
- **Analyzability:** easy to find the causes of defects.

### Portability: can it move to different environments?
- **Reusability:** parts can be reused elsewhere.
- **Adaptability:** easy to change to support another environment.
- **Compatibility:** follows common interfaces and official standards.
- **Internationalization:** easy to translate. *Externalised strings, Unicode, date and number formats.*
- **Localization:** adapted to the target culture or country.
- **User interface robustness:** still looks good when translated. *Text expansion, RTL, truncation.*

## Quick prompts

When time is short, ask these per area:
- Who would be most upset if this failed, and which characteristic would they name?
- What characteristic has nobody tested yet?
- Where do two characteristics pull against each other here?
- What changed recently, and which characteristics could that change affect?