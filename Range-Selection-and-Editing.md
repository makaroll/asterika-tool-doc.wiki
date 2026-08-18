<!-- v0.5 draft — English. Prune freely. -->

# Range Selection and Editing

Select a span of beats, then do one thing to everything inside it.

## Selecting a span

The **Range** tab in the right sidebar walks you through two steps.

1. **Step 1: Select Start Beat** — click a beat on the grid, then press the range button
   (**Select**) or its shortcut.
2. **Step 2: Select End Beat** — click the closing beat, then press **Set Range**.

Once both ends are set the panel becomes **Modify Range**, with three ways back:

- **Reset Start Point** — clear the start beat and pick again.
- **Reset End Point** — clear the end beat and pick again.
- **Reset Entire Range** — clear both and start over.

The end beat must not sit before the start beat. If you try, the panel says so and nothing
is applied.

## What you can do to a span

| Action | What it does | Watch out for |
| --- | --- | --- |
| **Copy & Paste** | Copies the obstacles in the span to another beat. | Anything identical to what is already on the target beat is skipped, and you are told how many. If every one is a duplicate, nothing is pasted. |
| **Cut & Paste** | Moves them instead of copying. | Same duplicate-skipping rule. |
| **Delete Obstacles** | Removes every obstacle inside the span. | Confirmed first, and it tells you the count. Undo still works. |
| **Mirror** | Flips positions and directions left ↔ right. | Not everything flips — see below. |
| **Rotate 90°** | Turns positions and directions a quarter turn clockwise around the grid centre. | Not everything rotates — see below. |
| **Fever Time** | Marks the span as a fever section. | See below. |
| **Repeat** | Replays the span later as a live link. | See below. Not a copy. |

A paste, move or repeat target that would run past the end of the song is refused.

## Mirror and Rotate do not touch everything

Both actions report how many obstacles they left alone. That count is not a failure — some
things simply do not change under the transform.

**Mirror** flips columns left ↔ right; rows stay put.

- Bullet directions and pattern firing edges flip horizontally.
- Vertical Lines move. Horizontal Lines stay put.
- T-Crossfire and vertical T-Stripes switch version; horizontal T-Stripes stay put.
- T-Cascadefire flips.
- Rush Drive and Charge Drive are unchanged — they have no position to flip.

**Rotate 90°** turns row and column around the grid centre.

- Bullet, Line, Mine, Square and T-X rotate; Squares turn their whole block, not just a corner.
- Bullet directions and Line orientation update.
- T-Crossfire and T-Stripes rotate orientation and version; T-Cascadefire's firing edge
  rotates; T-Pinch flips horizontal ↔ vertical.
- Clockwise / Counterclockwise patterns are unchanged, as are Rush Drive and Charge Drive.

## Fever Time

Marking a span as **Fever Time** turns it into a fever section: the grid opens up, the player
can reach more of it per beat, and the spark move becomes available.

**It does not change the song's speed, and it does not change the beat rate.** That is the
most common misreading of the name. The music is untouched; what changes is how far the player
can move and what they can do.

Rules:

- Fever sections cannot overlap. Starting one on a beat already covered is refused.
- If your new span overlaps existing ones, you are offered **Replace & Set** — the old sections
  go, the new one is marked.
- **Remove** clears fever from the selected span. Sections partly inside are shortened rather
  than deleted, and the panel tells you which happened.

## Repeat

**Repeat** is a live link, not a copy. It stores a directive: *play the obstacles from beats
A–B again, starting at beat C*. No obstacles are duplicated into the chart.

What follows from that:

- **The source stays the one source.** Edit an obstacle in the source span and every repeat of
  it changes too. This surprises people. It is the point of the feature.
- Repeated obstacles show up on the target beats as read-only ghosts, marked with ↻. Click one
  and the editor tells you which source beat to edit instead.
- **Removing a repeat removes the link, not the obstacles.** The source span is untouched.
- A span with no obstacles cannot be repeated — there would be nothing to replay.
- Repeats cannot overlap each other. If your selection collides with existing ones, you can
  only remove them, or pick a span that does not collide.

**Next:** [Difficulty](Difficulty)
