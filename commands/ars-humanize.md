---
disable-model-invocation: true
name: ars-humanize
description: ARS /ars-humanize — rewrite stiff or formulaic prose so it reads naturally in the author's voice
---

Humanize the text or file the user gives below.

$ARGUMENTS

Read `${CLAUDE_PLUGIN_ROOT}/shared/references/humanizer_protocol.md` and follow it, with `${CLAUDE_PLUGIN_ROOT}/academic-paper/references/writing_quality_check.md` as the checklist. Run its script from `${CLAUDE_PLUGIN_ROOT}/scripts/`. Keep every number, citation, quotation, and hedge. Write to a new file and leave the original unchanged. For short pasted text, answer in the chat.

Resolve plugin resources from `${CLAUDE_PLUGIN_ROOT}`, not from the paper project's working directory. If the protocol cannot be loaded, report the loading failure and stop.
