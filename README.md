# Ultrasonic Sensor Module in Verilog (HC-SR04)

A Verilog module (`t1b_ultrasonic`) that interfaces an HC-SR04 ultrasonic
sensor with an FPGA running on a 50 MHz clock. A finite-state machine
generates the trigger pulse, measures the echo pulse width, converts it to
a distance in millimetres, and raises a flag when an object is closer than
70 mm.

## Features
- 5-state FSM using a two-process (combinational + sequential) coding style
- 10 µs trigger pulse generated from the 50 MHz clock
- Single consolidated timer shared by startup, trigger, timeout and echo
  measurement, which saves registers
- Distance output in mm using a multiply-and-shift (`(cycles * 889) >> 18`),
  so no divider is needed
- Object-detection flag `op` (high when distance < 70 mm)
- Timeout and overflow protection: if no echo arrives or the echo is too
  long, the distance is cleared to 0 and `op` is deasserted
- Automatic, continuous measurement roughly every 12 ms
- Active-low asynchronous reset
- `current_state` diagnostic port for debugging in simulation or on hardware

## Ports
| Signal               | Direction | Description                                      |
|----------------------|-----------|--------------------------------------------------|
| `clk_50M`            | in        | 50 MHz system clock                              |
| `reset`              | in        | Active-low asynchronous reset                    |
| `echo_rx`            | in        | Echo pin from the sensor                         |
| `trig`               | out       | Trigger pin to the sensor                        |
| `op`                 | out       | High when a measured distance is below 70 mm     |
| `distance_out[15:0]` | out       | Measured distance in mm                          |
| `current_state[3:0]` | out       | Current FSM state (diagnostic)                   |

## How It Works
1. After reset, the FSM waits a short startup delay, then starts a measurement.
2. `trig` is driven high for 10 µs (500 clock cycles).
3. The FSM waits for `echo_rx` to go high. If it doesn't within 30 ms,
   it times out and returns to idle.
4. While `echo_rx` is high, a counter counts clock cycles.
5. On the falling edge of `echo`, the count is converted to millimetres and
   `op` is updated.
6. The FSM idles until the next measurement interval (~12 ms) and repeats.

## FSM States
| State         | Encoding | Description                                        |
|---------------|----------|----------------------------------------------------|
| `S_START`     | `4'b0000` | Short startup delay after reset                   |
| `S_IDLE`      | `4'b0001` | Holds outputs, waits for the measurement interval |
| `S_TRIG`      | `4'b0010` | Drives the 10 µs trigger pulse                    |
| `S_WAIT_ECHO` | `4'b0011` | Waits for the echo to go high (with timeout)      |
| `S_MEASURE`   | `4'b0100` | Counts echo high time, computes distance          |

```
        reset
          |
     +---------+   delay done   +--------+
     | S_START | -------------> | S_TRIG |<-----------------+
     +---------+                +--------+                  |
                                    | 10 us done            |
                                    v                       |
                             +-------------+  timeout  +--------+
                             | S_WAIT_ECHO | --------> | S_IDLE |
                             +-------------+           +--------+
                                    | echo high           ^   |
                                    v                     |   | interval
                              +-----------+  echo low /   |   | elapsed
                              | S_MEASURE | -- overflow --+   |
                              +-----------+                   |
                                                              +--> S_TRIG
```

## Timing Parameters (50 MHz clock, 20 ns per cycle)
| Parameter              | Value (cycles) | Time        | Purpose                          |
|------------------------|----------------|-------------|----------------------------------|
| `STARTUP_DELAY_COUNT`  | 52             | ~1.04 µs    | Delay after reset                |
| `TRIG_PULSE_COUNT`     | 500            | 10 µs       | Trigger pulse width              |
| `INTERVAL_COUNT`       | 600,554        | ~12.01 ms   | Time between measurements        |
| `ECHO_TIMEOUT_COUNT`   | 1,500,000      | 30 ms       | Max wait for echo to start       |
| Echo overflow limit    | 2²¹ - 1        | ~41.9 ms    | Max measurable echo duration     |

## Distance Calculation
Each clock cycle of echo high time corresponds to about 0.00339 mm of
distance (20 ns x ~339 m/s / 2, for the round trip). This is implemented
without division as:

```verilog
distance_mm = (echo_cycles * 889) >> 18;   // 889 / 2^18 ≈ 0.003391
```

The result is an integer in mm, so the resolution is 1 mm.

## Hardware
| Item        | Details                                                            |
|-------------|--------------------------------------------------------------------|
| FPGA board  | (add your board)                                                   |
| Sensor      | HC-SR04                                                            |
| Clock       | 50 MHz                                                             |
| Level shift | HC-SR04 `echo` is a 5 V output. Use a level shifter or a voltage divider if your FPGA pins are 3.3 V |

## Repository Structure
- `t1b_ultrasonic.v` - ultrasonic sensor module
- `tb.v` - testbench (add your file name)
- `*.qsf` / `*.xdc` - pin constraints (add yours)

## How to Run
1. Create a new project in Quartus/Vivado and add the Verilog source.
2. Run the testbench in ModelSim/Questa/Vivado Simulator and watch `trig`,
   `echo_rx`, `current_state`, `distance_out` and `op`.
3. Assign pins for `clk_50M`, `reset`, `echo_rx`, `trig` and the outputs.
4. Synthesize, program the FPGA and place an object in front of the sensor.

## Notes
- The sections of the file marked "DO NOT MAKE ANY CHANGES" hold the fixed
  module interface. All logic sits between those markers.
- The timing constants are calibrated against the provided testbench.
