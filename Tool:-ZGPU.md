# Tool: ``ZGPU``

| Function       | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| Purpose        | An advanced virtual processor.                                |
| Primary Fire   | Creates GPU/Flashes Memory                                    |
| Secondary Fire | Opens Editor and/or attaches debugger to ZGPU                 |
| Reload         | Wipe ROM/RAM and resets memory                                |

### Inputs

| Input           | Description                                                                                           |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Clk     | ???                                                                                                   |
| ![N][N] Reset   | Restore the GPU's internal RAM from ROM and restart execution.                                        |
| ![N][N] IOBus   | Connect to Data Port (or other Hi-Speed device) to be addressable using ports.                        |
| ![N][N] MemBus  | Connect to Hi-Speed device intended to be addressable from the end of the GPU's internal memory.      |
| ![N][N] VideoOut| Allows the GPU to render to the screen of another GPU, intended for the Chip memory models.           |

### Outputs

| Output         | Description                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Memory | Connect a Hi-Speed device to read/write to the GPU's internal memory.                                 |

## Description
The ZGPU is a clientside rendering counterpart to the [ZCPU](https://github.com/wiremod/wire/wiki/Tool:-ZCPU).
You can find a tutorial archived by Drunkie [here](https://web.archive.org/web/20150426185928/http://www.wiremod.com/forum/cpu-tutorials/16295-wire-gpu-tutorial-drunkie.html) and documentation on [Github Pages](https://wiremod.github.io/Miscellaneous/zcpudoc.html) (contains both zcpu and zgpu docs)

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