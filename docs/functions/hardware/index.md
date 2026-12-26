# Hardware functions

[All functions](../index.md)

This family contains 181 operations or editor elements and 32 palette folders. Open an entry to review its terminals, types and execution limits.

## Operations and editor elements

| Entry | Purpose |
| --- | --- |
| [ADC Stream Status](jetson_orin/adc/status.md) | Inspect the converter stream rate, queue occupancy and sample counters. |
| [ADC Stream Status](raspberry_pi/adc/status.md) | Read the state, queue occupancy and acquisition counters of the ADS1115 task. |
| [Capture Frame](jetson_orin/camera/capture.md) | Capture a contiguous image with its sequence number and logical timestamp. |
| [Clear Task · AI](daq/clear/ai.md) | Release the virtual reference even after an error. Keep its saved definition on the station. |
| [Clear Task · AO](daq/clear/ao.md) | Release the virtual reference even after an error. Keep its saved definition on the station. |
| [Clear Task · DI](daq/clear/di.md) | Releases the DI reference even after an error. The input definition remains in GHM. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Clear Task · DO](daq/clear/do.md) | Returns the output to low and releases the DO reference even after an error. The output definition remains in GHM. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Close Audio Codec](jetson_orin/audio/close.md) | Release the external audio codec after the last block. |
| [Close Board Monitor](jetson_orin/monitor/close.md) | Release the monitor reference, including when an earlier operation reported an error. |
| [Close Camera](jetson_orin/camera/close.md) | Close the virtual test-pattern camera. |
| [Close CAN](jetson_orin/can/close.md) | Release the virtual CAN controller. |
| [Close External Module](jetson_orin/analog/close.md) | Release the external analog module when the last transfer is complete. |
| [Close GPIO](jetson_orin/gpio/close.md) | Return an output to its idle level and release the GPIO line. |
| [Close GPIO](raspberry_pi/gpio/close.md) | Releases the line and invalidates its reference, even if an incoming error is set. |
| [Close I2C Bus](jetson_orin/i2c/close.md) | Release the I²C bus after the last transfer. |
| [Close I2C Device](raspberry_pi/i2c/close.md) | Closes the device and invalidates every copy of its reference, even if an incoming error is set. |
| [Close Model](jetson_orin/inference/close.md) | Release the model session. |
| [Close PWM Channel](jetson_orin/pwm/close.md) | Return the channel to its idle setting and release it. |
| [Close PWM Channel](raspberry_pi/pwm/close.md) | Disables and releases the PWM channel. The channel reference cannot be used again. |
| [Close SPI Bus](jetson_orin/spi/close.md) | Release the SPI bus. |
| [Close SPI Device](raspberry_pi/spi/close.md) | Closes the device and invalidates every copy of its reference, even if an incoming error is set. |
| [Close Stream](jetson_orin/stream/close.md) | Release the stream queue and its task. |
| [Close UART](jetson_orin/uart/close.md) | Release the serial port and its buffer. |
| [Close UART](raspberry_pi/serial/close.md) | Closes the port and invalidates every copy of its reference, even if an incoming error is set. |
| [Configure ADC Stream](jetson_orin/adc/configure.md) | Set the sampling rate and choose an external analog converter for an input stream. |
| [Configure ADC Stream](raspberry_pi/adc/configure.md) | Configure an ADS1115 channel, converter rate, block period and bounded queue. Use Start Stream to begin acquisition. |
| [Configure GPIO](jetson_orin/setup/gpio.md) | Set the pull mode, active-low interpretation and debounce interval of an open GPIO line. |
| [Configure PWM Channel](jetson_orin/pwm/configure.md) | Set the PWM period, pulse width and inversion in one operation. |
| [Configure PWM Channel](raspberry_pi/pwm/configure.md) | Sets and verifies period, pulse width in nanoseconds, and polarity while the channel is stopped. |
| [Configure SPI Device](jetson_orin/setup/spi.md) | Set the SPI mode, clock, chip select and bit order on an open bus. |
| [Configure SPI Device](raspberry_pi/spi/configure.md) | Applies and reads back the speed, mode, word size and bit order. |
| [Configure Stream](jetson_orin/setup/stream.md) | Select the clock and overflow policy for a stream. |
| [Configure Stream](raspberry_pi/stream/configure.md) | Direction 1 acquires, 2 generates. Timing 1 is software; timing 2 requires qualified hardware. Policy 1 drops the oldest block, 2 stops acquisition when full, 3 holds the last generated value. |
| [Configure UART](jetson_orin/setup/uart.md) | Set the baud rate, frame format and flow control of the open serial port. |
| [Configure UART](raspberry_pi/serial/configure.md) | Parity 0 none, 1 even, 2 odd. Flow control 0 none, 1 XON/XOFF, 2 RTS/CTS. |
| [Count CPU Cores](jetson_orin/performance/cores.md) | Count the CPU cores present and online. |
| [Create Stream](jetson_orin/stream/open.md) | Create a bounded queue of unsigned 32-bit samples. Its direction determines which side produces the samples. |
| [DAQ Read · AI DBL](daq/read/ai.md) | Read one simulated sample. When valid is true, data gives the scaled value and raw gives V or mA. Time is virtual seconds. Done marks the final sample in finite mode. |
| [DAQ Read · Edges U32](daq/read/edges.md) | Returns the U32 count of new rising edges since Start or the previous read. Use the returned DI reference for the next operation. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [DAQ Read · Level Bool](daq/read/level.md) | Reads the current Boolean input level. The next edge read still includes rises observed by this mode. Windows virtual DAQ Run only. |
| [DAQ Write · AO DBL](daq/write/ao.md) | Write one simulated sample in the configured unit. When valid is true, raw gives V or mA. Time is virtual seconds. Done marks the final sample in finite mode. |
| [DAQ Write · Line Bool](daq/write/line.md) | Applies the Boolean level to the active output. Use the returned DO reference for the next operation. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Download Vector](jetson_orin/compute/download.md) | Copy a completed result vector from the buffer to the client. |
| [I2C Combined Transfer](jetson_orin/i2c/transfer.md) | Write bytes and then read from the same register pointer. The first transmitted byte selects the register. |
| [I2C Transfer](raspberry_pi/i2c/transfer.md) | Executes the ordered read and write messages as one I2C transaction. |
| [Identify Target](jetson_orin/target/identify.md) | Read the active target profile, access mode, instance and logical clock. |
| [Image to Tensor](jetson_orin/vision/to_tensor.md) | Convert a grayscale frame to a double-precision tensor with values from 0 to 1 and dimensions ordered as height, width. |
| [List Board Sensors](jetson_orin/monitor/capabilities.md) | List the sensors exposed by this target profile. |
| [List Compute Backends](jetson_orin/vision/accelerators.md) | List the compute backends that this profile can execute. |
| [List Engines](jetson_orin/performance/engines.md) | List the processing engines available on the selected module. |
| [List Power Rails](jetson_orin/power/rails.md) | List the power rail names available to the board monitor. |
| [List Resources](jetson_orin/target/enumerate.md) | List the resource aliases, providers, simulation status and ownership of the current target. |
| [List Thermal Zones](jetson_orin/thermal/zones.md) | List the thermal zones available on this module. |
| [Modify PWM Pulse Width](jetson_orin/pwm/width.md) | Change the pulse width in nanoseconds on the configured PWM channel. |
| [Modify PWM Pulse Width](raspberry_pi/pwm/modify.md) | Changes only the pulse width in nanoseconds while PWM is running. |
| [Open Audio Codec](jetson_orin/audio/open.md) | Reserve the virtual mono codec for 48 kHz signed 16-bit PCM loopback. |
| [Open Board Monitor](jetson_orin/monitor/open.md) | Start monitoring and take an initial sample. Use the returned reference for subsequent queries. |
| [Open Camera](jetson_orin/camera/open.md) | Open the deterministic GRAY8 test pattern. Set each dimension to a value from 1 to 64 pixels. |
| [Open CAN](jetson_orin/can/open.md) | Open a classic CAN loopback channel with standard 11-bit identifiers. |
| [Open External Module](jetson_orin/analog/open.md) | Reserve a virtual external ADC and DAC module with a loopback connection. |
| [Open GPIO](jetson_orin/gpio/open.md) | Reserve a digital line for input or output. The virtual GPIO test profile connects the output back to the input. |
| [Open GPIO](raspberry_pi/gpio/open.md) | Reserves a line by its target alias. The Boolean output input selects output mode. |
| [Open I2C Bus](jetson_orin/i2c/open.md) | Reserve a virtual I²C bus. Its test peripheral responds at the 7-bit address 0x48. |
| [Open I2C Device](raspberry_pi/i2c/open.md) | Opens a device at the given address on an authorized target bus. |
| [Open Model](jetson_orin/inference/open.md) | Open the reference model moyenne-v1 with the reference-cpu backend. This is the supported model and backend pair for the virtual profile. |
| [Open PWM Channel](jetson_orin/pwm/open.md) | Reserve the virtual pulse-width modulation generator. |
| [Open PWM Channel](raspberry_pi/pwm/open.md) | Reserves the PWM channel identified by its alias on the target. Mode 1 selects hardware PWM. |
| [Open SPI Bus](jetson_orin/spi/open.md) | Open the virtual SPI test bus. The basic loopback configuration uses mode 0 and a declared clock range of 1 to 1,000,000 Hz. |
| [Open SPI Device](raspberry_pi/spi/open.md) | Opens the SPI device identified by its alias on the target. |
| [Open UART](jetson_orin/uart/open.md) | Open the virtual 8N1 serial loopback at 9,600 or 115,200 baud. |
| [Open UART](raspberry_pi/serial/open.md) | Parity 0 none, 1 even, 2 odd. Flow control 0 none, 1 XON/XOFF, 2 RTS/CTS. |
| [Read ADC Stream](jetson_orin/adc/read.md) | Read a block of unsigned samples and its timing information from the configured converter stream. |
| [Read ADC Stream](raspberry_pi/adc/read.md) | Read one available block of signed ADC codes with one observation time in nanoseconds per sample. An empty queue returns empty arrays. |
| [Read Analog Sample](jetson_orin/analog/read.md) | Read the 12-bit converter code and the corresponding quantized voltage. |
| [Read Board Alerts](jetson_orin/board/alerts.md) | Check supply and throttling alerts at the time of the monitor sample. |
| [Read Board Alerts](raspberry_pi/board/alerts.md) | Read active power and thermal flags separately from events recorded since boot. |
| [Read Board Information](jetson_orin/board/information.md) | Read the module, carrier and profile identity and check whether the target is simulated. |
| [Read Board Information](raspberry_pi/board/info.md) | Read the board model and the revision code from the device tree. |
| [Read Capabilities](jetson_orin/target/capabilities.md) | List the operations supported by a resource alias in the active profile. |
| [Read Clock Frequency](raspberry_pi/board/clock.md) | Read a supported clock in Hz, for example arm, core, v3d or isp. |
| [Read Cooling Fan Speed](raspberry_pi/board/fan.md) | Read the board PWM fan tachometer. An absent sensor returns an error. |
| [Read CPU Core](jetson_orin/performance/cpu.md) | Read load and frequency for a zero-based CPU core index. |
| [Read Engine](jetson_orin/performance/engine.md) | Read activity and frequency for an engine listed by this profile. |
| [Read Fan](jetson_orin/thermal/fan.md) | Read fan speed, commanded duty cycle and stall status. |
| [Read GPIO](jetson_orin/gpio/read.md) | Read the current Boolean level of a digital input. |
| [Read GPIO](raspberry_pi/gpio/read.md) | Returns the current logical level of the reserved line. |
| [Read GPIO Edge](jetson_orin/gpio/edge.md) | Take one timestamped transition from the queue. An empty queue returns a false presence flag. |
| [Read GPIO Edge](raspberry_pi/gpio/poll_edge.md) | Reads one pending edge without waiting. The event reports whether an edge was available. |
| [Read GPU](jetson_orin/performance/gpu.md) | Read GPU utilization and the clock frequency of each compute group. |
| [Read Hardware Clock](jetson_orin/rtc/read.md) | Read the board's real-time clock in UTC. |
| [Read Hardware Clock](raspberry_pi/board/rtc.md) | Read RTC0 in whole seconds since the Unix epoch. |
| [Read Memory Controller](jetson_orin/performance/emc.md) | Read memory controller utilization and frequency. |
| [Read Module Identity](jetson_orin/monitor/identity.md) | Read the module model and simulation flag from the profile without consulting a physical serial number. |
| [Read Network Link](jetson_orin/system/network.md) | Check the simulated network link and negotiated speed. |
| [Read PCM Block](jetson_orin/audio/read.md) | Read available PCM samples in the order they were written. |
| [Read PMIC Temperature](jetson_orin/thermal/pmic.md) | Read the power-management IC temperature in degrees Celsius. |
| [Read PMIC Temperature](raspberry_pi/board/pmic.md) | Read the power controller temperature in degrees Celsius. |
| [Read Power Mode](jetson_orin/power/mode.md) | Inspect the virtual scenario and its power budget without changing the board. |
| [Read Power Rail](jetson_orin/power/read.md) | Read voltage, current and instantaneous power on the selected rail. |
| [Read Power Rail](raspberry_pi/board/rail.md) | Read voltage, current and their product for a named PMIC rail such as VDD_CORE. USB and direct 5 V loads bypass the PMIC. |
| [Read Power Reset Event](jetson_orin/power/reset.md) | Read the cause of the last restart. |
| [Read Power Reset Event](raspberry_pi/board/reset.md) | Read the raw PMIC reset reason recorded at boot. |
| [Read PWM Configuration](jetson_orin/pwm/status.md) | Read the PWM period, pulse width, inversion, running state and current output level. |
| [Read PWM Configuration](raspberry_pi/pwm/read_configuration.md) | Reads back period, pulse width, polarity and whether the channel is configured and enabled. |
| [Read PWM Settings](jetson_orin/pwm/read.md) | Read back the applied frequency and duty cycle. |
| [Read Rail Energy](jetson_orin/power/energy.md) | Read accumulated rail energy in joules since virtual startup. |
| [Read RAM](jetson_orin/system/memory.md) | Read total, used and available RAM in MiB on the virtual board. |
| [Read RTC Battery Voltage](jetson_orin/rtc/battery.md) | Read the real-time clock battery voltage. |
| [Read RTC Battery Voltage](raspberry_pi/board/battery.md) | Read the backup battery input voltage. The reading alone does not establish battery presence. |
| [Read SoC Temperature](raspberry_pi/board/soc.md) | Read the internal processor temperature in degrees Celsius. |
| [Read Stream](raspberry_pi/stream/read.md) | Reads the next U32 block without waiting. An empty array means no block is available. |
| [Read Stream Samples](jetson_orin/stream/read.md) | Read samples acquired by the target from an input stream. |
| [Read Stream Status](jetson_orin/stream/status.md) | Inspect stream activity, capacity, occupancy and accepted or rejected sample counts. |
| [Read Supply Current Limit](jetson_orin/power/current_limit.md) | Read the supply current limit in amperes. |
| [Read Supply Current Limit](raspberry_pi/board/power_limit.md) | Read the bootloader supply current limit in mA. This is a rating, not a current measurement. |
| [Read Supply Events](jetson_orin/power/events.md) | Read the supply alert state and the number of alert transitions since startup. |
| [Read Supply Voltage](raspberry_pi/board/supply.md) | Read the measured external 5 V input in volts. |
| [Read Swap](jetson_orin/system/swap.md) | Read total and used swap space in MiB. |
| [Read System Status](jetson_orin/board/system.md) | Read memory, swap, storage and network status from a single board sample. |
| [Read System Status](raspberry_pi/board/system.md) | Read Linux uptime, total RAM and available RAM on the target. |
| [Read System Storage](jetson_orin/system/storage.md) | Read total and available system volume space and the read-only flag. |
| [Read Temperature](jetson_orin/thermal/read.md) | Read the temperature of a named thermal zone. |
| [Read Throttling Status](jetson_orin/thermal/limits.md) | Check separately for thermal and electrical throttling. |
| [Read UART](raspberry_pi/serial/read.md) | The byte limit is from 1 to 65536. A free delimiter input reads by size. A 0 ms timeout attempts an immediate read. |
| [Read UART Bytes](jetson_orin/uart/read.md) | Read queued bytes in order and check whether the requested count was available. |
| [Read UART Until Delimiter](jetson_orin/uart/read_until.md) | Retain fragments until the delimiter arrives. The result includes the delimiter. |
| [Read Uptime](jetson_orin/monitor/uptime.md) | Read elapsed seconds since the virtual board started. |
| [Read USB Power Status](jetson_orin/power/usb.md) | Read the USB power and overcurrent flags. |
| [Read USB Power Status](raspberry_pi/board/usb_power.md) | Read the USB current limit setting and the overcurrent flag recorded during boot. |
| [Read Virtual Clock](jetson_orin/target/clock.md) | Read logical milliseconds since the virtual session began. |
| [Receive CAN Frame](jetson_orin/can/receive.md) | Read the oldest CAN frame and check the presence flag before using the payload. |
| [Refresh Board Sample](jetson_orin/monitor/refresh.md) | Refresh the board sensors together and read the logical time of the new sample. |
| [Release Buffer](jetson_orin/compute/close.md) | Cancel any outstanding virtual work and release the buffer. |
| [Release Stream](raspberry_pi/stream/release.md) | Releases the task and invalidates its reference, even if an incoming error is set. |
| [Reserve Buffer](jetson_orin/compute/open.md) | Reserve a double-precision vector on the reference CPU backend. CUDA requires a separately qualified provider. |
| [Run Inference](jetson_orin/inference/run.md) | Compute the mean of the input tensor on the CPU with the reference model. |
| [Scale · AI](daq/scale/ai.md) | Before Start, map the electrical range endpoints to low and high in the specified unit. The two values must differ. A decreasing scale is supported. Applies only to this Run. |
| [Scale · AO](daq/scale/ao.md) | Before Start, map the electrical range endpoints to low and high in the specified unit. The two values must differ. A decreasing scale is supported. Applies only to this Run. |
| [Send CAN Frame](jetson_orin/can/send.md) | Send up to eight bytes with a standard CAN identifier. |
| [Set PWM](jetson_orin/pwm/set.md) | Set a frequency from 1 to 100,000 Hz and a duty cycle from 0 to 1 in the virtual model. |
| [SPI Duplex Transfer](jetson_orin/spi/transfer.md) | Perform a full-duplex SPI transfer. Each transmitted byte produces one received byte. |
| [SPI Transfer](raspberry_pi/spi/transfer.md) | Executes the ordered write, read and duplex segments as one SPI transaction. |
| [Start PWM](jetson_orin/pwm/start.md) | Start generating pulses with the configured period and width. |
| [Start PWM](raspberry_pi/pwm/start.md) | Enables the configured PWM channel and reads its state. |
| [Start Stream](jetson_orin/stream/start.md) | Enable transfers on the stream task. |
| [Start Stream](raspberry_pi/stream/start.md) | Starts an already configured stream task on the target. |
| [Start Task · AI](daq/start/ai.md) | Start the virtual task with its effective scale, clock and trigger. With a trigger, the first point arms detection. |
| [Start Task · AO](daq/start/ao.md) | Start the virtual task with its effective scale, clock and trigger. With a trigger, the first point arms detection. |
| [Start Task · DI](daq/start/di.md) | Reserves the digital input and starts counting rising edges. Wire the returned DI reference to Read. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Start Task · DO](daq/start/do.md) | Reserves the digital output at its initial low level. Wire the returned DO reference to Write. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Stop PWM](jetson_orin/pwm/stop.md) | Stop generating PWM pulses while retaining the reference. |
| [Stop PWM](raspberry_pi/pwm/stop.md) | Disables the PWM output and keeps the channel reserved for another start or configuration. |
| [Stop Stream](jetson_orin/stream/stop.md) | Suspend transfers and retain the stream counters. |
| [Stop Stream](raspberry_pi/stream/stop.md) | Stops a stream task and retains its reference for inspection or release. |
| [Stop Task · AI](daq/stop/ai.md) | Stop the virtual task even after an error. The same task may start again before it is cleared. |
| [Stop Task · AO](daq/stop/ao.md) | Stop the virtual task even after an error. The same task may start again before it is cleared. |
| [Stop Task · DI](daq/stop/di.md) | Stops counting even after an upstream error. Pass the stopped DI reference to Clear Task. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Stop Task · DO](daq/stop/do.md) | Returns the output to low even after an upstream error. Pass the stopped DO reference to Clear Task. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Stream Status](raspberry_pi/stream/status.md) | Returns the current state, buffer usage and counters for a stream task. |
| [Submit Scale](jetson_orin/compute/submit.md) | Queue a scale operation on the uploaded vector. Use the returned ticket to wait for completion. |
| [Task Reference · AI](daq/task/ai.md) | Select an analog task or channel saved on this station. Use a virtual device and a local PC DAQ Run. The reference is valid only for this Run. |
| [Task Reference · AO](daq/task/ao.md) | Select an analog task or channel saved on this station. Use a virtual device and a local PC DAQ Run. The reference is valid only for this Run. |
| [Task Reference · DI](daq/task/di.md) | Choose an input task or channel for this DI reference. New creates a virtual task here. If you also use DO, select the same device. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Task Reference · DO](daq/task/do.md) | Choose an output task or channel for this DO reference. New creates a virtual task here. If you also use DI, select the same device. Select a local DAQ Run. Save the selected tasks or bind portable roles manually. Windows Run only. EXE builds are unsupported. |
| [Threshold Image](jetson_orin/vision/threshold.md) | Apply a threshold on the CPU to produce pixels with values of 0 or 255. |
| [Timing · AI](daq/timing/ai.md) | Before Start, set mode to 0 for on demand, 1 for finite or 2 for continuous. Select 1–1000 Hz and 1–4096 samples. Each call advances one virtual step. |
| [Timing · AO](daq/timing/ao.md) | Before Start, set mode to 0 for on demand, 1 for finite or 2 for continuous. Select 1–1000 Hz and 1–4096 samples. Each call advances one virtual step. |
| [Trigger · AI](daq/trigger/ai.md) | Before Start, set edge to 0 for immediate, 1 or 2 for rising or falling threshold, 3 or 4 for rising or falling digital edge. Set threshold inside the V or mA range, before scaling. |
| [Trigger · AO](daq/trigger/ao.md) | Before Start, set edge to 0 for immediate, 1 or 2 for rising or falling threshold, 3 or 4 for rising or falling digital edge. Set threshold inside the V or mA range, before scaling. |
| [UART Bytes Available](jetson_orin/uart/available.md) | Count the bytes currently waiting in the receive buffer. |
| [UART Bytes Available](raspberry_pi/serial/available.md) | Counts the bytes ready to read. |
| [Upload Vector](jetson_orin/compute/upload.md) | Copy a vector into a reserved buffer. Its length must match the reservation. |
| [Wait for Result](jetson_orin/compute/wait.md) | Wait for the submitted command identified by the ticket to complete on the virtual clock. Download the result from the same buffer. |
| [Write Analog Voltage](jetson_orin/analog/write.md) | Set the virtual analog output to a voltage between 0 and 3.3 V. |
| [Write GPIO](jetson_orin/gpio/write.md) | Drive a digital output. The virtual GPIO loopback records level changes on the connected input. |
| [Write GPIO](raspberry_pi/gpio/write.md) | Writes a logical level to a reserved output line. |
| [Write PCM Block](jetson_orin/audio/write.md) | Queue a block of signed PCM samples and report how many were accepted. |
| [Write Stream](raspberry_pi/stream/write.md) | Queues one U32 block for generation. The count reports acceptance, independent of consumption. |
| [Write Stream Samples](jetson_orin/stream/write.md) | Write setpoints from the PC to the target. Check the accepted count when the queue is full. |
| [Write UART](raspberry_pi/serial/write.md) | Writes a U8 array and reports the number of bytes accepted, including on partial writes. |
| [Write UART Bytes](jetson_orin/uart/write.md) | Queue bytes for transmission. Check the accepted count because the 4,096-byte buffer can fill during a write. |

## Palette folders

| Entry | Purpose |
| --- | --- |
| [Audio and I2S](jetson_orin/audio.md) | Browse the Audio and I2S palette. |
| [Board Monitor](jetson_orin/monitor.md) | Browse the Board Monitor palette. |
| [Board Monitor](raspberry_pi/monitor.md) | Browse the Board Monitor palette. |
| [Camera](jetson_orin/camera.md) | Browse the Camera palette. |
| [CAN](jetson_orin/can.md) | Browse the CAN palette. |
| [Compute and Buffers](jetson_orin/compute.md) | Browse the Compute and Buffers palette. |
| [DAQ](daq.md) | Browse the DAQ palette. |
| [External Acquisition](jetson_orin/analog.md) | Browse the External Acquisition palette. |
| [GPIO](jetson_orin/gpio.md) | Browse the GPIO palette. |
| [GPIO](raspberry_pi/gpio.md) | Browse the GPIO palette. |
| [I2C](jetson_orin/i2c.md) | Browse the I2C palette. |
| [I2C](raspberry_pi/i2c.md) | Browse the I2C palette. |
| [Images and Tensors](jetson_orin/vision.md) | Browse the Images and Tensors palette. |
| [Inference](jetson_orin/inference.md) | Browse the Inference palette. |
| [Jetson Orin](jetson_orin.md) | Browse the Jetson Orin palette. |
| [Performance](jetson_orin/performance.md) | Browse the Performance palette. |
| [Performance](raspberry_pi/performance.md) | Browse the Performance palette. |
| [Power Supply](jetson_orin/power.md) | Browse the Power Supply palette. |
| [Power Supply](raspberry_pi/power.md) | Browse the Power Supply palette. |
| [PWM](jetson_orin/pwm.md) | Browse the PWM palette. |
| [PWM](raspberry_pi/pwm.md) | Browse the PWM palette. |
| [Raspberry Pi](raspberry_pi.md) | Browse the Raspberry Pi palette. |
| [SPI](jetson_orin/spi.md) | Browse the SPI palette. |
| [SPI](raspberry_pi/spi.md) | Browse the SPI palette. |
| [System Resources](jetson_orin/system.md) | Browse the System Resources palette. |
| [Target and Diagnostics](jetson_orin/target.md) | Browse the Target and Diagnostics palette. |
| [Tasks and Streaming](jetson_orin/stream.md) | Browse the Tasks and Streaming palette. |
| [Tasks and Streaming](raspberry_pi/stream.md) | Browse the Tasks and Streaming palette. |
| [Thermal and Fan](jetson_orin/thermal.md) | Browse the Thermal and Fan palette. |
| [Thermal and Fan](raspberry_pi/thermal.md) | Browse the Thermal and Fan palette. |
| [UART](jetson_orin/uart.md) | Browse the UART palette. |
| [UART](raspberry_pi/uart.md) | Browse the UART palette. |
