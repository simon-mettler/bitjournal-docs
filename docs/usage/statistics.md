---
sidebar_position: 9
---

# Statistics in detail

This page is for the curious. It explains exactly how bitjournal turns your logged data into the numbers and charts you see, so you know what they mean and where their limits are. You don't need any of it to use bitjournal.

## The building blocks

All numbers come from the data you logged for a signal. bitjournal first reads that data as plain numbers:

| Signal type | Number used           |
| ----------- | --------------------- |
| Tally       | 1 for every event     |
| Range       | The chosen value      |
| Value       | The entered number    |
| Duration    | The length in seconds |

## Time and periods

- **Your time zone.** Days and hours are based on the time zone of your device, not on the server. An event at 23:30 your time belongs to that day, whatever the time is elsewhere. If you change time zone, day boundaries move with you.
- **Calendar periods.** A week runs from Monday to Sunday, a month, quarter and year follow the calendar. A period starts at midnight on its first day and ends at midnight after its last day.
- **Last X days** counts back from today and includes today. _Last 7 days_ is today and the six days before it.
- **This week**, **this month** and so on are the current, possibly unfinished, period.

## Calculations

Value widgets, timeseries widgets and a signal's [stats page](./signal-stats.md) show one of three calculations. You choose it; the signal's [summary method](./signals.md#summary-method) only preselects it.

| Calculation                             | What it is                   |
| --------------------------------------- | ---------------------------- |
| [Total](#total)                         | The sum of all entries       |
| [Daily average](#daily-average)         | The mean of the daily values |
| [Average per entry](#average-per-entry) | The mean of all entries      |

All three are available for every signal, except that tallies have no average per entry: every entry counts as 1.

### An example

On Monday you log 4 and 5, on Tuesday nothing and on Wednesday 3. All three days are over.

| Calculation       | Cookies (_Total_ signal) | Mood (_Average_ signal)  |
| ----------------- | ------------------------ | ------------------------ |
| Total             | 12                       | 12                       |
| Daily average     | (9 + 0 + 3) / 3 = **4**  | (4.5 + 3) / 2 = **3.75** |
| Average per entry | 12 / 3 = **4**           | 12 / 3 = **4**           |

You can choose a total for a mood, but it rarely tells you much.

### Total

The **sum** of all numbers in the period or step. Without entries it is 0.

### Daily average

First every day gets one value, according to the summary method. The daily average is the **mean of these daily values**.

| Summary method                                                  | A day's value                 | Days without entries |
| --------------------------------------------------------------- | ----------------------------- | -------------------- |
| Total                                                           | The sum of the day's entries  | Count as 0           |
| Average                                                         | The mean of the day's entries | Left out             |
| Average, set to [count as 0](./signals.md#days-without-entries) | The mean of the day's entries | Count as 0           |

For _Total_ signals, and _Average_ signals that count empty days as 0:

- Only days since the signal's **first entry** count, so the time before you started tracking doesn't lower the average.
- Only **completed** days count. Today is unfinished, so neither the day nor its entries are part of the average. If there is no completed day, for example in the _Today_ timeframe, the daily average is today's total.
- Future days don't count. Entries in the future are only used if there is nothing else.

Every _Average_ signal can be set to count empty days as 0, ranges with any minimum included. On a range that doesn't start at 0, those days count as 0 although you couldn't log a 0, so a daily average can be **below the minimum**. For example, with a scale from 1 to 5, a single rating of 3 in seven completed days since your first entry gives a daily average of 3 / 7 = **0.43**. A minimum of 0 makes sense for such a signal.

For other _Average_ signals, every day with entries counts, today included. A day on which you logged four times weighs as much as a day on which you logged once, which usually answers "how was my week?" best.

### Average per entry

The **arithmetic mean** of all numbers: their sum divided by how many there are, for example the average length of a run. It includes today's entries, and days without entries play no part. A day with many entries has more influence than a day with one. It is the same for both summary methods.

## Steps of a timeseries

A timeseries widget splits its period into steps and shows one bar or point per step. The step is **one day** for most periods, and **one week** for long ones, because 365 bars are too dense to read.

| Timeframe                     | Length             | Step | Steps       |
| ----------------------------- | ------------------ | ---- | ----------- |
| This week, last week          | 7 days             | day  | 7           |
| This month, last month        | 28 to 31 days      | day  | 28 to 31    |
| This quarter, earlier quarter | 90 to 92 days      | day  | 90 to 92    |
| This year, earlier year       | 365 or 366 days    | week | 53 or 54    |
| Last X days                   | up to 100 days     | day  | X           |
| Last X days                   | more than 100 days | week | about X / 7 |

The rule is: periods of **more than 100 days** use weekly steps, all others use daily steps.

### Daily steps

Each step is one day, in the widget's calculation:

| Calculation       | _Total_ signal  | _Average_ signal |
| ----------------- | --------------- | ---------------- |
| Total             | Sum of the day  | Sum of the day   |
| Daily average     | Sum of the day  | Mean of the day  |
| Average per entry | Mean of the day | Mean of the day  |

If an _Average_ signal counts empty days as 0, its daily average shows 0 on empty days instead of a gap.

So with daily steps, a daily average looks like the total for _Total_ signals and like the average per entry for _Average_ signals. They differ in value widgets and in weekly steps.

### Weekly steps

Days are grouped into calendar weeks from Monday to Sunday. The first and last week of a period can be cut off, for example a year starts on whatever weekday January 1st falls. Only days inside the period count.

Each week is calculated like a [period](#calculations): the sum of its entries, the mean of its daily values, or the mean of its entries.

### Empty and incomplete steps

A step without entries is only 0 if it could have had entries. These are **gaps** instead:

- Days and weeks in the **future**.
- Days and weeks before the signal's **first entry**.
- Steps without entries in an average per entry, and in the daily average of an _Average_ signal that leaves empty days out, since there is nothing to average.

Some values don't cover their full step, so don't compare them directly with the others. Their bars are paler and the tooltip says _incomplete_:

- **Totals** of today or the current week.
- **Totals** of a week cut off at the start or end of the period.
- **Totals** of the week in which you logged the signal for the first time, if that wasn't a Monday.
- A **daily average** that counts empty days as 0, while it only rests on today.

Daily averages of cut-off or current weeks are otherwise comparable, because they are divided by the days they cover.

In line charts of averages (average per entry, and the daily average of an _Average_ signal that leaves empty days out), the line **connects across** days or weeks without a value, and a dot marks each one that has entries. Where the line has no dot, nothing was logged. Other lines are interrupted at gaps, and a value with gaps on both sides is shown as a single point.

## Average line

The dashed line of a timeseries chart is a **moving average**. Each point covers the current step and the steps before it:

- **7 days** for charts with daily steps.
- **4 weeks** for charts with weekly steps.

It smooths out day-to-day noise so that you can see the trend. What it averages follows the calculation:

| Calculation       | A point of the line is                     |
| ----------------- | ------------------------------------------ |
| Total             | The mean of the step totals                |
| Daily average     | The mean of the daily values in the window |
| Average per entry | The mean of the entries in the window      |

- The line **looks back before the period**: the first point of this week's chart includes days of last week. In weekly charts it always uses full calendar weeks, even where the bar of the first or last week is cut off.
- Averages per entry, and daily averages that leave empty days out: days without entries add nothing, they are not counted as 0. One day with entries in the window is enough for a point, so a point can rest on very little data.
- **Totals**, and daily averages that count empty days as 0: an empty day is a real 0 and counts into the window. Today and the current week are unfinished, so they have no point.
- In a line of totals, steps before the first entry, including the week in which it happened if that wasn't a Monday, don't count. One complete step in the window is enough for a point, so right after you start tracking a point can rest on very little data.
- There are no points in the future.

## Stacked charts

A [stacked widget](./widgets/stacked-widget.mdx) draws the [total](#total) of every signal as one part of a bar, for signals of both summary methods.

- The stack starts counting at the first entry of **any** of its signals. Before its own first entry, a part counts as 0, so that all parts cover the same days. The period in which tracking started is paler.
- The [average line](#average-line) follows the **height** of the bars. It is calculated from all entries together, never by adding the lines of the single signals.

## Chart axis

- Bar charts, totals, daily averages of _Total_ signals and all durations start at **0**.
- Averages (average per entry, and the daily average of an _Average_ signal) of **range** signals use the scale you configured, for example 1 to 5. Bar charts still start at 0. A line chart's axis also reaches further if it has values outside the scale, such as empty days counted as 0 on a scale from 1 to 5.
- Line charts of these averages for **value** signals zoom in on the data, so that small changes such as in your weight stay visible. The axis then doesn't start at 0.

## Day of week

The day-of-week chart pools all entries of the period by weekday, so every Monday of the period ends up in one bar. It follows the calculation you chose in the statistics:

- **Total**: the **sum** over all those days. A longer period produces higher bars, and a weekday that occurs more often in the period has a slight advantage.
- **Daily average**: the average Monday, Tuesday and so on, with the [daily average](#daily-average) rules. This is not affected by how often a weekday occurs.
- **Average per entry**: the mean of the entries on that weekday.

A weekday with nothing to average is a gap.

## Time of day heatmap

The heatmap sorts every entry into a cell of weekday and hour of the day (in your time zone), for example Monday between 08:00 and 08:59.

- **Total**: the sum of the entries in the cell.
- **Daily average** of an _Average_ signal: the mean per day within the cell, then the mean of those. Only logged entries are used, even if the signal counts empty days as 0: an empty hour doesn't mean the whole day was 0.
- **Daily average** of a _Total_ signal: a daily average per hour would be hard to read, so the heatmap shows **totals** and says so in its title.
- **Average per entry**: the mean of the entries in the cell.
- Cells without entries stay empty. The color scale runs from the lowest to the highest cell **with** data, not from 0, so even small differences stay visible.
- The number of events behind a cell is shown in its tooltip. An average of a single entry is much less reliable than an average of twenty, so keep it in mind when reading it.

:::caution
The color scale is recalculated for every period, from the lowest to the highest cell of that period. The same color therefore means different values in different periods: a dark cell in one week can be a lower value than a pale cell in another. Compare the numbers in the tooltips instead of the colors when you switch between periods.
:::

## Number formatting

Calculations use the full precision. Only the display is rounded:

- **Tally, range and value**: rounded to two decimals, with the unit for value signals. 2.0 is shown as 2.
- **Duration**: shown as hours and minutes (`1h 30m`), as minutes (`45min`) when under an hour, or as seconds (`30s`) when under a minute. Smaller units are cut off, not rounded, so 59 minutes and 59 seconds is shown as `59min`.
