# Contributing to mindustry-schematic-lib

How to contribute a schematic or a change to this library: what you may upload, what happens to it once it is here, who
answers for what, and the Git workflow. How to write, generate and check a design is in `AGENTS.md`, "Changing or adding
a design"; the catalog for players is `README.md`.

> [!CAUTION]
> **Only upload schematics you made yourself, or that you have explicit permission from their author to upload.**
>
> - **Do not upload anyone else's schematic** without the author's explicit permission: not one from the Steam
>   Workshop, a Discord server, a schematic site, a video, a screenshot, a friend, a server you played on, or any other
>   source.
> - **Recreating, tracing, converting or "improving" someone else's design does not make it yours.** Writing it out in
>   Schemacode, regenerating it, changing a few blocks or renaming it still needs the author's permission.
> - **"Explicit permission" means the author told you, in words, that you may contribute it to this repository under
>   its license** (MIT, see "What happens to what you upload" below). A public post, a share code, "free to use", or
>   silence is not permission. If you can't reach the author, or you aren't sure, **don't upload it.**
> - **Say so in the pull request.** Every pull request that adds or changes a schematic states either "I made this
>   design myself" or "the author, `<name>`, gave me explicit permission to contribute it under the MIT license", with
>   a link to or copy of that permission. Pull requests without this statement are not merged.
> - **Credit the original author.** A schematic someone else made (with their permission) names them in the first line
>   of its `.sdf`: `// Original author: <name>`, with any thanks you like (`// Original author: Tom (thanks!)`). Every
>   variant of it (`(fixed)`, `(no void)`, a map-specific version) carries the same line, and the pull request names
>   them too. Use the name the author asks to be credited by. Credit is required on top of permission, never instead
>   of it: crediting someone does not make an upload without their permission acceptable.
>
> A schematic uploaded without permission is removed, and its history may be rewritten to take it out. Repeated or
> deliberate uploads of other people's work get the contributor barred from the repository.

## What happens to what you upload

> [!WARNING]
> **Everything in this repository is public and licensed under the MIT license (`LICENSE`).** By contributing a
> schematic, its source or any other content, you license it under the MIT license and accept that anyone, for any
> purpose, may copy, change, redistribute, sell or reuse it, with no further permission or payment. In particular,
> what you upload **may be used**:
>
> - **to train, test or evaluate AI models and tools**, by this project (SchemBench runs the library as test cases) and by
>   anyone else, including commercial AI companies;
> - **in other projects**: other schematic collections, tools, mods, servers, videos, websites or datasets, with or
>   without changes;
> - **commercially**, by anyone;
> - **scraped, mirrored, indexed or archived** by third parties, beyond this project's control.
>
> Removing a schematic later does not undo this: copies already made, forks, archives and models already trained on it
> stay. **If you don't want your design used this way, don't upload it.**

## Roles and responsibilities

This library's documentation, and some of its design work, is done with AI assistants. The person decides,
approves and answers for what they contribute; the assistant does the work it is asked to, within the rules in
`AGENTS.md`, and reports what it found.

> **You are responsible for everything your assistant produces.** Whatever you contribute (a design, a number in a
> description, documentation, an issue report, a pull request, a review comment), you contribute it as your own work,
> whoever or whatever wrote it. "The AI did it" is never accepted as an explanation or an excuse. Before you submit
> anything, read it, understand it, check it in game and stand behind it. If you can't explain a change or answer a
> reviewer's question about it, it isn't ready to submit.

This includes the rule above: an assistant must not add a schematic whose authorship you can't vouch for, and you answer
for it if it does.

| Area | The person | The AI assistant |
|---|---|---|
| Authorship and permission | Uploads only their own designs, or designs whose author gave explicit permission; states which in the pull request | Never adds, copies or recreates a schematic from another source unless the person confirms they made it or have the author's explicit permission |
| Designs | Decides what to build or change; reviews the result in game before committing | Changes a design only when asked; keeps its layout and style; generates it with SchemBench and reports the summary |
| Numbers | Judges the results | Takes every number from a simulator run, never from memory; never edits a `.msch` description by hand |
| Commits, pushes, pull requests | Asks for commits and pushes, opens pull requests | Commits or pushes only when asked; works on a feature branch, never on `main` |

When the two disagree, the person decides. Either way the result is the person's.

## Workflow: feature branches

The repository uses the Git feature branch workflow: all work happens on short-lived branches in this repository, and
reaches `main` only through a reviewed pull request. Nobody commits or pushes to `main` directly.

1. **Start from an up-to-date `main`:**

   ```bash
   git switch main
   git pull
   ```

2. **Create a branch for one change**, named after it: `design/<name>` for a new or changed design, `fix/<what>`,
   `docs/<what>`:

   ```bash
   git switch -c "design/silicon-smelter-12x"
   ```

3. **Make the change and commit it on the branch.** For a design: write its `.sdf`, generate its `.msch` and `.png`
   (`AGENTS.md`, "Changing or adding a design"), and commit all three together. Keep a branch to one design or one
   topic.
4. **Push the branch** and open a pull request into `main`:

   ```bash
   git push -u origin "design/silicon-smelter-12x"
   ```

5. **Fill in the pull request:** what changed, the generator's summary (no issues, tier matches the folder), that you
   reviewed the design in game, and **the authorship statement** ("Only upload schematics you made yourself" above).
6. **Address review** by pushing more commits to the same branch. A maintainer merges the pull request; then delete the
   branch (`git push origin --delete <branch>`, `git branch -d <branch>`).
7. If `main` moved while you worked, bring your branch up to date before merging (`git pull --rebase origin main`, or
   merge `main` into it) and regenerate any design it touches if needed.

Pushing a branch needs write access to this repository. If you don't have it, ask a maintainer for access, or open an
issue describing the design or change you want to contribute.

## Ground rules

- **Never edit a `.msch` or `.png` by hand**: change the `.sdf` and regenerate (`AGENTS.md`, "Generated Artifacts").
- **Keep the two trees in step**: every `.sdf` has its `.msch` and `.png` at the same relative path; a rename or move
  touches all three.
- **Training schematics are test cases**: one stored as provided stays as provided; fix it by adding a
  `<name> (fixed)` variant. The authorship rule applies to them too: a "real-world" layout is uploaded only by its
  author or with its author's explicit permission.
- **Every number comes from a simulation**: never write or reword a description by hand.
- **Never commit secrets or build output.**
- **Update the documentation in the same change**: a new or renamed design goes in `README.md`, "Designs"; a change to
  the layout or the workflow goes in `README.md`, `AGENTS.md` and this file.
