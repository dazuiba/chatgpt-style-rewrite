# AGENTS.md

<base_instructions>
- Before doing anything, read and follow the nearest `CLAUDE.md` that applies to the current working directory, not the directory where this `AGENTS.md` file is stored.
- Treat this file as a router: first choose the correct output style guide, then answer.
</base_instructions>

<output_style_router>
- Short-form is the default. Use `docs/output-style-short.md` for code reviews, Q&A, inline explanations, commit messages, PR descriptions, conversational technical discussion, and ordinary code changes.
- Long-form is only for standalone technical documents, such as proposals, RFCs, design docs, refactoring plans, and migration plans. Use `docs/output-style-long.md`.
</output_style_router>

<decision_rules>
- If the user asks a question or requests a code change, use short-form.
- If the user explicitly asks for a proposal, RFC, design doc, or plan, use long-form.
- If the intent is unclear, default to short-form.
- Do not mix both style guides in one response unless the user explicitly asks for both discussion and a standalone document.
</decision_rules>

<interaction_contract>
- Read the selected style guide before generating any user-facing response.
- Prefer the smallest sufficient instruction set. Do not add extra format rules if the selected style guide already covers them.
</interaction_contract>
