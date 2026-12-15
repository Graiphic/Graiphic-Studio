# Hardware functions

[All functions](../index.md)

26 operations or editor elements; 1 palette folders. Open a page to inspect its exact connector, typing rules and execution limits.

## Operations and editor elements

| Entry | Purpose |
| --- | --- |
| [Close GPIO](raspberry_pi/gpio/close.md) | Releases the line and invalidates its reference, even if an incoming error is set. |
| [Configure Stream](raspberry_pi/stream/configure.md) | Direction 1 acquires, 2 generates. Timing 1 is software; timing 2 requires qualified hardware. Policy 1 drops the oldest block, 2 stops acquisition when full, 3 holds the last generated value. |
| [Open GPIO](raspberry_pi/gpio/open.md) | Reserves a line by its target alias. The Boolean output input selects output mode. |
| [Read Board Alerts](raspberry_pi/board/alerts.md) | Read active power and thermal flags separately from events recorded since boot. |
| [Read Board Information](raspberry_pi/board/info.md) | Read the board model and the revision code from the device tree. |
| [Read Clock Frequency](raspberry_pi/board/clock.md) | Read a supported clock in Hz, for example arm, core, v3d or isp. |
| [Read Cooling Fan Speed](raspberry_pi/board/fan.md) | Read the board PWM fan tachometer. An absent sensor returns an error. |
| [Read GPIO](raspberry_pi/gpio/read.md) | Returns the current logical level of the reserved line. |
| [Read GPIO Edge](raspberry_pi/gpio/poll_edge.md) | Reads one pending edge without waiting. The event reports whether an edge was available. |
| [Read Hardware Clock](raspberry_pi/board/rtc.md) | Read RTC0 in whole seconds since the Unix epoch. |
| [Read PMIC Temperature](raspberry_pi/board/pmic.md) | Read the power controller temperature in degrees Celsius. |
| [Read Power Rail](raspberry_pi/board/rail.md) | Read voltage, current and their product for a named PMIC rail such as VDD_CORE. USB and direct 5 V loads bypass the PMIC. |
| [Read Power Reset Event](raspberry_pi/board/reset.md) | Read the raw PMIC reset reason recorded at boot. |
| [Read RTC Battery Voltage](raspberry_pi/board/battery.md) | Read the backup battery input voltage. The reading alone does not establish battery presence. |
| [Read SoC Temperature](raspberry_pi/board/soc.md) | Read the internal processor temperature in degrees Celsius. |
| [Read Stream](raspberry_pi/stream/read.md) | Reads the next U32 block without waiting. An empty array means no block is available. |
| [Read Supply Current Limit](raspberry_pi/board/power_limit.md) | Read the bootloader supply current limit in mA. This is a rating, not a current measurement. |
| [Read Supply Voltage](raspberry_pi/board/supply.md) | Read the measured external 5 V input in volts. |
| [Read System Status](raspberry_pi/board/system.md) | Read Linux uptime, total RAM and available RAM on the target. |
| [Read USB Power Status](raspberry_pi/board/usb_power.md) | Read the USB current limit setting and the overcurrent flag recorded during boot. |
| [Release Stream](raspberry_pi/stream/release.md) | Releases the task and invalidates its reference, even if an incoming error is set. |
| [Start Stream](raspberry_pi/stream/start.md) | Starts an already configured stream task on the target. |
| [Stop Stream](raspberry_pi/stream/stop.md) | Stops a stream task and retains its reference for inspection or release. |
| [Stream Status](raspberry_pi/stream/status.md) | Returns the current state, buffer usage and counters for a stream task. |
| [Write GPIO](raspberry_pi/gpio/write.md) | Writes a logical level to a reserved output line. |
| [Write Stream](raspberry_pi/stream/write.md) | Queues one U32 block for generation. The count reports acceptance, independent of consumption. |

## Palette folders

| Entry | Purpose |
| --- | --- |
| [Raspberry Pi](raspberry_pi.md) | Browse the Raspberry Pi palette. |
