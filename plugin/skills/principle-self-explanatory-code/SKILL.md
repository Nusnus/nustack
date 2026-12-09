---
name: principle-self-explanatory-code
description: "Code that explains itself, and docs for what it cannot say."
disable-model-invocation: true
triggers: [user]
---

# Self-explanatory code

The code says what it does through its names, types and structure; its comments and docs say only what it cannot.

- **Docstrings belong to packages, modules and classes.** In domain terms, a package's or module's docstring summarizes everything it holds, so a reader learns what is there without opening the code, and a class's states its responsibility or, in tests, its domain term's promises and edge cases; a test group that cannot hold a docstring names its term. A function's or method's name and signature are its documentation, and no docstring repeats what the path, the imports or the names already say.
- **Write each claim of a docstring from the code it speaks of, read whole.**
- **Treat a docstring a program reads as code,** even on a function or method, such as one a framework shows as a command's help: change it with the behaviour it states.
- **Define each new domain term** in the docstring of the package, module or class that introduces it, or in the project's docs where none does.
- **Comments point outside the code,** to what it cannot show, such as a spec, an upstream issue, an external constraint or a tool quirk, with its link where one exists. Where a comment would explain what a better name or structure would show, change the code.
- **Use the fewest words that say it clearly.** In every text, cut each word that changes nothing for the reader; where fewer words read less clearly, keep the clearer text.
- **What you are given or read for a task is context, not content.** An example, a name, a wording, a value or a decision, from the conversation, a summary, another project, a review or a tool's output, shows what is wanted: work out the reason behind it, keep it only where that reason holds without its source, and build it in this project's own terms, for a reader who never saw the source. A copy under new names still carries its source's choices. A piece enters the result as it is only where its reason holds here, or where the user asks for it as it is.
