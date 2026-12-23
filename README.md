# CX700-Automation-Belt-PLC

Structured Text (ST) PLC program for automating a conveyor belt with a Beckhoff CX7000 controller and an MD13S motor driver.

## What It Does
- **Start / Stop Logic:** A simple state machine (`0 = Stopped`, `10 = Running`) starts the belt when `SensorI` triggers and stops it when `SensorO` triggers.
- **Speed Control:** Clamps `nSpeedPercent` to `0..100%` and scales it to a 16-bit PWM signal (`0..65535`).
- **Signal Inversion:** When `bInvertPWM` is enabled, inverts the PWM output (`65535 - nRawPWM`) to account for the optocoupler and 5 V pull-up resistor.
- **PWM Period & Direction:** Outputs the PWM period (`nPwmPeriodUs`, commented as 1000 µs / 1 kHz) and direction bit (`bDirection`).

## Hardware & Mechanical Setup
- **Controller & Driver:** Beckhoff CX7000 PLC and MD13S motor driver (with optocoupler and 5 V pull-up interface).
- **Sensors:** Two digital (`BOOL`) sensors control the start/stop cycle:
  - `SensorI` (start / entry sensor) – *[sensor model/type]*
  - `SensorO` (stop / exit sensor) – *[sensor model/type]*
- **3D-Printed Holder:** Custom 3D-printed holder design for the conveyor belt.

## I/O Overview (`IO`)
- `inputToggle` (`%I* BOOL`) – Box 2 (`BK1250`) `WcState -> InputToggle`
- `SensorI` (`%I* BOOL`) – Start sensor
- `SensorO` (`%I* BOOL`) – Stop sensor
- `nOut_PWM` (`%Q* UINT`) – Term 2 (`KL2512`) Ch. 1 `Data Out`
- `bOut_DIR` (`%Q* BOOL`) – Term 3 (`KL2134`) Ch. 1 `Output`
- `nOut_PWM_Period` (`%Q* UINT`) – PWM period output (µs)
