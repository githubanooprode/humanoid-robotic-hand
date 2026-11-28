# V2 · Spring assisted

> Fewer servos, moved towards the base.

[← V1](../v1-direct-drive/README.md) · [Overview](../../README.md) · [V3 →](../v3-spring-free-cords/README.md)

![V2 overview](images/overview.png)

## What it is

The arm drops from twelve servos to **seven**. Shoulder and elbow are now driven through cranks, push rods and levers, so their servos no longer have to sit in the joint. Elastics at the shoulder, elbow and fingers help the servos.

## Why

Taking five servos off the arm removes weight exactly where it hurts most. A lever also adds torque: the shoulder crank is 20 mm and its lever 40 mm, so the joint gets about twice the servo torque and moves half as far.

## How it works

- `Servo_Crank` → `Push_Rod` → lever, once for the shoulder and once for the elbow.
- Light side plates (`Upper_Arm_Plate`, `Forearm_Beam`) replace the chain of brackets.
- `Tendon_Guide` leads the finger tendons through the centre of the `Wrist_Rotator`.
- The model is static. It has no movable joints yet.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The hand. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Side view. | The arm from behind. |

## What it taught

Printed volume falls by 18 %, but the design depends on elastics that must be tuned for every joint, and they pull against the servo all the time. The next version removes them.

## In numbers

| | V2 (change from V1) |
|---|---|
| Servos | 7 (-5) |
| Driven axes | Shoulder, elbow, 5 fingers |
| Finger drive | Tendon spool, elastic return |
| Printed part designs | 16 (+6) |
| Printed pieces | 33 (-2) |
| Solid volume of printed parts | 685 cm³ (-147) |
| User parameters | 16 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V2.f3d`](cad/Robo_Arm_V2.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V2.step`](cad/Robo_Arm_V2.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Base_Foot`](stl/Base_Foot.stl) | 1 | 120 × 120 × 6 | – |
| [`Elbow_Lever`](stl/Elbow_Lever.stl) | 2 | 6 × 78 × 46 | – |
| [`Elbow_Servo_Bay`](stl/Elbow_Servo_Bay.stl) | 1 | 95 × 136 × 38 | – |
| [`Elbow_Servo_Frame`](stl/Elbow_Servo_Frame.stl) | 1 | 109 × 29 × 68 | – |
| [`Finger_Distal`](stl/Finger_Distal.stl) | 5 | 17 × 39 × 18 | – |
| [`Finger_Proximal`](stl/Finger_Proximal.stl) | 5 | 17 × 53 × 18 | – |
| [`Forearm_Beam`](stl/Forearm_Beam.stl) | 1 | 80 × 66 × 62 | – |
| [`Palm_Light`](stl/Palm_Light.stl) | 1 | 117 × 99 × 23 | – |
| [`Push_Rod`](stl/Push_Rod.stl) | 2 | 10 × 115 × 5 | – |
| [`Servo_Crank`](stl/Servo_Crank.stl) | 2 | 42 × 28 × 6 | – |
| [`Shoulder_Deck`](stl/Shoulder_Deck.stl) | 1 | 132 × 84 × 50 | – |
| [`Shoulder_Side`](stl/Shoulder_Side.stl) | 2 | 6 × 84 × 141 | – |
| [`Tendon_Guide`](stl/Tendon_Guide.stl) | 1 | 54 × 7 × 14 | – |
| [`Tendon_Spool`](stl/Tendon_Spool.stl) | 5 | 28 × 28 × 8 | – |
| [`Upper_Arm_Plate`](stl/Upper_Arm_Plate.stl) | 2 | 5 × 215 × 49 | – |
| [`Wrist_Rotator`](stl/Wrist_Rotator.stl) | 1 | 50 × 27 × 50 | – |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. Version 2: light lever arm, 7 MG996R servos
2. Spring-assisted version: 7 x MG996R, lever and push-rod shoulder and elbow, needs elastics at shoulder, elbow and fingers. Static model, no movable joints. Superseded by the spring-free design.

</details>

---

[← V1](../v1-direct-drive/README.md) · [Overview](../../README.md) · [V3 →](../v3-spring-free-cords/README.md)
