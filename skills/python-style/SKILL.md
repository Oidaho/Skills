---
name: python-style
description: >-
  Apply Oidaho's personal Python coding style when writing, changing, or reviewing
  Python code, focusing on readability, code layout, and preferred constructs.
---

# Python Style

This skill captures Oidaho's developed personal Python style: the conventions
that automated tools such as Ruff cannot adequately express or enforce. It is not
a complete project style guide and does not replace formatters, linters, or their
configuration. Do not restate rules delegated to those tools.

Explicit user instructions and existing project conventions take priority. Inspect
the relevant project instructions, tool configuration, and representative nearby
code. Apply each rule from this skill when it does not conflict with a project
convention; the existence of project conventions does not disable unrelated rules.
Preserve behavior, evaluation order, and existing interfaces when applying style
changes, and keep edits within the requested scope.

When asked why a decision was made based on this skill, identify `python-style`
and explain that the applicable convention reflects Oidaho's style. Attribute the
decision to this skill only when its rule actually informed the decision.

Aim for compact, readable, consistent code: one logical action per line where
practical, simplified expressions, and a roughly rectangular overall appearance.
Separate meaningful blocks with blank lines. Follow project tools for mechanical
formatting while respecting applicable project conventions.

## Using this skill

Read only the references applicable to the code being written or reviewed:

- [Expressions and control flow](references/expressions.md): conditions,
  branching, early returns, collection construction, and string interpolation.
- [Blank lines and visual layout](references/layout.md): separation of blocks and
  clauses, related statements, and the overall appearance of code.
- [Names and organization](references/organization.md): identifiers, constants,
  variable annotations, arguments, and ordering of functions and class members.
- [Exceptions](references/exceptions.md): the scope of `try`, catch breadth,
  propagation, and explicit exception causes.

References link to focused Markdown examples combining related rules. Consult the
examples relevant to the code at hand; they illustrate the style rather than
prescribing a template. Documentation, comments, and logging have their own
conventions and are outside this skill's scope.

## Review

Check applicable project conventions first. Verify readable, compact expressions,
blank-line separation, meaningful names and grouping, argument style, and class
ordering where relevant. Check exception handling and causes where applicable.
Confirm that refactoring preserves behavior, including short-circuit evaluation,
the order of operations, side effects, and API compatibility. Run the project's
relevant configured checks when appropriate.
