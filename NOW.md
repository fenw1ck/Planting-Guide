# NOW: Planting Guide

The quick read. Read this first; open the longer notes only for the part your work touches.

Updated: 2 Dec 2026

## Goal

A planner for gardens and houseplants: place plants in a bed, move the season slider, and see where each plant will do well, with the reason and a fix for every flag.

## Rules

- The whole site is one self-contained `index.html` with its data built in, plus `.md` notes. No zips, no server: builds live in the browser with export/import.
- The ring is placement only (spacing, neighbours, shade from taller plants to the south); the ⚑ flag is conditions, and every flag carries a fix.
- When sources disagree, take the risk-averse value; with three or more sources, the majority wins (full rule in `project-index.md`).
- Companion rules carry an evidence level and never change a colour.
- Native and invasive status are keyed by state (state or ZIP), not by hardiness zone.
- Units: inches, °F, days, gallons; planting weeks are counted from the last spring frost.
- Every control stays rebindable in Settings.

## Next up (at most three)

Build order is in `roadmap.md` (decision 6). When one is done, mark it ✅ there and bring the next one up here.

1. Calendar tab: a weekly itinerary from the current build (sow, transplant, harden off, water, harvest, frost checks), done boxes, "delay by n days" that shifts dependent tasks, and .ics export.
2. Site objects in the 2D planner: walkways, fences (height, buried depth, animal checklist), walls and a house that cast shade, a "which way is south" control, and sun hours per spot.
3. Garden 3D as a full editor: same palette, place/move/remove and conditions panel, state shared with 2D.

## Where the rest lives

- `roadmap.md`: decisions and the full plan, section by section.
- `FACTORS.md`: factor ranking, ring and flag rules, growth model, every plant field, source checks, still to do.
- `project-index.md`: decisions so far and which plant values are still unchecked.
- `PLANT_ART.md`: an old copy; plant drawing research now lives in Art-Assets `research/subjects/plants/`.
