# simpac: AxK commutation frame test on a CX

Test project used on our bench: Beckhoff CX (Windows CE7, ARM), one AxK drive,
1 ms cycle. The I/O configuration (`simpac.tsproj`) is our bench's: **take only
the PLC** (`Untitled1/DUTs`, `Untitled1/POUs`) into your project.

Tested: OP, commutation frame round trip (delay 2 cycles), speed loop in the
PLC with the drive in CST, both with 0x3502 = 0 (own encoder) and 1 (frame).

## Changes to the PLC

- `MAIN`: loop over `nAxes` drives (1 here, 3 with the motor); every drive gets
  drive 1's frame (`dwCommTx` -> `dwCommRx`) and the torque in the same cycle.
  `byCounter` / `byDelay` show the frame published by drive 1.
- `FB_SpeedLoop`: `bReset` clears the integrator while the drive is not in
  Operation enabled (it wound up before enabling: large overshoot at start);
  `rOutMax` = `rTrqMax`, to be kept equal to 0x6072 on the drive.
- `ST_AxisIn` / `ST_AxisOut`, `FB_AxisEnable`: statusword/controlword UINT,
  torque INT, no fixed addresses (`AT`): the link types must match the PDO
  entries or TwinCAT drops the link.
- `rTs` must equal the task cycle time.

## Settings

| | |
|---|---|
| 0x6060 | 10 (CST), in the drive's startup SDOs |
| 0x6072 | 200 permille (= `rTrqMax`) |
| 0x3502 | 1: commutate on the frame (drives 2 and 3) |
| `rKp` | 3.9E-4 / nominal current [A] (0x3400:05), half the drive's own velocity Kp |
| `rTi` | 0.16 s |
| `nSetSpeed` | user units/s of 0x606C: 2^20/60 = 17476 per rpm |

Cycle: 1 ms. At 500 us our CX sent the outputs with about ±125 us of jitter,
some frames arrived after SYNC0 and the drive's sync counter (Modbus 8535)
drifted towards the SafeOp limit.
