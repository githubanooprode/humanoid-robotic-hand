# V6 · Top pivot

> Shoulder at the top, counterweight gone.

[← V5](../v5-free-palm/README.md) · [Overview](../../README.md) · [V7 →](../v7-separate-joints/README.md)

![V6 overview](images/overview.png)

## What it is

The shoulder pivot moves to the **top end of the upper arm**, where a human shoulder is. The counterweight block disappears. The elbow servo moves to the front into a new `Biceps_Block`, which also joins the two arm plates.

## Why

In V4 and V5 the pivot sat part of the way down the arm so that a tail could balance it. That made the arm bulky and did not look or move like a human arm. With the pivot on top, the servo does the structural work that dead weight did before.

## How it works

- Shoulder to elbow grows from 60 mm to 95 mm.
- The shoulder crank shrinks to 17.8 mm on a 42 mm lever, about 2.4 : 1, to make up for the lost counterweight.
- Shoulder travel is limited to 47° as the price for that torque.
- `Tail_Block` is replaced by `Biceps_Block`.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The hand. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

Printed volume drops by 19 % in a single step, the biggest saving since V2. The proportions are now human, but shoulder and elbow are still nested into each other and the wrist cannot bend.

## In numbers

| | V6 (change from V5) |
|---|---|
| Servos | 8 (same) |
| Driven axes | Shoulder, elbow, forearm rotation, thumb, 4 fingers |
| Finger drive | Printed push-pull strips |
| Printed part designs | 31 (same) |
| Printed pieces | 45 (same) |
| Solid volume of printed parts | 944 cm³ (-215) |
| User parameters | 44 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V6.f3d`](cad/Robo_Arm_V6.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V6.step`](cad/Robo_Arm_V6.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Biceps_Block`](stl/Biceps_Block.stl) | 1 | 99 × 62 × 32 | Holds the elbow servo and joins the two arm plates. Provisional until a servo is measured. Print front face down. |
| [`Clamp_Screw`](stl/Clamp_Screw.stl) | 2 | 33 × 33 × 60 | Print knob down. Thread M20 x 2.5, made 0.4 undersize. |
| [`Coupling`](stl/Coupling.stl) | 4 | 6 × 48 × 9 | Print flat, pins up. Turn over for index and ring. |
| [`Elbow_Crank`](stl/Elbow_Crank.stl) | 1 | 15 × 45 × 18 | Print outer face down, hub and pin up. The horn arms are cut flush with the hub. |
| [`Elbow_Strip`](stl/Elbow_Strip.stl) | 1 | 21 × 107 × 17 | Print outer face down, pin up. |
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
| [`Root_Side`](stl/Root_Side.stl) | 2 | 19 × 153 × 62 | Two alike, the second turned over. Print outer face down, saddle up. |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 11 × 35 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](stl/Shoulder_Strip.stl) | 1 | 12 × 79 × 17 | Print outer face down, pin up. |
| [`Small_Crank`](stl/Small_Crank.stl) | 4 | 12 × 22 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Stand_Side_L`](stl/Stand_Side_L.stl) | 1 | 35 × 111 × 113 | Print outer face down, journal up. |
| [`Stand_Side_R`](stl/Stand_Side_R.stl) | 1 | 35 × 111 × 113 | Print outer face down, journal up. |
| [`Stand_Tie`](stl/Stand_Tie.stl) | 1 | 163 × 50 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Index`](stl/Strip_Index.stl) | 1 | 4 × 88 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Little`](stl/Strip_Little.stl) | 1 | 4 × 66 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Middle`](stl/Strip_Middle.stl) | 1 | 4 × 120 × 14 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print flat. |
| [`Strip_Ring`](stl/Strip_Ring.stl) | 1 | 15 × 145 × 13 | Turn-lock eye goes on the crank, thin eye on the guided pin. Print on edge, wide side of the bar down. |
| [`Thumb`](stl/Thumb.stl) | 1 | 65 × 22 × 57 | Print standing on the hub. |
| [`Thumb_Shaft`](stl/Thumb_Shaft.stl) | 1 | 17 × 17 × 61 | Print standing on the horn socket. |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 138 × 95 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 138 × 95 | Print outer face down, elbow journal up. |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. V6: shoulder pivot at the top end of the arm
2. V6: pivot at the top end, elbow servo in front, joints
3. V6 finished: pivot at the top end
4. V6 finished: pivot at the top end

</details>

---

[← V5](../v5-free-palm/README.md) · [Overview](../../README.md) · [V7 →](../v7-separate-joints/README.md)
