---
name: lease-plan-check
description: Check what a lease says about the premises against a scaled floor plan, covering area, frontage, what is included or excluded, and clear access. Use for "does the area in the lease match the plan", "is the terrace included", or checking premises before signing. Needs the plan as a PNG image and known measurements to set its scale. Not a survey.
---

# lease-plan-check

Compare a lease's statements about the premises with measurements taken from its plan.

## Before you start

- Run the `lease-plan-check` command; do not redo its work by hand. If the command is not found, ask the user before
  installing it from GitHub:
  `python -m pip install "lease-plan-check @ git+https://github.com/kevanwee/lease-plan-check.git"`.
  If it cannot be installed, say that the check was not run.
- Work only from files the user supplied or named. Never use an example from this skill's own folder
  as if it were the user's document.
- You need the lease wording as UTF-8 text and one plan as a PNG. Confirm that both are the current
  versions and belong together.

## Prepare the matter file

Run `lease-plan-check schema matter` for the format. Then:

1. **Set the scale.** Get at least three points on the plan, not in a line, whose real positions in
   metres are known, such as corners with printed dimensions. Four or more let the tool test the fit. Ask
   the user for them. Never estimate the scale from the image.
2. **Mark the features.** Trace each area or line in pixel positions and say in `provenance` who traced
   it. If you propose the points, say so and have the user check them on the plan.
3. **Record the claims.** For each statement choose `area`, `length`, `includes`, `excludes` or
   `access-clear`. Quote the lease exactly, with its place and its start and end positions. Find the
   positions with a script. Agree the tolerance with the user.
4. Add the SHA-256 hash of the plan and of the lease text.

## Check

```bash
lease-plan-check check matter.json --out <new folder>
```

Open `annotated-plan.png` and confirm that each shape sits on the right part of the plan. If one does
not, correct the matter file and run again into a new folder. Read `report.md`.
Then run `lease-plan-check verify <folder>` and give the user `review.html`, which opens in a browser and
works offline. The person responsible confirms, corrects or dismisses each finding there and downloads
`review-decisions.json`. Finish with:

```bash
lease-plan-check finalize <folder> --decisions review-decisions.json --out <new folder>
```

Never write or fill in the decisions file yourself. It records a person's judgement.

## Rules

- Only the claims you list are checked. Say which lease statements were left out.
- Three scale points cannot show whether the scale is wrong. Say so if only three were used.
- Curves, holes in a shape and several floors on one plan are not supported.
- Exit code 0 means the check ran. The result is not a survey or a boundary opinion.

**Report:** each lease statement beside its measurement and tolerance, the clause affected, how the scale
was set, and whether a surveyor is needed.
