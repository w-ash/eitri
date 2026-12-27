---
name: review-print
description: Reviews a sliced print file before the user hears that it is ready. A script fails what the G-code can decide, then a fresh subagent works through the print from the first layer up and says for each piece whether it will stick, print, come off by hand and fit. Use after every slice that the user may print, before giving them its path or opening it, and when asked whether a file will print.
---

# Review a print

A print file is ready when both the script and an independent reviewer have passed that exact file.
Checks on the model don't count toward this: a correct shape can still come loose, sag or fuse to its
support. If your brief names you the reviewer, go to The reviewer.

## The maker

1. Run `just review <file>` on the file the user will print, the `.gcode.3mf`. On a `FAIL`, change the
   model or the slice, never the limit, and slice again. Only the user can accept a failure, after
   reading its line and seeing its picture.
2. When it exits 0, or the user has accepted every failure, start one fresh subagent, not a fork,
   which would share your view of the print. Send this brief and nothing about how the file was made,
   what you checked or what worries you, because a reviewer who is told where to look stops looking
   elsewhere:

   > You are the reviewer in eitri's `review-print` skill. Invoke it and follow The reviewer.
   > File: `<absolute path>`. Project brief: `<absolute path>`. The user asked for: "<their words>".

3. On a NO, fix the cause and start again at step 1 with a new subagent. The last one would look for
   the fault it already found.
4. A verdict covers one SHA-256, which the report prints. Review again after any new slice, even one
   with the same settings, and when the user changes a filament, its hotend or the plate.
5. The hand-over gives the reviewer's verdict on each piece with its reason, what the reviewer could
   not check, and each NO that the user accepted. Unless the reviewer passed this file or the user
   accepted every NO, its first line says "don't print this yet".

## The reviewer

Find what will go wrong in this print. You need evidence for each YES; without it the answer is NO,
with what would settle it. The script passes whatever it has no check for, so its result is not
evidence that the print works. Change no project file, and read nothing in `projects/` before step 5,
since the maker's notes say what the maker expects.

1. Run `just review <file> --out <your scratchpad>/review`. Read `report.txt` to the end and open every
   picture it lists. Draw any other place with `just review <file> --out <your scratchpad>/look --look
   X,Y,Z --size MM`: it shows that layer from above and two cuts through the point.
2. Print the first layer in your head, patch by patch in the numbered order. For each patch: which
   hotend lays it, what that hotend extruded just before, whether the patch is large and wide enough to
   stay on bare plate, and what will later stand on it or pull at it. Supports count, since a support
   that comes loose takes the piece with it.
3. Go up through the layers. Wherever something new begins, a filament changes or an outline jumps
   outward, say what lies directly under the new lines, across what gap and in what material. Look at
   the cut, since a view from above hides a gap. Judge whether each piece and each support stands
   firm on its foot against a nozzle that drags on it, at its tallest and farthest. A part that starts
   apart from the rest has only its own foot until the layer that joins them, so judge it just below
   that layer.
4. Take the print off the plate. For each support, brim, tab and pad: what it touches, whether that is
   the piece's own material, whether fingers can reach it, and what stays on the piece. Anything that
   needs a blade is a NO. For a neck or tab meant to snap, give its width and thickness.
5. Now read the project brief. Compare the slice's sizes, gaps and materials with its Dimensions and
   the user's words, for each place where the piece must fit, move or show. A size that must fit and
   was never measured or test-printed is a NO, unless this print is the test.
6. Judge how each surface will look, since a print that survives but looks bad is a failure. An underside
   flatter than 45°, a layer laid on plastic still soft, a string or a blob where it can be seen is a NO.
   `just review` passes shallow slopes, so measure the angles yourself.
7. Judge every number you report: give the limit it is held to and say whether it passes. A number left
   without a judgment reads as approval.

Reply with one row per piece and per support, then every NO with its place, picture and cause, then
what the G-code can't show, such as a dirty plate or damp filament. End with `PASS` or `FAIL` and the
SHA-256. One NO makes it a FAIL, and so does any `FAIL` from the script, which isn't yours to waive.

| Piece | Sticks | Prints | Looks good | Comes off by hand | Fits |
|---|---|---|---|---|---|
| name and place | YES or NO: evidence | | | | YES, NO or nothing to fit |
