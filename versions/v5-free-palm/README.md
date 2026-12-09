# V5 · Free palm

> Thumb servo out of the palm, clamp on top.

[← V4](../v4-printed-parts-only/README.md) · [Overview](../../README.md) · [V6 →](../v6-top-pivot/README.md)

![V5 overview](images/overview.png)

## What it is

The thumb servo moves out of the palm and into the forearm. It turns the thumb through a long hexagonal shaft. Wrist bending is dropped, which leaves **eight servos**. The table clamp moves to the top of the arm.

## Why

A hand needs an empty palm to hold anything. In V4 the thumb servo filled that space. Moving it also takes weight out of the hand. With the clamp on top, the arm hangs freely below the table edge and the stand becomes much lower.

## How it works

- `Thumb_Shaft` with a 9 mm hexagon links the forearm servo to the thumb.
- The finger base joints gain range: index, middle and ring now reach 87° instead of 75°.
- The stand sides shrink from 219 mm to 141 mm in height.
- `Tail_Block` needs 40 % infill instead of solid plastic.
- The whole motion range was checked for collisions in a **726-pose sweep**, which came out clear.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The palm cover is hidden to show the finger mechanism. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

The palm is free and the hand grips further, but the arm still carries a counterweight above the shoulder. V6 questions whether it is needed at all.

## In numbers

| | V5 (change from V4) |
|---|---|
| Servos | 8 (-1) |
| Driven axes | Shoulder, elbow, forearm rotation, thumb, 4 fingers |
| Finger drive | Printed push-pull strips |
| Printed part designs | 31 (-4) |
| Printed pieces | 45 (-6) |
| Solid volume of printed parts | 1159 cm³ (+10) |
| User parameters | 44 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V5.f3d`](cad/Robo_Arm_V5.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V5.step`](cad/Robo_Arm_V5.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Clamp_Screw`](stl/Clamp_Screw.stl) | 2 | 33 × 33 × 60 | Print knob down. Thread M20 x 2.5, made 0.4 undersize. |
| [`Coupling`](stl/Coupling.stl) | 4 | 6 × 48 × 9 | Print flat, pins up. Turn over for index and ring. |
| [`Elbow_Crank`](stl/Elbow_Crank.stl) | 1 | 15 × 45 × 18 | Print outer face down, hub and pin up. The horn arms are cut flush with the hub. |
| [`Elbow_Strip`](stl/Elbow_Strip.stl) | 1 | 21 × 153 × 17 | Print outer face down, pin up. |
| [`Finger_Link_Inner`](stl/Finger_Link_Inner.stl) | 2 | 12 × 84 × 7 | Print on edge, on the flat that runs along both pins. Same part for the mirrored finger, turned over. |
| [`Finger_Link_Outer`](stl/Finger_Link_Outer.stl) | 2 | 8 × 84 × 7 | Print on edge, on the flat that runs along both pins. Same part for the mirrored finger, turned over. |
| [`Fingertip_A`](stl/Fingertip_A.stl) | 2 | 17 × 39 × 25 | Print back of the fingertip down. |
| [`Fingertip_B`](stl/Fingertip_B.stl) | 2 | 17 × 39 × 25 | Print back of the fingertip down. |
| [`Forearm_Spine`](stl/Forearm_Spine.stl) | 1 | 65 × 184 × 74 | Provisional until a servo is measured. Print flat, -x face down. |
| [`Knuckle_Segment_A`](stl/Knuckle_Segment_A.stl) | 2 | 22 × 59 × 18 | Print palm face down (z +5 on the bed). M3 x 10 at the middle joint. |
| [`Knuckle_Segment_B`](stl/Knuckle_Segment_B.stl) | 2 | 22 × 59 × 18 | Print palm face down (z +5 on the bed). M3 x 10 at the middle joint. |
| [`Palm_Back`](stl/Palm_Back.stl) | 1 | 104 × 103 × 17 | Print back of the hand down. |
| [`Palm_Front`](stl/Palm_Front.stl) | 1 | 104 × 99 × 15 | Print palm face down. |
| [`Roll_Disc`](stl/Roll_Disc.stl) | 1 | 82 × 16 × 82 | Print flat, tabs up. |
| [`Root_Bar`](stl/Root_Bar.stl) | 1 | 84 × 21 × 41 | Solid, 100% infill: it is tail weight. Print rear face down. |
| [`Root_Side`](stl/Root_Side.stl) | 2 | 19 × 132 × 66 | Two alike, the second turned over. Print outer face down, saddle up. |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 11 × 38 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](stl/Shoulder_Strip.stl) | 1 | 12 × 110 × 17 | Print outer face down, pin up. |
| [`Small_Crank`](stl/Small_Crank.stl) | 4 | 12 × 22 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Stand_Side_L`](stl/Stand_Side_L.stl) | 1 | 35 × 199 × 141 | Print outer face down, journal up. |
| [`Stand_Side_R`](stl/Stand_Side_R.stl) | 1 | 35 × 199 × 141 | Print outer face down, journal up. |
| [`Stand_Tie`](stl/Stand_Tie.stl) | 1 | 163 × 50 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Index`](stl/Strip_Index.stl) | 1 | 4 × 88 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Little`](stl/Strip_Little.stl) | 1 | 4 × 66 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Middle`](stl/Strip_Middle.stl) | 1 | 4 × 120 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Ring`](stl/Strip_Ring.stl) | 1 | 15 × 145 × 13 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print on edge, wide side of the bar down. |
| [`Tail_Block`](stl/Tail_Block.stl) | 1 | 99 × 63 × 76 | 40% infill: still a small counterweight, at least 90 g. Provisional until a servo is measured. Print rear face down. |
| [`Thumb`](stl/Thumb.stl) | 1 | 65 × 22 × 57 | Print standing on the hub. |
| [`Thumb_Shaft`](stl/Thumb_Shaft.stl) | 1 | 17 × 17 × 61 | Print standing on the horn socket. |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 196 × 63 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 196 × 36 | Print outer face down, elbow journal up. |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. V5: 8 servos, thumb servo in forearm, clamp on top
2. V5: built, joints, first checks
3. V5 finished: 8 servos, top clamp, free palm, review fixes
4. V5: rotation disc can be fitted from the rear; 726-pose sweep clear
5. V5: clamp screw tips enter the thread

</details>

---

[← V4](../v4-printed-parts-only/README.md) · [Overview](../../README.md) · [V6 →](../v6-top-pivot/README.md)
