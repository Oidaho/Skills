# ![Oidaho · Agent Skills](.github/assets/cover.svg)

<p align="center">
  <a href="https://agentskills.io/specification"><img alt="Agent Skills" src="https://img.shields.io/badge/-Agent_Skills-8ADEFF?style=flat-square&amp;logo=markdown&amp;logoColor=8ADEFF&amp;labelColor=192C42"></a>
  <a href="LICENSE"><img alt="Apache License 2.0" src="https://img.shields.io/badge/license-Apache_2.0-C1D5E7?style=flat-square&amp;labelColor=192C42"></a>
</p>

A collection of reusable Markdown instructions for AI agents. Each skill follows the open [Agent Skills](https://agentskills.io/specification) format so you can use it across tools and projects.

## Quick start

With Node.js 22.20 or later, run the [Skills CLI](https://github.com/vercel-labs/skills#install-a-skill) in your project and choose your skills and agents.

```sh
npx skills add Oidaho/Skills
```

Name the skill in your prompt and describe the task. For agents without native support, share `SKILL.md` and the relevant files it links to.

## Catalog

| Skill | Purpose | Examples |
| :--- | :--- | :--- |
| [`python-style`](skills/python-style/SKILL.md) | Keep naming, layout, and control flow consistent. | [Browse](skills/python-style/examples/) |
| [`python-docstrings`](skills/python-docstrings/SKILL.md) | Write Google-style docstrings and clear code comments. | [Browse](skills/python-docstrings/examples/) |
