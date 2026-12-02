# V3 · Cords and steel

> Driven both ways, no springs.

[← V2](../v2-spring-assisted/README.md) · [Overview](../../README.md) · [V4 →](../v4-printed-parts-only/README.md)

![V3 overview](images/overview.png)

## What it is

A spring-free redesign. Every finger is **driven both ways**, opening and closing, by cords that run in steel sheaths like bicycle brake cables. Forearm rotation and wrist bending return, which brings the count to nine servos. It is also the first model in which both joints of a finger are coupled and stop at a limit.

## Why

Without springs the servo controls the finger in both directions and does not waste torque on stretching an elastic. The sheaths let the finger servos sit behind the shoulder, where their weight balances the arm instead of loading it.

## How it works

- `Cord_Spool` and `Wrist_Spool` pull the cords; barrel adjusters set the tension.
- A steel coupling link in each finger makes the fingertip follow the first segment.
- Ball bearings (608ZZ, 6704ZZ, 623ZZ) carry the main joints.
- A gear pair turns the forearm.
- Steel ballast behind the shoulder and elbow balances the arm.
- Two `Locking_Link` parts allow a smaller build with seven servos.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The hand. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

Mechanically it is the most ambitious version, and that is its problem. It needs bearings, sheaths, adjusters, steel links, pins and ballast. It was stopped as an **unfinished checkpoint**. V4 answers with a strict rule about what the arm may be made of.

## In numbers

| | V3 (change from V2) |
|---|---|
| Servos | 9 (+2) |
| Driven axes | Shoulder, elbow, forearm rotation, wrist, 5 fingers |
| Finger drive | Cords in steel sheaths, both ways |
| Printed part designs | 37 (+21) |
| Printed pieces | 46 (+13) |
| Solid volume of printed parts | 696 cm³ (+11) |
| User parameters | 14 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V3.f3d`](cad/Robo_Arm_V3.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V3.step`](cad/Robo_Arm_V3.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Adjuster_Bracket_L`](stl/Adjuster_Bracket_L.stl) | 1 | 32 × 19 × 68 | – |
| [`Adjuster_Bracket_R`](stl/Adjuster_Bracket_R.stl) | 1 | 32 × 19 × 68 | – |
| [`Bundle_Guide`](stl/Bundle_Guide.stl) | 1 | 40 × 3 × 21 | – |
| [`Cord_Spool`](stl/Cord_Spool.stl) | 5 | 15 × 21 × 21 | – |
| [`Elbow_Crank`](stl/Elbow_Crank.stl) | 1 | 13 × 38 × 36 | – |
| [`Elbow_Root`](stl/Elbow_Root.stl) | 1 | 71 × 104 × 90 | – |
| [`Elbow_Servo_Mount`](stl/Elbow_Servo_Mount.stl) | 1 | 37 × 60 × 54 | – |
| [`Finger_Distal_Index`](stl/Finger_Distal_Index.stl) | 1 | 13 × 40 × 23 | – |
| [`Finger_Distal_Little`](stl/Finger_Distal_Little.stl) | 1 | 13 × 35 × 22 | – |
| [`Finger_Distal_Middle`](stl/Finger_Distal_Middle.stl) | 1 | 13 × 42 × 24 | – |
| [`Finger_Distal_Ring`](stl/Finger_Distal_Ring.stl) | 1 | 13 × 40 × 23 | – |
| [`Finger_Proximal_Index`](stl/Finger_Proximal_Index.stl) | 1 | 15 × 56 × 21 | – |
| [`Finger_Proximal_Little`](stl/Finger_Proximal_Little.stl) | 1 | 15 × 50 × 21 | – |
| [`Finger_Proximal_Middle`](stl/Finger_Proximal_Middle.stl) | 1 | 15 × 59 × 21 | – |
| [`Finger_Proximal_Ring`](stl/Finger_Proximal_Ring.stl) | 1 | 15 × 56 × 21 | – |
| [`Forearm_Frame`](stl/Forearm_Frame.stl) | 1 | 48 × 55 × 31 | – |
| [`Locking_Link`](stl/Locking_Link.stl) | 2 | 20 × 54 × 45 | – |
| [`Palm`](stl/Palm.stl) | 1 | 74 × 79 × 31 | – |
| [`Ring_Gear_Tube`](stl/Ring_Gear_Tube.stl) | 1 | 33 × 43 × 33 | – |
| [`Rod_End_Long`](stl/Rod_End_Long.stl) | 2 | 8 × 59 × 18 | – |
| [`Rod_End_Short`](stl/Rod_End_Short.stl) | 2 | 8 × 43 × 18 | – |
| [`Roll_Gear`](stl/Roll_Gear.stl) | 1 | 42 × 8 × 42 | – |
| [`Shoulder_Crank`](stl/Shoulder_Crank.stl) | 1 | 13 × 27 × 43 | – |
| [`Shoulder_Hub`](stl/Shoulder_Hub.stl) | 1 | 101 × 37 × 34 | – |
| [`Shoulder_Lever`](stl/Shoulder_Lever.stl) | 1 | 13 × 51 × 48 | – |
| [`Stand`](stl/Stand.stl) | 1 | 174 × 140 × 153 | – |
| [`Tail_Frame_L`](stl/Tail_Frame_L.stl) | 1 | 28 × 84 × 73 | – |
| [`Tail_Frame_R`](stl/Tail_Frame_R.stl) | 1 | 28 × 84 × 73 | – |
| [`Thumb_Distal`](stl/Thumb_Distal.stl) | 1 | 13 × 41 × 26 | – |
| [`Thumb_Proximal`](stl/Thumb_Proximal.stl) | 1 | 15 × 56 × 21 | – |
| [`Upper_Arm_Plate_L`](stl/Upper_Arm_Plate_L.stl) | 1 | 7 × 202 × 42 | – |
| [`Upper_Arm_Plate_R`](stl/Upper_Arm_Plate_R.stl) | 1 | 7 × 202 × 42 | – |
| [`Upper_Arm_Spacer`](stl/Upper_Arm_Spacer.stl) | 3 | 37 × 7 × 7 | – |
| [`Window_Comb`](stl/Window_Comb.stl) | 1 | 37 × 6 × 24 | – |
| [`Wrist_Spool`](stl/Wrist_Spool.stl) | 1 | 15 × 21 × 21 | – |
| [`Wrist_Stop_Block`](stl/Wrist_Stop_Block.stl) | 1 | 9 × 9 × 27 | – |
| [`Wrist_Yoke`](stl/Wrist_Yoke.stl) | 1 | 39 × 34 × 22 | – |

</details>

<details>
<summary><b>Steel parts, not printed</b></summary>

- `Coupling_Link_Index_STEEL` × 1
- `Coupling_Link_Middle_STEEL` × 1
- `Coupling_Link_Ring_STEEL` × 1
- `Coupling_Link_Little_STEEL` × 1
- `Coupling_Link_Thumb_STEEL` × 1
- `Knuckle_Rod_STEEL` × 1
- `Finger_Pin_STEEL` × 5
- `Thumb_Pin_STEEL` × 1
- `Sheath_Stop_4mm_STEEL` × 10
- `Tail_Ballast_STEEL` × 1
- `Elbow_Ballast_STEEL` × 1
- `Shoulder_Rod_M4_STEEL` × 1
- `Elbow_Rod_M4_STEEL` × 1
- `Locking_Slug_55g_STEEL` × 2

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. Version 3 start: copy of V2 before the spring-free rebuild
2. Gate 1 milestone: spring-free hand modelled, joints not added yet
3. Gate 1: spring-free hand only. Five digits driven both ways, real coupled finger joints with limits. Arm not built; waiting for spec 1.1.
4. Gate 1 complete: spring-free hand only. Five digits driven both ways, coupled finger joints with limits. Arm not built; waiting for spec 1.1.
5. Step 1: hand to spec 1.2, wrist at Y 220, steel sheaths and metal stops
6. Step 2: arm structure to spec 1.2 with real joints, rods and bought parts
7. Step 3: replaceable cord parts, steel sheath routes, 7-servo locking links
8. Gate 3: full arm to spec 1.2, checked; 9-servo and 7-servo builds
9. Gate 3: servo screw holes and horn seat now follow the user parameters
10. Checkpoint: spec 1.2 with steel and cords, unfinished, superseded

</details>

---

[← V2](../v2-spring-assisted/README.md) · [Overview](../../README.md) · [V4 →](../v4-printed-parts-only/README.md)
