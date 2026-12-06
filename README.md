# HDD Trainer

A directional drilling (HDD) training simulator for the crew. It is one HTML file that plays in a phone browser (touch) or on a desktop (keyboard).

**Play:** https://spartan811117-evie.github.io/hdd-trainer/

It is built on the same engine as the dig game: clock-face steering, 10-ft rods, the 10% bend rating (the rod snaps at 18%), depth, APWA paint, potholes and storm inlets. The dig game itself is a separate project and was not changed.

## Pick a seat

- **Driller:** run the rig. Set the clock face, then HOLD BORE to steer or HOLD SPIN + BORE to go straight. PULL BACK backs up, and Pothole digs to check a line.
- **Locator:** walk the receiver ("the box") on the surface and find the head. Read the depth, then call the steer ("4 o'clock, 2 feet, then rotate"). A simulated driller pushes each rod exactly as you called it.

## Jobs

1. Clean shot
2. Curb inlet
3. Mark's off (bad day): one line is painted in the wrong spot
4. No paint (bad day): a live line nobody marked
5. Buried box (bad day): an old vault under a patch
6. Bad day on the job: all three at once

The white dashed plan is drawn from the paint. On bad-day jobs the paint is wrong, so pothole before you trust it. Every job is checked by a solver to make sure it can be finished with every rod under 10%.

## Views

- Tap the **box** to zoom into the full-screen receiver. Tap again to zoom back out.
- Tap the **rig** to zoom into **RIGVIEW**, the drill-side display (original design, not affiliated with any locator maker):
  - **HOME**: roll dial, pitch with history, depth (turns blue when fresh) and predicted depth, target steering, and the rod/call card. In the driller seat tap the roll dial to set the face and it suggests the steer to the target. In the locator seat it shows your latest call and what the driller is doing.
  - **PLOT**: the bore profile (depth vs distance) with the paint plan, potholed utilities and the target, plus the rod-by-rod log (rod, pitch, depth, distance, time or call).
  - **TRAIL**: the driller's chase view following the box, with the receiver remote. A RIGVIEW chip there brings the display back.

## Coach

After a strike, a snap, a stressed rod, a lost head or a jam, a short card explains what went wrong and what a pro would do.

## Keys

| Seat | Keys |
| --- | --- |
| Any | L receiver · V RIGVIEW (1 home, 2 plot) · T trail · Esc job view · P pothole · M mute |
| Driller | Q/E or ←/→ face · Space bore · S spin · Z pull back |
| Locator | WASD/arrows walk · Q/E call face · [ ] steer length · R read depth · Enter send call |

The receiver is an original, generic design. It is not affiliated with any locator maker.

## Inlets (v2)

The collision box for an inlet is now the drawn box (grate and frame) pulled in about 2 inches, with no extra padding for the head. In v1 it was padded by the head radius on every side and the buried outfall pipe reached 2.2 ft either side, so inlets played about twice as wide as they looked. The outfall stub is drawn at its real size and sits under the box. Hold the hit box overlay with `__HDD__.hitbox(true)` in the console.
