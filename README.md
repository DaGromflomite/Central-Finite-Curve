# Central Finite Curve

**A desktop dashboard for a Meshtastic mesh, with live drone Remote ID tracking.**
Created by **DaGromflomite**.

Central Finite Curve connects to a Meshtastic radio over USB, Bluetooth or Wi-Fi and shows you the
mesh at a glance: the nodes your radio hears, where they sit on a live map, and the messages passing
through. It's a full day-to-day Meshtastic client — set up your radio, manage channels, message,
react, trace routes and read telemetry — and when a Remote ID drone detector is on the mesh, it also
turns those alerts into a live flight path and identifies the drone's manufacturer from its MAC
address. It even keeps itself up to date — once it's installed, it checks for new versions and
installs them for you.

> **1.0 — stable, and Windows-first.** It's in daily use on real radios: the feature set is complete
> for everyday mesh use, and the Releases page carries a ready-to-run Windows installer that updates
> itself from then on. **macOS is experimental:** the code is cross-platform and should run from
> source, but it has never been launched on a Mac, so treat the macOS build as an untested backup.
> There's no prebuilt macOS app yet.
>
> Central Finite Curve is free and open source under the GPL-3.0, and it is never for sale.
>
> Designed, directed and tested by DaGromflomite on real Meshtastic radios. The code is written
> with AI assistance (Claude). See [CREDITS](CREDITS.md#how-it-was-made).

---

## Screenshots

**Drone tracking** — each Remote ID ping from the detector is plotted and joined into the drone's
flight path, alongside the pilot's location and the manufacturer resolved from the MAC:

![Drone flight tracking](docs/img/drone-track.png)

**Live mesh** — every node the radio hears, with signal, hops, battery and when it was last heard:

![Active node list](docs/img/active.png)

*(Screenshots use the built-in demo data at a neutral location.)*

---

## How it works

- Connect a **Meshtastic radio** (for example a Heltec V3) to your PC over USB, Bluetooth or Wi-Fi.
  Central Finite Curve talks to it through the Meshtastic Python API and listens to every channel
  you are on.
- Set your radio up right from the app if you want: name it, pick your **region** and **modem
  preset**, and manage your **channels** — no phone required.
- The nodes it hears appear in the **Active** and **History** tables and on the **Map**, updated
  live as packets arrive. The map is a live view: a node drops off about an hour after its last
  transmission (matching how often a healthy node beacons), so it shows what's really current.
- For drone tracking, a **Remote ID detector** on the mesh — such as Colonel Panic's
  [Mesh-Detect](https://github.com/colonelpanichacks/mesh-detect) — picks up nearby drone
  broadcasts and sends one text alert per ping, carrying the drone's GPS, the pilot's GPS, the
  drone's MAC and the signal strength. Central Finite Curve reads those alerts, draws the drone's
  path on the **Drone** tab, marks the pilot, and looks up the manufacturer from the MAC's first
  three octets using the bundled IEEE registry.
- Optionally, alerts can be forwarded to your phone through [ntfy](https://ntfy.sh).

## Features

The short version is below. For every button, setting and how-to, see the
[Feature guide](#feature-guide).

- **Connect by USB, Bluetooth or Wi-Fi** — plug the radio in, or pair it over Bluetooth and go
  wireless. Pick the one you want in Settings; for Bluetooth there's a **Scan** button that finds
  nearby radios for you.
- **Set up your radio (📡)** — name your node, choose your **region** and **modem preset**
  (LongFast and the rest), and get onto the public mesh without the phone app.
- **Manage channels** — add, edit, delete or disable channels; set each one's encryption
  (none / default / AES128 / AES256 / custom key), mute, position precision and MQTT; **share your
  whole channel set as a link and QR code**, or **import** one someone sends you. The primary
  channel and the **Everyone** send target are labelled by your preset (e.g. **LongFast**, the
  public default), so you always know which mesh a broadcast reaches.
- **Updates itself** — once installed, it checks for a new version once a day, downloads it in
  the background, and installs with one click. It shows the release notes so you know what changed.
- **Live node dashboard** — Active and History tables showing SNR, RSSI, hops, battery and last
  heard. The Active list drops a node once it goes quiet, so it only ever shows what's current.
- **Live map** — your radio's nodes and, if you want them, internet nodes from meshmap.net, in dark
  or satellite styles, with a tile engine that is easy on memory and data and sleeps when off-screen.
  A neat bar of controls sits **above the map**: toggles for internet nodes, aircraft, airspace,
  names, **movement trails** and **location circles**, a dropdown to choose how far back to show
  nodes, and **Fit all**. The internet nodes follow wherever you pan, so you can explore other areas,
  not just home. Nodes with no GPS aren't faked onto the map — they're listed in an **Active · no
  GPS** panel at the top-right instead.
- **Movement trails** — turn on **Trails** to draw a line through each node's past positions and
  watch it move.
- **Shared waypoints** — right-click the map and **Add waypoint here** to drop a point everyone on
  the channel sees; click a waypoint to delete it.
- **Full screen** — a button up top, **F11** to toggle, **Esc** to come back, and an option to
  start in full screen every time.
- **Message any node on the map** — click a pin and hit **Message**. A chat opens right there on
  the node's card, with your conversation so far and a box to reply in. **Node names in chat are
  clickable** and open that node's card.
- **React, quick-chat and ring a bell** — right-click any message to react with a tapback
  (👍 ❤️ 😂 …), fire off a one-tap canned reply, or send an alert **🔔 Bell** that buzzes other nodes.
  Emoji in chat are shown large, and hovering one names it.
- **Trace a route** — right-click a node to see the hop-by-hop path your packets take to reach it,
  with per-hop signal. You can also ask a node for its user info/key, position or telemetry, or
  **favorite / ignore / remove** it.
- **Three message panels** — direct messages, drone alerts and channel traffic each get their own
  panel along the bottom. Pop any of them out into its own window, with everything you need to
  reply from there.
- **Telemetry** — node cards show battery, voltage, channel use and temperature, plus air-quality
  (PM / CO₂), power-sensor and mesh-stats values when a node sends them, with **sparkline charts**
  over the session. **Export a node's track to GPX or CSV.**
- **Drone alert banner** — a red **DRONE DETECTED** bar drops in under the top buttons the moment
  a drone shows up, telling you who made it, how strong the signal is and how many pings you've had.
  One click takes you to it on the map.
- **Chat archive** — every message is kept for as long as you choose (a week up to forever), and
  you can search and scroll back through all of it whenever you like.
- **Aircraft on the map** — planes and helicopters near you, live from adsb.fi.
- **Drone / aircraft conflict alerts** — a warning when a drone is close to a low-flying aircraft.
- **Airspace and no-fly zones (US)** — airport airspace and temporary flight restrictions from the
  FAA, with a warning when a drone flies into one.
- **Incident report** — a printable report of a drone flight, ready for the police or the FAA.
- **Drone tab** — live flight-path tracking from Remote ID alerts: the drone's path, a pilot
  marker, the manufacturer resolved from the MAC, and a running "pings · manufacturer · RSSI"
  readout.
- **Save flight** — export the current track to `flights/flight-<time>.csv` (time, drone GPS, RSSI,
  MAC, manufacturer and pilot GPS), together with a PNG snapshot of the map.
- **Spots nodes passing through** — every few minutes it checks for radios that have come into range
  and nudges them to check in, so a node moving through the area shows up on its own, without anyone
  clicking. It only reaches radios right next to you, not the wider mesh, so it never adds to everyone
  else's traffic. Change how often it runs, or turn it off, in Settings. The **Search** button does a
  bigger sweep whenever you want one.
- **Messaging** — send and receive mesh text, with delivery reports and **resend** for anything that
  didn't go through.
- **Hover tooltips** — hover any icon button and a little label tells you what it does.
- **Light on your PC** — it's a widget, so it's built to sit quietly in the corner: about 100 MB
  of memory and well under 1% CPU on a normal mesh. The archive isn't even opened until you go
  looking through it.
- **Phone push** (optional) — forward alerts to your phone through ntfy.
- Runs minimised to the **system tray**, allows only a single instance, and recovers cleanly when a
  radio is unplugged and plugged back in.

## Installing

**Windows:** **[⬇ Download the installer](https://github.com/DaGromflomite/Central-Finite-Curve/releases/latest/download/CentralFiniteCurve-Setup.exe)** (always the newest version) and run it.
A portable zip is on the [Releases](../../releases) page if you would rather not install. Neither
needs Python.

After that, **the app keeps itself up to date.** Once a day it checks for a new version. When it finds one it downloads it in the background, then asks
once whether to install, showing you the release notes. Say yes and it closes for a few seconds,
installs, and reopens by itself. Your settings and history are kept. (Turn this off in Settings ▸
Updates.)

> **First run:** the app isn't code-signed yet, so Windows SmartScreen shows a blue "Windows
> protected your PC" warning the first time. That's normal for a new indie app — click **More
> info → Run anyway**.

**From source** (Windows, or macOS at your own risk):

```bash
# Python 3.10 or newer, with Tkinter.
#   Windows: the python.org installer includes Tkinter.
#   macOS:   use the python.org build, or run: brew install python-tk
pip install -r requirements.txt
python mesh_widget.pyw
```

On first run, open **Settings** (the gear icon) to choose your radio's port and set your home
location. The widget only ever talks to your radio; your location and settings stay on your PC and
are never sent over the mesh.

## Feature guide

Everything Central Finite Curve can do, where to find it, and how far along it is. Each feature
has one of these labels:

- ✅ **Working.** Used on real radios and doing its job.
- 🧪 **Needs more real-world time.** Works in the built-in demo, passes the automated tests, and has
  had some use on a real mesh, but depends on events that are hard to validate often (a drone near
  an aircraft, a no-fly zone). Please tell us if something's off.
- ⚠️ **Limited.** Works, with a catch that's explained next to it.
- 🚧 **Not ready.** Planned or untested.

### The window at a glance

From top to bottom: the **header** (logo and name), the **top bar** (connection status and buttons),
the **drone banner** (only when a drone is about), a line of **radio info**, the **tabs** (Active,
History, Map, Drone), the **message panels** with quick-chat buttons, and the **send bar** at the
bottom. Cards and dialogs — a node's info, an aircraft, Radio settings, Channels, Settings, Feedback,
the archive — slide out from the right edge of the window rather than opening as separate pop-ups.
Hover any icon button to see what it does.

### Top bar

| Control | What it does | Status |
|---|---|---|
| ● status dot and text | Green when connected to your radio, amber when paused or connecting, red when disconnected. | ✅ |
| **Pause** / **Resume** | Lets go of the radio so another app (such as the Meshtastic phone or web app) can use the connection. Click again to reconnect. | ✅ |
| **Search** | A bigger sweep for nodes. It nudges every node your radio knows to check in, and asks any radio within two hops to announce itself. Replies show up in Active within a minute or so. It can only be used every 12 seconds, so it can't flood the mesh. | ✅ |
| **Reconnect** | Drops the connection and opens it again. Handy after you unplug or reflash the radio. | ✅ |
| 📡 | **Radio settings** — your node's name, region and modem preset, and a button to **Manage channels…** (see below). | ✅ |
| ⛶ | Full screen on or off. **F11** does the same, and **Esc** leaves full screen. | ✅ |
| 📌 | Keeps the window on top of everything else. | ✅ |
| ⚙ | Opens **Settings** (see below). | ✅ |

The radio info line underneath shows your radio's battery, GPS state, how busy the channel is, how
many other nodes it knows, and your region and modem preset.

### Radio settings and channels (📡)

| Control | What it does | Status |
|---|---|---|
| **Node name** | Set your radio's long and short name. | ✅ |
| **Region** | Pick your LoRa region (US, EU_868, etc.) — required to transmit legally. | ✅ |
| **Modem preset** | Choose the preset that sets range vs. speed: **LongFast** (the public default), LongSlow, MediumFast, ShortFast and the rest. The app labels your primary channel and the **Everyone** target with this, so you can see which mesh a broadcast reaches. | ✅ |
| **Manage channels…** | Add, edit, delete or disable channels (8 slots). For each: name, **encryption** (none / default / AES128 / AES256 / custom key), **mute**, **position precision**, and **MQTT** uplink/downlink. | ✅ |
| **Share channels** | Produces a Meshtastic URL and a **QR code** for your whole channel set, to send to someone or scan into a phone. | ✅ |
| **Import channels** | Paste a channel URL someone shared to set your channels from it (asks first). | ✅ |

⚠️ Changing region, preset or channels reconfigures your radio — the same thing the official app
does. The app writes the change and the radio applies it; give it a moment.

### Drone banner

| What | How to use it | Status |
|---|---|---|
| Red **DRONE DETECTED** bar | Appears under the top bar the moment a drone alert arrives. It shows the drone's maker (from its MAC address), the MAC, the signal strength and how many pings have come in. **Show on map** jumps to the Drone tab; **Dismiss** hides it. It goes away by itself 5 minutes after the last ping. | ✅ |

### Active tab

| What | How to use it | Status |
|---|---|---|
| Node list | Every node heard within the "Active" window (3 hours by default; change it in Settings). Shows name, SNR, RSSI, hops away, battery and when it was last heard. Once a node goes quiet past that window it drops out of Active (it's still in History and on the map), so this list only ever shows what's current. | ✅ |
| Click a node | Sets it as the recipient in the send bar, so you can message it straight away. | ✅ |
| Right-click a node | **Keep on clear** pins it with a ★ so it survives a history clear; **Open its card**; **Favorite / Unfavorite** and **Ignore / Un-ignore** on the radio; **Remove from radio**; **Request user info (key)**, **Request position**, **Request telemetry**; and **Trace route** (see below). | ✅ |

### History tab

| What | How to use it | Status |
|---|---|---|
| Every node ever heard | Name, whether it's active now, first and last seen, how many packets, and the best signal. Kept for up to a year (5,000 nodes at most). | ✅ |
| Click a node | Sets it as the message recipient, even if it isn't on the map. | ✅ |
| Right-click a node | Same actions as the Active tab (card, favorite/ignore, remove, requests, trace route). | ✅ |
| **Clear history…** (red button at the top of the tab) | Clears this list and the map, after asking first, whether or not a radio is connected. Nodes only come back once they're actually heard again. It keeps your own node and any you've pinned with **Keep on clear** (★), and can also wipe the radio's own node memory so cleared nodes don't come straight back. A backup is saved as `nodes-history-backup.json`. | ✅ |

### Trace route and node requests

| What | How it works | Status |
|---|---|---|
| **Trace route** | Right-click a node → **Trace route**. The app sends a traceroute request and, when the reply comes back, prints the hop-by-hop path (you → relay → … → node) with the per-hop signal, in the Direct messages panel. A direct neighbour shows "(direct)". | ✅ |
| **Request user info / position / telemetry** | Asks a specific node to send its key, its location, or its telemetry now. The reply arrives like any other packet and updates the node's card. Whether a node answers is up to that node. | ✅ |

### Map tab

| Control | How to use it | Status |
|---|---|---|
| Pins | **Green**: active nodes. **Grey**: heard before, but not lately. **Purple**: nodes from the internet map (meshmap.net). **Amber outline**: repeaters and routers. **Red**: a drone flying right now. A node your radio heard that never sent a location is **not** drawn — it's listed in the **Active · no GPS** panel instead (see below). | ✅ |
| Click a pin | Opens the node's **info card**: identity, hardware, location, signal, telemetry and charts, with **Copy location**, **Google Maps**, **Export track** and **Message** buttons. | ✅ |
| Controls bar (above the map) | A tidy bar across the top of the map: **Fit all**, the time-range dropdown, and the toggles **Internet / Aircraft / Airspace / Names / Trails / Circles**. | ✅ |
| **Active · no GPS** panel | Top-right list of nodes your radio hears that never send a position (many relay, base and muted nodes, or any with GPS off). Click a name to open its card. This keeps the map honest — only real locations get pins. | ✅ |
| **Time range** dropdown | Choose what's on the map: **Live (active in the last hour)**, **Last 2 hours**, **Last 3 hours**, **Last day**, or **All time**. One hour matches how often a healthy node beacons, so quiet nodes clear off while live ones stay. Your choice is remembered. | ✅ |
| **Internet** | Show or hide the purple nodes from meshmap.net. They're fetched every 10 minutes within the radius you set in Settings, and follow wherever you pan the map, so you can look at other areas too. | ✅ |
| **Aircraft** | Planes and helicopters near you, drawn as little plane/helicopter icons pointing the way they're flying, labelled with callsign and altitude when you're zoomed in. Emergencies are red. Click one for its type, registration, speed, distance and, for airline flights, a **ROUTE** panel showing where it departs and arrives; there's a **Show on map** button to jump to it, or follow it on adsb.fi. Updates every 15 seconds while the map is on screen. | ✅ |
| **Airspace** | Outlines airport airspace (Class B, C, D and E surface areas, in blues and purple) and active temporary flight restrictions (red), US/FAA data. Click an outline for its name, altitudes and times. | ✅ |
| **Names** | Show or hide the text labels on every pin, to declutter a busy map. Names are still there on the pins' cards. | ✅ |
| **Trails** | Draw a line through each shown node's past positions, so you can watch a node move. A trail follows the live view — when a node drops off, its trail goes with it. | ✅ |
| **Circles** | Show the location-precision circle around nodes that send a blurred position, so you can see how coarse a position is. | ✅ |
| **Add waypoint here** (right-click the map) | Drop a shared waypoint — a named point everyone on the channel sees. Click a waypoint to delete it. | ✅ |
| **Fit all** | Zooms to fit every pin. | ✅ |
| **+ / − and the slider** | Zoom in and out. The scroll wheel works too. | ✅ |
| Bottom bar: **All / Nodes / Repeaters**, **◀ ▶** | Step through the pins one by one, optionally only repeaters or only regular nodes. Click the name in the bar to open its card. | ✅ |
| **◢ Resize grip** (bottom-right corner of the map) | Drag it to make the map taller, shorter, wider or narrower. The message panels below use whatever space is left. Drag it all the way right for full width; double-click it to go back to the normal size. Your size is remembered. | ✅ |

⚠️ **About positions:** a pin is only as accurate as the location that node sends. Many nodes send a
blurred position on purpose (turn on **Circles** to see how coarse), and internet-map positions are
often blurred by a kilometre or more. Nodes that send no position at all aren't placed on the map —
they're in the **Active · no GPS** list. Your own node shows at the **home location** from Settings
if it has no GPS. If you allow it, the app can estimate that location from your internet connection
instead. It asks first, and the estimate is only town-level, so it can be a few miles off. Type your
exact spot in Settings for a precise pin.

### Drone tab

| Control | How to use it | Status |
|---|---|---|
| Flight path | Each Remote ID ping from your detector adds a point. The orange line is the drone's route, the red marker its latest position, and the blue marker the pilot. Today's flight is loaded automatically when you open the tab. | ✅ |
| Readout | Total pings, the manufacturer and the latest signal strength. | ✅ |
| **Fit path** | Frames the whole flight. | ✅ |
| **Save flight** | Saves `flights/flight-<time>.csv` (time, drone position, RSSI, MAC, manufacturer, pilot position) plus a PNG picture of the map. | ✅ |
| **Clear** | Starts a fresh track. | ✅ |
| **Incident report** | Writes a report of the latest flight and opens it in your browser: start and end, drone ID and maker, every position, the pilot's reported position, closest distance to your home, the detectors that heard it, aircraft conflicts, airspace it entered, and a map picture. Print it or save it as PDF. Saved in the `flights` folder. | ✅ |

### Airspace awareness

| What | How it works | Status |
|---|---|---|
| **Conflict alerts** | Needs *Show aircraft* switched on. When a drone that's flying now is within 3 km (about 2 miles) of an aircraft at or below 3,500 ft, you get a red CONFLICT banner, a line in the Drone panel, a sound and a phone alert (if those are on). Each drone and aircraft pair warns at most once every 5 minutes. | 🧪 |
| **No-fly zone alerts** | When a drone flies inside an active temporary flight restriction that reaches down to drone heights, you get the banner, a sound and a phone alert. Restrictions that start high up (say, 9,000 ft) are ignored. | 🧪 |
| **Controlled airspace notes** | When a drone flies in airspace near an airport where drones need FAA authorization, the Drone panel says so, along with the FAA's maximum altitude for that exact spot (from the UAS Facility Map). | 🧪 |
| **Several detectors** | If two or more detectors hear the same drone, their pings are merged into one track, and the banner and Drone tab show how many heard it. | 🧪 |

⚠️ **Drone altitude:** Mesh-Detect's stock alerts don't include the drone's altitude, so conflicts
are judged by distance and the aircraft's altitude, and "above 400 ft" can't be checked. The
detector does decode altitude, though, so a small firmware change fixes this: add
` ALT:<metres>m AGL:<metres>m SPD:<m/s>m/s ID:<serial>` to the end of its `Drone:` line, and
Central Finite Curve picks the extras up automatically. Older detectors keep working as before.

⚠️ **Other limits:**
Airspace data is for the **United States only**. Aircraft only show where adsb.fi's volunteer
receivers have coverage, and not every aircraft broadcasts its position. Routes are a callsign's
usual route, not a filed flight plan, and only exist for airline flights. Treat all of this as
awareness, never as an official airspace or safety tool.

To get alerts at all, your Remote ID detector needs to be powered on and on the same region,
preset and channel as your radio (by default a channel called **DroneAlert**).

### Message panels

| Panel | What goes in it | Status |
|---|---|---|
| **Direct messages** | Private messages between you and other nodes, plus delivery reports (✓ delivered, ✗ not delivered), traceroute results and reactions. | ✅ |
| **Drone detect** | Drone alerts in a compact form: maker, MAC, signal, and the drone and pilot positions. | ✅ |
| **Channel traffic** | Every public message on the channels your radio is on, with the channel name. | ✅ |
| Names in chat | **Click a sender's or recipient's name** to open that node's card. | ✅ |
| Emoji | Shown large so they read at a glance; hover one to see what it is. | ✅ |
| Quick-chat buttons + **🔔 Bell** | One-tap canned messages sit above the send bar, along with a **Bell** that sends an alert to buzz other nodes. | ✅ |
| Drag the gaps | Resize the panels. | ✅ |
| **Open in window ↗** | Pops a panel into its own window that keeps updating live. Each window has its own send bar: a recipient picker for direct messages, a channel picker for channel traffic, and **Show on map** plus sending on the drone channel for drone alerts. **Clear all** is there too. | ✅ |
| **Right-click a message** | **React** with a tapback (👍 👎 ❤️ 😂 ‼️ ❓ 👀 🔥), **Reply to [name]** (points the send bar at the sender), **Resend** (re-send one that failed), **Delete this message** (gone for good), **Archive this message**, **Archive whole conversation with [name]**, or **Open [name]'s card**. Archiving only hides from the panels — messages stay in the archive; deleting is permanent. | ✅ |
| **Clear** (above the panels) | Empties the panels. Your messages stay in the archive. | ✅ |
| **Archive** (above the panels) | Opens the chat archive (see below). | ✅ |

⚠️ **What you can't see:** your radio relays plenty of messages it can't read: other people's private
messages, and channels you don't have the key for. That's how Meshtastic's encryption is meant to
work, so the Channel traffic panel only shows what your radio can decrypt.

### Sending messages

| How | Steps | Status |
|---|---|---|
| Send bar (bottom) | Pick **Everyone** or a node from the dropdown, type, and press Enter or **Send**. A hint next to it names the channel **Everyone** actually reaches (e.g. **LongFast**). The dropdown lists every node on the map, with the ones your radio knows at the top and internet-map nodes marked *(internet)*. | ✅ |
| Quick-chat / Bell | Tap a canned-message button, or **🔔 Bell** to send an alert. | ✅ |
| From a node card | Click a pin, then **Message**. A small chat opens on the card with your conversation so far, a box to type in, and delivery reports. | ✅ |
| From a pop-out window | Use the send bar at the bottom of the window. | ✅ |
| React | Right-click a message → pick an emoji. | ✅ |

⚠️ **"Your radio doesn't have this node's encryption key yet."** Meshtastic encrypts direct messages
end to end, so your radio needs the other node's public key first. Nobody has to accept anything:
every radio announces its key now and then, and yours saves the ones it hears. If it hasn't heard a
node yet (common for internet-map nodes, which may be out of radio range), Central Finite Curve
asks that node for its key. If the node can hear you, the key arrives within a minute or so and you
can send again. If it never arrives, the node is out of range. You can still reach it with a public
message to Everyone.

### Chat archive

| Control | How to use it | Status |
|---|---|---|
| **Archive** button | Opens a window where you can search and scroll back through old messages. | ✅ |
| Search box | Finds messages by text, sender or recipient. Press Enter or **Search**. | ✅ |
| Type filter | All messages, Direct messages, Drone detect or Channel traffic. | ✅ |
| Time filter | Today, Last 7 days, Last 30 days or Everything. Shows the newest 3,000 matches. | ✅ |
| **Clear archive** | Permanently deletes every saved message after asking first. This can't be undone. | ✅ |
| How long it keeps messages | **Settings → Keep chat archive**: 1 week, 1 month, 3 months (default), 1 year or Forever. "Forever" still stops at 100,000 messages so the file can't grow without limit. Old messages are cleared out once a day. | ✅ |

### Settings (⚙)

| Setting | What it does | Status |
|---|---|---|
| **Connect by** | USB cable, Wi-Fi, or **Bluetooth**. | ✅ USB / ⚠️ Wi-Fi less tested / ✅ Bluetooth |
| **USB port (or auto)** | Your radio's COM port, or `auto`. If the port changes, it only switches to a radio with the same node ID, so it never grabs someone else's device. | ✅ |
| **Wi-Fi IP address** | For radios connected over the network. | ⚠️ |
| **Bluetooth radio + Scan** | When Connect by is Bluetooth: click **Scan** to list nearby radios and pick yours, or leave it blank for the nearest. First-time pairing uses the Meshtastic PIN shown on the radio (or the fixed PIN if you've set one). | ✅ |
| **Sound on new message** | Plays a sound when a message arrives (at most one every 3 seconds). | ✅ |
| **Play sound on** | Pick a speaker or headset. | ✅ |
| **Alert sound** | Choose a sound; it plays a preview when you pick one. | ✅ |
| **Active = heard in last (min)** | How recent a node must be to count as active (default 180). | ✅ |
| **Map style** | Dark, Street or Satellite. | ✅ |
| **Online nodes within (km)** | Radius for internet-map nodes around you. | ✅ |
| **Aircraft: at least (nautical mi)** | How far out to show aircraft (default 50, up to 250). | ✅ |
| **Home location** | Where your node sits on the map if it has no GPS. Paste "lat, lon" straight from Google Maps. It stays on your PC and is never sent over the mesh. Tick **Estimate from internet (IP)** to let the app place it from your internet connection instead (one request to ipinfo.io, which sees your public IP; town-level accuracy). A location you type always wins. | ✅ |
| **Transient tracking** | How often it checks for nodes passing through: Off, Light (3 min, default), Active (1 min) or Real-time (20 s). These checks only reach radios right next to you and are never relayed, so they don't add traffic to the wider mesh. | ✅ |
| **Keep chat archive** | How long messages are kept (see Chat archive). | ✅ |
| **Phone alerts: topic** | Your ntfy topic or link; **New private topic** makes a random one. Blank turns phone alerts off. | ✅ |
| **Phone alerts: Send to phone** | Drone alerts only, drone alerts + direct messages, or every message. | ✅ |
| **Phone alerts: Send test** | Sends a test notification so you know it works. | ✅ |
| **Window: Full screen** | Go full screen now, and/or **Start in full screen every launch** (off by default). | ✅ |
| **What's new** | Shows the release notes for the version you're on. | ✅ |
| **Updates** | Shows the version you're on, a button to **check for updates** (or **download & install** when one's waiting), and a switch to check automatically (once a day). | ✅ |
| **Send feedback…** (bottom left) | Opens the feedback form (see Feedback below). | ✅ |

Radio name, region, modem preset and channel management live under the **📡** button in the top bar
(see [Radio settings and channels](#radio-settings-and-channels-)).

### System tray

| Item | What it does | Status |
|---|---|---|
| Tray icon | Its colour shows the connection status, it gets a marker when there are unread messages, and hovering over it shows the status and how many are new. Closing the window only hides it to the tray. | ✅ |
| **Show / hide**, **Pause / resume**, **Settings**, **Clear messages** | Same as the buttons in the window. | ✅ |
| **What's new** | Shows the release notes for this version. | ✅ |
| **Check for updates** | Looks for a newer version and, if there's one, offers to download and install it. | ✅ |
| **Send feedback** | Opens the feedback form. | ✅ |
| **Quit Central Finite Curve** | The only way to close it completely. | ✅ |

### Behind the scenes

| What | Status |
|---|---|
| Only one copy runs at a time; opening it again just brings the window forward. | ✅ |
| Reconnects by itself when the radio is unplugged and plugged back in. | ✅ |
| Sets your radio's clock from your PC when it connects (and every 6 hours), so radios without GPS keep correct times. | ✅ |
| Moves the window back on screen if it was left on a monitor that's no longer plugged in. | ✅ |
| Keeps itself up to date: checks GitHub once a day, downloads new versions in the background and asks before installing, with the release notes (turn it off in Settings). | ✅ |
| Stores your settings, history and messages in your user folder, so updating the app never wipes them. | ✅ |
| Writes an error log to `mesh_widget.log` (kept small) to help track down problems. | ✅ |
| **Demo mode:** start it with `--demo` (for example `CentralFiniteCurve.exe --demo`, or `python mesh_widget.pyw --demo`) for a pretend mesh full of tricky nodes, without touching your radio. | ✅ |
| Phone alerts through ntfy (see below). | ✅ |
| macOS. | 🚧 Source only, never tested |

## Phone alerts with ntfy

Central Finite Curve can send alerts to your phone through [ntfy](https://ntfy.sh), a free
push-notification service. There's no account to make: you pick a private "topic" name, subscribe
to it on your phone, and tell Central Finite Curve to post to it.

**Setting it up (about two minutes):**

1. **Install the ntfy app** on your phone (iPhone App Store or Google Play).
2. In Central Finite Curve, open **Settings (⚙) → Phone alerts** and click **New private topic**.
   It fills in a long, random topic name, something like `https://ntfy.sh/cfc-k7m2q9xw4hpr3tna`.
   Anyone who knows the name can read your alerts, so treat it like a password. You can also type
   your own topic name, or a link to your own ntfy server.
3. In the ntfy app, tap **+** and enter the same topic name (the part after `ntfy.sh/`). Leave the
   server as `ntfy.sh` unless you run your own.
4. Back in Settings, click **Send test**. Your phone should buzz within a few seconds. If it says
   "Didn't send", check your internet connection and the topic name.
5. Choose what to send under **Send to phone**, then click **Save**.

**What gets sent (Send to phone):**

| Choice | You'll get |
|---|---|
| **Drone alerts only** (default) | Every drone alert from your detector, marked urgent. |
| **Drone alerts + direct messages** | The above, plus private messages sent to you. |
| **Every message received** | The above, plus every public channel message. Can be chatty on a busy mesh. |

While a drone is about, alerts come thick and fast, so they're bundled together: you'll get at
most one notification every 30 seconds, like "3 drone alerts" or "1 drone alert + 2 messages",
listing the first five. That keeps you well inside ntfy.sh's free daily limit. Drone alerts arrive
as high priority; ordinary messages as normal priority.

**To turn it off,** clear the topic box in Settings and click Save.

**Troubleshooting:** if alerts show up in the widget but never on your phone, look in
`mesh_widget.log` for a "Phone push failed" line; it says why. Your drone channel needs to be called
**DroneAlert** for drone alerts to be recognised. If yours has another name, quit the app and add
`"push_channel": "YourChannelName",` to `config.json` (installed version:
`%LOCALAPPDATA%\Central Finite Curve\config.json`).

**Privacy:** alerts travel over the internet to the ntfy server, and drone alerts include the
drone's and pilot's coordinates. Keep your topic name to yourself. It's saved only in `config.json`
on your PC, which is never uploaded to this repository.

## Feedback

Found a bug, got an idea, or just want to say it worked? Open **Send feedback** from the tray menu
or from the bottom of Settings.

1. Pick what it is (something's broken, an idea, or "it worked!"), give it a short title, and say
   what happened.
2. The form adds the useful details for you: app version, Windows version, radio model and
   firmware, and how you're connected. There's a preview, so you see exactly what will be shared.
3. If something broke, you can tick the box to include the last 40 lines of the error log. Names,
   node IDs, coordinates, MAC addresses and links are removed before you ever see it.
4. Click **Open on GitHub**. Your browser opens a new issue with everything filled in; check it over
   and click **Submit**. Nothing is sent from the app itself.

No GitHub account? Click **Copy report** and send it however suits you.

## Is this a fork?

No. Central Finite Curve is an original, standalone project, not a fork of anything. It is designed
to work alongside third-party detector hardware (see Credits), but it shares no code with it.

## Credits

The full list is in [CREDITS.md](CREDITS.md). In short, Central Finite Curve is built on the
**Meshtastic** project and the wider open-source Python ecosystem (tkintermapview, Pillow, requests,
sounddevice, pystray, qrcode and PyPubSub), with map tiles from **OpenStreetMap** contributors and
**Esri**, manufacturer data from the **IEEE** OUI registry, and mesh node data from **meshmap.net**.
It is designed to pair with Colonel Panic's **Mesh-Detect** drone detector. Thank you to everyone
whose work it builds on.

## License

**GPL-3.0-or-later.** Copyright © 2026 DaGromflomite.

Central Finite Curve depends on the Meshtastic Python library, which is GPL-3.0, so Central Finite
Curve is GPL-3.0 as well. That keeps it free and open for good: anyone may use, modify and share it,
but forks and derivatives must stay open source under the GPL and must keep this attribution to the
original author. See [LICENSE](LICENSE) for the full text.

## Known issues

- Direct messages to a node your radio has never heard won't go through until that node answers
  the key request (see Messaging above). Nodes that are out of range will never answer.
- Bluetooth: connecting over BLE can be slow the first time, and disconnecting can lag — the window
  stays responsive, but give a Bluetooth reconnect a moment.
- The map uses online tiles, so keep the providers' terms in mind, along with your data plan on
  cellular connections.
- Airspace, conflict and no-fly-zone awareness is US-only and depends on real drone-near-aircraft or
  drone-in-zone events that are hard to validate often — treat it as awareness, not an official tool.
- Tray and sound behaviour varies a little between operating systems.
- macOS is experimental — it has not been launched on a Mac. Treat the macOS source as an untested
  backup, not a working build.
