# STM32_Based-Common-Anode-Seven-Segment-Display-Using-74HC595

#

## Project Overview

This project demonstrates the interfacing of a Common Anode Seven-Segment Display with an STM32 microcontroller using the 74HC595 Serial-In Parallel-Out (SIPO) shift register.

The STM32 microcontroller transmits serial data to the 74HC595 shift register, which converts the incoming data into parallel outputs to control the seven-segment display.

Unlike the common cathode configuration, the common anode display uses active-LOW logic to activate individual segments.

This project focuses on understanding active-LOW logic, segment encoding, shift register operation, and digital display control using Embedded C.

## Project Objectives

- Interface a Common Anode Seven-Segment Display with STM32 using the 74HC595.
- Understand serial-to-parallel data conversion.
- Implement active-LOW segment control.
- Generate hexadecimal segment patterns for numerical digits.
- Develop practical experience in STM32 peripheral interfacing.

## Hardware Components

- STM32 Microcontroller
- 74HC595 Shift Register
- Common Anode Seven-Segment Display
- Current-Limiting Resistors
- Connecting Wires
- Power Supply

## Software and Development Tools

- STM32CubeIDE
- STM32CubeMX
- Embedded C
- Proteus Design Suite

## Working Principle

The STM32 microcontroller communicates with the 74HC595 shift register through three control signals:

1. **SER (DS):** Serial data input.
2. **SRCLK (SHCP):** Shift register clock.
3. **RCLK (STCP):** Storage register clock (latch).

The STM32 sends serial data to the shift register. The 74HC595 converts this data into eight parallel outputs connected to the seven-segment display.

In a Common Anode configuration, the common anode terminal is connected to the positive supply. Individual segments turn ON when their corresponding output receives a LOW logic level.

Therefore, the segment encoding is different from the common cathode configuration.

## Implementation

- Configured STM32 GPIO pins to interface with the 74HC595.
- Implemented serial data transmission using Embedded C.
- Developed active-LOW hexadecimal segment patterns.
- Transmitted display data through the shift register.
- Controlled individual segments to represent numerical digits.
- Verified the circuit operation through Proteus simulation.

## Key Learning Outcomes

- STM32 GPIO configuration and control.
- 74HC595 shift register interfacing.
- Serial-to-parallel data conversion.
- Active-LOW logic implementation.
- Common anode display interfacing.
- Hexadecimal segment encoding.
- Embedded C programming and debugging.

## Project Result

Successfully implemented and simulated a Common Anode Seven-Segment Display controlled by an STM32 microcontroller using a 74HC595 shift register.

## Conclusion

This project enhanced my practical understanding of common anode display interfacing and active-LOW digital logic. By implementing the same shift register architecture with a different display configuration, I gained experience in adapting embedded software to different hardware logic requirements.

## Project Demo

https://drive.google.com/drive/folders/12FpDPiDaFu3iacBZ6Jp6GZv6DaDO-vrs?usp=sharing
