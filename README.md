# rs-majula-spec

The 2011 feature specs for rs-majula's 647 build (May 2011). They moved here from
`docs/spec/` in rs-majula so that the main repo's pull requests carry code, not
specs.

## Setup

Clone this repo into the `docs/spec` folder of an rs-majula checkout. rs-majula's
`.gitignore` already excludes that folder.

    cd rs-majula
    git clone git@github.com:RustCityRS/rs-majula-spec.git docs/spec

The generators and checkers read rs-majula's content (`content/647/...`), so they
only work from that location. Run them from the rs-majula root, for example:

    python3 docs/spec/feature-spec/scripts/spec_check.py docs/spec/647/quests/cooks_assistant.toml

## What is here

- `647/`: one TOML spec per feature, grouped by category (interfaces, npcs, spells,
  skills, world, shops, systems, activities, items, quests, ...). Each spec has a
  `.checks.toml` beside it with the result of checking each fact against its sources.
- `647/REVIEW.md` and `647/REVIEW/`: values that are not from May 2011, and facts where
  2011 sources disagree. These need a decision.
- `647/PLAN.md`, `COVERAGE.md`, `CHECKING.md`: the plan, coverage counts and checking method.
- `feature-spec/`: the spec rules (`SKILL.md`) and the scripts that generate and check specs.

## History

Imported on 2026-12-08 from rs-majula's `main` and the closed spec pull requests
#217 (interfaces), #218 (npcs), #219 (spells), #220 (skills), #221 (world),
#222 (shops), #223 (systems), #224 (activities) and #225 (items). Their history
stays on those rs-majula branches.
