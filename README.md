# bogachev-viz

English · [Русский](README.ru.md) · [MIT](LICENSE)

[![skills.sh](https://skills.sh/b/mansh1n/bogachev-viz)](https://skills.sh/mansh1n/bogachev-viz)

**Help your AI agent create charts that tell the truth.** A reusable Agent Skill for choosing, creating, and auditing data visualizations, from business dashboards to slide decks.

![Before and after: the same data on a misleading truncated bar chart and a corrected zero-baseline chart](assets/before-after.svg)

Same data, different impression. In this synthetic example, 98 orders become 102: a 4.1% increase, not a 133% surge. The visualization demonstrates the intended audit workflow; it is not a measured model benchmark.

## Install

```bash
npx skills add mansh1n/bogachev-viz
```

Installation verified in a clean Codex project. Select your compatible agent and installation scope. Review the skill first and avoid overwriting an existing installation with the same name.

For manual installation in Codex:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/mansh1n/bogachev-viz.git ~/.agents/skills/bogachev-viz
```

Invoke it explicitly with `$bogachev-viz`. The current skill instructions are in Russian; the workflow is designed for multilingual AI agents and is not tied to one charting library.

## What it does

- **Choose the right chart:** match the visual encoding to the question, audience, units, and time period.
- **Audit the numbers:** catch inconsistent denominators, missing values treated as zero, truncated bar scales, and unsupported conclusions.
- **Improve a chart:** prioritize substantive problems, propose actionable fixes, and check the rendered result.
- **Make results reproducible:** distinguish calculations, assumptions, and source data.

### Try it

> Use $bogachev-viz to audit this chart. Recalculate the claim from the original table and suggest a corrected chart.
>
> Choose the best visualization for monthly planned versus actual sales.
>
> Identify the three most consequential chart problems, then redesign the chart.

## Repository layout

- [SKILL.md](SKILL.md) — agent workflow.
- [Chart selection](references/chart-selection.md) — decision table for analytical questions.
- [Audit checklist](references/audit.md) — data integrity, geometry, and readability.
- [Evaluation cases](tests/cases.md) — eight synthetic scenarios with expected behavior, not an automated benchmark claim.

## Inspiration and attribution

Inspired by Alexander Bogachev’s book *Charts That Convince Everyone* (Графики, которые убеждают всех), 2nd revised and expanded edition, AST, 2024, ISBN 978-5-17-157450-5. [Publisher’s page](https://ast.ru/book/grafiki-kotorye-ubezhdayut-vsekh-2-e-dopolnennoe-i-pererabotannoe-izdanie-874030/).

This is an independent Agent Skill, not an official product or endorsement by the author or publisher. It includes original instructions and synthetic examples, not the book’s text, scans, or illustrations. A copy of the book is not required.

## License and feedback

[MIT](LICENSE) applies to the original materials in this repository. If the skill helps you, consider starring the repo or sharing a chart-audit case in Issues.
