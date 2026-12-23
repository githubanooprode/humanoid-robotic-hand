# V9 · String and rubber band

> One string closes, a rubber band opens.

[← V8](../v8-string-driven/README.md) · [Overview](../../README.md)

![V9 overview](images/overview.png)

## What it is

The current design. **One string per finger closes it and a rubber band on the back opens it.** Ten strings become five.

## Why

Two strings on one wheel only work if both have exactly the right length. A rubber band takes up the slack by itself, so there is one string to tie per finger and nothing to balance. The finger can also be pushed closed by hand without working against the servo. Elastics return here only where the forces are small: the arm joints stay spring-free.

## How it works

- `Finger_Wheel` needs one groove and becomes 3 mm narrower.
- The back of each finger has a channel for the band. It hooks into the fingertip and into a window in `Palm_Back`.
- `Wrist_Guide` parts lead five strings through the wrist axis.
- The model joints stay where they are put, so a pose can be set by hand in Fusion.
- In the model, strings are orange and rubber bands are green.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| Strings in orange. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

The idea of the elastic return comes from V2, but it is now used in the right place. The hand has the simplest finger drive of all nine versions.

## In numbers

| | V9 (change from V8) |
|---|---|
| Servos | 8 (same) |
| Driven axes | Shoulder, elbow, wrist, thumb, 4 fingers |
| Finger drive | One string, one rubber band |
| Printed part designs | 30 (same) |
| Printed pieces | 38 (same) |
| Solid volume of printed parts | 882 cm³ (-16) |
| User parameters | 45 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V9.f3d`](cad/Robo_Arm_V9.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V9.step`](cad/Robo_Arm_V9.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Biceps_Block`](stl/Biceps_Block.stl) | 1 | 99 × 61 × 32 | Holds the elbow servo in the middle of the upper arm and joins the two arm plates. Provisional until a servo is measured. Print front face down. |
| [`Clamp_Screw`](stl/Clamp_Screw.stl) | 2 | 33 × 33 × 60 | Print knob down. Thread M20 x 2.5, made 0.4 undersize. |
| [`Elbow_Crank`](stl/Elbow_Crank.stl) | 1 | 16 × 46 × 18 | Print outer face down, hub and pin up. The horn arms are cut flush with the hub. |
| [`Elbow_Strip`](stl/Elbow_Strip.stl) | 1 | 21 × 87 × 17 | Print outer face down, pin up. |
| [`Elbow_Yoke_L`](stl/Elbow_Yoke_L.stl) | 1 | 48 × 46 × 78 | Elbow bearing of the forearm. Print outer face down. |
| [`Elbow_Yoke_R`](stl/Elbow_Yoke_R.stl) | 1 | 48 × 57 × 78 | Elbow bearing of the forearm. Print outer face down. |
| [`Finger_Wheel`](stl/Finger_Wheel.stl) | 4 | 9 × 26 × 26 | String wheel on the finger servo. One groove. Print horn side down. |
| [`Fingertip_A`](stl/Fingertip_A.stl) | 2 | 17 × 40 × 24 | Print back of the fingertip down. The string is knotted in the recess at the end. The rubber band hooks into the back. |
| [`Fingertip_B`](stl/Fingertip_B.stl) | 2 | 17 × 40 × 24 | Print back of the fingertip down. The string is knotted in the recess at the end. The rubber band hooks into the back. |
| [`Forearm_Spine`](stl/Forearm_Spine.stl) | 1 | 65 × 187 × 74 | Provisional until a servo is measured. Print flat, -x face down. |
| [`Knuckle_Segment_A`](stl/Knuckle_Segment_A.stl) | 2 | 22 × 60 × 20 | Print palm face down. M3 x 10 at the middle joint. String tube on the palm side, channel for the rubber band on the back. |
| [`Knuckle_Segment_B`](stl/Knuckle_Segment_B.stl) | 2 | 22 × 60 × 20 | Print palm face down. M3 x 10 at the middle joint. String tube on the palm side, channel for the rubber band on the back. |
| [`Palm_Back`](stl/Palm_Back.stl) | 1 | 105 × 68 × 17 | Print back of the hand down. Hooks for the rubber bands are cut into the back. |
| [`Palm_Front`](stl/Palm_Front.stl) | 1 | 105 × 64 × 15 | Print palm face down. Holds the string tubes. |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 11 × 32 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](stl/Shoulder_Strip.stl) | 1 | 12 × 85 × 17 | Print outer face down, pin up. |
| [`Stand_Side_L`](stl/Stand_Side_L.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Side_R`](stl/Stand_Side_R.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Tie`](stl/Stand_Tie.stl) | 1 | 163 × 50 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Wrist`](stl/Strip_Wrist.stl) | 1 | 4 × 72 × 14 | Print flat. Slotted eye on the crank. |
| [`Thumb`](stl/Thumb.stl) | 1 | 65 × 22 × 57 | Print standing on the hub. |
| [`Thumb_Shaft`](stl/Thumb_Shaft.stl) | 1 | 13 × 13 × 40 | Shaft of the thumb with a string groove. Print standing on the plain end, with a brim. |
| [`Thumb_Wheel`](stl/Thumb_Wheel.stl) | 1 | 19 × 19 × 15 | String wheel on the thumb servo. One groove. Print horn side down. |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Wrist_Cheek`](stl/Wrist_Cheek.stl) | 1 | 14 × 51 × 39 | Outer half of the wrist hinge with the lever the wrist servo pushes and pulls. Print outer face down, pins up. |
| [`Wrist_Crank`](stl/Wrist_Crank.stl) | 1 | 22 × 26 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Wrist_Guide_Back`](stl/Wrist_Guide_Back.stl) | 1 | 80 × 30 × 12 | Leads the five strings through the wrist axis. Print outer face down, grooves up. |
| [`Wrist_Guide_Palm_Side`](stl/Wrist_Guide_Palm_Side.stl) | 1 | 80 × 30 × 12 | Leads the five strings through the wrist axis. Print outer face down, grooves up. |
| [`Wrist_Pin`](stl/Wrist_Pin.stl) | 1 | 21 × 42 × 16 | Inner half of the wrist hinge, turns in the eye of the spine. Print the flat side down, pin up. |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. One string per finger, rubber band opens it
2. One string per finger, rubber bands, joints
3. Joints stay where they are put; checked
4. Final view

</details>

---

[← V8](../v8-string-driven/README.md) · [Overview](../../README.md)
