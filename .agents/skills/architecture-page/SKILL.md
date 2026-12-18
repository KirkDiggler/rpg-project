---
name: architecture-page
description: Use when a layer's architecture page is written or brought to the code — before the first design call on a layer, and with any slice that changes what a layer does. The form of the page, who reads the code and who checks the page, what the writer is handed and what comes back.
---

# Architecture page

An **architecture page** says what one layer of the code is, as the code is
today, so that the next design call on that layer stands on a page and not
on someone's memory of forty files. Its drawings are drawn from the code by
a tool, every claim on it names its proof, and a reviewer who did not write
it reads it against the code before it merges.

This skill owns how such a page is made. When a page turns out wrong, or a
rough edge in the code was there to be seen and no page showed it, the fix
is a change to this skill as well as to the page.

The examples of the form are two toolkit pages under
`rpg-toolkit/docs/architecture/components/`: statuses and effects
(`rulebook-dnd5e-status-effects.md`) and refs (`refs.md`). The tool that
draws is `rpg-toolkit/docs/architecture/draw`; its README says how to add a
drawing and what a line means.

## When a page is written

- **Before the first design call on a layer.** A design that adds a word, a
  field or a door to a layer names the page it stands on. If the layer has
  no page, the page is the first slice.
- **With any slice that changes what the layer does.** The builder brings
  the page along in the same wave (build-slice, "Docs of the layers
  touched").
- **Not for a plan.** A page describes the code at one commit. What is
  wished for goes in a design doc or an issue.

## The form

1. **The page opens with what the layer is for, in the operator's words**,
   quoted and dated. Under each line: **Holds** (what the code does toward
   it) and **Falls short** (what it does not), each a claim with a proof.
2. **A section is:** its drawing; a **Key** saying what each line style in
   that drawing means and what each red mark says; only the plain prose the
   drawing cannot say; then a folded two-column table, claim and proof.
3. **A box that stands for something in the code is read from the code**: a
   type with its real field names and types, or a set of constants. A dashed
   note is for what is not a type, and every row of a note is a claim.
4. **A line that leaves a field row says that field holds or names that
   shape.** A relationship between whole things leaves from the title bar.
   Bands are layers.
5. **Every claim names its proof**: a test by name, or a file and symbol.
   The proof sits in the folded table, never in the sentence. A claim is
   never wider than what its proof shows: one test of one case does not
   prove "every" or "never". A claim with no proof found says "believed".
6. **What is missing, or found and not fixed, is a red numbered mark** on
   the drawing, with one sentence in the key and the issue link where one
   exists.
7. **The code as it is.** No plans, no history, no "now", "new" or "since".
8. **Plain words.** A term is explained in a clause where it first appears.
   Words the game keeps for something else stay kept (hear and listen are
   a creature's senses; a rule is not a "law").
9. **One table of the whole**, not folded, where the layer has a countable
   whole (every condition, every door, every word): one row each, read from
   each thing's own file, with the row count proven against the code's own
   list.

## Who does what

- **The writer reads the code whole.** A page is judgment about what
  matters in files read end to end, so the writer is the largest model the
  team runs (for Claude sessions, Opus). This is the larger-builder
  exception of the working agreements (section 9), and this sentence is its
  written reason.
- **A scout only finds where things are.** A scout's quoted line is
  evidence that the line exists. It is not evidence of what a file does,
  and a search that finds nothing is "not found by this search", never
  "nothing does" (scout skill).
- **The reviewer did not write the page and is a different model** (pr-review).
  The tool makes type boxes true; the reviewer tests everything typed by
  hand: note rows, example values, which row a line leaves from, labels,
  keys, prose, red marks, tables.
- **The lead reads the verdict and merges.** A hold is answered by the
  writer; a small answer to a hold is read by the lead alone.

## What the writer is handed

- The operator's words for what the layer is for, quoted exactly.
- The page that is the form, to be read whole before writing.
- The sections to write, each with the question it answers and the files it
  starts from. A page over about four drawings is written in halves, a
  slice each.
- **Any earlier reading of the layer, marked "claims to check, not
  trusted".** The lead's notes, a scout's report and an older page are all
  earlier readings. The writer proves each at its base commit or reports it
  false. Nothing goes on the page from memory or from the brief.
- What the slice must not touch: no code of the layer, and the drawing
  tool's own code only on a stop-and-ask.

## What comes back

- The page, its drawings regenerated by the tool, and the tool's check
  passing: from the toolkit root, `go -C docs/architecture/draw run . -check`.
- A claims list, one row per claim, from which the folded tables are made;
  how many rows say "believed".
- **Every handed-over claim that was false, with what is true instead.**
  This is the part that pays for the page.
- What was found wrong in the code, one line each, recorded and not fixed.
  Each becomes an issue or a red mark; none is fixed in the page's slice.
- One look at each drawing as rendered: no text over a box edge, no label
  over a line, every arrow ends on a box.

## Keeping it true

- The drawings cannot drift silently: the check fails when a type box no
  longer matches the code or a cited test no longer exists, and says which.
  It is the builder's and the reviewer's command to run (build-slice,
  pr-review). It is not a required job on every pull request.
- The prose and the notes can drift. A slice that changes the layer's
  behaviour adds its sentence and its proof row, and the reviewer of that
  slice reads the changed section against the code.
- A claim found false after merge is corrected on the page in the same
  pull request that found it, and the cause is brought to this skill.
