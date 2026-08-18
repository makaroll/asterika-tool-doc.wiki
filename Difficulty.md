<!-- v0.5 draft — English. Prune freely. -->

# Difficulty

One chart holds all four difficulty levels at once; each obstacle declares which levels it
appears at.

You are not authoring four charts. You are authoring one, and tagging the parts that only the
harder levels should face.

## The two boxes

Every obstacle in the **Edit** tab list carries two small number boxes.

| Field | What it does | Notes |
| --- | --- | --- |
| **Min difficulty** | The lowest level this obstacle appears at. | 1 to 4. Default 1 — appears everywhere. |
| **Max difficulty** | The highest level it appears at. | Leave it empty (**—**) for no upper limit. It can never be lower than Min. |

Reading them together: an obstacle is in level *N* when *N* is at or above Min, and at or
below Max if a Max is set.

## Worked example

Three obstacles in the same chart:

| Obstacle | Min | Max | Appears at levels |
| --- | --- | --- | --- |
| A wide Line | 1 | — | 1, 2, 3, 4 |
| A tight Bullet cluster | 3 | — | 3, 4 |
| A slow warm-up Square | 1 | 2 | 1, 2 |

Level 1 sees A and C. Level 4 sees A and B. Nobody sees all three.

## The practical pattern

- **Leave everything at the default** for a flat chart that plays the same at every level.
  This is a fine place to start.
- **Raise Min on the hard material** so level 1 stays playable. This is the main move.
- **Set Max to retire something** the harder levels replace with a denser version.

## What you do not maintain

- **Difficulty tags and the chart's level are computed for you**, and refreshed again on
  export. There is nothing to keep in sync by hand.
- **The mana each grid clear costs is fixed** at the same value for every level. It is not a
  knob in this editor.

## Test what you claim

A level that exists on paper is not a level that plays. Two things to know:

- The export check is run **per level, 1 to 4**. A chart that is dense at level 4 and nearly
  empty at level 1 will be blocked on level 1 — see [Exporting](Exporting).
- Passing that check is not the same as being playable. A level can clear every automated
  check and still be unreadable because it is too dense. Only a real run tells you.

Play each level you support end to end: [Testing Your Chart](Testing-Your-Chart).

**Next:** [Testing Your Chart](Testing-Your-Chart)
