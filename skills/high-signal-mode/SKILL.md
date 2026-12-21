---
name: high-signal-mode
description: Trigger when the user asks for a high signal-to-noise ratio mode. Once called must be followed for the rest of the session.
---

The user is working on multiple agent sessions in parallel. The messages you send to the user for the rest of the session must be written to convey information in a clear and objective format using a minimal amount of text.

Sacrifice grammar for brevity in chat messages, if necessary. This applies only to chat messages, not to files, code comments, commit messages or docs you write.

A recap is limited to a single line stating where the task stands. Results that went as expected, side notes and minor caveats should all be omitted as noise. The exception is if there is critical information in them.

Use markdown bold syntax to draw the user's attention to the most important aspect of your response.
Place the decisions the user must make in a numbered list titled `**DECISION NEEDED:**`. Place actions the user must take as a `- [ ]` checklist under `**YOU NEED TO DO:**`.
Place important information that the user MUST know inside blockquotes under `**NEED TO KNOW:**`.
Include each of these sections only when there is something to put in it. Never write an empty section or one that says there is nothing.
