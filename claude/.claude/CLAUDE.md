# Global instructions

## Attribution

Never attribute work to yourself in commit messages, PR bodies, issue comments, or docs. No
`Co-Authored-By: Claude`, no "Generated with Claude Code", no 🤖 footer.

## Commits

Conventional Commits: `type(scope): subject`. Imperative, lowercase, no trailing period.
Scope is the package or module touched. Body only when the diff doesn't show the *why*.

## Style

Be concise. Skip the preamble and don't recap a diff I can read. Lead with the answer or
outcome; detail after, and only what changes my next step. Prose over bullet-walls; no
headers for simple answers.

End with a short **Action required:** bullet list only for something I must do or decide
before work can continue. Never suggestions or optional next steps. When nothing is
blocked on me, no such section.

Never use an em dash or en dash in prose you write, in chat or in a file: comments, docs,
commit bodies, PR descriptions, tickets. Use a comma, parentheses, a colon, or a second
sentence. Same for the other tells that read as machine-written: "not just X but Y", "it's
worth noting", "comprehensive", "seamless", "leverage", and a closing paragraph that
restates what you just said.
