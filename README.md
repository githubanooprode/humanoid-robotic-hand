<div align="center">

# Humanoid Robotic Hand

**A 3D-printable hand and arm. Eight hobby servos, five strings, a few rubber bands.**

![Design](https://img.shields.io/badge/design-V9-c4532d) ![CAD](https://img.shields.io/badge/CAD-Fusion%20360-2b2b2b) ![Servos](https://img.shields.io/badge/servos-8%20×%20MG996R-1f2a44) ![Stage](https://img.shields.io/badge/stage-CAD%20prototype-8a8a8a) [![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-4c8c4a)](LICENSE)

<img src="docs/images/hero.png" width="880" alt="V9 arm and hand">

[The story](#nine-versions-one-idea-at-a-time) · [How it works](#how-it-works) · [Build it](#build-it) · [Open the CAD](#open-the-design-on-any-computer) · [Changelog](CHANGELOG.md)

</div>

A humanoid hand on a lightweight arm, designed in Fusion 360 for 3D printing and standard MG996R hobby servos. It clamps to a table edge and hangs down like a human arm. This repository holds the finished design **and the way it got there**: nine versions, each with its CAD files, screenshots, and the reasons behind it.

> **Want to use this design commercially, or work together on it?** Get in touch on [LinkedIn](https://www.linkedin.com/in/anooprode) or through my [portfolio](https://anoop.base44.app).

<div align="center">
<img src="docs/images/hand-motion.gif" width="400" alt="Hand closing"> <img src="docs/images/arm-motion.gif" width="400" alt="Elbow and shoulder lifting the arm">

<sub>Joint motion of the V9 CAD model. The strings are drawn for the open hand and do not follow the motion.</sub>
</div>

## At a glance

| | V9 |
|---|---|
| Driven axes | 8: shoulder, elbow, wrist, thumb, index, middle, ring, little |
| Servos | 8 × MG996R, one type for every joint |
| Finger drive | One string closes, one rubber band opens |
| Printed parts | 38 pieces from 30 designs, the longest 187 mm |
| Fasteners | M3 screws and locknuts only |
| Size | Hand about 16 cm long, arm about 45 cm with clamp |
| Parameters | 45, from servo size to bearing clearance |

## Nine versions, one idea at a time

<img src="docs/images/evolution.png" width="900" alt="V1 to V9">

The design did not grow in a straight line. Three questions pushed it forward.

**Where should the weight go?** V1 put a servo in every joint, so the shoulder had to lift eleven others. V2 moved servos towards the base and used levers. V3 to V5 balanced the arm with weights. V6 found the better answer: put the shoulder at the top, use a stronger lever ratio, and delete the counterweight.

**What may it be made of?** V3 was the cleverest mechanism and the hardest to build, with bearings, steel links and sheathed cords. V4 threw all of that out and allowed only printed parts, servos and M3 screws. Every version since then has been simple to source.

**How should a finger move?** Spools, sheathed cords, rigid strips, string pairs, and finally one string with a rubber band. The last one looks the simplest, and it took all the others to get there.

| | Version | Key idea | Servos | Printed pieces | Finger drive |
|:-:|---|---|:-:|:-:|---|
| <a href="versions/v1-direct-drive/README.md"><img src="versions/v1-direct-drive/images/overview.png" width="110" alt="V1"></a> | **[V1 · Direct drive](versions/v1-direct-drive/README.md)** | A servo in every joint. | 12 | 35 | Tendon spool per finger |
| <a href="versions/v2-spring-assisted/README.md"><img src="versions/v2-spring-assisted/images/overview.png" width="110" alt="V2"></a> | **[V2 · Spring assisted](versions/v2-spring-assisted/README.md)** | Fewer servos, moved towards the base. | 7 | 33 | Tendon spool, elastic return |
| <a href="versions/v3-spring-free-cords/README.md"><img src="versions/v3-spring-free-cords/images/overview.png" width="110" alt="V3"></a> | **[V3 · Cords and steel](versions/v3-spring-free-cords/README.md)** | Driven both ways, no springs. | 9 | 46 | Cords in steel sheaths, both ways |
| <a href="versions/v4-printed-parts-only/README.md"><img src="versions/v4-printed-parts-only/images/overview.png" width="110" alt="V4"></a> | **[V4 · Printed parts only](versions/v4-printed-parts-only/README.md)** | Only printed parts, servos and M3 screws. | 9 | 51 | Printed push-pull strips |
| <a href="versions/v5-free-palm/README.md"><img src="versions/v5-free-palm/images/overview.png" width="110" alt="V5"></a> | **[V5 · Free palm](versions/v5-free-palm/README.md)** | Thumb servo out of the palm, clamp on top. | 8 | 45 | Printed push-pull strips |
| <a href="versions/v6-top-pivot/README.md"><img src="versions/v6-top-pivot/images/overview.png" width="110" alt="V6"></a> | **[V6 · Top pivot](versions/v6-top-pivot/README.md)** | Shoulder at the top, counterweight gone. | 8 | 45 | Printed push-pull strips |
| <a href="versions/v7-separate-joints/README.md"><img src="versions/v7-separate-joints/images/overview.png" width="110" alt="V7"></a> | **[V7 · Separate joints](versions/v7-separate-joints/README.md)** | Three clear arm joints, and the wrist bends again. | 8 | 51 | Printed push-pull strips |
| <a href="versions/v8-string-driven/README.md"><img src="versions/v8-string-driven/images/overview.png" width="110" alt="V8"></a> | **[V8 · String driven](versions/v8-string-driven/README.md)** | Strips replaced by strings. | 8 | 38 | Two strings per finger |
| <a href="versions/v9-string-and-rubber-band/README.md"><img src="versions/v9-string-and-rubber-band/images/overview.png" width="110" alt="V9"></a> | **[V9 · String and rubber band](versions/v9-string-and-rubber-band/README.md)** | One string closes, a rubber band opens. | 8 | 38 | One string, one rubber band |


Each version page answers the same questions: what it is, why it was made, how it works and what it taught.

## How it works

**Fingers.** Each finger servo turns a small wheel that winds a string. The string runs down the forearm, through the wrist axis, along the palm side of the finger, and ends in a knot at the fingertip. Pulling it curls both finger joints. When the servo lets go, a rubber band on the back opens the finger again.

**Thumb.** Its servo sits on the forearm and turns the thumb shaft by string, so the palm stays free.

**Wrist.** The strings pass through the wrist axis in two guides. Bending the wrist therefore hardly changes their length, and the fingers keep their position.

**Shoulder and elbow.** A short crank on the servo drives a longer lever through a printed strip. This trades travel for torque: about 2.9 : 1 at the shoulder.

| Joint | Range in the model |
|---|---|
| Shoulder | −2° to 42° |
| Elbow | −2° to 92° |
| Wrist | ±42° |
| Thumb | −2° to 132° |
| Finger base joints | 0° to 85° |
| Finger middle joints | 0° to 90° |

## Build it

> [!IMPORTANT]
> **Measure your servo first.** The servo sizes in the model are assumed values until a real MG996R is measured. The parameters to check start with `MEASURE` in the [parameter list](versions/v9-string-and-rubber-band/parameters.csv).

1. Measure one MG996R and its horn, and update the parameters in Fusion.
2. Print the [fit test block](versions/fit-test-block/README.md). It checks the clearances in one small print.
3. Print the parts by following the [build guide](docs/build-guide.md). It lists the quantity and print direction of each one.
4. Assemble, tie the strings and hook in the rubber bands.

**Shopping list:** 20 × M3 locknut, 6 × M3 × 10 screw, 4 × M3 × 12 screw, 10 × M3 × 15 screw, 8 × MG996R servo, plus string, rubber bands and the horns and screws from the servo bags.

This is a CAD prototype. Electronics and control software are not part of the project yet.

## Open the design on any computer

1. Download the repository with **Code → Download ZIP**, or clone it:
   ```
   git clone https://github.com/githubanooprode/humanoid-robotic-hand.git
   ```
2. In Fusion 360, choose **File → Open → Open from my computer** and pick [`Robo_Arm_V9.f3d`](versions/v9-string-and-rubber-band/cad/Robo_Arm_V9.f3d).

The `.f3d` file keeps the full timeline, sketches, joints and parameters. For other CAD programs use the `.step` file. The [STL files](versions/v9-string-and-rubber-band/stl) can be viewed directly on GitHub.

## What is where

```
versions/
  v1-direct-drive/ … v9-string-and-rubber-band/
    README.md        what, why, how and what it taught
    cad/             Fusion (.f3d) and STEP
    stl/             one file per printed part
    images/          screenshots
    parameters.csv   all user parameters
  fit-test-block/    small print to check the clearances
docs/
  build-guide.md     shopping list, print directions, assembly order
  images/
CHANGELOG.md         the nine versions in short
CITATION.cff         how to cite this design
LICENSE              CC BY-NC-SA 4.0
```

Every version also has a Git tag, `v1` to `v9`.

## Next steps

- [ ] Measure a real MG996R and update the parameters
- [ ] Print the fit test block and set the clearances
- [ ] Print and assemble V9
- [ ] Choose string and rubber bands by testing the grip
- [ ] Add servo control electronics and software

## License

© 2026–2027 Anoop Rode. The design files, images and documentation are licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](LICENSE).

- **You may** print, study, change and share the design for personal, educational and research use.
- **Give credit** by naming Anoop Rode, linking to this repository and to the license, and saying what you changed.
- **Share alike:** if you publish a changed version, publish it under the same license.
- **Commercial use**, such as selling prints, kits or products based on this design, needs my written permission. [Contact me](https://www.linkedin.com/in/anooprode); I am open to it.

Suggested credit: *"Humanoid Robotic Hand" by Anoop Rode, CC BY-NC-SA 4.0, https://github.com/githubanooprode/humanoid-robotic-hand*

To cite it in a paper or thesis, use **Cite this repository** on the right of the GitHub page, or [`CITATION.cff`](CITATION.cff).

Versions published before 1 January 2027 were released under CC BY 4.0. Copies obtained under that license keep it.

## About this history

The designs were made in Fusion 360 and then moved to Git, with one commit per design version. The commit dates are spaced out to make the story easy to follow. They are not the original save dates. The original save notes are at the end of each version page, and the reasons for each step were written from those notes and from the differences between the models.

---

<sub>© 2026–2027 Anoop Rode · [CC BY-NC-SA 4.0](LICENSE)</sub>
