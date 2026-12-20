# Magnetic Ball Wall Clock with Arduino Nano

![Photo of the finished magnetic ball wall clock on a wall: a round walnut-veneered face with no hands and two steel balls showing the hour and minute](images/cover.jpg)

A minimalist wall clock without hands. Two steel balls roll slowly around a walnut-veneered face: the outer ball shows the minutes and the inner ball the hours. Behind the face, two 3D printed ring gears carry magnets that pull the balls along. Two small 28BYJ-48 stepper motors turn the rings, two Hall sensors find 12 o'clock when the clock starts, and a DS3231 real-time clock keeps the time. An Arduino Nano runs it from one 5 V plug-in adapter. The clock is 12 in (305 mm) across.

Remix of [Mesmerizing Magnetic Wall Clock](https://www.instructables.com/Mesmerizing-Magnetic-Wall-Clock/) by tomatoskins, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The Arduino sketch the guide flashes is `source/upstream/files/Clock.ino`, unchanged from the original Instructable (CC BY-NC-SA 4.0). It compiles for the Arduino Nano with RTClib and Stepper, but Hawkridge has not run it on a physical build. The 16 print files are in `print-files/`. The files attached to the original Instructable (print files, SolidWorks sources, the sketch and the author's step photos and block diagram) are in `source/upstream/`.

### 1. How it works

The face is a 12 in (305 mm) disc of hardboard covered in walnut veneer. Two steel balls sit on the face. Behind it, two printed ring gears turn inside printed retaining rings: the outer (minute) ring turns once an hour and the inner (hour) ring once every 12 hours. Each ring gear carries magnets that hold its ball against the face and drag it round. A 28BYJ-48 stepper motor with a printed spur gear drives each ring.

When the clock starts, both rings turn until a Hall sensor sees the magnet at 12 o'clock. The Arduino then reads the time from the DS3231 real-time clock and moves both balls to the current time. After that it steps the rings slowly. Once a day, at midnight, it returns both rings to 12 and sets the time again, which keeps the error small (the original designer measured about 5 seconds a day).

### 2. Flash the Arduino and set the time

Do this on the bench before anything goes into the frame.

1. Install the Arduino IDE (2.x). In the Library Manager install **RTClib** by Adafruit (it also installs Adafruit BusIO) and **Stepper**.
2. Download `Clock.ino` from this repository (folder `source/upstream/files`). Put it in a folder named `Clock` and open it.
3. Select **Tools > Board > Arduino Nano**. For a CH340 Nano select **Processor > ATmega328P**; if the upload fails, try **ATmega328P (Old Bootloader)**.
4. Wire the DS3231 to the Nano with four Dupont wires (VCC to 5V, GND to GND, SDA to A4, SCL to A5). The sketch uses the RTClib DS1307 driver. It works with the DS3231 because both chips sit at I2C address 0x68 with the same time registers, so leave that line as it is.
5. Set the clock: remove the `//` in front of the line `rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));` and upload. This writes your computer's time (a few seconds late) into the DS3231.
6. Put the `//` back in front of that line and upload again. If you skip this, the clock resets to the upload time every time it is powered.
7. Optional: `resetHour` and `resetMinute` near the top set the daily re-sync time (24 hour format, midnight by default).

Unplug the USB cable before you connect the 5 V adapter later, and unplug the adapter whenever you reconnect USB to re-flash.

### 3. Print the parts

The ring gears and retaining rings are split into segments that fit a 180 x 180 mm bed. If your bed is 290 mm or larger you can print the one-piece rings instead (Ring Gear Hour, Ring Gear Minute, Hour Retaining Ring, Minute Retaining Ring) and skip the segment joining.

| Part | Qty | Note |
|---|---|---|
| Hour Ring Gear Segment Magnet | 1 | has the 6 mm magnet hole |
| Hour Ring Gear Segment Basic | 6 | |
| Hour Retaining Ring Segment Stepper Mount | 1 | hour motor mount |
| Hour Retaining Ring Segment Basic | 6 | |
| Hour Hall Effect Sensor Holder | 1 | |
| Minute Ring Gear Segment Magnet | 1 | has the 6 mm magnet hole |
| Minute Ring Gear Segment Basic | 7 | |
| Minute Retaining Ring Segment Stepper Mount | 1 | minute motor mount |
| Minute Retaining Ring Segment Basic | 6 | |
| Minute Hall Effect Sensor Holder | 1 | |
| Spur Gear | 2 | one per motor |
| Electronics Mount | 1 | holds both driver boards, the RTC and the Nano |

Settings: PLA, 0.2 mm layers, 3 walls, 20 % infill, no supports. All parts together use about 400 g. The original was printed in ABS so the seams could be welded with acetone; PLA joined with super glue works as well.

### 4. Ring gears, magnets and sensor holders

1. Sand the edges of every segment. Dry-fit each ring flat on the table and check that the teeth line up across every joint.
2. Join the segments with a thin line of super glue in each dovetail joint (ABS: brush on acetone with dissolved ABS scraps instead). Let it cure, then sand each seam flat on both faces. The ring gears must lie flat and turn without catching.
3. Magnets: push two 6 x 3 mm magnets, stacked, into the 6 mm hole of each magnet segment so they sit flush with the face side of the gear. Mark the outward-facing pole of each stack with a pen. Use the same pole outward on both gears. If a hole is tight, open it with a 6 mm drill bit turned by hand.
4. Press a spur gear onto each motor shaft (the bore has the flats of the 28BYJ-48 shaft).
5. Fix each motor to its stepper mount segment with two M3 x 8 mm screws through the motor tabs and an M3 nut under each.
6. Sensor holders: push an A3144 sensor into the pocket of each holder with its printed face toward the gear. Each holder clamps to its retaining ring with two M3 x 16 mm screws: put the screw head in the 8 mm counterbore under the ring, pass it up through the ring and the curved slot of the holder, and add a nut on top. Leave the nuts loose for now; the slot lets you slide the sensor along the ring in section 10. The original cut a screwdriver slot into the threaded end so the screw can be held while the nut is turned; with a socket head you can hold it with a hex key from below before the ring is fitted.

### 5. Cut the wooden frame

The frame is a laminated block cut into concentric rings. You need a 3/4 in plywood, MDF or particle board panel (a 2 x 2 ft hardware-store panel is plenty) and a 1/8 in hardboard panel of the same size for the face and the back plate.

| Piece | Material | Size |
|---|---|---|
| Frame blank | three 13 x 13 in squares, glued into one block | about 2-1/4 in thick |
| Face disc | 1/8 in hardboard | 13 x 13 in, trimmed to 12 in later |
| Back disc | 1/8 in hardboard or 1/4 in plywood | 12 in diameter |
| Back locating ring | 1/8 in hardboard | 11-1/8 in outside, 10 in inside |

1. Glue the three squares into one block with wood glue and clamp it overnight.
2. Mark the centre and cut five concentric circles with a circle-cutting jig on a router (or a band saw circle jig): 12 in, 11-1/4 in, 9-1/4 in, 7-1/4 in and 5-3/8 in.
3. Keep three pieces: the **outer ring** (12 in outside, 11-1/4 in inside), the **inner ring** (9-1/4 in outside, 7-1/4 in inside) and the **inner disc** (5-3/8 in). The two rings in between are off-cuts: keep them as clamping cauls for the veneer.
4. The minute retaining ring and gear live in the gap between the outer and inner rings; the hour retaining ring and gear live in the gap between the inner ring and the inner disc.

### 6. Fit the rings and glue the frame to the face

1. Place the minute retaining ring with its gear inside the outer ring, and the hour retaining ring with its gear inside the inner ring. Turn the motor mounts to the top (12 o'clock).
2. Mark where each motor and its spur gear meet the wood and cut reliefs with a chisel and a small saw until each motor sits down and its spur gear meshes with its ring gear. If the inner ring is a loose fit around the hour retaining ring, shim it with a strip of veneer or edge banding.
3. Cut a clearance hole through the inner ring for the minute sensor holder and a slot for the hour sensor holder, so both holders sit near 12 o'clock.
4. Spread wood glue on the outer ring and glue it to the hardboard face disc. Use the minute retaining ring and gear as a spacer to place the inner ring, then glue the inner ring. Check twice that the rings are glued the right way round, with the reliefs toward the back.
5. Glue the inner disc in place, using the hour retaining ring and gear to centre it.
6. When dry, trim the hardboard to the outer ring with a disc sander, sanding block or flush-trim router bit.

### 7. Veneer and finish the face

1. Edge: cut a strip of veneer a little wider than the clock is deep and about 40 in long (3.14 x 12 in plus 2 in spare). Dry-fit it, cut it to length, glue it round the frame and pull it tight with a band clamp. Let it dry for a few hours, then trim the overhang front and back with a sharp chisel or sanding block.
2. Face: tape over any cracks in the veneer with painter's tape on the show side. Lay the clock face down on the veneer and cut round it with a craft knife, leaving about 1/8 in extra. Orient the grain vertically.
3. Spread glue on the untaped side of the veneer, lay it on the face and clamp it evenly: use the off-cut rings from section 5 as cauls and tighten many clamps a little at a time so the veneer cannot shift.
4. Trim the overhang, remove the tape and sand the face smooth, starting at 220 grit and finishing at 600 grit.
5. Spray 10 to 20 thin coats of clear lacquer, sanding lightly between every few coats. The lacquer is the surface the balls roll on: the thicker and smoother it is, the longer it lasts before faint tracks appear.

### 8. Power jack

1. Drill a hole straight up into the bottom edge of the frame, centred in the outer ring and closer to the back than to the face, so the jack body stays clear of the minute gear. The outer ring is about 3/8 in (9.5 mm) of wood, too thick for the jack's nut, so do as the original did and screw the jack into the wood: the DC-021/DC-022 type jacks in the Bill of Material have an 11.5 mm thread, so drill 27/64 in (10.7 mm) and let the thread cut its way in. If it will not turn, open the hole to 7/16 in (11.1 mm).
2. Solder a red and a black 22 AWG lead of about 30 cm to the jack (centre pin positive) and cover the joints with heat-shrink. If your jack came with red and black leads already fitted, extend those instead. Screw the jack in from the outside until its flange sits on the wood; the nut is not needed.

### 9. Electronics and wiring

1. Screw the two ULN2003 boards (four M2.5 x 8 mm self-tapping screws each) and the DS3231 to the electronics mount. Hold the Nano in its pocket with a cable tie through the slot.
2. DS3231 coin cell: the common ZS-042 board has a charging circuit meant for a rechargeable LIR2032. With a normal CR2032 cell, remove its charge path first: desolder or snip the 200 ohm resistor marked 201 next to the diode near the SCL pin. Then fit the CR2032.
3. Sensors: solder three 22 AWG leads to each A3144 (about 25 cm, red, black and a signal colour), insulate each leg with heat-shrink and fit a female Dupont housing or a jumper end on the other end. A3144 pins, flat printed face toward you, from left to right: 1 = +5 V, 2 = GND, 3 = output.
4. Connect everything as in the wiring table below. Splice the 5 V and GND leads with solder and heat-shrink: the jack feeds the Nano 5V pin, both driver boards, the RTC and both sensors. Do not use the Nano VIN pin.
5. Fix the electronics mount to the inner disc with four #6 x 3/4 in pan head wood screws.
6. Place both retaining rings with their gears, motors and sensor holders in the frame, check that both rings turn freely by hand, then fix the retaining rings with hot glue. Tie and hot-glue loose wires so nothing can touch the gears.

| From | To | Note |
|---|---|---|
| Jack + (red) | Nano 5V, both ULN2003 +, DS3231 VCC, both sensor pin 1 | 5 V supply rail |
| Jack - (black) | Nano GND, both ULN2003 -, DS3231 GND, both sensor pin 2 | ground rail |
| Nano D6, D5, D4, D3 | Hour ULN2003 IN1, IN2, IN3, IN4 | hour motor |
| Nano D10, D9, D8, D7 | Minute ULN2003 IN1, IN2, IN3, IN4 | minute motor |
| Nano D12 | Hour sensor pin 3 | input with internal pull-up |
| Nano D11 | Minute sensor pin 3 | input with internal pull-up |
| Nano A4 / A5 | DS3231 SDA / SCL | I2C |
| Motor cables | ULN2003 white sockets | keyed plugs |

### 10. First start and adjustment

1. Put the clock face down on a towel. Plug in the 5 V adapter. Both rings should turn until their magnet reaches the sensor, stop, then move to the current time. The ULN2003 LEDs flicker while a motor steps.
2. If a ring keeps turning and never stops, its sensor does not see the magnet: check the wiring, then try turning that magnet stack over (the A3144 switches on one pole only) or slide the sensor holder closer to the magnet path.
3. Turn the clock face up and place the two balls on the face over the magnets: the outer ball shows minutes, the inner ball hours. Unplug and plug in again: after homing, both balls should pass through 12 o'clock. If a ball stops left or right of 12, loosen the holder nuts, slide that sensor along its slot by the same amount and tighten the nuts.
4. The motors stay powered between steps and get warm; that is normal for this sketch.

### 11. Back plate and hanging

1. Glue the locating ring centred on the back disc so that the ring fits inside the back opening of the outer ring.
2. Cut a slot about 1 in long and 1/4 in wide near the top edge of the back disc to hang the clock on a screw head. Drill and countersink four holes over the outer ring.
3. Paint the back plate black, let it dry and fix it with four #6 x 1 in flat head wood screws.
4. Hang the clock on a screw in the wall and route the adapter lead down from the jack.

### 12. Troubleshooting

- Nothing moves: check the adapter (5 V, centre positive) and the 5 V and GND splices; the Nano power LED must be on.
- A motor hums or shakes without turning: its four IN wires are in the wrong order; compare with the wiring table.
- The balls show the wrong time after the start: the DS3231 time is wrong. Set it again (section 2) and check the coin cell.
- The clock is set to the upload time after every power cut: the `rtc.adjust` line is still active; comment it out and upload again.
- A ball drops off or stalls: the magnet stack is too far from the face or the lacquer is rough. Sand and lacquer the face again or add a third magnet to the stack.
- A ring catches once per turn: a seam is not flat; sand it or reglue it.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-magnetic-ball-wall-clock/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=magnetic-ball-wall-clock)
- [Bill of Material (PDF)](docs/Magnetic%20Ball%20Wall%20Clock%20with%20Arduino%20Nano%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Magnetic%20Ball%20Wall%20Clock%20with%20Arduino%20Nano%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 16 print files (STL) this build uses: the hour and minute ring gear and retaining ring segments, the one-piece rings for large beds, the two Hall sensor holders, the spur gear and the electronics mount, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2020-03-26`): the STL files, the SolidWorks SLDPRT sources and the Arduino sketch `Clock.ino` in `files/`, and the author's step photos and block diagram in `images/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: tomatoskins, Mesmerizing Magnetic Wall Clock - https://www.instructables.com/Mesmerizing-Magnetic-Wall-Clock/ (Instructable `Instructable, published 2020-03-26`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, SolidWorks sources, Arduino sketch and photos were published by tomatoskins under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a Bill of Material with US-available parts and every fastener size named (M3 sensor-holder and motor screws, M2.5 board screws, #6 wood screws, 6 x 3 mm magnets, 3/8 in steel balls), a DS3231 module with its backup-cell note, a plug-in 5 V 2 A adapter and panel jack, PLA + CA glue as an alternative to ABS and acetone, a frame cut list, a wiring table and a rewritten build guide. Print files and the Arduino sketch unchanged.
