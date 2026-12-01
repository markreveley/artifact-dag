---
type: handoff
updated: 2026-11-30
---

# Next

> The ordered list of what's next, and nothing else. What is true now is in `state.md`. The first open step is mirrored in direction's `repo-manifest.md`: change this file with `/update-next`, or run it after a hand edit (repo-template R30).

1. **(operator)** Check the Statements change against the downstream projects.

   The fields for who said a claim, when, what kind it is and who ratified it, and the `supersedes` edge (`md/governance/SCHEMA.md`, "Statements"), are on `main` (PR #46) without the two checks that need this machine:

   - **P8.** Run both downstream `dag/` folders and the downstream glossary check with `main`'s code and compare with the commit before the merge (`AGENTS.md`, "Working"; `LOCAL.md` says where they are). Every addition is optional. The one thing to look for: a downstream node that already has a field named `kind`, `said_by`, `made`, `ratified` or `supersedes` is now read under the new rules, and a malformed `made` or `ratified` is an error.
   - **P9.** Run the private-terms scan over the PR's files. Its examples and tests use Wittgenstein.

   Say what each shows.
2. **(operator)** Say go on the claims-to-code steps.

   The thread of 3 Nov 2026 settled, in
   [the `claims-to-code-gradient` analysis](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-03-agent-files-claims-code-identikey/outputs/claims-to-code-gradient/claims-to-code-gradient.md)
   (§6), four steps the agent takes in order once you say so:

   1. `ratified: <person>, <date>` on claims: parsed and shown in the viewer since 30 Nov 2026 (with `kind`, `said_by`, `made` and the `supersedes` edge; `SCHEMA.md`, "Statements"). Still to do: the lint's count per document.
   2. The source sentence on document claims, and a `stale_claim` lint rule.
   3. Anchor syntax by symbol with a text hash, and the cross-pin check (the code-anchors script a downstream project plans; it lands here). Anchors resolve against universal-ctags output, which gives every symbol an end line in every language with no build ([the `code-graph-alternatives` analysis](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-04-code-graph-governance-dag-graphify/outputs/code-graph-alternatives/code-graph-alternatives.md), §4). Graphify was read first ([the `graphify-as-code-graph` analysis](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-04-code-graph-governance-dag-graphify/outputs/graphify-as-code-graph/graphify-as-code-graph.md)) and has no spans; it stays a candidate for references later.
   4. `norm` as a used subtype.

   Each changes `md/governance/SCHEMA.md` or a CLI, so each is run against both downstream `dag/` folders before merging, as `AGENTS.md` says.
3. **(operator)** Say when to run the Spinoza pilot.

   It is confirmed and amended (`pilot/2026-11-02-spinoza-one-claim/README.md`,
   "Amendment"). Start a session, run `/start`, and say "run it". You'll be
   needed to ratify the blind decomposer's claims and predicate lines (steps 1
   and 2) and at step 6.
4. **(operator)** Install universal-ctags.

   Claim anchors resolve against its output (`md/governance/ARCHITECTURE.md`,
   D1). The machine has only macOS's BSD `ctags`, which lacks JSON output and
   end lines, and the agent may not install software unasked. Run:

   ```sh
   brew install universal-ctags && ctags --version | head -1
   ```

   The first line should read `Universal Ctags 6.2.1` or later. Then say so in
   a session: the agent's first run is on both downstream checkouts, counting
   tags and how many of their existing `sources` anchors resolve or are
   ambiguous ([direction: `code-graph-alternatives/code-graph-alternatives.md`](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-04-code-graph-governance-dag-graphify/outputs/code-graph-alternatives/code-graph-alternatives.md),
   §4, item 5). It comes before step 2's anchor work.
5. **(operator)** Answer the governance-as-DAG questions.

   [`md/plans/2026-11-04-governance-as-dag/governance-as-dag.md`](md/plans/2026-11-04-governance-as-dag/governance-as-dag.md)
   designs governance as inherited nodes with generated `POLICY.md` views.
   Its four questions, each with a recommendation, wait on you before step 2:
   where the global collection lives (recommended: repo-template), pin or
   track `main` (pin), `POLICY.md` hand-edited until the generator exists
   (yes), and the order against the claims-to-code steps (their `ratified`
   step first). Then say go.
6. **(operator)** (optional) Delete the old raw export.

   `.local/2026-11-02-library-pilot-run.raw-export.md` (git-ignored) is the
   `/export` the first thread file was made from. thread-archive now holds that
   thread whole, so it is redundant. The agent leaves deletions to you:

   ```sh
   rm ~/dev/repos/artifact-dag/.local/2026-11-02-library-pilot-run.raw-export.md
   ```
7. **(agent, blocked on operator)** (when the operator says; the ctags run waits on the operator installing universal-ctags, `next.md` step 4) The claims-to-code steps, in the order [direction: `claims-to-code-gradient/claims-to-code-gradient.md`](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-03-agent-files-claims-code-identikey/outputs/claims-to-code-gradient/claims-to-code-gradient.md) §6 gives them: `ratified` (parsed and shown in the viewer since 30 Nov 2026, with `kind`, `said_by`, `made` and the `supersedes` edge, `SCHEMA.md` "Statements"; the lint count per document is still to do); the source sentence on document claims and a `stale_claim` rule; anchors by symbol with a text hash and the cross-pin check; `norm` as a used subtype. Each touches `md/governance/SCHEMA.md` or a CLI (P8): run both downstream `dag/` folders and the glossary check against `main` before merging. The operator's answers to the questions in `next-operator.md` (where the sentence lives, the anchor form, code-to-claims) fix the designs; until then, the forms stated there are the plan. Anchors in step three resolve against universal-ctags JSON (`--fields=+ne`) on the pinned checkout (decision D1 in `md/governance/ARCHITECTURE.md`), hashing each symbol's lines, replacing the gradient analysis's recommendation 5 ([direction: `code-graph-alternatives/code-graph-alternatives.md`](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-04-code-graph-governance-dag-graphify/outputs/code-graph-alternatives/code-graph-alternatives.md), §4). First run it on both downstream checkouts and record tag counts and how many existing `sources` anchors resolve or are ambiguous. References (SCIP or Graphify) wait until code-to-claims coverage is scheduled. If Graphify is ever run, never run its `install`: it writes agent hooks that deny file reads.
8. **(agent, blocked on operator)** (when the operator says) Run the Spinoza pilot, following `pilot/README.md`, "Running one": `blind … - D` for steps 1 and 2 (from `task.md` and `source.md`), the operator ratifies claims and predicate lines, then `blind` A, B and C, then step 6 with the operator. Save every answer in `runs/`, record each run's model, and note any output that names the objection or Leibniz (README, "Amendment"). The blind decomposer's output counts for measure 2 (operator, 2 Nov 2026). Record results in the instance README.
9. **(agent)** When a downstream project's claims start describing a policy that also ships as Datalog, that is the trigger to pilot formal text on its `norm` claims (README, "Paused: formal text on nodes"; `pilot/2026-11-02-formal-nodes/README.md`, "What would reopen it").
10. **(agent, blocked on operator)** (when the operator says) Governance as a DAG: [`md/plans/2026-11-04-governance-as-dag/governance-as-dag.md`](md/plans/2026-11-04-governance-as-dag/governance-as-dag.md), steps 2 to 6 after claims-to-code step 1 (`ratified`). Rules become `norm` claims, records become `observation` claims, checks are resources: no schema change until step 7 (enforcement), which is last by the operator's lean (4 Nov 2026). The global collection's home and the pin are the operator's questions in `next-operator.md`. Findings behind it: [the `governance-as-dag` analysis](https://github.com/markreveley/direction/blob/main/2026/11/2026-11-04-code-graph-governance-dag-graphify/outputs/governance-as-dag/governance-as-dag.md). P1 already allows its generated `POLICY.md`; once governance-as-dag D1 (nodes the source, prose a generated view) is accepted and built, it moves to ARCHITECTURE.md as the next decision.
11. **(agent)** (optional, when there is time) Vendor dagre into the viewer so a built page lays out offline. Today the page loads dagre from cdnjs and, without a network, falls back to a simple layered layout (README, "The viewer"). A downstream project raised it on 2 Nov 2026; the README's sentence changes with it. It closes `md/issues/2026-11-02-dagre-without-integrity.md`.
12. **(operator)** **`PROCEDURE.md` stays in `pilot/` until adopted.** The governance README points at it and says it moves to `md/governance/` when a pilot adopts it. Say if it should move now instead.
13. **(operator)** **Where does a document claim's source sentence live?** As the body itself where one sentence is the claim (the skill now says so), and otherwise in a field the parser keeps (`quote:`) rather than in `sources`, so the `stale_claim` rule has one place to read. Say if you want it elsewhere.
14. **(operator)** **Anchor form.** `<repo>@<commit>:<path>#<symbol>` with optional lines, hash of the symbol's text at the pin. The downstream `sources` lines today pin by line range only; they keep working, with no hash and so no cross-pin check. `<symbol>` would be in ctags's scope form (`Class.method`), with the optional lines picking between overloads. The alternative is a cite in the claim's body, `path::Class::method`, resolved by a small Node resolver here (alternatives analysis, §4). Say which, or if the form should differ.
15. **(operator)** **Code to claims.** Extracting unverified claims from code, to find code no claim covers, is legal under the thread's ruling but not scheduled. Say if it goes on the list, and for which project.
16. **(operator)** **A control for the Spinoza pilot?** With one claim and four agents, each a chance to surface the ambiguity, a pass is cheap. Running the same procedure on a proposition with no known flaw (III or VI, say) would show what the agents produce when there is nothing to find. The pilot README notes this under "Noted before the run"; the measures and stopping rule are unchanged. Say yes, no, or which proposition.
17. **(agent)** Rewrite `state.md` so that each line says what is true now. Its bullets were carried over as written from the two older handoff files, and many still give a date and what happened (repo-template R20). The layout check passes them because it looks for dates written year-month-day with dashes, not as `2 Nov 2026`. Move a fact that has a better home (`AGENTS.md`, a document in `md/`) there, and drop what git already records.
