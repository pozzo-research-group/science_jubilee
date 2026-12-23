# science_jubilee (group fork): session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

The group's fork of the Science Jubilee control software. **The current code is upstream:** [machineagency/science-jubilee](https://github.com/machineagency/science-jubilee).

## Objectives

Shows the group's contributions and lists its Jubilee projects (see README). Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

- **Out of date:** 527 commits behind upstream. Its own changes: the README, a labware demo notebook, and small edits to `Machine.py` and `Labware.py`.
- The software is an old version (0.0.1) with a different layout and different commands.

## Where things are

`science_jubilee/` old library, `tool_library/` old tool designs, `README.md` group page.

## Working here

**Do not run experiments from this folder.** Use the upstream code. Fixes to the software go upstream as pull requests.

## Known gaps

- Not synchronised with upstream. Whether to do so, or to archive the fork, is Lilo's decision.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
- Keep the upstream MIT licence.
