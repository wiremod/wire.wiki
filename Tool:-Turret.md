# Tool: ``Turret``

<img src="https://user-images.githubusercontent.com/56230599/174449672-87d8b8c1-e462-4a6e-9dab-b001dd2193b6.png" align="right" width=30% title="A turret entity firing wired to a button."/>


| Function       | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| Purpose        | Throws bullets at things                                      |
| Primary Fire   | Create/Update Turret.                                         |
| Secondary Fire | None                                                          |
| Reload         | None                                                          |

### Inputs

| Input              | Description                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Fire       | Makes the turret fire if "Fire" is not 0                                                              |
| ![N][N] Force      | Knockback force applied by bullets                                                                    |
| ![N][N] Damage     | Damage to deal per bullet                                                                             |
| ![N][N] NumBullets | Number of bullets to fire each volley                                                                 |
| ![N][N] Spread     | Firing spread                                                                                         |
| ![N][N] Delay      | Delay in between shots                                                                                |
| ![S][S] Sound      | Sound to play while shooting                                                                          |
| ![S][S] Tracer     | Material to use for tracer rounds                                                                     |

### Variables
**Tracer dropdown**  
Sets the tracer the turret will use.

**Damage**  
Sets the amount of damage each bullet will inflict at the target.

**Bullet Spread**  
Sets how much the bullets will spread when the turret is shooting.

**Bullet Force**  
Sets how much force each bullet will deal to the target it hits.

**Delay**  
The amount of time the turret will wait in seconds before it fires another bullet.


[Gate]: https://user-images.githubusercontent.com/56230599/174400386-824682a9-ec0f-4a6d-af83-707adf7353b7.png

[N]: https://github.com/wiremod/wire/wiki/Type-Number.png
[A]: https://github.com/wiremod/wire/wiki/Type-Angle.png
[R]: https://github.com/wiremod/wire/wiki/Type-Array.png
[V]: https://github.com/wiremod/wire/wiki/Type-Vector.png
[XV2]: https://github.com/wiremod/wire/wiki/Type-Vector2.png
[XV4]: https://github.com/wiremod/wire/wiki/Type-Vector4.png
[S]: https://github.com/wiremod/wire/wiki/Type-String.png
[E]: https://github.com/wiremod/wire/wiki/Type-Entity.png
[XWL]: https://github.com/wiremod/wire/wiki/Type-WireLink.png
[XRD]: https://github.com/wiremod/wire/wiki/Type-RangerData.png
[M]: https://github.com/wiremod/wire/wiki/Type-Matrix.png
[M2]: https://github.com/wiremod/wire/wiki/Type-Matrix2.png
[M4]: https://github.com/wiremod/wire/wiki/Type-Matrix4.png