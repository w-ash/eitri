---
name: design-model
description: Designs, changes and verifies a 3D-printable OpenSCAD model in eitri, from the user's description in chat to a checked 3MF for Bambu Studio. Use when the user asks to design, model, make, change, resize, fix or print a model or anything to 3D print, or when editing a .scad file under projects/ or examples/.
---

# Design a model

## Starting work

- Read `.claude/rules/openscad.md` before the first Write of a `.scad` file. It loads on its own
  only once a `.scad` file is read or written.
- Read the project's brief, `projects/<project>/<project>.md`, and its `reference/` files: they
  hold the decisions, dimensions and reference images. For a new project, follow the layout,
  names and brief template in `docs/reference/project-format.md`.
- Keep the brief's `status` current, from the values in `project-format.md`: `active` once work
  starts, `printed` once the user reports a print, and `done` or `parked` only when the user says
  so.
- Take printer, plate and Bambu Studio facts from `docs/reference/bambu-x2d.md`,
  `tools/bambu-profile` and `just manual` first. When they don't cover a question, search for
  X2D sources, and label what comes from another printer, a forum user or an inference. For
  wiki.bambulab.com, use the `web-fetch-fallback` skill if that skill is available. Record what
  you learn in `bambu-x2d.md`.
- A fact about the user's own setup that `projects/printer.md` doesn't give, such as which hotend
  the AMS feeds, is a question for the user. Don't guess it.
- Before assigning a filament to the auxiliary hotend, check its rating in
  `docs/reference/bambu-x2d.md`, Auxiliary hotend filaments. If it isn't rated Available, or it
  would print a visible surface there, tell the user and get their OK before slicing.
- Before using a filament in a role it wasn't made for, such as a support interface, read its
  Bambu store page and data sheet.
- Beyond CLAUDE.md's dimension rule, a size you would choose, such as a wall width, is a
  proposal for the user. A size that reads two ways, such as across flats or across corners of a
  polygon, inner or outer, or diameter or radius, is a question for the user. Ask these, with any
  missing dimension, in one message before writing geometry.
- In that message, also lay out the print choices that trade against each other for this model,
  each with its numbers and a recommendation. Raise only the ones that matter for this model:
  - layer height: steps on shallow slopes against print time; 0.08–0.28 mm on the 0.4 mm nozzle,
    and the Fine finish keys for a smooth surface (both in `docs/reference/bambu-x2d.md`).
  - walls and infill: strength against time and filament. Small features that carry load, such as
    keys, bosses and strap loops, need a higher `wall_loops` (`docs/reference/bambu-x2d.md`, PLA
    Pure).
  - orientation: which faces show steps or need supports, and the weak direction across layers.
  - one print or several pieces.
  - fit test prints against time.
  - how each visible top face and gentle slope will look (Print quality, below).

  The user's choices go in the brief's Decisions, and the slicer values in `<model>.slice.json`.
- When holes, slots or bosses split a visible top face, set `"top_surface_pattern":
  "globalmonotonicline"` in `<model>.slice.json` without asking. It prints the face as one sweep
  and adds about 2% to the time. Keep the preset's pattern on a plain, hidden or ironed top
  (`docs/reference/bambu-x2d.md`, Top surfaces).
- Slice a test of fit, flex or a supported face in the final print's model and support filaments,
  with the same layers, speeds, walls, infill and supports.

## After every change

1. Run `just verify <model> [set]`. It builds `out/<model>/<stem>.3mf` once (`<stem>` is
   `<model>`, or `<model>-<set>`), checks it, then renders five PNGs. Every build first deletes
   the 3MF and PNGs it replaces. It fails on a non-manifold mesh, min z other than 0, a model
   bigger than the build volume (`bed` in the justfile), or any OpenSCAD error or warning. Fix
   from the `FAIL`, `ERROR` or `WARNING` line it prints.
   - The check prints its JSON line `{model,size,min,max}` only when the mesh imports cleanly. A
     non-manifold mesh fails on `WARNING: PolySet -> Manifold conversion failed`, with no JSON,
     and can't be rendered. After a failed size or min-z check, `just render <model> [set]` still
     shows the model.
   - A `NOTE` that a model is too wide (over 235.5 mm in X) or too tall (over 256 mm) for the
     auxiliary hotend is not a failure: only the main hotend can print it.
2. Compare the JSON `size` with what the `.scad` parameters give.
3. Read all five PNGs in parallel: `out/<model>/<stem>-{iso,front,top,side,bottom}.png`. They are
   current only after a `verify` or `render` that exited 0. Write one short line per view naming
   the features in it, then a verdict against the request and any reference images in the
   project's `reference/` files. These lines are your check, not part of the hand-over. When
   parameter sets differ only in a fit dimension, read the renders of one set and check the
   others by their JSON line.
4. Fix and repeat until the check passes and the latest renders match.

## What each view shows

- **iso**: the whole model, every feature present and joined.
- **front** and **side** (ortho): the profile. The renders draw no bed: the lowest outline is the
  model's own base, and z = 0 comes from the check's `min`. A gap under a piece means it floats.
- **top** (ortho, tilted toward the front): raised features and holes get an outline, and faces at
  different tilts shade differently.
- **bottom** (ortho, looking up at the face on the bed, tilted toward the front and one side):
  open-back holes and other through-holes show the background, and the walls of a pocket or
  hollow outline it.

Each view is fitted to the whole model, so small details come out tiny. To judge one, crop and
enlarge it into the session scratchpad with `sips` and Read the crop:

```sh
sips -c <h> <w> --cropOffset <y> <x> in.png --out <scratchpad>/crop.png
sips -Z 1024 <scratchpad>/crop.png
```

## Checks the renders can't make

- **A clearance:** in a scratchpad file that includes BOSL2 and `use`s the model, move the mating
  piece toward its partner by the intended gap and intersect the two. Run `tools/openscad` on it
  with `OPENSCADPATH=<repo>/lib:<repo>/projects/<project>`. Exit 1 with "Current top level object
  is empty" means the gap holds (touching counts as empty); a solid shows where it closes.
- **Same geometry after a refactor:** compare the two builds' vertex and triangle lists, since the
  3MF's metadata (creation date, UUIDs) changes on every build.

## Print quality

Before the hand-over slice, check how the print will look. Settings that affect it, with test
results, are in these entries of `docs/reference/bambu-x2d.md`: Decks over hollow pots, Top
surfaces, Variable layer height, Scarf seam and Fine finish. Back any other setting chosen for looks
with a cited source.

- **Visible top faces:** plot the top ~40 layers' paths from the G-code by `; FEATURE:` and read the
  plot for what holds the top up, the longest unsupported bridge run, and whether the line pattern
  suits the form.
- **Gentle slopes:** a slope at angle a from horizontal leaves a step of `layer_height / tan(a)` per
  layer. Where steps show, thin the layers there with a variable layer height profile that ramps
  between heights.
- **Seams:** check in the G-code where they fall, and that they keep a regular form regular.
- **Features that repeat round an axis:** check in mesh sections that they close evenly.

## Parameter sets

- OpenSCAD drops a set key that names no parameter, clamps a value to the parameter's
  `[min:step:max]` range, and ignores a dropdown value not in its list, all without a message.
  Spell each key as its parameter and keep each value valid; widen the range in the `.scad` when a
  real value needs it.
- Write a vector value as a string, `"[3, 4]"`, since OpenSCAD ignores a JSON array. JSON numbers
  work.

## Hand-over

Slice last, after the final `verify`. If the project has `slice.sh`, slice each model only through
it: `projects/<project>/slice.sh <model> [set]` from eitri's root. It holds the model's filament,
preset and the steps `just slice` can't carry (`docs/reference/project-format.md`, Layout). When a
model needs height ranges, a layer profile or a modifier, add its whole sequence to `slice.sh`, or
create the file. After `just slice`, `tools/reslice` adds the ranges and profile to
`<stem>.project.3mf`, slices it again and writes both files. End the sequence with it, so the
print file holds every step. `tools/profile-layers` tunes a profile so the last layer ends at the
model's height. Then check the print file: `unzip -p <stem>.gcode.3mf
Metadata/layer_config_ranges.xml` and `Metadata/layer_heights_profile.txt` hold what was asked
for, and the G-code header's `max_z_height` is the model's height.

`just slice <model> [set]` writes to `out/<model>/`: `<stem>.gcode.3mf`, the print file;
`<stem>.project.3mf`, the same slice with the model, which the app must slice again before it
prints; `<stem>-settings.json`; and `<stem>-plate.png`. Read the PNG to confirm the orientation and
that no piece is missing. It shows neither the bed nor the supports. The key rules for `.slice.json`
are in `docs/reference/bambu-x2d.md`, Overrides. Other Bambu Studio options, such as `--rotate`, go
in its `"cli"` list (`docs/reference/bambu-studio-cli.md`). A later build keeps these files, so
slice again after any change. Run a separate `just slice` for each model and set, not a shell loop:
zsh passes an unquoted `$a` that holds "model set" as one argument. `just slice` rebuilds the model,
which deletes its renders, so run `just render` before reading them again.

`just slice` takes one filament. For a second one, such as a support interface on the auxiliary
hotend, slice with the command in `docs/reference/bambu-x2d.md`, Supports, once more with
`--min-save` for the `.gcode.3mf`, and record the settings in the brief. Before hand-over, compare the support keys with Bambu Studio's
recommendation (`support_recommended_params.json`) and Bambu's support guide for that pair of
filaments, and check in the G-code that the second filament prints only where intended, on the
intended hotend.

Tell the user nothing is ready until the `review-print` skill has passed this exact file. Then give:

- the `<stem>.gcode.3mf` path, to open and print with no slicing, and the plate it was sliced
  for, the slice line's `bed`: the printer checks that the plate matches (manual §6.4.2, in
  `docs/reference/bambu-x2d.md`). `<stem>.project.3mf` is for changing settings in the app;
- the check before printing: in Preview, set Color Scheme to "Layer Height", and compare the
  layer count on the slider and the grams with the slice line. The window's total time includes
  preparation, so it runs longer than the slice line's `print_time`;
- the print orientation: which face sits on the bed;
- the slice's JSON line, quoted;
- every assumed value, with the parameter that holds it;
- what to check on the print: fits, sizes and features the check and renders can't confirm;
- for a print that needed `slice.sh`, that the project opens with its ranges and profile, but
  slicing the plain `<stem>.3mf` in the app, or a plain `just slice`, drops them.

When the user asks to open a print file, run `open -n -a /Applications/BambuStudio.app <absolute
path>`. It opens a new window and doesn't disturb one the user has open.

When the user reports a print, add a row to the brief's Prints table.
