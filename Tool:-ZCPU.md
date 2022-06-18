# Tool: ``ZCPU``

| Function       | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| Purpose        | An advanced virtual processor.                                |
| Primary Fire   | Creates CPU/Flashes Memory                                    |
| Secondary Fire | Opens Editor                                                  |
| Reload         | Enables/Disables Debugger                                     |

### Inputs

| Input          | Description                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| ![N][N] MemBus         | Connect to Hi-Speed device intended to be addressable from the end of the CPU's internal memory.      |
| ![N][N] IOBus          | Connect to Data Port (or other Hi-Speed device) to be addressable using ports.                        |
| ![N][N] Frequency      | Integer value of number of instructions to execute per tick. Default 2000, Max 1,400,000.             |
| ![N][N] Reset          | Restore the CPU's internal RAM from ROM and restart execution.                                        |
| ![N][N] Interrupt      | Cause an external interrupt of the inputted value.                                                    |

### Outputs

| Output         | Description                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| ![N][N] Error          | Outputs the current error information in the format ErrorNumber.ErrorAddress (See [ZCPU/ErrorCodes](https://web.archive.org/web/20160301115249/http://wiki.wiremod.com/wiki/ZCPU/ErrorCodes)), otherwise this outputs the number of the last executed interrupt.      |

### Description
The CPU is a fully-programmable advanced virtual processor based on the ZVM (like GPU and SPU). It emulates a realistic processor, and can be programmed using [HL-ZASM](https://web.archive.org/web/20160301115249/http://wiki.wiremod.com/wiki/ZCPU/HL-ZASM), a C-like language with capability for embedded assembly code, which is then compiled to bytecode for use by the CPU.

Various [tutorials](https://web.archive.org/web/20160301115249/http://www.wiremod.com/forum/cpu-tutorials/) are available on the forums.

For tutorials on using the CPU in your contraptions, see [Category:ZCPU Tutorials](https://web.archive.org/web/20160301115249/http://wiki.wiremod.com/w/index.php?title=Category:ZCPU_Tutorials&action=edit&redlink=1). A handbook describing the CPU's features in-depth is at [Category:ZCPU Handbook](https://web.archive.org/web/20160301115249/http://wiki.wiremod.com/wiki/Category:ZCPU_Handbook).

You can find a list of the currently known bugs [in the issues tab](https://github.com/wiremod/wire/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+label%3ABug+label%3AZCPU).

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