<!-- v0.5 draft — English. Prune freely. -->

# Adding Obstacles

The six things you can place on a beat, and the fields each one uses.

## Placing one

1. Click the beat you want on the beat grid.
2. Press **Add Obstacle** in the **Edit** tab.
3. Choose a **Type**.
4. Fill in the fields the type shows — usually a **Location** on the 6x6 picker.
5. Press **Save**.

New obstacles land on the beat that is selected. To move an existing one to another beat,
select it in the list and change its **Beat** box.

## The six types

| Type | What the player faces | What they do about it |
| --- | --- | --- |
| **Bullet** | A 1x1 hazard that travels across the grid, one cell per beat. | Read its direction and step out of the lane. |
| **Line** | A hazard covering a whole row or column for one beat. | Leave that row or column before the beat lands. |
| **Square** | A block of cells that is a hazard for one beat. | Be outside the block on that beat. |
| **Mine** | A 1x1 hazard that lingers for a set number of beats instead of vanishing after one. | Treat the cell as closed until its timer runs out. |
| **Rush Drive** | A multi-beat section where the player mashes keys to fill a counter before it ends. | Mash. Fill the counter in time. |
| **Charge Drive** | A multi-beat section where the player holds a key and releases it on the beat the section ends. | Hold, then release exactly on the closing beat. |

## Fields

| Field | What it does | Notes |
| --- | --- | --- |
| **Type** | Which of the six (or which pattern) you are placing. | Patterns are the `T-` entries — see [Adding Obstacle Templates](Adding-Obstacle-Templates). |
| **Beat** | The beat the obstacle sits on. | Only shown when you edit an existing obstacle. A new one uses the selected beat. |
| **Location** | The 6x6 cell picker. | Row and column each run 0–5. Not used by Rush Drive or Charge Drive — those play at the centre of the screen. |
| **Countdown Beats** | How many beats the warning shows before the obstacle appears. | Bullet has no such box. Mine needs at least 1. |
| **Duration** | How long the section lasts. | Rush Drive and Charge Drive only. 2 to 16 beats. |
| **Size** | How large the block is. | Square only. 1 to 4. |
| **Direction** | Which way it travels: Up, Down, Left, Right. | Bullet only. |
| **Orientation** | Horizontal or Vertical. | Line only. It also decides which half of the Location picker you use. |
| **Timer** | How many beats the mine stays armed after it appears. | Mine only. At least 1. |
| **Min difficulty** | Lowest difficulty level this obstacle appears at. | See [Difficulty](Difficulty). |
| **Max difficulty** | Highest level it appears at; empty means no upper limit. | See [Difficulty](Difficulty). |

## Which fields each type shows

| Type | Fields |
| --- | --- |
| **Bullet** | Location, Direction |
| **Line** | Countdown Beats, Orientation, Location |
| **Square** | Countdown Beats, Size, Location |
| **Mine** | Countdown Beats, Timer, Location |
| **Rush Drive** | Countdown Beats, Duration |
| **Charge Drive** | Countdown Beats, Duration |

A field you never see is a field you do not own — the editor keeps a few settings to itself
and fills them in for you.

## Authoring quality

- **Give the warning time to be read.** Countdown Beats is how long the player has to react.
  A hazard that appears with almost no warning is not hard, it is unfair.
- **Do not fill the grid.** The player needs somewhere to stand. Leave lanes open.
- **Prefer readable shapes over dense ones.** A clean line the player sees coming beats a
  scatter of cells they can only survive by luck.
- **Two obstacles with identical settings on the same beat are refused.** If Save does
  nothing, you are placing a duplicate.

**Next:** [Adding Obstacle Templates](Adding-Obstacle-Templates)
