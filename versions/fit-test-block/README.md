# Fit test block

[Overview](../../README.md)

![Fit test block](images/overview.png)

Four small parts that check the clearances before any large part is printed. They were made for V5 and use the same clearance parameters as the arm.

**Why:** the arm depends on printed journals, servo pockets and a printed M20 thread. If a clearance is wrong on your printer, this print shows it with about 20 cm³ of plastic instead of several hundred.

| Part | Qty | Size (mm) | Notes |
|---|:-:|---|---|
| [`Test_Base`](stl/Test_Base.stl) | 1 | 106 × 28 × 20 | Print flat, no supports. |
| [`Test_Strip`](stl/Test_Strip.stl) | 1 | 4 × 42 × 19 | Print flat. Small eye: crank pin. Large eye: journal. |
| [`Test_Crank`](stl/Test_Crank.stl) | 1 | 12 × 22 × 14 | Same as Small_Crank. Print horn side down. |
| [`Test_Clamp_Screw`](stl/Test_Clamp_Screw.stl) | 1 | 27 × 27 × 14 | Print knob down. M20 x 2.5, made 0.4 undersize, as in V5. |

## Files

- [`cad/Robo_Arm_Test_Block.f3d`](cad/Robo_Arm_Test_Block.f3d)
- [`cad/Robo_Arm_Test_Block.step`](cad/Robo_Arm_Test_Block.step)
- [`stl/`](stl)
