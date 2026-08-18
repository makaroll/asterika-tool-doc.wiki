<!-- v0.5 draft — English. Prune freely. -->

# Exporting

**Export Chart** hands the finished chart out of the editor. It is the only thing that does.

## Where the chart goes

Where an exported chart lands is decided by the app the editor is embedded in, not by the
editor. It may become a file you download, an entry in a library, or something the app keeps
for you. This wiki cannot promise you a folder.

The status line tells you which way it went: **Chart exported** on success, or the app's own
failure message, word for word, if it did not.

## Draft vs export

| | Draft | Export |
| --- | --- | --- |
| Kept by | The app, automatically | You, by pressing **Export Chart** |
| When | Shortly after you stop editing | Only when you press the button |
| What it is for | Not losing your work | Delivering the chart |

Cancelling an export loses nothing. Your work is already in the draft, and the editor treats a
cancelled export as a non-event.

If the app you are in does not keep drafts, the status line says *Unsaved — use Export Chart*.
In that case export is your only save, so export early and often.

## Why Export Chart can be greyed out

Three reasons, in the order you are most likely to hit them.

**1. No track is selected.** The button says *Select a track first*. Pick a song.

**2. The app has no music source connected.** The button says *No music source connected*.
Nothing you can do in the editor fixes this — it is the app's side.

**3. Your chart is too empty.** This is the real one. Two rules, checked separately at **every
difficulty level 1 to 4**:

- **Not enough to dodge.** Across the playable part of the song there must be roughly one
  obstacle every few beats. A chart a player can walk through without moving is not a chart.
- **No long empty stretches.** One dead run of beats with nothing in it will block the
  export on its own, even if the chart is dense elsewhere.

When export is blocked the status line reads *Cannot export:* followed by the reasons, and
**each reason names the difficulty level that failed**. Read it — the usual case is a chart
that is full at level 4 and nearly empty at level 1, because most of it has a raised **Min
difficulty** ([Difficulty](Difficulty)).

Two things worth knowing before you go hunting:

- The check runs on the chart **after** difficulty filtering and **after** repeats are
  expanded, so a repeated section does count.
- A placed pattern counts as **everything it draws**, across every beat it draws on
  ([Adding Obstacle Templates](Adding-Obstacle-Templates)), so a chart built from patterns is
  judged by what the player actually dodges.

Drafts are never blocked by any of this. Only the export button is.

**Next:** [Glossary](Glossary)
