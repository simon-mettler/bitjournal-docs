---
sidebar_position: 7
---

import Screenshot from '@site/src/components/Screenshot';

# Dashboard

The **Dashboard** is made of widgets that you arrange yourself.

<Screenshot
  light="/img/screenshots/dashboard_light.png"
  dark="/img/screenshots/dashboard_dark.png"
  alt="The dashboard with widgets"
  height={560}
/>

Press the pencil icon to edit. In edit mode you can add, reorder, edit and remove widgets.

## Widgets

Use the **Add widget** tile in edit mode to add one. It opens a gallery: pick a widget, then fill in its settings. To change a widget, use **Edit widget** on its menu. Its type stays the same; to switch, add a new widget. There are three types:

- [Value widget](./widgets/value-widget.mdx): a single number.
- [Timeseries widget](./widgets/timeseries-widget.mdx): a bar or line chart.
- [Stacked widget](./widgets/stacked-widget.mdx): several signals added up in one bar chart.

:::info
**More widgets are coming soon!**
They will make analysing your data far more interesting and functional.
:::

Curious how the numbers are calculated? See [Statistics in detail](./statistics.md).
