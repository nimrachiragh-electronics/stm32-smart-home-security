# STM32 Smart Home Automation and Security System

A Wokwi simulation of a smart door lock and alarm built around the STM32C031C6 (NUCLEO-C031C6). The firmware uses a PWM-controlled servo to model the lock, four LEDs to indicate the system state, and a passive piezo buzzer for the alarm.

## Features

- **Automatic locking.** The system starts locked. After unlocking, the warning LED begins flashing at 7 seconds and the servo returns to the locked position at 10 seconds.
- **Alarm override.** A push button or serial command triggers the alarm, commands the servo to lock, flashes the red LED, and activates a nominal 2 kHz buzzer tone. The firmware blocks unlock requests until the alarm is cleared.
- **Interrupt-driven firmware.** The button uses EXTI, TIM3 generates servo PWM, TIM14 provides a 10 ms time base, and TIM16 generates the alarm tone.

## UART commands

Send commands through the Wokwi serial monitor. The firmware uses USART2 at 115200 baud.

| Command | Action |
| --- | --- |
| `OPEN` | Unlocks the door and starts or restarts the auto-lock timer. Blocked during an alarm. |
| `CLOSE` | Locks the door immediately. An active alarm stays active. |
| `STATUS` | Reports the current state and commanded lock position. |
| `ALARM` | Locks the door and activates the alarm. |
| `RESET` | Clears the alarm and returns the system to the locked state. |

## Build and simulate

1. Open the firmware project folder in Visual Studio Code. Use STM32CubeMX to inspect the peripheral configuration in the `.ioc` file.
2. Build the firmware using the project's CMake configuration and STM32 toolchain.
3. Check that `wokwi.toml` points to the built firmware, then start the Wokwi simulation in VS Code.
4. Send `OPEN` to observe the warning and auto-lock sequence. Press the alarm button, send `OPEN` to check that it is rejected, then send `RESET` to clear the alarm.

The servo position is commanded by the firmware. The simulation does not measure whether a physical door has latched.

## Author

Nimra Chiragh · EEE525 Embedded Systems
