# CX700-Automation-Belt-PLC

PLC control program written in IEC 61131-3 Structured Text (ST) for automating a conveyor belt using a Beckhoff CX7000 controller and an MD13S motor driver. It handles sensor-triggered start/stop sequencing, clamped speed scaling, direction control, and inverted 16-bit PWM generation conditioned for an optocoupler stage.

## How It Works

Each PLC scan executes five stages in sequence:

1. **PWM Period Setup:** Writes `nPwmPeriodUs` directly to `IO.nOut_PWM_Period` (configured for 1000 µs / 1 kHz in the code comments).
2. **Speed Clamping:** Safely bounds the requested speed (`nSpeedPercent`) to the `0..100%` range (`nClampedSpeed`).
3. **16-Bit PWM Scaling:** When `bRun` is `TRUE`, scales `nClampedSpeed` linearly onto the `0..65535` `UINT` range (`nRawPWM`). When stopped, `nRawPWM` is forced to `0`.
4. **Signal Inversion (Optocoupler Interface):** When `bInvertPWM` is enabled, inverts the PWM value (`65535 - nRawPWM`) to compensate for the optocoupler and 5 V pull-up resistor between the PLC output and the MD13S PWM pin.
5. **Direction & State Machine:** Writes `bDirection` to `IO.bOut_DIR` and updates the conveyor run state based on the entry (`SensorI`) and exit (`SensorO`) sensors.

### PWM Inversion Mapping (`bInvertPWM = TRUE`)

| Motor State | `nRawPWM` | `IO.nOut_PWM` | MD13S PWM Pin Voltage | Duty Cycle |
|---|---|---|---|---|
| Stopped | `0` | `65535` | `0.0 V` | 0% |
| Full Speed | `65535` | `0` | `+5.0 V` | 100% |

### Conveyor State Machine (`CASE I OF`)

| State (`I`) | Label (`Text`) | Behavior | Transition |
|---|---|---|---|
| `0` | `Stopped` | Sets `bRun := FALSE` | Moves to `10` when `IO.SensorI` is `TRUE` |
| `10` | `Running` | Holds `bRun := TRUE` while active | Returns to `0` and sets `bRun := FALSE` when `IO.SensorO` is `TRUE` |
| `ELSE` | `Stopped` | Safe fallback — resets `I := 0` and `bRun := FALSE` | — |

## I/O Variable Mapping (`IO` — `qualified_only`)

| Variable | Direction & Type | Hardware Link / Role |
|---|---|---|
| `inputToggle` | `%I*` (`BOOL`) | Box 2 (`BK1250`) -> `WcState` -> `InputToggle` |
| `SensorI` | `%I*` (`BOOL`) | Start / entry sensor (triggers `Stopped` -> `Running`) |
| `SensorO` | `%I*` (`BOOL`) | Stop / exit sensor (triggers `Running` -> `Stopped`) |
| `nOut_PWM` | `%Q*` (`UINT`) | Term 2 (`KL2512`) -> Channel 1 -> `Data Out` |
| `bOut_DIR` | `%Q*` (`BOOL`) | Term 3 (`KL2134`) -> Channel 1 -> `Output` |
| `nOut_PWM_Period` | `%Q*` (`UINT`) | PWM period output (in microseconds) |

## Key Program Variables

These control and status variables are referenced by the main program:

- **Inputs / Setpoints:** `nPwmPeriodUs` (PWM period in µs), `nSpeedPercent` (0–100% speed request), `bInvertPWM` (enables signal inversion), `bDirection` (motor direction bit)
- **Internal / Status:** `nClampedSpeed`, `nRawPWM`, `bRun`, `I` (state step), `Text` (status string: `'Stopped'` / `'Running'`)
