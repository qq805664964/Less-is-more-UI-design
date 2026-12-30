# Less is more ui design

A cross-platform Agent Skill for designing practical, clear, efficient user interfaces and presentation slides.

**Core idea:** preserve meaning, compress presentation, organize information with MECE principles, follow the target platform, and remove decoration that does not improve comprehension or task completion.

## What it covers

- PowerPoint, Keynote, and Google Slides
- Web sites, SaaS products, and admin systems
- Native desktop applications
- Native mobile applications
- BI dashboards and data-heavy screens
- Special-purpose screens such as onboarding, empty states, errors, dialogs, upload, and payment
- UI audits and redesigns

## Repository structure

```text
Less is more ui design/
├── SKILL.md
├── readme-en.md
├── readme-cn.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── .gitignore
└── references/
    └── design-systems.md
```

## Install / use

This repository follows the Agent Skills convention with a root `SKILL.md` file and YAML frontmatter.

- **Codex / compatible agents:** place or install this skill in the agent's supported skills directory, preserving the `Less is more ui design/SKILL.md` structure.
- **Claude / compatible agents:** install the skill folder using the platform's supported skill import mechanism.
- **Other AI products:** if they support Agent Skills, import the folder or ZIP. Otherwise, add the contents of `SKILL.md` to the product's custom instructions or knowledge base.

Platform-specific installation paths and ZIP support vary by product and version. Check the product's current documentation rather than assuming a universal path.

## Default design preferences

- Select a workflow for the actual medium.
- Prefer high useful information density and operational efficiency, especially for professional tools.
- Adapt visual style to product, brand, audience, task, and platform; do not enforce one aesthetic.
- Consult official platform guidelines and mature commercial products when research tools are available.
- Use MECE classification to merge overlapping outline items and reduce repetition.
- Refine and compress presentation without deleting necessary meaning.
- Design decoration for the specific page; do not apply a generic decoration template.

## Reference sources

See [`references/design-systems.md`](references/design-systems.md) for official documentation links and source-selection guidance.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Versioning

See [`CHANGELOG.md`](CHANGELOG.md).

## License

No open-source license is included in this repository yet. Choose a license before making the repository public if you want to grant others explicit reuse, modification, and redistribution rights. Until a license is added, default copyright rules apply.
