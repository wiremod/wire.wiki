# Tool: ``Prop Spawner``  

<img src="https://user-images.githubusercontent.com/56230599/174449309-0d2761b0-943a-4b76-aab6-18efdf66e457.png" align="right" width=30%/>

| Function       | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| Purpose        | Used to set the view of the owner, or a player in a vehicle.  |
| Primary Fire   | Turns a prop into a prop spawner                              |
| Secondary Fire | None                                                          |
| Reload         | None                                                          |


### Inputs
| Input              | Description                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Spawn      | Spawns a prop from the prop spawner                                                                   |
| ![V][V] Undo       | Undo the most recently spawned prop                                                                   |
| ![E][E] UndoEnt    | Undo a specific entity                                                                                |
| ![N][N] SpawnEffect| Whether the prop should spawn with the normal spawning effect                                         |


### Outputs
| Output             | Description                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| ![N][N] Out        | Returns if there are spawned props?                                                                  |
| ![E][E] LastSpawned| Returns the last spawned prop                                                                        |
| ![R][R] Props      | Returns all props the spawner has created                                                            |

### Variables
**Spawn Delay**  
Cooldown between consecutive prop spawns.

**Automatic Undo Delay**  
How much to wait until automatically undo-ing the prop. Leave as 0 to never undo.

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