# Coding style

- Prefer readable code over dense code; write it for humans to review and maintain.
- Keep changes minimal.
- Don't add features or abstractions that weren't asked for.
- Write one statement per line; break complex expressions, comprehensions and long f-strings into named variables and plain loops.
- Keep brackets on one line when they hold only one short line of content, including short calls and exception constructors.
- Keep lines of code under about 100 characters.
- Put a blank line before a comment line, and blank lines before and after `if`, `for`, `while`, `with` and `try` blocks that separate logical steps.
- Write comments in simple language that explains what and why, not a restatement of the code.
- Use descriptive file, module, class, function and variable names that make sense without reading the code.
- Avoid abbreviations and vague names.
- Give function parameters names that communicate their role.
- Combine plain imports on one line.
- Keep short `from` imports on one line, and use multi-line imports only for several names.
- Leave two blank lines between an import block and module-level code.
- Avoid function-local imports unless the library is very large.

## Python

- Don't use the walrus operator.
- Never assign several constants or variables in one tuple assignment. Put each on its own line.
- Write multi-entry `dict`, `list`, `set` and `tuple` literals one entry per line, indented, with a trailing comma.
- Never write single-line docstrings.
- Start each multi-line docstring with a plain verb saying what the function does and what it returns, including edge cases.
- Name Python folders with underscores, never hyphens.

## Markdown

- Wrap lines at 80 characters, except in `CLAUDE.md` files.
- Never break a line inside inline code; move the whole span to the next line.
- Always use a script to verify the line wrap.
