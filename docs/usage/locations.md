---
sidebar_position: 5.5
---

# Locations

An event can have a location: where it happened. It is optional, and you can add it while you log an event or later when you edit it.

Every location you use is saved as a **place**, which your events refer to. Use the same place for many events, and a change to the place shows on all of them.

## Adding a location

In the draft bar on the [Log](./logging.md) screen, tap the pin button. A list of places opens:

- **Favorites** are on top, then your **recent** places. Tap one to use it right away.
- **Search** for a place or an address. Places you already used that match are listed first. Tap a result to check it on the map, then confirm.
- **My location** uses your device's position.
- **Choose on map** lets you move around the map and tap to set a point. Drag the point to adjust it.

When you pick a new point, bitjournal looks up a name for it, like an address or a place. You can change the name, or leave it empty: the coordinates are shown then. The place is saved together with the event.

Once a location is set, a dot on the pin button shows it. Tap the pin again to open the list, with the event's location under **Selected**. Tap it to see it on the map, choose another one, or use **Remove location from event** at the bottom.

## Favorites and recent places

Tap the ☆ next to a place to make it a favorite, for example "Home" or "Office". Favorites stay on top of the list. Tap the ★ again to remove it from your favorites. Below them, **Recent** lists the places you used last.

## Managing places

Open **Places** in the menu to see all your places and how many events use each one. Tap a place to edit it. You can also tap the pencil next to a place while picking a location.

- **Rename** a place: all its events show the new name.
- **Move** it by tapping the map or dragging the point: all its events show the new position. If you have moved house, don't move "Home". Pick the new address on your next event and save it as a new place, so older events keep the old one.
- **Delete** it: the place is removed from all its events. The events themselves stay. This cannot be undone.

A place stays in the list even when no event uses it anymore, until you delete it. Two places cannot have exactly the same position. Merging places is not possible yet.

## Using your device's location

**My location** asks your device where you are. Your position is only read at that moment, when you tap the button. It is not tracked in the background, and it is only saved if you use it for an event or save it as a place.

The first time, bitjournal explains this and then your device or browser asks for permission.

If you declined, bitjournal cannot ask again: the device has to be told in its settings:

- **iPhone and iPad**: Settings, Privacy & Security, Location Services. Make sure it is on, then set Safari Websites (or bitjournal, if you added it to your home screen) to "While Using the App" or "Ask Next Time".
- **Android**: tap the lock or settings icon next to the address bar, open Permissions and allow Location. For the installed app, long-press its icon, then App info, Permissions.
- **Desktop browsers**: click the icon on the left of the address bar and allow Location for the site.

:::note
On iPhones, installed web apps may ask for permission again from time to time. That is how iOS handles it...
:::

If you do not want to share your position at all, simply search for a place or use the map. Everything else works the same.

## Privacy

Searching and looking up names is done through the bitjournal server, which asks a public geocoder (OpenStreetMap based). The public geocoder cannot see your personal ip address.
