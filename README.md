**English** · [Português](README.pt-BR.md)

# FSE - Trabalho 2

**A MODBUS-over-UART exercise and a timed heating controller on Raspberry Pi, with PID, an LCD and commands from the board.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![UnB · FSE · 2022](https://img.shields.io/badge/UnB%20%C2%B7%20FSE%20%C2%B7%202022-003366)

## Goal

Exercise 2 and assignment 2 of the course *Fundamentos de Sistemas Embarcados* (Embedded Systems Fundamentals), University of Brasília (UnB), Software Engineering, August–September 2022. The goal was to talk to the lab board's microcontroller with a MODBUS-style protocol and use it to control the temperature of a heating chamber with a timer, like a small air fryer.

## What it does

**`Exercicio2-MODBUS`**: requests an integer, a float and a string from the board, and sends them back, over `/dev/serial0`. Each message has the device address (`0x01`), a function code (`0x23` to read, `0x16` to write), a sub-code, four identification bytes and a **CRC16** at the end.

**`Trabalho`**: the heating controller.

1. A loop reads the user command from the board every 500 ms: turn on, turn off, start, cancel, add one minute and remove one minute.
2. On start, a separate thread runs the heating: it reads the internal temperature and the reference over UART, and the room temperature from a BME280 sensor over I2C.
3. The resistor and the fan are driven with software PWM. The control signal is sent back to the board.
4. The 16x2 LCD shows "Aquecendo!" until the internal temperature reaches the reference. Then the timer starts and the LCD shows the temperature and the time left.
5. When the time ends, the fan turns on to cool down. `Ctrl + C` turns everything off and resets the board state.

![Temperatures and control signal during a 4-minute run](grafico.png)

## What I learned

- Framing MODBUS-style messages by hand and validating them with a CRC16.
- Splitting the work between a command loop and a control thread with pthreads.
- Tuning a PID controller and reading the result on real temperature and control-signal charts.
- Driving an I2C LCD and a BME280 sensor from C.

## Looking back

- The PID output is computed and applied, but right after that an ON/OFF rule sets the resistor or the fan to 100%. In practice the system is bang-bang: the control signal in the chart only switches between -100% and 100%, and the temperature ends above the reference.
- `seconds` is shared between the command loop and the heating thread without a lock. "Remove one minute" can also make it negative when less than a minute is left, and then the `seconds == 0` stop condition never happens.
- The preset menu (command 7) was left as a placeholder.

## Stack

C · Raspberry Pi · wiringPi · MODBUS over UART · CRC16 · BME280 (I2C) · 16x2 I2C LCD · pthreads · Make

## Run locally

Needs a Raspberry Pi with wiringPi and the course's board and sensors connected.

```bash
cd Trabalho
make
bin/bin
```

For the exercise: `cd Exercicio2-MODBUS && make && bin/bin`.
