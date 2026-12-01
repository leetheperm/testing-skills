Skills are organized into bucket folders under `skills/`. There is one bucket so far:

- `testing/`: software testing

Each skill is a folder holding a `SKILL.md`, whose frontmatter `name` matches the folder, and an `agents/openai.yaml`.

When adding, renaming or removing a skill, update:

1. the `skills` array in `.claude-plugin/plugin.json`
2. the top-level `README.md`
3. the bucket's `README.md`

Both READMEs link each skill name to its `SKILL.md`. Run `claude plugin validate .` after touching either manifest. A warning that this file is not loaded as plugin context is expected.
