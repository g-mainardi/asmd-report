# ASMD report

Report of the ASMD project: the workflow used to develop software with coding agents, and an experiment on LLMs that write aggregate programs with simulation in the loop. Written in [Quarkdown](https://quarkdown.com).

- Read it online: https://g-mainardi.github.io/asmd-report/
- PDF of the latest version: https://g-mainardi.github.io/asmd-report/report.pdf
- PDF of each released version: [Releases](https://github.com/g-mainardi/asmd-report/releases)

## Build

With [Quarkdown](https://quarkdown.com/wiki/quickstart) installed:

```bash
quarkdown c main.qd --strict --pdf   # PDF in quarkdown-output/
quarkdown c main.qd -p -w            # live preview in the browser
```

## Delivery

The `Report` workflow builds the site and the PDF on every push and pull request, and fails on any Quarkdown error. A push to `main` publishes both on GitHub Pages; a tag `v*` (for example `git tag v1.0 && git push origin v1.0`) also creates a release with the PDF attached.
