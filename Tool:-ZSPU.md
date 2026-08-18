# Tool: ``ZSPU``

| Function       | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| Purpose        | An advanced virtual processor.                                |
| Primary Fire   | Creates SPU/Flashes Memory.                                   |
| Secondary Fire | Opens Editor.                                                 |

### Inputs

| Input            | Description                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Clk      | Clock, pauses and resumes execution.                                                                  |
| ![N][N] Reset    | Restore the SPU's internal RAM from ROM and restart execution.                                        |
| ![N][N] IOBus    | Connect to Data Port (or other Hi-Speed device) to be addressable using ports.                        |
| ![N][N] SoundOut | ????                                                                                                  |

### Outputs

| Output         | Description                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Memory | The SPU's internal memory                                                                             |

## Description
The ZSPU is a clientside sound counterpart to the [ZCPU](https://github.com/wiremod/wire/wiki/Tool:-ZCPU). Documentation can be found at [Github Pages](https://wiremod.github.io/Miscellaneous/zcpudoc.html) (contains both zcpu and zgpu and (very little zspu) docs).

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