# CX7000-Automation-Belt-PLC

Structured Text (ST) PLC program for automating a conveyor belt with a Beckhoff CX7000 controller and an MD13S motor driver.

## What It Does
- **Start / Stop Logic:** A simple state machine (`0 = Stopped`, `10 = Running`) starts the belt when `SensorI` triggers and stops it when `SensorO` triggers.
- **Speed Control:** Clamps `nSpeedPercent` to `0..100%` and scales it to a 16-bit PWM signal (`0..65535`).
- **Signal Inversion:** When `bInvertPWM` is enabled, inverts the PWM output (`65535 - nRawPWM`) to account for the optocoupler and 5 V pull-up resistor.
- **PWM Period & Direction:** Outputs the PWM period (`nPwmPeriodUs`, commented as 1000 µs / 1 kHz) and direction bit (`bDirection`).

## Hardware & Mechanical Setup
- **Controller & Driver:** Beckhoff CX7000 PLC and MD13S motor driver (with optocoupler and 5 V pull-up interface).
- **Sensors:** Two **Pepperl+Fuchs** M18 photoelectric sensors (`Part No. 82414`, model `...-18GM70-E...`) with fixed cables, `SENS.` adjustment trimmer, and `OUTPUT` LED:
  - `SensorI` – start / entry sensor
  - `SensorO` – stop / exit sensor
- **3D-Printed Holder:** Custom 3D-printed mounting bracket bolted to the conveyor frame to hold the sensors in place.

## I/O Overview (`IO`)
- `inputToggle` (`%I* BOOL`) – Box 2 (`BK1250`) `WcState -> InputToggle`
- `SensorI` (`%I* BOOL`) – Start sensor
- `SensorO` (`%I* BOOL`) – Stop sensor
- `nOut_PWM` (`%Q* UINT`) – Term 2 (`KL2512`) Ch. 1 `Data Out`
- `bOut_DIR` (`%Q* BOOL`) – Term 3 (`KL2134`) Ch. 1 `Output`
- `nOut_PWM_Period` (`%Q* UINT`) – PWM period output (µs)
