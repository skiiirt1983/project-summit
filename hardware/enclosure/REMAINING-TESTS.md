# Remaining tests

**Left to do: A. Reprints: 0 · B. Tests not done yet: 0 · C. Needs the board: 1 · D. Measurements: 4**

Only what is still open. Finished tests are not here (the record of those is COUPON-RESULTS.md). Tick a box or write in a blank. Never press on the screen glass.

## Print settings (use these for every remaining piece)

| Piece | Settings |
|---|---|
| BTN-pin-rib3.05, -rib3.1, -rib3.15 (PETG) | 0.4 mm nozzle. 0.12 mm layers. Line width 0.42 mm for every line type. Wall generator Classic. 3 walls, 100 % infill (they are only 2.6 mm thick). Supports off. They stand on their heads (laid that way in the 3MF). Elephant foot compensation 0.15 mm. |
| Where the settings are | Bambu Studio: Process, tab Quality, 'Line width'; tab Strength, 'Wall generator'. Set both before slicing. Classic keeps every wall exactly 0.42 mm; the other generator (Arachne) squeezes wall widths to fit thin features, which changes how a lip or a pocket comes out. |

## A. Reprints (pieces changed by your last results)

Nothing left to print. The cap, clip, seat, back cover, glass ring and button pin tests are all finished.

## B. Tests not done yet

Nothing left here. The seat test is finished, and the T1/T2/T3 material test was answered long ago (TPU for AMS, T1, no firm zone, 13 mm legs right).

## C. Needs the board (when it arrives)

One test once the battery arrives: battery-only power-on. The plate, ports, labels and button tests are done.

### C6. Battery only: does POWER start the board?

![C6](tests/D-board.png)

**What you're testing and why:** You read that some boards need USB 5 V to start. Waveshare's page for this board says a short press of POWER turns it on, and the schematic shows the battery feeding its own 5 V converter switched by the POWER button, so battery-only start should work. A new battery's protection board, or a fully drained one, can need a few minutes on USB to wake up. This settles it.

**Print settings:** Nothing to print.

**What to do:**

1. Check the battery's polarity against the + mark at the board's battery socket, then plug it in. No USB cable.
2. Short-press POWER. Watch the screen and the power light.
3. If nothing happens: plug in USB for 5 minutes, unplug it, and press POWER again.
4. With it running on battery, hold POWER for 2 seconds: it should switch off. Then short-press to switch it back on.

| Question | Answer |
|---|---|
| On battery alone, does a short POWER press start it? | ☐ yes, first time  ☐ only after USB was plugged in once  ☐ no |
| Does a 2-second hold switch it off, and a short press back on (battery only)? | ☐ yes  ☐ no: ___ |
| Is the battery's red wire on the + of the board socket with your plug? | ☐ yes  ☐ no, I swapped the wires |

## D. Measurements (calipers)

Everything else is finished. These four wait for the battery and the accelerometer board to arrive. Calipers, in mm, one decimal.

### D1. Battery thickness

![D1](tests/D-measure.png)

**What you're testing and why:** The most important number. It sets how thick the front wall of the case is.

**What to do:**

1. Lay the battery flat. Close the jaws across the thickest point, including the taped circuit board at the end. Just touching: do not squeeze.

| Question | Answer |
|---|---|
| Thickness (T) | ☐ ___ mm |

### D2. Battery length and width

**What you're testing and why:** Checks the battery fits its bay (106 x 70 mm now).

**What to do:**

1. Measure the outer edges of the pouch, including the folded seam and the circuit-board end.

| Question | Answer |
|---|---|
| Length (L) | ☐ ___ mm |
| Width (W) | ☐ ___ mm |

### D5. Battery wires

**What you're testing and why:** Decides which way round the battery goes and where its wires pass.

**What to do:**

1. Note which edge the wires leave from. Measure from the pouch to the plug.

| Question | Answer |
|---|---|
| Wires leave from | ☐ a short end  ☐ a long side |
| Wire length | ☐ ___ mm |

### D6. Accelerometer board

**What you're testing and why:** So its seat can be made the right size; it has to sit rigid and square.

**What to do:**

1. Measure the little board: length, width, total height including the tallest part and any pins, hole size, and the spacing between hole centres.

| Question | Answer |
|---|---|
| Length x width | ☐ ___ x ___ mm |
| Height | ☐ ___ mm |
| Hole size and spacing | ☐ hole ___ mm  ☐ spacing ___ mm |

---

<details><summary>For Claude: what each answer changes (ignore this)</summary>

| Test | Answer | Changes in cad/params.py |
|---|---|---|
| C6 | battery only | `no / only after USB -> note in CLAUDE.md and the user guide; the USB-C ports in the cap stay reachable, so no case change` |
| D1 | T | `BATT_T (drives FRONT_T)` |
| D2 | L, W | `BATT_L, BATT_W; decides the speaker (decisions.md)` |
| D5 | wires | `battery orientation, WIRE_NOTCH` |
| D6 | accelerometer | `ACC_L, ACC_W, ACC_T, seat on the plate` |

</details>
