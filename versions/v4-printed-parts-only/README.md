# V4 · Printed parts only

> Only printed parts, servos and M3 screws.

[← V3](../v3-spring-free-cords/README.md) · [Overview](../../README.md) · [V5 →](../v5-free-palm/README.md)

![V4 overview](images/overview.png)

## What it is

A clean restart under one rule: **printed parts, MG996R servos and M3 screws only**. No bearings, no steel, no cords. The arm now hangs from a stand that clamps to a table, and rigid printed strips push and pull the fingers.

## Why

V3 showed that a clever mechanism is useless if it is hard to buy and build. With this rule, anyone with a 3D printer, nine servos and a bag of M3 screws has everything that the model needs.

## How it works

- Small cranks drive the strips `Strip_Index` to `Strip_Little`. Guided pins carry the motion across the wrist to the finger links.
- A `Coupling` in each finger bends the fingertip together with the first segment.
- Printed journals replace the ball bearings.
- `Tail_Block` is printed solid as a counterweight, so even the ballast is printed.
- Parameters grow from 14 to 46 and now include every fit and clearance.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The hand. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

The rule works, and every later version keeps the printed-parts approach. Two things are still in the way: the thumb servo sits inside the palm, and the heavy counterweight and tall stand cost a lot of plastic.

## In numbers

| | V4 (change from V3) |
|---|---|
| Servos | 9 (same) |
| Driven axes | Shoulder, elbow, forearm rotation, wrist, thumb, 4 fingers |
| Finger drive | Printed push-pull strips |
| Printed part designs | 35 (-2) |
| Printed pieces | 51 (+5) |
| Solid volume of printed parts | 1149 cm³ (+453) |
| User parameters | 46 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V4.f3d`](cad/Robo_Arm_V4.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V4.step`](cad/Robo_Arm_V4.step): neutral format for other CAD programs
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
| [`Finger_Lock`](stl/Finger_Lock.stl) | 1 | 6 × 23 × 14 | OPTIONAL, print 2, only while the ring and little servos are not fitted. Sits in the guide slot and the empty strip lane and holds the guided pin 4 mm behind the wrist axis. Parked and hidden beside the stand. Print standing on the plug ends. |
| [`Fingertip_A`](stl/Fingertip_A.stl) | 2 | 17 × 39 × 25 | Print back of the fingertip down. |
| [`Fingertip_B`](stl/Fingertip_B.stl) | 2 | 17 × 39 × 25 | Print back of the fingertip down. |
| [`Forearm_Spine`](stl/Forearm_Spine.stl) | 1 | 15 × 184 × 72 | Provisional until a servo is measured. Print flat, -x face down. |
| [`Knuckle_Segment_A`](stl/Knuckle_Segment_A.stl) | 2 | 22 × 59 × 18 | Print palm face down (z +5 on the bed). M3 x 10 at the middle joint. |
| [`Knuckle_Segment_B`](stl/Knuckle_Segment_B.stl) | 2 | 22 × 59 × 18 | Print palm face down (z +5 on the bed). M3 x 10 at the middle joint. |
| [`Palm_Back`](stl/Palm_Back.stl) | 1 | 97 × 67 × 14 | Print back of the hand down. |
| [`Palm_Front`](stl/Palm_Front.stl) | 1 | 97 × 63 × 39 | Provisional until a servo is measured. Print standing on the wrist end. The thumb servo drops in from the palm side and is held by its ear screws. |
| [`Roll_Disc`](stl/Roll_Disc.stl) | 1 | 82 × 16 × 82 | Print flat, tabs up. |
| [`Root_Bar`](stl/Root_Bar.stl) | 1 | 84 × 21 × 41 | Solid, 100% infill: it is tail weight. Print rear face down. |
| [`Root_Side`](stl/Root_Side.stl) | 2 | 19 × 132 × 66 | Two alike, the second turned over. Print outer face down, saddle up. |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 11 × 38 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](stl/Shoulder_Strip.stl) | 1 | 12 × 110 × 17 | Print outer face down, pin up. |
| [`Small_Crank`](stl/Small_Crank.stl) | 4 | 12 × 22 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Stand_Side_L`](stl/Stand_Side_L.stl) | 1 | 35 × 203 × 219 | Print outer face down, journal up. |
| [`Stand_Side_R`](stl/Stand_Side_R.stl) | 1 | 35 × 203 × 219 | Print outer face down, journal up. |
| [`Stand_Tie`](stl/Stand_Tie.stl) | 1 | 163 × 86 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Index`](stl/Strip_Index.stl) | 1 | 4 × 88 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Little`](stl/Strip_Little.stl) | 1 | 4 × 66 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Middle`](stl/Strip_Middle.stl) | 1 | 4 × 120 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Ring`](stl/Strip_Ring.stl) | 1 | 15 × 145 × 13 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print on edge, wide side of the bar down. |
| [`Strip_Wrist`](stl/Strip_Wrist.stl) | 1 | 4 × 46 × 14 | Print flat. Slotted eye on the crank. |
| [`Tail_Block`](stl/Tail_Block.stl) | 1 | 99 × 63 × 76 | Solid, 100% infill: it is the counterweight. Provisional until a servo is measured. Print rear face down. |
| [`Thumb`](stl/Thumb.stl) | 1 | 56 × 22 × 41 | Print standing on the horn side. |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 196 × 55 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 196 × 36 | Print outer face down, elbow journal up. |
| [`Wrist_Block`](stl/Wrist_Block.stl) | 2 | 82 × 30 × 11 | Provisional until a servo is measured. Two alike, the second turned over. Print outer face down, lanes up. |
| [`Wrist_Cheek`](stl/Wrist_Cheek.stl) | 2 | 14 × 46 × 34 | Two alike, the second turned over. Print outer face down, pins up. |
| [`Wrist_Crank`](stl/Wrist_Crank.stl) | 1 | 22 × 26 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. V4: printed parts, MG996R servos and M3 screws only
2. Fingers, wrist, spine and hand built; checked for overlap
3. Whole arm built, joints with limits
4. Joints, assembly fixes, finger lock
5. V4 finished: joints, checks, assembly fixes

</details>

---

[← V3](../v3-spring-free-cords/README.md) · [Overview](../../README.md) · [V5 →](../v5-free-palm/README.md)
