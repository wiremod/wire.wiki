# Tool: ``Address Bus``

| Function       | Description                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| Purpose        | Maps up to four Hi-Speed devices memory into a single address space.        |
| Primary Fire   | Creates/Updates Address Bus                                                 |

### Inputs

| Input           | Description                      |
| --------------- | ---------------------------------|
| ![N][N] Memory1 | Connect to Hi-Speed device.      |
| ![N][N] Memory2 | Connect to Hi-Speed device.      |
| ![N][N] Memory3 | Connect to Hi-Speed device.      |
| ![N][N] Memory4 | Connect to Hi-Speed device.      |                                                                                                 

### Outputs

| Output         | Description                      |
| -------------- | -------------------------------- | 
| ![N][N] Memory | Connect to Hi-Speed device.      |                     

## Description
The Address Bus allows you to map up to four Hi-Speed devices memory into a single address space. Each slot has an internal offset, external offset, and a size. The internal offset is where that slot begins in the address space. The size is how much space the slot gets. The external offset is an offset to the devices memory.

Say you have slot 1 with an internal offset of 100, an external offset of 0 and a size of 8 and a ram gate connected. The addresses 100-108 on the bus will map to 0-8 on the ram gate. If you set the external offset to 4 then the addresses 100-108 on the bus will map to addresses 4-12 on the ram gate.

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
