---
disable-model-invocation: true
name: ars-verify-citation
description: ARS /ars-verify-citation — check whether citations are real, correct, and not retracted
---

Check the citations the user gives below. They may be a DOI, one citation, a reference list, or a manuscript file.

$ARGUMENTS

Read `${CLAUDE_PLUGIN_ROOT}/shared/references/citation_verification_protocol.md` and follow it. Run its scripts from `${CLAUDE_PLUGIN_ROOT}/scripts/`. Every verdict must rest on a lookup made in this session, never on memory. Run the support check only when the user asks for it or passes `--support`.

For formatting errors and mismatches between the text and the reference list, use `/ars-citation-check` instead.

Resolve plugin resources from `${CLAUDE_PLUGIN_ROOT}`, not from the paper project's working directory. If the protocol cannot be loaded, report the loading failure and stop.
