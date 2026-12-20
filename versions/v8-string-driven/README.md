# V8 · String driven

> Strips replaced by strings.

[← V7](../v7-separate-joints/README.md) · [Overview](../../README.md) · [V9 →](../v9-string-and-rubber-band/README.md)

![V8 overview](images/overview.png)

## What it is

The V7 arm with a new hand. All finger strips, links and couplings are replaced by **strings: one to close and one to open** each finger. Both run on the same printed wheel on the servo.

## Why

A string bends around the wrist by itself, so the guided pins and the universal joint are no longer needed. Weight in the hand goes down and the mechanism disappears inside the fingers, close to how tendons work in a real hand.

## How it works

- `Finger_Wheel` has two grooves. The inner one winds the closing string while the outer one releases the opening string.
- Every finger segment has two string tubes: palm side for closing, back side for opening.
- `Wrist_Guide` parts lead all ten strings through the wrist axis, so bending the wrist hardly changes the string length.
- The strings are knotted in recesses at the fingertips.
- In the model, closing strings are orange and opening strings are blue.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| Closing strings in orange. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

The printed piece count falls from 51 to 38. What remains is assembly work: ten strings, and each pair must be kept at the right length against the other.

## In numbers

| | V8 (change from V7) |
|---|---|
| Servos | 8 (same) |
| Driven axes | Shoulder, elbow, wrist, thumb, 4 fingers |
| Finger drive | Two strings per finger |
| Printed part designs | 30 (-8) |
| Printed pieces | 38 (-13) |
| Solid volume of printed parts | 898 cm³ (+26) |
| User parameters | 45 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V8.f3d`](cad/Robo_Arm_V8.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V8.step`](cad/Robo_Arm_V8.step): neutral format for other CAD programs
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
| [`Finger_Wheel`](stl/Finger_Wheel.stl) | 4 | 12 × 26 × 26 | String wheel on the finger servo. Inner groove: closing string. Outer groove: opening string. Print horn side down. |
| [`Fingertip_A`](stl/Fingertip_A.stl) | 2 | 17 × 40 × 24 | Print back of the fingertip down. Both strings are knotted in the two round recesses at the end. |
| [`Fingertip_B`](stl/Fingertip_B.stl) | 2 | 17 × 40 × 24 | Print back of the fingertip down. Both strings are knotted in the two round recesses at the end. |
| [`Forearm_Spine`](stl/Forearm_Spine.stl) | 1 | 65 × 187 × 74 | Provisional until a servo is measured. Print flat, -x face down. |
| [`Knuckle_Segment_A`](stl/Knuckle_Segment_A.stl) | 2 | 22 × 60 × 20 | Print palm face down. M3 x 10 at the middle joint. Two string tubes: closing string on the palm side, opening string on the back. |
| [`Knuckle_Segment_B`](stl/Knuckle_Segment_B.stl) | 2 | 22 × 60 × 20 | Print palm face down. M3 x 10 at the middle joint. Two string tubes: closing string on the palm side, opening string on the back. |
| [`Palm_Back`](stl/Palm_Back.stl) | 1 | 105 × 68 × 17 | Print back of the hand down. Holds the opening string tubes. |
| [`Palm_Front`](stl/Palm_Front.stl) | 1 | 105 × 64 × 15 | Print palm face down. Holds the closing string tubes and the thumb string tubes. |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 11 × 32 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](stl/Shoulder_Strip.stl) | 1 | 12 × 85 × 17 | Print outer face down, pin up. |
| [`Stand_Side_L`](stl/Stand_Side_L.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Side_R`](stl/Stand_Side_R.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Tie`](stl/Stand_Tie.stl) | 1 | 163 × 50 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Wrist`](stl/Strip_Wrist.stl) | 1 | 4 × 72 × 14 | Print flat. Slotted eye on the crank. |
| [`Thumb`](stl/Thumb.stl) | 1 | 65 × 22 × 57 | Print standing on the hub. |
| [`Thumb_Shaft`](stl/Thumb_Shaft.stl) | 1 | 13 × 13 × 40 | Shaft of the thumb with two string grooves. Print standing on the plain end, with a brim. |
| [`Thumb_Wheel`](stl/Thumb_Wheel.stl) | 1 | 19 × 19 × 15 | String wheel on the thumb servo. Groove next to the wrist: closing string. Print horn side down. |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Wrist_Cheek`](stl/Wrist_Cheek.stl) | 1 | 14 × 51 × 39 | Outer half of the wrist hinge with the lever the wrist servo pushes and pulls. Print outer face down, pins up. |
| [`Wrist_Crank`](stl/Wrist_Crank.stl) | 1 | 22 × 26 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Wrist_Guide_Back`](stl/Wrist_Guide_Back.stl) | 1 | 80 × 30 × 12 | Leads all ten strings through the wrist axis. Print outer face down, grooves up. |
| [`Wrist_Guide_Palm_Side`](stl/Wrist_Guide_Palm_Side.stl) | 1 | 80 × 30 × 12 | Leads all ten strings through the wrist axis. Print outer face down, grooves up. |
| [`Wrist_Pin`](stl/Wrist_Pin.stl) | 1 | 21 × 42 × 16 | Inner half of the wrist hinge, turns in the eye of the spine. Print the flat side down, pin up. |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. V7 arm with string driven fingers
2. Built with strings, joints added
3. String driven fingers, checked
4. String colours

</details>

---

[← V7](../v7-separate-joints/README.md) · [Overview](../../README.md) · [V9 →](../v9-string-and-rubber-band/README.md)
