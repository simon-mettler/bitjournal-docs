---
sidebar_position: 3
---

import Screenshot from '@site/src/components/Screenshot';

# Signals

Open **Signals** in the menu to see all your signals. You can search them by name.

## Creating a signal

Choose to add a signal and fill in the form:

- **Name**: what you call it.
- **Signal type**: see below.
- **Summary method**: _Total_ or _Average_. It says how several entries on one day are combined, and preselects the calculation in widgets and statistics. Tallies are always totalled. See [Summary method](#summary-method).
- **Days without entries**: _Leave out_ or _Count as 0_, for signals summarised by _Average_. See [Days without entries](#days-without-entries).
- An **icon** and a **color**, so the signal is easy to recognise on boards and in charts.

You can also create a signal directly from a board while you are editing it. It is added to that board automatically.

<Screenshot
  light="/img/usage/signal-form_light.png"
  dark="/img/usage/signal-form_dark.png"
  alt="The form for a new range signal"
  height={560}
/>

## Signal types

The type decides which data a signal records every time you log it.

| Type         | Data                                                                          | Extra settings                                        | Example                             |
| ------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------- | ----------------------------------- |
| **Tally**    | No data to enter. Every event counts as 1.                                    | none                                                  | Coffee, headache                    |
| **Range**    | A whole number between a minimum and a maximum that you set, in steps of one. | Min and max value, plus optional labels for both ends | Mood from 1 to 5, pain from 0 to 10 |
| **Value**    | Any number, with up to two decimal places.                                    | A unit                                                | Weight in kg                        |
| **Duration** | A length of time in hours, minutes and seconds.                               | none                                                  | Run, meditation                     |

:::caution
A signal's type **cannot be changed** after it is created. If you picked the wrong one, create a new signal.
:::

## Summary method

The summary method says how several entries of a signal on **one day** are combined.

- **Total** adds them up. Use it for things you count or accumulate: a tally, minutes of running, glasses of water. Two coffees and a third later the same day make a total of 3.
- **Average** takes their mean. Use it for things you rate or measure: mood, weight, resting heart rate. A mood of 4 and a mood of 2 make a day of 3.

A tally is always summarised by _Total_: every entry counts as 1, so its average would always be 1.

### Default calculation

Widgets and statistics let you choose a [calculation](./statistics.md#calculations): _Total_, _Daily average_ or _Average per entry_. The summary method never limits this choice, it only preselects it:

| Summary method | Preselected calculation |
| -------------- | ----------------------- |
| Total          | Total                   |
| Average        | Daily average           |

Only tallies have no _Average per entry_.

## Days without entries

Sometimes not logging an _Average_ signal means "none". If you only rate sadness when you feel sad, ratings of 3 and 4 in a week give a daily average of 3.5: how sad you were when you were sad. Set **Days without entries** to _Count as 0_ to get (3 + 4) / 7 = 1 instead: how sad you were across the week. Several entries on one day are still averaged first.

The setting is offered for all _Average_ signals. For a range, a **minimum of 0** makes sense when you use it, so that 0 is part of your scale, but it isn't required. The setting only affects [daily averages](./statistics.md#daily-average); totals and averages per entry don't change.

:::caution

- bitjournal can't tell "none" from "I forgot to log it": both count as 0. If you need that difference, leave this off and log a 0 yourself.
  :::

:::tip
The exact calculations, including weeks, the average line, weekdays and the heatmap, are explained in [Statistics in detail](./statistics.md).
:::

## Editing and deleting

Open a signal from the Signals list, or choose **Edit signal** from the menu on its card on the Log screen, to change its name, icon, color or settings.

:::caution
**Deleting a signal cannot be undone!**
Deleting a signal permanently removes it from all your entries, including past ones. The data you logged for it is lost and cannot be restored.
:::
