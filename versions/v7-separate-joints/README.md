# V7 · Separate joints

> Three clear arm joints, and the wrist bends again.

[← V6](../v6-top-pivot/README.md) · [Overview](../../README.md) · [V8 →](../v8-string-driven/README.md)

![V7 overview](images/overview.png)

## What it is

Shoulder, elbow and wrist become **three clearly separate joints**. Forearm rotation is given up, and its servo now bends the wrist by a lever, up to 42° each way.

## Why

Bending the wrist does more for reaching and placing an object than rolling the forearm, and it is easier to build. Without the large rotation disc there is also room for a proper elbow bearing on both sides.

## How it works

- `Elbow_Yoke_L` and `Elbow_Yoke_R` replace the disc and its saddle.
- `Wrist_Crank` → `Strip_Wrist` → `Wrist_Cheek` bend the wrist.
- The thumb shaft crosses the moving wrist through a small **universal joint**: `Thumb_Fork`, `Thumb_Cross` and `Thumb_Shaft`.
- `Wrist_Block` parts guide the four finger pins across the wrist axis.
- Shoulder to elbow grows again, to 115 mm.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The palm cover is hidden to show the finger mechanism. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

The arm is right, and V8 and V9 keep it almost unchanged. The hand is now the complicated half: 20 printed pieces do nothing but carry or guide the motion from the servos to the fingers and thumb, and all of it has to pass a bending wrist.

## In numbers

| | V7 (change from V6) |
|---|---|
| Servos | 8 (same) |
| Driven axes | Shoulder, elbow, wrist, thumb, 4 fingers |
| Finger drive | Printed push-pull strips |
| Printed part designs | 38 (+7) |
| Printed pieces | 51 (+6) |
| Solid volume of printed parts | 872 cm³ (-72) |
| User parameters | 47 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V7.f3d`](cad/Robo_Arm_V7.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V7.step`](cad/Robo_Arm_V7.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Biceps_Block`](stl/Biceps_Block.stl) | 1 | 99 × 61 × 32 | Holds the elbow servo in the middle of the upper arm and joins the two arm plates. Provisional until a servo is measured. Print front face down. |
| [`Clamp_Screw`](stl/Clamp_Screw.stl) | 2 | 33 × 33 × 60 | Print knob down. Thread M20 x 2.5, made 0.4 undersize. |
| [`Coupling`](stl/Coupling.stl) | 4 | 6 × 48 × 9 | Print flat, pins up. Turn over for index and ring. |
| [`Elbow_Crank`](stl/Elbow_Crank.stl) | 1 | 16 × 46 × 18 | Print outer face down, hub and pin up. The horn arms are cut flush with the hub. |
| [`Elbow_Strip`](stl/Elbow_Strip.stl) | 1 | 21 × 87 × 17 | Print outer face down, pin up. |
| [`Elbow_Yoke_L`](stl/Elbow_Yoke_L.stl) | 1 | 48 × 46 × 78 | Elbow bearing of the forearm. Print outer face down. |
| [`Elbow_Yoke_R`](stl/Elbow_Yoke_R.stl) | 1 | 48 × 57 × 78 | Elbow bearing of the forearm. Print outer face down. |
| [`Finger_Link_Inner`](stl/Finger_Link_Inner.stl) | 2 | 12 × 84 × 7 | Print on edge, on the flat that runs along both pins. Same part for the mirrored finger, turned over. |
| [`Finger_Link_Outer`](stl/Finger_Link_Outer.stl) | 2 | 8 × 84 × 7 | Print on edge, on the flat that runs along both pins. Same part for the mirrored finger, turned over. |
| [`Fingertip_A`](stl/Fingertip_A.stl) | 2 | 17 × 39 × 25 | Print back of the fingertip down. |
| [`Fingertip_B`](stl/Fingertip_B.stl) | 2 | 17 × 39 × 25 | Print back of the fingertip down. |
| [`Forearm_Spine`](stl/Forearm_Spine.stl) | 1 | 65 × 187 × 74 | Provisional until a servo is measured. Print flat, -x face down. |
| [`Knuckle_Segment_A`](stl/Knuckle_Segment_A.stl) | 2 | 22 × 59 × 18 | Print palm face down (z +5 on the bed). M3 x 10 at the middle joint. |
| [`Knuckle_Segment_B`](stl/Knuckle_Segment_B.stl) | 2 | 22 × 59 × 18 | Print palm face down (z +5 on the bed). M3 x 10 at the middle joint. |
| [`Palm_Back`](stl/Palm_Back.stl) | 1 | 104 × 68 × 17 | Print back of the hand down. |
| [`Palm_Front`](stl/Palm_Front.stl) | 1 | 104 × 64 × 15 | Print palm face down. |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 11 × 32 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](stl/Shoulder_Strip.stl) | 1 | 12 × 85 × 17 | Print outer face down, pin up. |
| [`Small_Crank`](stl/Small_Crank.stl) | 4 | 12 × 22 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Stand_Side_L`](stl/Stand_Side_L.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Side_R`](stl/Stand_Side_R.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Tie`](stl/Stand_Tie.stl) | 1 | 163 × 50 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Index`](stl/Strip_Index.stl) | 1 | 4 × 115 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Little`](stl/Strip_Little.stl) | 1 | 4 × 93 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Middle`](stl/Strip_Middle.stl) | 1 | 4 × 147 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Ring`](stl/Strip_Ring.stl) | 1 | 15 × 172 × 13 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print on edge, wide side of the bar down. |
| [`Strip_Wrist`](stl/Strip_Wrist.stl) | 1 | 4 × 72 × 14 | Print flat. Slotted eye on the crank. |
| [`Thumb`](stl/Thumb.stl) | 1 | 65 × 22 × 57 | Print standing on the hub. |
| [`Thumb_Cross`](stl/Thumb_Cross.stl) | 1 | 18 × 18 × 4 | Print flat. Lies loose between the two forks, the pins turn in their open seats. |
| [`Thumb_Fork`](stl/Thumb_Fork.stl) | 1 | 18 × 18 × 17 | Sits on the horn of the thumb servo. Print standing on the horn side. |
| [`Thumb_Shaft`](stl/Thumb_Shaft.stl) | 1 | 18 × 18 × 64 | Print standing on the fork. |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Wrist_Block_Back`](stl/Wrist_Block_Back.stl) | 1 | 78 × 30 × 12 | Guides the four finger pins across the wrist. Print outer face down, lanes up. |
| [`Wrist_Block_Palm_Side`](stl/Wrist_Block_Palm_Side.stl) | 1 | 78 × 30 × 12 | Guides the four finger pins across the wrist. Print outer face down, lanes up. |
| [`Wrist_Cheek`](stl/Wrist_Cheek.stl) | 1 | 14 × 51 × 39 | Outer half of the wrist hinge with the lever the wrist servo pushes and pulls. Print outer face down, pins up. |
| [`Wrist_Crank`](stl/Wrist_Crank.stl) | 1 | 22 × 26 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Wrist_Pin`](stl/Wrist_Pin.stl) | 1 | 21 × 42 × 16 | Inner half of the wrist hinge, turns in the eye of the spine. Print the flat side down, pin up. |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. Separate shoulder, elbow and wrist
2. Shoulder, elbow and wrist apart; wrist bends by lever
3. Slots and thumb joint cleared for full wrist bend
4. Final views
5. Final views

</details>

---

[← V6](../v6-top-pivot/README.md) · [Overview](../../README.md) · [V8 →](../v8-string-driven/README.md)
