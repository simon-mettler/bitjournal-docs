---
sidebar_position: 5
---

import Screenshot from '@site/src/components/Screenshot';

# Events

You log events from the **Log** screen. An event is built up in a draft bar at the bottom of the screen, and only saved once you press **Save event**.

## Logging an event

Tap a signal card to add it to the draft:

- **Tally**: added immediately.
- **Range**: pick a value on the slider and press **Add**.
- **Value**: enter the value on the number pad and press **Add**.
- **Duration**: enter hours, minutes and seconds, then press **Add**.

<Screenshot
  light="/img/usage/log-range_light.png"
  dark="/img/usage/log-range_dark.png"
  alt="Adding a range signal with the slider"
  maxWidth={380}
/>

Each added signal appears as a chip in the draft bar. Add as many signals as you like, they are saved together as one event.

<Screenshot
  light="/img/usage/log-draft_light.png"
  dark="/img/usage/log-draft_dark.png"
  alt="The draft bar with two signals added"
  maxWidth={380}
/>

- Tap a chip to change its value (not available for tallies), or use its ✕ to remove it.
- Set the **date** and **time**. By default it is when you started the draft, so you can also log things that happened earlier.
- Tap the pin button to add a [location](./locations.md).
- Tap the pencil button to add a note: plain text with line breaks, up to 2000 characters. A dot on the button shows that the draft has a note. To remove it, delete the text. Notes show on the event in the [Journal](./journal.md).
- **Cancel** discards the draft. **Save Entry** saves it and needs at least one signal.

## Editing an existing event

Open the event's menu in the [Journal](./journal.md) and choose **Edit event**. The Log screen opens with the event loaded. Change what you need and save. Saving replaces the previous version of the event.
