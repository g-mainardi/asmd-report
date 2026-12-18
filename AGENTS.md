# ASMD report

The report of the ASMD exam project, in English, written in [Quarkdown](https://quarkdown.com) as a paged document. It covers two projects: the agentic workflow used to develop software with coding agents (chapter `agentic-workflow`) and the experiment on LLMs with simulation in the loop (chapter `simulation-in-the-loop`).

## Layout

- `main.qd`: document setup (metadata, theme, numbering) and the list of included files, in reading order.
- `frontmatter.qd`: title, abstract, table of contents.
- `chapters/*.qd`: one file per chapter; a new chapter is a new file plus its `.include` in `main.qd`.
- `references.bib`: BibTeX, cited with `.cite {key}`.

## Writing

- Before writing or editing a `.qd` file, follow the Quarkdown agent skill. Claude Code loads it from `~/.claude/skills/quarkdown`; other agents read `$(quarkdown doctor get agent-skill)/SKILL.md`. Check syntax in the offline wiki under `$(quarkdown doctor get install-dir)/docs/wiki/` instead of guessing.
- One paragraph or list item per source line, never hard-wrapped.
- Every heading has an id (`# Title {#id}`), and sections refer to each other with `.ref {id}`.
- State only facts checked in the sources: the Gotion repository (`~/SAPSPENOTION/gotion`, public at `github.com/Bending-Forks/gotion`) and the experiment repository (`~/ASMD/experiment-2025-llm-with-simulation-in-the-loop`, its `docs/` first). A BibTeX entry comes from its DOI (`curl -sL -H "Accept: application/x-bibtex" https://doi.org/<doi>`), never from memory.

## Build

```bash
quarkdown c main.qd --strict --pdf
```

`--strict` makes any error fail the build; without it Quarkdown renders errors as boxes inside the PDF. The output goes to `quarkdown-output/`, which is not versioned. Live preview, for a person, not for an agent: `quarkdown c main.qd -p -w`.

## Delivery

`.github/workflows/report.yml` builds the HTML site and the PDF on every push and pull request, with the Quarkdown version pinned there; a push to `main` deploys both to GitHub Pages (`report.pdf` next to the site), a tag `v*` creates a release with the PDF. Upgrading Quarkdown means changing that pin too. Tag only at the user's request.
