# micro:bit → cables bridge

Connects a micro:bit over Bluetooth LE and sends its data to cables.gl
**standalone**, TouchDesigner, or another WebSocket/OSC application.

Choose **WebSocket** (the default) or **OSC** in the app's Output selector.
WebSocket exposes the data on `ws://localhost:8080`. Because the port is the same on every machine,
**one patch file works on every student's laptop with no editing.**

In WebSocket mode, data flows both ways: micro:bit sensors into the patch, and
messages from the patch back to the micro:bit. OSC mode sends numeric sensor
data over UDP to an editable destination, initially `127.0.0.1:9000`.

```
micro:bit  ──BLE UART──▶  this app  ──ws://localhost:8080──▶  cables standalone
           ◀───────────────────────────────────────────────
                                  └─OSC / UDP───────────▶  TouchDesigner / others
```

---

## Student setup

**1. Flash the micro:bit.** Open [makecode.microbit.org](https://makecode.microbit.org),
new project, switch the editor to JavaScript, paste in
[`microbit/starter.js`](microbit/starter.js). Then, before downloading, open
**Project Settings** (gear icon) and:

- add the **Bluetooth** extension, and
- turn on **"No Pairing Required: Anyone can connect via Bluetooth"**.

That second setting is not optional. Skip it and you land in Windows pairing
dialogs, which is where classroom time goes to die.

**2. Run the bridge.** Choose **WebSocket** for cables or **OSC** for TouchDesigner.
WebSocket shows `listening` when its server is ready. OSC shows `ready to send`
until the board sends numeric data. Your output selection and OSC destination
are saved for the next launch.

On **64-bit Linux (x86-64)**, download the `.AppImage` from
[GitHub Releases](https://github.com/hectorC/MicroBitWebSocketBridge/releases)
when available, or build it using the instructions below. Make the downloaded
file executable in your file manager, then open it. Run the following in the folder containing the file,
using the version you downloaded:

```bash
app=microbit-cables-bridge-0.3.2-linux-x86_64.AppImage
chmod +x "$app"
"./$app"
```

If the system cannot mount the AppImage with FUSE, add
`--appimage-extract-and-run` to the launch command. Turn on Bluetooth in
your system settings before clicking **Connect**.

**3. Connect.** Click **Connect** and pick your micro:bit from the list. Devices
are named `BBC micro:bit [vatav]`.

**Those five letters are how you find yours in a room of 30.** The board scrolls
its own name across the display when it starts up, and again whenever you press
**button A** while it isn't connected — so nobody has to remember it or catch it
first time. The name is fixed per board: it's derived from the serial number and
can't be changed, so students keeping the same micro:bit all term will learn it.

**4. Open the receiving application.** In WebSocket mode, the app's *patches connected*
counter goes to 1 when cables attaches. For OSC, follow the TouchDesigner steps below.

The micro:bit shows a tick when connected and a cross when it drops.

---

## Wiring it up in cables

Select **WebSocket** output in the bridge.

Add an **`Ops.Net.WebSocket.WebSocket_v2`** op and set its URL to:

```
ws://localhost:8080
```

Useful ports on that op:

| Port | Use |
| --- | --- |
| `Result` | the parsed message as an object — this is the one you want |
| `Raw Data` | the same thing as a string, handy while debugging |
| `Received Data` | trigger, fires once per micro:bit frame |
| `Connected` | wire this to something visible so students can see the link is live |

Each message looks like this:

```json
{ "raw": "24,-112,-1032,0,1,148", "values": [24, -112, -1032, 0, 1, 148], "t": 1753000000000 }
```

`values` is the incoming line split on commas and converted to numbers, so with
the starter program you get `values[0]` = accel X, `[1]` = Y, `[2]` = Z,
`[3]` = button A, `[4]` = button B, `[5]` = light level. Anything that isn't a
number becomes `null` rather than breaking the frame. Use cables' object/array
accessor ops to pull fields off `Result`.

Students who change what the micro:bit sends just get a different `values`
array — no change needed here or in the bridge.

### Sending back to the micro:bit

Feed the `Connection` output of `WebSocket_v2` into an
**`Ops.Net.WebSocket.WebSocketSend`** op and send:

```json
{ "tx": "5" }
```

A bare string works too. The starter program draws a number it receives as a bar
graph on the LED display, scaled 0–100. Anything non-numeric scrolls as text.

Writes are deliberately rate-limited to ~20/sec and chunked to 20 bytes, because
the UART characteristic will not take frame-rate traffic and flooding it drops
the connection. If you send faster than that, the oldest queued messages are
discarded rather than backing up.

---

## OSC output / TouchDesigner

The same micro:bit starter program works with either output. No re-flashing is
needed when switching between WebSocket and OSC.

1. In the bridge, choose **OSC** in the Output selector.
2. For TouchDesigner on the same computer, keep the destination at `127.0.0.1`
   and the UDP port at `9000`. Click **Apply** after editing the destination.
3. In TouchDesigner, add an **OSC In CHOP**, choose **Messaging (UDP)**, set
   **Network Port** to `9000` (or the port you chose), and turn **Active** on.
4. Connect the micro:bit in the bridge. Numeric readings appear as CHOP channels.
   Use a Select CHOP to select readings and a Math CHOP to scale their ranges.

Each incoming frame is sent as one immediate OSC bundle containing one message
per numeric array element. Indices start at zero:

| OSC address | Starter program reading |
| --- | --- |
| `/microbit/value/0` | Acceleration X (mg) |
| `/microbit/value/1` | Acceleration Y (mg) |
| `/microbit/value/2` | Acceleration Z (mg) |
| `/microbit/value/3` | Button A (0 or 1) |
| `/microbit/value/4` | Button B (0 or 1) |
| `/microbit/value/5` | Light level (0–255) |

Channel names in TouchDesigner depend on its **Strip Prefix Segments** setting.
The addresses stay generic so students can send any number of comma-separated
readings. Numbers are sent as OSC int32 when possible, otherwise float32.
Non-numeric fields are skipped without shifting later indices; their receiver
channels may retain the last valid value. Numbers outside float32 range are
also skipped. Text-only frames produce no OSC packet; use WebSocket for raw text.

OSC is one-way in this version. To send messages back to the board, choose
WebSocket. Switching outputs closes the old transport; only the selected
output receives frames. OSC does not need port 8080 to be available.

**UDP has no connection handshake.** The app's packet counter confirms local
sends, not delivery to TouchDesigner. If you see packets sent but no channels,
check the receiver's UDP port, Active setting, and OSC address scope (`*`).
For a receiver on another computer, enter that computer's IP address and check
its firewall allows incoming UDP on the chosen port.

The Windows, macOS, and Linux builds use the same OSC implementation.

See [Derivative's OSC In CHOP documentation](https://derivative.ca/UserGuide/OSC_In_CHOP).

---

## Developing

```bash
npm install
npm start
```

Run `npm test` to check packet encoding, actual UDP/WebSocket delivery, output
switching, input validation and network-error recovery. GitHub Actions runs
these tests on all three platforms before packaging.

Run `npm run test:electron` for a hidden-window check of the real UI, preload,
IPC, UDP delivery and saved settings. After building Windows or Linux, use
`npm run test:electron -- --packaged --restored` to check the packaged source
with an existing OSC configuration. On Linux without a display, prefix the
command with `xvfb-run -a`. Test screenshots are written to `dist/smoke`.

## Building installers

```bash
npm run dist
```

On Linux, run `npm run dist:linux` to build the x86-64 AppImage in `dist/`.
For a release on all three platforms, set the release version in
`package.json` and `package-lock.json`, then push a matching `v` tag.

[`.github/workflows/build.yml`](.github/workflows/build.yml) builds on
`windows-latest`, `macos-latest`, and `ubuntu-latest`, then publishes the Windows
installer, Windows portable app, macOS DMG, and Linux AppImage to
[GitHub Releases](https://github.com/hectorC/MicroBitWebSocketBridge/releases).
Students can download those files without a GitHub account.

The Windows installer is per-user, so students don't need admin rights. The
macOS dmg is universal — one download for both Intel and Apple Silicon.

The Mac app is signed ad hoc and is not notarized. Copy it from the DMG into
**Applications**. If macOS blocks the first launch, use **System Settings →
Privacy & Security → Open Anyway**. Allow Bluetooth access when you first click
**Connect** if prompted, including after upgrading from an older build. The
Windows builds are unsigned. If SmartScreen appears, choose **More info →
Run anyway**.

---

## Troubleshooting

**Nothing in the device list — but the board appears if you hold A+B and press
reset.** *No Pairing Required* is not set in the hex. With MakeCode's default
JustWorks pairing the micro:bit stays invisible to anything it hasn't already
bonded with, so it looks completely dead to every scanner while running
perfectly. This is the failure that will strand students. Fix it in Project
Settings and **re-download** — the setting is compiled in, so changing it
without re-flashing does nothing.

Note that pairing mode is a diagnostic only: in that mode the board runs a
built-in pairing app rather than your program, so it has no UART service to
connect to.

**Nothing in the device list at all.** The micro:bit is not advertising. It only
advertises when it isn't already connected to something — check it isn't still
paired to a phone or another laptop. Re-flashing is the reliable reset. A
blinking top-left pixel confirms the program is running and waiting.

**"This micro:bit is asking to pair."** It was flashed without the *No Pairing
Required* setting. Re-flash it.

**Connects, then immediately drops.** Usually a low battery. This is the single
most common failure in a classroom set — it presents as a flaky connection
rather than a dead board.

**`Port 8080 is already in use`.** Another copy of the app is running (the app
allows only one, but a crashed instance can linger), or something else has the
port. The app deliberately does *not* fall back to another port, because that
would break the "one patch works everywhere" guarantee. Close the other process
and press Retry.

**Device list shows other students' micro:bits.** Expected — BLE advertising is
public. That's what the five-letter name is for.

**Data arrives but the patch shows nothing.** Check *patches connected* reads 1.
If it reads 0, cables never attached — check the URL. If it reads 1 and the
Activity log is scrolling, the problem is downstream in the patch.

**macOS: no devices appear.** Check that the bridge is allowed under
**System Settings → Privacy & Security → Bluetooth**. Quit and reopen the
bridge after granting access. If the normal scan stays empty, cancel it,
enable **Show all nearby Bluetooth devices (diagnostic)**, and scan again.
Select only your own board. The **Activity** log shows which Bluetooth backend
is in use, whether it sent device list updates, and how many names matched.
The macOS package uses Core Bluetooth. Windows and Linux use Electron Web Bluetooth.
If Chrome or another computer is connected to the board, disconnect it before
scanning.

**Linux: no devices appear.** Check that Bluetooth is enabled and that
`bluetoothctl show` lists a controller with `Powered: yes`. The bridge uses
the system BlueZ service. If no controller appears, check your adapter and
that BlueZ is installed and running. If the controller is powered, cancel the
scan and try **Show all nearby Bluetooth devices (diagnostic)**.
