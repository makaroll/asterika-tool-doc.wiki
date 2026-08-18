# Difficulty

One chart holds all four **Difficulty Levels**. Each obstacle declares which levels it appears at.

## Difficulties

| Difficulty Level | Difficulty Name |
| ---------------- | --------------- |
| 1                | Standard        |
| 2                | Master          |
| 3                | Phantom         |
| 4                | Nightmare       |

## The two boxes next to obstacle name

Every obstacle in the **Edit** tab list has two number boxes.

| Field                              | What it does                                          | Notes                                                                            |
| ---------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Min difficulty** (the green box) | The lowest Difficulty Level this obstacle appears at. | Default 1.                                                                       |
| **Max difficulty** (the red box)   | The highest Difficulty Level it appears at.           | Default Empty (**—**) means no upper limit. Cannot be lower than Min difficulty. |

## Example

| Obstacle | Min difficulty | Max difficulty | Appears (Difficulty Level) |
| -------- | -------------- | -------------- | -------------------------- |
| A        | 1              | —              | 1, 2, 3, 4                 |
| B        | 3              | —              | 3, 4                       |
| C        | 1              | 2              | 1, 2                       |

## Usage

- Leave both at default: all four levels play the same chart.
- Raise **Min difficulty**: the obstacle appears from that level up.
- Set **Max difficulty**: the obstacle stops appearing after that level.

**Next:** [Testing Your Chart](Testing-Your-Chart)
