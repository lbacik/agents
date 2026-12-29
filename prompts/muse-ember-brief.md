---
name: muse-ember-brief
description: triage Workflow prompt - how to write an agent brief that Muse Ember will implement
disable-model-invocation: true
---

# Agent briefs for Muse Ember

The agent that implements your brief is Muse Ember, running unattended. It is an **executor**: it carries out a settled plan well and rarely notices that the plan rests on a wrong assumption. In this triage you are the **planner**. A brief is ready when the executor has nothing left to look up or decide.

This prompt adds to the triage policy and decides how the document of a `ready` result is written. Where it differs from the `triage` skill's `AGENT-BRIEF.md`, follow this prompt: name file paths, and quote outside formats. The policy's rules on results, the disclaimer, the `Supersedes` line and closing keywords stand.

## Size

A brief fits the executor when all three hold:

- one sentence can state its single outcome;
- you can list the files it will change;
- tests that run offline can prove it.

When the first or second fails, report `human` and describe the split: one part per outcome, each meeting all three. When the third fails, report `human` and name what has to be checked by hand or against a live system.

## Before you write

1. **Reproduce the current behavior.** Done when you have an input and the result the code gives for it. If the project does not run in your workspace, trace the code path instead and write "traced, not run" in the brief.
2. **Open the source of every outside format** the change relies on: an API response, a file format, an SDK call, a command's output. Sources are the installed package, a recorded real response in the repository, or the provider's documentation when you can reach it. A fake or fixture somebody wrote by hand shows an assumption, not the format. Done when every field, default, order and paging rule the change relies on has a source you opened. When you cannot open one, report `blocked` and ask for exactly that material, for example one real response.
3. **Settle every decision** with the Advisor. Done when the brief would contain no "probably", "consider" or "to be decided".
4. **Try a small fix** in a copy under `/tmp`, so that the workspace holds only the files triage may write. Done when the reproduction gives the right result there. Say in the brief what you tried and what you did not.

## The brief

```markdown
## Agent Brief

**Category:** bug / enhancement
**Summary:** the outcome, in one sentence

**Current behavior:**
The file and function, what it does now, and an example: input, actual result.

**Source material:**
Each outside format, quoted: a shortened real response, the parameters with
their defaults, or the SDK signature. Name where each comes from.

**Desired behavior:**
1. Numbered and exact: values, order, error type.
2. The failure cases too: malformed, missing, slow, concurrent.
3. The existing pattern in the code to follow, by name.

**Files:**
Change only these files. If the change cannot work without another one,
change it and say why in the summary.
- `path/file.py`, `function_name`: what changes there
- `tests/test_file.py`
- each document that states the old behavior

**Acceptance criteria:**
- [ ] One test per line: input or situation, expected result

**Checks:**
Write the tests first and see them fail on the current code.
After the last edit:
- `tests/test_file.py`: all pass
- `<type check or lint command>`: `<the last line it prints on success>`

If the code contradicts this brief, or the change needs a decision that is
not made here, report `blocked` and name the exact conflict.

**Out of scope:**
- Neighboring problems you noticed and left out
```

Leave out **Source material** when the change relies on no outside format. Take the check commands from the repository's CI configuration or contributor documentation.

## Before you report `ready`

Check the brief against each of these:

- **Self-contained.** Everything needed from a comment, a parent issue or a linked page is restated in the brief.
- **Paths exist** in the checkout, each with the function or type name, so the executor can find code that has moved.
- **Fakes match reality.** Where a test uses a fake server or client, the brief says what the real one does, including what it refuses.
- **Real topology.** Where it matters, the brief says how the parts run in production: separate processes, separate databases, several workers.
- **Hard cases are acceptance criteria.** The executor tests the cases you list and rarely adds the one that breaks its own assumption. For each outside call list the slow and the malformed answer; for each parser, the nested and the unterminated input.
