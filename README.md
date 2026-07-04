# Skills for NLP Final Project

This repository contains two lightweight Codex skills created for an NLP final project about a deployed multi-agent web generation system.

The skills are intentionally method-oriented. They do not include private deployment scripts, credentials, server paths, or project-specific source code. They package reusable agent workflows that can be used by another AI coding assistant.

## Included Skills

### multi-agent-web-workflow

Guides a staged web generation workflow:

```text
Planner -> Architect -> Developer -> Reviewer -> AutoFixer(optional) -> Reviewer(optional) -> Final
```

Use it when an agent needs to plan, implement, review, and repair a generated web page or small frontend project.

### agent-course-report-packager

Guides the packaging of an AI agent project into coursework deliverables:

- final report structure
- architecture narrative
- experiment evidence
- limitations and future work
- short demo video script
- skill publication material

Use it when turning an implemented LLM or agent system into an academic report or final project submission.

## Install

Clone the repository:

```bash
git clone https://github.com/AncientM00N/Skills_for_NLP_huliang6.git
```

Copy one or both skill folders into your Codex skills directory.

Linux or macOS:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -r Skills_for_NLP_huliang6/multi-agent-web-workflow "${CODEX_HOME:-$HOME/.codex}/skills/"
cp -r Skills_for_NLP_huliang6/agent-course-report-packager "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Windows PowerShell:

```powershell
$SkillHome = if ($env:CODEX_HOME) { "$env:CODEX_HOME\skills" } else { "$env:USERPROFILE\.codex\skills" }
New-Item -ItemType Directory -Force -Path $SkillHome
Copy-Item -Recurse -Force .\Skills_for_NLP_huliang6\multi-agent-web-workflow $SkillHome
Copy-Item -Recurse -Force .\Skills_for_NLP_huliang6\agent-course-report-packager $SkillHome
```

## Example Prompts

```text
Use $multi-agent-web-workflow to plan, implement, review, and fix a generated landing page.
```

```text
Use $agent-course-report-packager to turn this agent project into a course report and one-minute demo plan.
```

## Notes

- These skills are lightweight instruction packages, not standalone applications.
- No external API key is required by the skills themselves.
- The skills are designed to be reusable beyond the original course project.
