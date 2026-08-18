# Tool: ``Port``

| Function       | Description                                                                            |
| -------------- | -------------------------------------------------------------------------------------- |
| Purpose        | Meant for the [ZCPU](https://github.com/wiremod/wire/wiki/Tool:-ZCPU) port input.      |
| Primary Fire   | Creates/Updates port.                                                                  |

### Inputs

| Input           | Description        |
| --------------- | ------------------ |
| ![N][N] Port0   | Number input.      |
| ![N][N] Port1   | Number input.      |
| ![N][N] Port2   | Number input.      |
| ![N][N] Port3   | Number input.      |
| ![N][N] Port4   | Number input.      |
| ![N][N] Port5   | Number input.      |
| ![N][N] Port6   | Number input.      |
| ![N][N] Port7   | Number input.      |

### Outputs

| Output         | Description         |
| -------------- | ------------------- |
| ![N][N] Port0  | Number/Hi-Speed.    |
| ![N][N] Port1  | Number/Hi-Speed.    |
| ![N][N] Port2  | Number/Hi-Speed.    |
| ![N][N] Port3  | Number/Hi-Speed.    |
| ![N][N] Port4  | Number/Hi-Speed.    |
| ![N][N] Port5  | Number/Hi-Speed.    |
| ![N][N] Port6  | Number/Hi-Speed.    |
| ![N][N] Port7  | Number/Hi-Speed.    |                  

## Description
Intended for the [ZCPU](https://github.com/wiremod/wire/wiki/Tool:-ZCPU) port input, however any Hi-Speed device may write to its memory which is especially useful for connecting multiple ports to the CPU via the [Address Bus](https://github.com/wiremod/wire/wiki/Tool:-Address-Bus). The Port inputs and outputs map to the addresses 0-7. For example, writing 5 to address 0 will make Port0 output 5 and reading address 0 will read the Port0 input.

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
