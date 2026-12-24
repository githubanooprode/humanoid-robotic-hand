# Build guide · V9

[← Overview](../README.md)

> [!IMPORTANT]
> The servo sizes in the model are assumed. Measure one MG996R first and update the parameters that start with `MEASURE`.

## Shopping list

| Item | Qty |
|---|:-:|
| M3 locknut | 20 |
| M3 × 10 screw | 6 |
| M3 × 12 screw | 4 |
| M3 × 15 screw | 10 |
| MG996R servo | 8 |
| String, one piece per finger and thumb | 5 |
| Rubber bands, one per finger and thumb | 5 |

The plastic servo horns and their screws come from the servo bags. Six horns are cut flush with the crank or wheel hub on both sides, and two keep one arm (shoulder and wrist).

## 1. Check the fit

Print the [fit test block](../versions/fit-test-block/README.md) and try a servo, a horn and an M3 locknut in it. If something is too tight or too loose, change the matching parameter:

| Parameter | Value | Fit |
|---|---|---|
| `servo_gap` | 0.2 mm | case in window, total |
| `horn_gap` | 0.2 mm | horn in pocket, total |
| `fit_fixed` | 0.2 mm | fixed fits, total |
| `fit_pin8` | 0.3 mm | pins 8 and 10, on diameter |
| `fit_j12` | 0.35 mm | arm and wrist journals, on diameter |
| `fit_base` | 0.3 mm | finger base journals, on diameter |
| `fit_small` | 0.3 mm | lever and coupling pins, on diameter |
| `m3_hole` | 3.4 mm | M3 clearance hole |
| `nut_af` | 5.8 mm | M3 locknut pocket across flats |
| `nut_h` | 4.3 mm | M3 locknut slot height |

## 2. Print the parts

| Part | Qty | Size (mm) | Print notes |
|---|:-:|---|---|
| [`Biceps_Block`](../versions/v9-string-and-rubber-band/stl/Biceps_Block.stl) | 1 | 99 × 61 × 32 | Holds the elbow servo in the middle of the upper arm and joins the two arm plates. Provisional until a servo is measured. Print front face down. |
| [`Clamp_Screw`](../versions/v9-string-and-rubber-band/stl/Clamp_Screw.stl) | 2 | 33 × 33 × 60 | Print knob down. Thread M20 x 2.5, made 0.4 undersize. |
| [`Elbow_Crank`](../versions/v9-string-and-rubber-band/stl/Elbow_Crank.stl) | 1 | 16 × 46 × 18 | Print outer face down, hub and pin up. The horn arms are cut flush with the hub. |
| [`Elbow_Strip`](../versions/v9-string-and-rubber-band/stl/Elbow_Strip.stl) | 1 | 21 × 87 × 17 | Print outer face down, pin up. |
| [`Elbow_Yoke_L`](../versions/v9-string-and-rubber-band/stl/Elbow_Yoke_L.stl) | 1 | 48 × 46 × 78 | Elbow bearing of the forearm. Print outer face down. |
| [`Elbow_Yoke_R`](../versions/v9-string-and-rubber-band/stl/Elbow_Yoke_R.stl) | 1 | 48 × 57 × 78 | Elbow bearing of the forearm. Print outer face down. |
| [`Finger_Wheel`](../versions/v9-string-and-rubber-band/stl/Finger_Wheel.stl) | 4 | 9 × 26 × 26 | String wheel on the finger servo. One groove. Print horn side down. |
| [`Fingertip_A`](../versions/v9-string-and-rubber-band/stl/Fingertip_A.stl) | 2 | 17 × 40 × 24 | Print back of the fingertip down. The string is knotted in the recess at the end. The rubber band hooks into the back. |
| [`Fingertip_B`](../versions/v9-string-and-rubber-band/stl/Fingertip_B.stl) | 2 | 17 × 40 × 24 | Print back of the fingertip down. The string is knotted in the recess at the end. The rubber band hooks into the back. |
| [`Forearm_Spine`](../versions/v9-string-and-rubber-band/stl/Forearm_Spine.stl) | 1 | 65 × 187 × 74 | Provisional until a servo is measured. Print flat, -x face down. |
| [`Knuckle_Segment_A`](../versions/v9-string-and-rubber-band/stl/Knuckle_Segment_A.stl) | 2 | 22 × 60 × 20 | Print palm face down. M3 x 10 at the middle joint. String tube on the palm side, channel for the rubber band on the back. |
| [`Knuckle_Segment_B`](../versions/v9-string-and-rubber-band/stl/Knuckle_Segment_B.stl) | 2 | 22 × 60 × 20 | Print palm face down. M3 x 10 at the middle joint. String tube on the palm side, channel for the rubber band on the back. |
| [`Palm_Back`](../versions/v9-string-and-rubber-band/stl/Palm_Back.stl) | 1 | 105 × 68 × 17 | Print back of the hand down. Hooks for the rubber bands are cut into the back. |
| [`Palm_Front`](../versions/v9-string-and-rubber-band/stl/Palm_Front.stl) | 1 | 105 × 64 × 15 | Print palm face down. Holds the string tubes. |
| [`Shoulder_Crank`](../versions/v9-string-and-rubber-band/stl/Shoulder_Crank.stl) | 1 | 11 × 32 × 17 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Shoulder_Strip`](../versions/v9-string-and-rubber-band/stl/Shoulder_Strip.stl) | 1 | 12 × 85 × 17 | Print outer face down, pin up. |
| [`Stand_Side_L`](../versions/v9-string-and-rubber-band/stl/Stand_Side_L.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Side_R`](../versions/v9-string-and-rubber-band/stl/Stand_Side_R.stl) | 1 | 35 × 114 × 119 | Print outer face down, journal up. |
| [`Stand_Tie`](../versions/v9-string-and-rubber-band/stl/Stand_Tie.stl) | 1 | 163 × 50 × 12 | Print flat. Slides in from below; the table top holds it. |
| [`Strip_Wrist`](../versions/v9-string-and-rubber-band/stl/Strip_Wrist.stl) | 1 | 4 × 72 × 14 | Print flat. Slotted eye on the crank. |
| [`Thumb`](../versions/v9-string-and-rubber-band/stl/Thumb.stl) | 1 | 65 × 22 × 57 | Print standing on the hub. |
| [`Thumb_Shaft`](../versions/v9-string-and-rubber-band/stl/Thumb_Shaft.stl) | 1 | 13 × 13 × 40 | Shaft of the thumb with a string groove. Print standing on the plain end, with a brim. |
| [`Thumb_Wheel`](../versions/v9-string-and-rubber-band/stl/Thumb_Wheel.stl) | 1 | 19 × 19 × 15 | String wheel on the thumb servo. One groove. Print horn side down. |
| [`Upper_Arm_Plate_L`](../versions/v9-string-and-rubber-band/stl/Upper_Arm_Plate_L.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Upper_Arm_Plate_R`](../versions/v9-string-and-rubber-band/stl/Upper_Arm_Plate_R.stl) | 1 | 14 × 159 × 93 | Print outer face down, elbow journal up. |
| [`Wrist_Cheek`](../versions/v9-string-and-rubber-band/stl/Wrist_Cheek.stl) | 1 | 14 × 51 × 39 | Outer half of the wrist hinge with the lever the wrist servo pushes and pulls. Print outer face down, pins up. |
| [`Wrist_Crank`](../versions/v9-string-and-rubber-band/stl/Wrist_Crank.stl) | 1 | 22 × 26 × 14 | Print horn side down, pin up. Horn is trimmed to one arm. |
| [`Wrist_Guide_Back`](../versions/v9-string-and-rubber-band/stl/Wrist_Guide_Back.stl) | 1 | 80 × 30 × 12 | Leads the five strings through the wrist axis. Print outer face down, grooves up. |
| [`Wrist_Guide_Palm_Side`](../versions/v9-string-and-rubber-band/stl/Wrist_Guide_Palm_Side.stl) | 1 | 80 × 30 × 12 | Leads the five strings through the wrist axis. Print outer face down, grooves up. |
| [`Wrist_Pin`](../versions/v9-string-and-rubber-band/stl/Wrist_Pin.stl) | 1 | 21 × 42 × 16 | Inner half of the wrist hinge, turns in the eye of the spine. Print the flat side down, pin up. |

The longest part is 187 mm, so a 220 × 220 mm print bed is large enough. The STL files are in the position of the CAD model. Turn them in the slicer as described in the notes.

## 3. Assemble

This order follows from how the parts enclose each other. It has not been tried on a printed arm yet.

1. **Stand:** join `Stand_Side_L` and `Stand_Side_R` with `Stand_Tie`, then turn in the two clamp screws.
2. **Upper arm:** put the elbow servo into `Biceps_Block` and close it with the two `Upper_Arm_Plate` parts.
3. **Forearm:** fit the finger, thumb and wrist servos to `Forearm_Spine`, then add the elbow yokes.
4. **Wheels and cranks:** centre every servo electrically *before* the horn goes on.
5. **Levers:** connect the shoulder, elbow and wrist strips.
6. **Hand:** join the finger segments with M3 × 10 screws and place them between `Palm_Front` and `Palm_Back`.
7. **Strings:** lead each string from its wheel through the wrist guide and the palm to the fingertip, and knot it there with the finger open.
8. **Rubber bands:** hook each band into the fingertip and into the back of the palm.

Move every joint slowly by hand before you switch the servos on.
