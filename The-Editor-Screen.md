<!-- v0.5 draft — English. Prune freely. -->

# The Editor Screen

What every region of the editor is for, named the way the screen names it.

## Anatomy

| Region | What lives there |
| --- | --- |
| **Track picker** (top) | Choose the song. Until it has a track, nothing else on the screen responds. |
| **Waveform** | The song's shape, with a playhead. Click it to jump. |
| **Toolbar** | **Play**, **Undo**, **Redo**, **Anchor**, the range button (**Select** / **Set Range** / **Cancel**), and **Tips**. |
| **Beat grid** | Every beat of the song, in rows. Click a beat to select it; obstacles are placed on the selected beat. |
| **Right sidebar** | Two tabs: **Edit** (the obstacle editor and the obstacle list for the selected beat) and **Range** (actions over a span of beats). |
| **Footer — Game Preview** | The play grid drawn at the selected beat. Always on. Placement check, not a play test. |
| **Footer — Test Play** | Difficulty 1–4 and the **Test** button. Opens a real playable run. |
| **Footer — System** | **Export Chart**, **Open Manual**, **Restart**, **Exit**. |
| **Status line** (bottom) | Loading progress, success and failure messages, and the reasons export is blocked. |

## Toolbar details

- **Play** starts and pauses the editor's own playback of the song.
- **Undo** and **Redo** cover chart edits.
- **Anchor** lists obstacles on the beat they appear on screen, not the beat they are stored
  on. With it on, changing countdown keeps that appear-beat fixed.
- The **range button** changes label as you go: **Select** sets the start beat, **Set Range**
  confirms the end beat, **Cancel** drops the selection. See
  [Range Selection and Editing](Range-Selection-and-Editing).
- **Tips** shows the keyboard shortcuts. They are documented in the app, not in this wiki.

## Sidebar tabs

- **Edit** — the obstacle list for the selected beat, the **Add Obstacle** button, and the
  obstacle editor itself. Each obstacle in the list also carries its two difficulty boxes
  ([Difficulty](Difficulty)).
- **Range** — a two-step beat-span selection, then a menu of actions over that span.

## The end of the editable timeline

The beat grid, the waveform, the seeker and range selection all **stop a little past the end
of your chart**. You cannot scroll, click or select beyond that line. This is normal.

If obstacles sit past that line, the status area tells you so:

> *N obstacles exist past the end of the editable timeline*

Read that as a notice, not an error:

- Those obstacles **still exist** and **still play**.
- They still count toward the chart's difficulty tags.
- They are simply out of reach in this grid. The chart end is not something you set here.

Authors routinely misread this as data loss. Nothing has been deleted.

**Next:** [Adding Obstacles](Adding-Obstacles)
