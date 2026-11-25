# V1 · Direct drive

> A servo in every joint.

[Overview](../../README.md) · [V2 →](../v2-spring-assisted/README.md)

![V1 overview](images/overview.png)

## What it is

A complete arm and hand with **twelve MG996R servos**. Seven sit directly in the arm joints: shoulder flexion, shoulder abduction, upper arm rotation, elbow, forearm rotation, wrist flexion and wrist side to side. The other five sit in a bay behind the palm, and each one winds the tendon of one finger on a spool.

## Why

Direct drive is the shortest path from an idea to a moving model. The servo horn *is* the joint, so there are no linkages to design, and one bracket can be repeated all along the arm. Ten part designs are enough for the whole machine.

## How it works

- `Joint_Bracket` and `Joint_Fork` repeat along the arm and hold one servo each.
- `Turntable` and `Turntable_Collar` carry the three rotating axes.
- `Servo_Bay` holds the five finger servos, and a `Tendon_Spool` sits on each horn.
- All servo sizes are user parameters, so the servo can be swapped without redrawing the parts.

| | |
|---|---|
| ![Hand](images/hand.png) | ![Hand, back](images/hand-back.png) |
| The hand. | The hand from the other side. |
| ![Side](images/side.png) | ![Back](images/back.png) |
| Front view. | The arm from behind. |

## What it taught

Every joint has to lift all the servos that come after it, and the heaviest group, the five finger servos, sits near the far end. That makes the shoulder the weak point. V2 starts from this problem.

## In numbers

| | V1 |
|---|---|
| Servos | 12 |
| Driven axes | 7 arm axes, 5 fingers |
| Finger drive | Tendon spool per finger |
| Printed part designs | 10 |
| Printed pieces | 35 |
| Solid volume of printed parts | 832 cm³ |
| User parameters | 12 |

The volume is that of the CAD solids. A print with infill uses less plastic.

## Files

- [`cad/Robo_Arm_V1.f3d`](cad/Robo_Arm_V1.f3d): Fusion design with full timeline and parameters
- [`cad/Robo_Arm_V1.step`](cad/Robo_Arm_V1.step): neutral format for other CAD programs
- [`stl/`](stl): one STL per printed part, in millimetres
- [`parameters.csv`](parameters.csv): all user parameters

<details>
<summary><b>Printed parts</b></summary>

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Finger_Distal`](stl/Finger_Distal.stl) | 5 | 17 × 39 × 18 | – |
| [`Finger_Proximal`](stl/Finger_Proximal.stl) | 5 | 17 × 53 × 18 | – |
| [`Joint_Bracket`](stl/Joint_Bracket.stl) | 7 | 28 × 64 × 36 | – |
| [`Joint_Fork`](stl/Joint_Fork.stl) | 4 | 38 × 45 × 69 | – |
| [`Palm`](stl/Palm.stl) | 1 | 117 × 80 × 18 | – |
| [`Servo_Bay`](stl/Servo_Bay.stl) | 1 | 95 × 136 × 38 | – |
| [`Shoulder_Base`](stl/Shoulder_Base.stl) | 1 | 110 × 110 × 6 | – |
| [`Tendon_Spool`](stl/Tendon_Spool.stl) | 5 | 28 × 28 × 8 | – |
| [`Turntable`](stl/Turntable.stl) | 3 | 56 × 56 × 8 | – |
| [`Turntable_Collar`](stl/Turntable_Collar.stl) | 3 | 56 × 67 × 15 | – |

</details>

<details>
<summary><b>Save notes from Fusion 360</b></summary>

1. Version 1: direct-drive arm and hand, 12 servos

</details>

---

[Overview](../../README.md) · [V2 →](../v2-spring-assisted/README.md)
