# Testing Skills

Agent skills for context-driven software testing.

## Skills

### Testing

#### Model-invoked

Model- or user-reachable.

- **[quality-grilling](./skills/testing/quality-grilling/SKILL.md)**: Get interviewed about a product, feature or test plan until quality criteria, risks and test focus are agreed.
- **[quality-grilling-with-docs](./skills/testing/quality-grilling-with-docs/SKILL.md)**: Run the quality-grilling interview while recording every answer in a document that grows round by round.
- **[quality-characteristics-test-ideas](./skills/testing/quality-characteristics-test-ideas/SKILL.md)**: Generate test ideas, risk lists, charters or a test strategy, or review coverage, using quality characteristics.

## Install

In a terminal:

```bash
claude plugin marketplace add leetheperm/testing-skills
claude plugin install testing-skills@lee-testing-skills
```

## Update

```bash
claude plugin marketplace update lee-testing-skills
claude plugin update testing-skills@lee-testing-skills
```

## Credits

- The skills draw on the Software Quality Characteristics by Rikard Edgren, Henrik Emilsson and Martin Jansson (The Test Eye), which builds on work by James Bach and Michael Bolton.
- The repository layout follows [mattpocock/skills](https://github.com/mattpocock/skills), and quality-grilling's design tree and rounds follow its `grilling` skill.
