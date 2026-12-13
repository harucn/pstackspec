# pstackspec

[![License: MIT](https://img.shields.io/github/license/harucn/pstackspec)](LICENSE)

pstackspec connects [OpenSpec](https://github.com/Fission-AI/OpenSpec) to [pstack](https://github.com/cursor/plugins/tree/main/pstack). OpenSpec keeps what people agreed on: why a change is made, the decisions a human took, and the scenarios the software must satisfy. pstack builds the change and proves that it works.

A change has two artifacts, `proposal.md` and the delta specs. It has no `design.md` and no `tasks.md`. The agent explores the design in code during apply.

pstackspec is one OpenSpec schema. It has no skill and no CLI of its own. You keep using the standard OpenSpec commands.

## Requirements

- OpenSpec CLI 2.0 or later, with your project initialized by `openspec init --tools claude`. Tested with 2.3.0. If the project was initialized by an older CLI, run `openspec update` after you upgrade.
- The `verify` workflow enabled. The default profile does not include it. Add it with `openspec config profile`, then run `openspec update`. Do the same for `ff`, `new`, and `continue` if you use them.
- Claude Code with the pstack plugin

  ```text
  /plugin marketplace add cursor/plugins
  /plugin install pstack@cursor-plugins
  ```

## Install

Run this at the root of your project. It replaces `openspec/schemas/pstackspec/`:

```bash
rm -rf /tmp/pstackspec
git clone --depth 1 https://github.com/harucn/pstackspec /tmp/pstackspec
mkdir -p openspec/schemas
rm -rf openspec/schemas/pstackspec
cp -R /tmp/pstackspec/openspec/schemas/pstackspec openspec/schemas/
```

Then set `schema: pstackspec` in `openspec/config.yaml`. That line is all pstackspec needs there, and whatever else the file holds stays as it is.

Commit the files so that your teammates get them too.

### Upgrade from an earlier pstackspec

Earlier versions used other workflows: first a `pstackspec` schema with research, design, tasks, and verify artifacts, then the built-in `spec-driven` schema. A change records only the name of its schema. So archive the changes that are in progress before you install this version. Otherwise an old change is read with the new two-artifact workflow.

## Use

You type three commands:

```text
/openspec-propose add CSV export
/openspec-apply-change
/openspec-archive-change
```

There are two ways to start a change. Both are standard OpenSpec commands, and pstackspec leaves the choice of when to ask you to them:

- `/openspec-propose` asks you first when the request leaves the scope or the behavior unclear, then writes the proposal and the specs.
- `/openspec-ff-change` does not ask. It decides, writes the proposal and the specs, and lists what it decided for you under `## Open decisions`.

Review the proposal and the specs before you start apply. The proposal opens with `## Open decisions`, the choices that are yours, each with the default the agent assumed. Answer one in chat and the agent records the answer in the proposal and updates the specs to match. Starting apply accepts the defaults you did not answer. Apply then implements the change, has a fresh subagent verify it, and stops with the verify report. Try the result yourself, then archive the change.

You never start pstack yourself. Apply also stops when a scenario turns out wrong. `/openspec-verify-change` still works on its own.

## How it works

The schema defines the two artifacts and lets apply start as soon as the specs exist. For the format of the proposal and the specs, its instructions point to the built-in `spec-driven` schema instead of copying it, so the format follows your OpenSpec version. A change that alters no behavior sets `skip_specs: true` and needs only the proposal. Apply and verify then go by What Changes in the proposal and by the existing tests.

The instructions of the schema say what pstack does at each stage. OpenSpec returns them for the proposal, for the specs, and for apply. `/openspec-verify-change` reads the apply instructions, so the verify rules sit there too. Archive is left as OpenSpec ships it:

| Stage | What the agent does |
| --- | --- |
| Propose | Runs `in-your-own-words`, `sharpen`, and `how`, then writes the proposal and the delta specs. The restatement becomes the Why. Whether the agent asks you before it writes is up to the command you started with. `## Open decisions` comes first in the proposal and holds only what a human must decide: a choice that makes the change wider or narrower than the request, a choice that changes behavior existing users rely on or that cannot be undone, and a preference that neither the codebase nor an experiment can settle. Each one carries the default the agent assumed and the alternative. The agent decides everything else, and values and edge cases go into scenarios. The agent writes only the artifact files. |
| Apply | Commits the change directory if it is not committed yet, then commits its work as it goes. Runs `poteto-mode` on the proposal and the specs, from the first step of the playbook it matches. How to build is the agent's call. As a rule, every scenario ends with a test, and the agent says why where one does not. The agent checks that the test fails without the change, where the behavior is new. If a scenario is wrong or cannot be met, the agent stops and tells you. It does not change the specs. When the implementation is done, a fresh subagent that has not seen the work runs the verify checks. The agent then stops and shows the report. It does not archive the change and does not fix what the report found. On a CRITICAL issue, you choose: have the agent fix the implementation, or change the scenario and run apply again. |
| Verify | Follows `principle-prove-it-works`. For each scenario, the agent exercises the real software, names the test that guards it, and reports the scenario as observed, guarded by a test only, or not verified. A scenario that fails or is not verified is a CRITICAL issue. A scenario that works but has no test is a WARNING. |
| Archive | You run it after you have tried the change. It is the standard OpenSpec archive, unchanged: it asks whether to sync the delta specs into the main specs, then moves the change to the archive. It does not commit. |

If pstack is not installed, the agent says so and stops. Where pstack and OpenSpec conflict, OpenSpec wins.

## Limits

- Tested with Claude Code only. The instructions read the plugin path from `~/.claude/plugins/installed_plugins.json`.
- The schema instructions are instructions to the agent, not hard gates.
- Apply commits to the current branch: the proposal and the specs before it starts, and the code as it goes. Start it on the branch you want the commits on. Archive leaves the move and the spec sync for you to commit. The agent pushes or opens a PR only when you ask.

## License

MIT ([LICENSE](LICENSE)). The proposal and spec templates in `openspec/schemas/pstackspec/templates/` are adapted from OpenSpec's `spec-driven` schema (MIT, see `openspec/schemas/pstackspec/LICENSE.openspec`).
