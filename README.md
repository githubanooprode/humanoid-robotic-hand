# Humanoid Robotic Hand

A humanoid hand on a lightweight arm, designed in Fusion 360 for 3D printing and standard MG996R hobby servos.

![V9](versions/v9-string-and-rubber-band/images/overview.png)

**Current version: [V9 · String and rubber band](versions/v9-string-and-rubber-band/README.md)**

## Versions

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

## Goals

- A human-like hand with a thumb and four fingers that can close around an object.
- An arm that carries the hand, small enough for a desk.
- Low-cost MG996R servos everywhere, so one spare fits all joints.
- Fully parametric CAD: measure the servo, change a number, and the parts follow.
