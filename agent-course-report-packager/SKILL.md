---
name: agent-course-report-packager
description: Package an AI agent project into academic coursework deliverables, including report structure, method narrative, architecture explanation, experiment evidence, limitations, demo script, and skill-publication material. Use when Codex needs to turn an implemented LLM or agent system into a clear course report, final project submission, presentation outline, or short video demonstration plan.
---

# Agent Course Report Packager

## Purpose

Use this skill to convert a real agent project into coursework artifacts. Prioritize evidence, clear structure, and defensible claims over marketing language.

The expected outputs are usually a report, figures, experiment tables, demo script, and optional skill-publication text.

## Intake

Before writing, identify:

- Course requirements and grading rubric.
- Project goal and target application scenario.
- Agent type: single agent, sequential multi-agent, or multi-agent collaboration.
- Models used, tools used, and deployment status.
- Available evidence: screenshots, logs, traces, test results, online URL, generated artifacts.
- Constraints: page limit, format, deadline, required language, video duration.

If requirements conflict with project reality, keep the report honest and frame the gap as a limitation or future improvement.

## Report Structure

Use this default structure unless the course requires another format:

1. Background and Motivation
2. Task Definition
3. System Design
4. Agent Roles and Workflow
5. Core Modules and Interfaces
6. Experiments and Results
7. Analysis and Discussion
8. Limitations and Future Work
9. Conclusion
10. Appendix or Links

For Chinese coursework, concise technical Chinese is acceptable. Keep terms such as RAG, VFS, SSE, Tool Calling, Reviewer Gate, and AutoFixer in English when they are clearer.

## Claim Discipline

Separate claims into three levels:

- `Implemented`: backed by code, deployment, logs, tests, or screenshots.
- `Demonstrated`: shown in a sample run or video, but not exhaustively tested.
- `Planned`: described as future work, not current capability.

Do not describe planned work as implemented. Do not claim benchmark-level accuracy unless measured.

## Architecture Narrative

For an agent system, explain:

- User input and task context.
- Planner or router behavior.
- Agent roles and handoff artifacts.
- Tool boundaries and permissions.
- Memory or RAG mechanism.
- Execution and verification loop.
- User-facing output and deployment path.

Prefer one clean framework diagram and one workflow diagram over many decorative figures.

## Experiment Section

Use task-based evaluation rather than generic praise.

Recommended table columns:

```text
Task ID | User Request | Agent Path | Output | Verification | Result | Notes
```

Include at least:

- One successful generation case.
- One modification or repair case.
- One review or quality-control case.
- One deployed-access or preview case if available.

Use screenshots or trace snippets as evidence. Explain failures or partial successes directly.

## Skill Publication Material

When the course gives extra credit for publishing a skill, package a small reusable skill rather than a private project dump.

A publishable skill should include:

- A clear `SKILL.md` with `name` and `description`.
- A concise workflow that another agent can reuse.
- No secrets, server addresses, tokens, private paths, or personal credentials.
- No oversized logs or irrelevant documentation.
- Optional UI metadata if the target platform supports it.

Good skill topics:

- Agent workflow method.
- Report packaging method.
- Domain-specific prompting and review standards.

Avoid publishing:

- Deployment scripts with private server details.
- Course-only notes with personal identifiers.
- Large source-code dumps.

## Video Script

For a one-minute demo, use this structure:

```text
0-10s: State the task and system purpose.
10-25s: Show the user request and agent stages.
25-45s: Show generated result, preview, or repair loop.
45-55s: Mention technical highlights.
55-60s: State conclusion and course relevance.
```

Keep narration factual. Show the working system, not slides only.

## Final Packaging Checklist

Before final delivery, verify:

- The report matches every required section in the rubric.
- Each major claim has evidence.
- Figures have captions and are referenced in text.
- Experiment results are concrete.
- Limitations are honest and technical.
- Video length and format match requirements.
- Published skill contains no private credentials or server-only operational details.
