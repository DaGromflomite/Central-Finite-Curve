# Changelog

## 1.0.0 — 2026-12-15

**First stable release.** After weeks of daily use on real radios, Central Finite Curve is now a
complete day-to-day Meshtastic client *and* a live drone / airspace awareness tool — so it's leaving
beta. If you're coming from an earlier beta, this bundles everything below.

- **A full Meshtastic client.** Set up your radio from the app (📡): node name, **region**, **modem
  preset**; and manage channels — add/edit/delete/disable, encryption, mute, position precision,
  MQTT, **share as a link + QR code** or **import** one. The primary channel and the **Everyone**
  target are labelled by your preset (e.g. **LongFast**), so you always know which mesh you're on.
- **Messaging, done properly.** Direct and channel messages with delivery reports and **resend**;
  **emoji reactions** (tapbacks); **quick-chat** buttons and an alert **🔔 Bell**; emoji shown large
  with a hover label; and **clickable node names** that open the node's card.
- **Know your mesh.** **Trace route** to any node with the hop path and per-hop signal; request a
  node's user info/key, position or telemetry; **favorite / ignore / remove** nodes; **shared
  waypoints** on the map; telemetry on node cards (battery, voltage, air quality, power, mesh stats)
  with **sparkline charts**, and **export a node's track to GPX/CSV**.
- **A live map.** Nodes drop off about an hour after their last transmission; no-GPS nodes are
  listed (**Active · no GPS**) rather than faked onto the map; **movement trails** and location
  **circles**; internet nodes that follow where you pan; aircraft (ADS-B) and US airspace layers.
- **Drone Remote ID tracking.** Flight path, pilot marker, manufacturer from the MAC, conflict and
  no-fly-zone awareness, and a printable incident report.
- **Keeps itself up to date**, shows release notes when it updates, and has hover tooltips on every
  icon. Light on the PC (~100 MB, well under 1% CPU). Windows installer; macOS experimental.

## 0.8.0-beta — 2026-12-15

This release closes the gap with the official Meshtastic apps for everyday use — you can now set up
your radio, manage channels, and do the things the phone app does, all from the widget.

- **"LongFast" is now named everywhere it matters.** The primary channel and the "Everyone" send
  target are labelled with your radio's modem preset (e.g. **LongFast**, the public default channel),
  so you can see at a glance which mesh a broadcast reaches. Your own node card now also shows your
  region and preset.
- **New: Radio settings (📡 button).** Set your node's long/short name, **region**, and **modem
  preset** right from the widget — so you can get onto LongFast / the public mesh without the phone.
- **New: channel management.** Add, edit, delete and disable channels; set each channel's key
  (none / default / AES128 / AES256 / custom), mute, position precision and MQTT up/downlink; and
  **share your whole channel set as a URL + QR code**, or **import** one someone sends you.
- **New: emoji reactions.** Right-click any message to react with a tapback (👍 ❤️ 😂 …).
- **Easier-to-read chat.** Emoji in messages are now shown larger so they're clear at a glance, and
  hovering any emoji pops up a small label naming it (👍 "Thumbs up", 🔥 "Fire", …).
- **Click a node's name in chat to open its card.** Sender and recipient names in the message panels
  are now clickable (underlined) — one click opens that node's card, with its info, charts and a
  Message button.
- **Hover hints on the toolbar.** Hovering a toolbar icon now shows a floating tooltip naming what it
  does, so you don't have to guess what each button is.
- **New: traceroute and on-demand requests.** Right-click a node to trace the route to it (with the
  hop path), request its user info/key, position, or telemetry, or **favorite / ignore / remove** it.
- **New: quick-chat buttons and a bell.** One-tap canned messages and an alert "bell" sit above the
  message box.
- **New: shared waypoints.** Right-click the map to drop a waypoint everyone on the channel sees;
  click a waypoint to delete it.
- **New: resend** a message that failed to deliver (right-click your message ▸ Resend).
- **New: location-precision circles** can be toggled on the map ("Circles"), now for radio nodes too.
- **New: more telemetry.** Node cards show air-quality (PM/CO₂), power-sensor and mesh-stats values
  when a node sends them, plus **sparkline charts** of battery, voltage, channel use and temperature
  over the session, and you can **export a node's track to GPX or CSV**.

## 0.7.0-beta — 2026-12-12

- **The map is now a live view.** It shows nodes that are currently transmitting plus
  internet-registered nodes, and a node drops off an hour after its last transmission. One hour
  matches how often a Meshtastic node broadcasts its position by default, so a node that has really
  gone quiet clears off while a healthy one stays. Set the window from the map's "Show" list:
  **Live (last hour) · Last 2 hours · Last 3 hours · Last day · All time**.
- **Nodes with no location are listed, not faked.** A node that never sends a position (many relay,
  base and muted nodes, or any node with GPS turned off) used to get a hollow pin placed near you.
  Those are gone — such nodes now appear in a small **"Active · no GPS"** list at the top-right of
  the map (click a name to open its card), so the map only ever shows pins at real locations.
- **New: movement trails.** Turn on "Trails" in the map toolbar to draw a line through each node's
  past positions, so you can watch a node move — the same idea as the drone flight path. Trails
  follow the live view: when a node drops off, its trail goes with it.
- **A node is plotted the instant it sends a GPS fix.** Its location is read straight from the
  position packet as it arrives (and its pin moves as new fixes come in), instead of waiting for the
  next scan of the radio's node database.

## 0.6.8-beta — 2026-11-26

- **Fixed: nodes with no location were drawn miles away from you.** Nodes that never send a
  location get a hollow pin near you. That pin was placed a fixed number of screen pixels away, so
  zoomed out it ended up several miles off. It now always stays within about 150 m of you.
- **New: estimate your location from your internet connection when your node has no GPS.** The
  first time it's needed, the app asks first. Say yes and your node is placed at a rough location
  from your internet provider (town level, can be a few miles off). Say no and nothing is sent.
  Turn it on or off any time in Settings ▸ Home location. A location you type there always wins.

## 0.6.7-beta — 2026-11-22

- **Fixed: clicking "Yes" to install an update showed a "Windows cannot find" error and nothing
  installed.** This affected the automatic updater in 0.6.3 to 0.6.6. Updates now install in the
  background and the app reopens by itself. If you're on one of those versions, download this
  installer by hand once; from then on updates install themselves.
- Updates now install fully hidden (no installer window), then the app reopens where it was.
- Fixed a harmless error logged when the radio connected just as the app was quitting.

## 0.6.6-beta — 2026-11-22

- **New: resize the map by dragging its corner.** A small ◢ grip sits at the bottom-right corner of
  the map area. Drag it to make the map taller, shorter, wider or narrower; the message panels take
  whatever space is left. Drag it all the way right for full width, or double-click it to reset.
  Your size is remembered between launches.
- **Fixed: internet nodes vanished for up to 10 minutes after Clear history.** Clearing history also
  cleared the purple internet nodes, and they only came back on the next 10-minute refresh. They're
  now fetched again straight away.
- **Fixed: a radio that stops answering could lock up its USB port.** If the radio didn't respond
  when connecting, the port could stay held so retries failed and Quit hung. Failed connections now
  always let go of the port, Quit never waits on a stuck radio, and the status names the port
  actually being tried.

## 0.6.5-beta — 2026-11-16

- **Fixed: Clear history now actually clears the History tab.** Before, it cleared the map, but the
  History list filled straight back up with every node your radio still remembered. Now a node only
  comes back once it's actually heard again after you clear.
- **Fixed: Clear history works with no radio connected.** The list on screen was only redrawn when
  the radio sent an update, so with nothing connected the old nodes stayed visible after clearing.

## 0.6.4-beta — 2026-11-15

- **Update checks are once a day again.** 0.6.3 checked at every start and every 3 hours, which
  was more often than needed. It now checks at most once a day, whether the app is restarted or left
  running. When it finds an update, it still downloads it in the background and asks once before
  installing.

## 0.6.3-beta — 2026-11-15

Updates now take care of themselves.

- **Automatic updates download by themselves.** The app checks for a new version. When it finds one, it downloads it in the background and
  asks once: install now? Say yes and the app closes for a few seconds, installs quietly, and reopens
  by itself. Say later and it's ready to go from Settings ▸ Updates or the tray menu.
- **One-click download link.** The README now has a direct link that always gets the newest
  installer.

## 0.6.2-beta — 2026-11-15

A small one: the **Clear history** button is now where you'd actually look for it.

- **Clear history… moved to the History tab.** It's a red button in a bar across the top of the tab,
  above the list. It used to be tucked away on the Map tab's toolbar in dim grey, where it was easy to
  miss. It works the same as before: it asks first, keeps your own node and any you've starred with
  **Keep on clear**, and can also wipe the radio's own node memory.

## 0.6.1-beta — 2026-11-12

First beta — a big usability + connectivity update, plus a new look. The headline: **the app updates
itself**, checking GitHub for new versions and downloading and installing them for you (Settings ▸
Updates, or the tray menu).

Also fixes a data-persistence bug: the installed app now keeps your settings, history and messages
in your user folder (`%LOCALAPPDATA%`), so **they survive updates** instead of being replaced each time.

- **Bluetooth (BLE) connection.** You can now connect to a Meshtastic radio wirelessly over
  Bluetooth instead of a USB cable or Wi-Fi. In *Settings ▸ Connect by* choose **Bluetooth**, click
  **Scan** to find nearby radios (power the radio on and unpair it from phones first), pick one and
  Save. Leave the address blank to use the nearest radio.
- **Automatic updates.** Central Finite Curve checks GitHub for a newer release about once a day
  (toggle in *Settings ▸ Updates*) and tells you when one is out. Click **Download & install update**
  in Settings or the tray menu and it fetches the installer and runs it for you. From a source
  checkout it just opens the releases page.
- **Full-screen mode.** A ⛶ button in the top bar, **F11** to toggle and **Esc** to leave. In
  *Settings ▸ Window* you can also turn on **Start in full screen every launch** (off by default).
- **A modern look.** The window now carries the logo and name across the top, flat themed controls,
  roomier lists, pill tabs and slim scrollbars — and the pop-out windows (node and aircraft cards,
  Settings, Feedback, the chat archive) now **slide in from the right edge** of the window instead of
  opening as separate windows that appear wherever.
- **Tidied Map controls.** The layer toggles (Internet, Aircraft, Airspace, Names), the view filter,
  Fit all and Clear history now live in a clean bar **above the map** instead of floating on top of it;
  the zoom slider and node stepper stay as light overlays on the map itself.
- **Clearer flight routes.** The aircraft card now shows a **ROUTE** section with **Departs** and
  **Arrives** airports (code + city), plus any mid-route stop. A scheduled route is shown even when the
  aircraft looks slightly off it (flagged rather than hidden); private / GA flights say so plainly.
- **The Active list drops stale nodes.** A node you haven't heard from within the Active window (and
  nodes with no timestamp at all) now leave the Active tab for History and the map, so Active only
  shows what's genuinely current. Right-click any node to **Keep on clear (location test)** — kept
  nodes are marked ★ and survive a history clear.
- **Clear history, your way.** *Clear history…* on the Map tab now keeps your own node and any you've
  marked for the location test, and offers to also reset the radio's own node database
  (reset-nodedb) so cleared nodes don't repopulate on the next sync.
- **Channel traffic: reply and delete.** Right-click a message to **Reply** straight to whoever sent
  it (it resolves the sender and points the message bar at them) or **Delete** it for good — a deleted
  message never shows again, in the panels or the archive.
- **Jump to an aircraft.** The aircraft card has a **Show on map** button that recenters the map on
  that plane.
- **Internet nodes follow the map.** Purple internet-map nodes now load around wherever you pan the
  map, not just near home, so you can explore other areas' nodes. Radius in Settings.

## 0.5.0-alpha — 2026-11-08

Central Finite Curve becomes an airspace-awareness tool: drones, aircraft and no-fly zones together.

- **Aircraft on the map.** Tick *Show aircraft (adsb.fi)* on the Map tab to see planes and
  helicopters near you as arrows pointing the way they're flying, with callsign and altitude.
  Click one for its type, registration, speed, heading, squawk and distance, or to follow it on
  adsb.fi. Emergencies (squawk 7500/7600/7700) show in red. It only downloads while a map is on
  screen, every 15 seconds, and backs off if adsb.fi is busy. Radius in Settings.
- **Drone / aircraft conflict alerts.** When a drone that's flying now is within 3 km of an aircraft
  at or below 3,500 ft (a medical helicopter, a crop duster, a plane on approach), you get a red
  CONFLICT banner, a line in the Drone panel, a sound, and a phone alert if those are on. Each
  drone/aircraft pair warns at most once every 5 minutes.
- **Airspace and no-fly zones (US).** Tick *Show airspace & no-fly zones (FAA, US)* to outline airport
  airspace (Class B, C, D and E surface areas) and active temporary flight restrictions (red), from
  the FAA's own open data. Click an outline for details. A drone flying inside a no-fly zone raises
  the banner and a phone alert; a drone in controlled airspace near an airport is noted in the
  Drone panel, along with the FAA's maximum altitude for that spot. Zones are downloaded about once
  a day and kept on disk; the restriction list is checked every 30 minutes.
- **Where airline flights are going.** The aircraft card shows the flight's usual route (for example
  ORD Chicago → BOS Boston), looked up once per callsign from the free VRS route database, and only
  when the plane is actually somewhere between those two airports. Private planes have no route.
- **Drone altitude, when the detector sends it.** If a detector adds `ALT:` (above sea level),
  `AGL:` (above the ground), `SPD:` and `ID:` (the Remote ID serial) to its alerts, Central Finite
  Curve uses them: the banner shows the height, drones above 400 ft are flagged, conflicts compare
  altitudes, and the incident report gets a height column and the serial. Older detectors keep
  working exactly as before. (Mesh-Detect's stock firmware decodes these already but doesn't put
  them in its mesh messages yet; see the README.)
- **Several detectors work as one.** When more than one detector hears the same drone, the pings
  are merged into one track instead of doubling up, and the banner and Drone tab show how many
  detectors heard it.
- **Live drones on the main map.** Drones in the air right now show as red pins on the Map tab too,
  next to aircraft and nodes.
- **Incident report.** *Incident report* on the Drone tab writes a clean report of the latest
  flight: when it started and ended, the drone's ID and maker, every position, the pilot's
  reported position, how close it came to your home, which detectors heard it, any aircraft
  conflicts and airspace it entered, and a map picture. It opens in your browser, ready to print or
  save as PDF for the police or the FAA.

## 0.4.0-alpha — 2026-11-07

- **Phone alerts are now set up in Settings.** A new *Phone alerts (ntfy)* section has a topic box,
  a **New private topic** button that makes a long random topic for you, and a **Send test**
  button that tells you straight away whether it worked. No more editing `config.json` by hand.
- **Choose what reaches your phone:** drone alerts only (the default, as before), drone alerts plus
  direct messages, or every message received. Bursts are still bundled into at most one
  notification every 30 seconds. Drone alerts are sent as high priority, other messages as normal.
- **Send feedback.** A feedback form (tray menu, or the bottom of Settings) builds a GitHub issue
  with the app version, Windows version, radio model and firmware filled in, and an optional
  cleaned-up excerpt of the error log (names, node IDs, coordinates, MAC addresses and links
  removed). It opens in your browser for you to check and submit; nothing is sent from the app.
  **Copy report** is there for people without a GitHub account.

## 0.3.0-alpha — 2026-11-07

Messaging, drone alerts and the map, reworked.

- **Message any node on the map.** Every node card (click a pin, or the name in the bar under the
  map) has a **Message** button. It opens a message panel on the card itself: your conversation with
  that node, a box to type in, and delivery reports. The main **Message to** list follows the card. The
  list holds every node on the map: nodes your radio knows (newest first), then nodes heard before,
  then internet-map nodes marked *(internet)*. The chosen recipient stays put through refreshes.
- **Missing encryption keys are handled.** Firmware 2.5+ refuses a direct message
  (`PKI_SEND_FAIL_PUBLIC_KEY`) until your radio has the other node's public key. The widget now says
  so in plain words and asks that node for its node info (which carries the key), at most once a
  minute per node. Opening a card's message panel asks up front if the key is missing.
- **Three message panels.** Direct messages, Drone detect (a compact drone/pilot position list) and
  Channel traffic (every public message on the channels your radio shares). Drag the gaps to resize.
  **Open in window ↗** pops any panel into its own window that keeps updating, with the right send
  controls: a recipient picker for direct messages, a channel picker for channel traffic, and
  *Show on map* plus sending on the drone channel for Drone detect.
- **Red DRONE DETECTED banner** under the top buttons when a drone alert comes in: the maker (from the
  MAC), the MAC, RSSI and a ping count, plus *Show on map* and *Dismiss*. It hides itself 5 minutes
  after the last ping.
- **Chat archive.** The **Archive** button (next to Clear) opens a searchable, scrollable window of
  old messages, filtered by type (direct, drone, channel) and time (today, 7 days, 30 days,
  everything), with **Clear archive** to delete it all. *Settings → Keep chat archive* sets how long
  messages are kept: 1 week, 1 month, 3 months (the default), 1 year or forever, with a hard cap of
  100,000 messages. **Clear** now only empties the panels; the messages stay in the archive.
  **Right-click** any message to archive that message, or the whole conversation with that node, out
  of the panels. New messages from that node still show. The archive costs nothing while it's closed:
  the file is only read when you search, and it's trimmed once a day.
- **Map: choose which nodes to show.** A dropdown on the map: *Nodes currently active*, *active in the
  last hour / day / month*, or *All recorded nodes*. "Currently active" removes the grey pins.
  The old "Online: on/off" button is now a checkbox, **Show internet-map nodes (purple)**.
  **Clear map history** removes recorded nodes, and keeps a backup.

## 0.2.0-alpha — 2026-11-07

- **Search is now a real mesh discovery, not just a hub ping.** Alongside nudging the nodes the
  radio already knows, Search now **broadcasts a node-info request** (`^all`) on your primary and
  drone channels, so **any node in range announces itself** — including one the hub has forgotten
  or never saw. Previously it could only re-ping nodes already in the node database (your hubs), so
  a quiet or dropped node (like the drone detector) couldn't be found. Targeted nudges to the drone
  node are still sent.
- **Background auto-discovery — the widget now actively tracks transient nodes.** On a timer it
  sends a **DIRECT (0-hop) node-info request**, so a node that passes into range — even a silent one
  — is prompted to check in without anyone clicking Search. Because every background request is
  **0-hop, it only touches your local airspace and is never relayed into the wider mesh**, so it's
  safe to run continuously. Short-lived daemon thread (no polling loop); measured CPU impact ≈ 0%.
- **Tracking cadence setting** (*Settings → "Transient tracking"*). Default **Light — 3 min** keeps
  the widget feather-light; choose **Active — 1 min** or **Real-time — 20 s** for near-live tracking
  (still 0-hop / local-only), or **Off**. The interval is floored at 20 s so a config can never
  hammer the air. The **manual Search** button stays the thorough option (pings known nodes + a
  2-hop broadcast).

## 0.1.0-alpha — 2026-11-01
First public alpha by DaGromflomite.

- Live Meshtastic node dashboard — Active / History tables and a Map, with a memory- and
  data-friendly tile engine that sleeps when off-screen.
- **Drone tab** — live Remote ID flight-path tracking: drone path, pilot marker, and the drone's
  **manufacturer resolved from its MAC (IEEE OUI)**. **Save flight** exports a CSV of every ping
  plus a PNG snapshot of the map.
- **Search** — pings quiet nodes (and the drone detector) so they re-announce immediately.
- Optional phone push via ntfy; messages with delivery reports; system-tray; single-instance.
- **Windows:** tested platform; prebuilt installer + portable zip provided.
- **macOS:** cross-platform code is in place (guarded Windows-only APIs; OS-aware default sound),
  but it is **completely untested — never launched on a Mac**. Published as a pre-alpha source
  backup only; no prebuilt macOS app yet.
- GPL-3.0; bundled IEEE OUI table for offline manufacturer lookups.

Known issues: two heavy GUI timing tests are flaky and under investigation; macOS is untested and
has no prebuilt app (source-only, pre-alpha backup).
