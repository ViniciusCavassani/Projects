<h1 align="center">ESP32 monitor with an MQ-2 sensor</h1>

<p align="center">🟢 <strong>Completed project</strong></p>

I built a monitor to visualize changes in the signal from an MQ-2 sensor. The LCD shows one of four ranges, a buzzer signals the highest range, and the serial monitor displays the raw reading.

<p align="center"><code>ESP32</code> &nbsp; <code>MQ-2</code> &nbsp; <code>ADC</code> &nbsp; <code>LCD 16×2</code> &nbsp; <code>I²C</code></p>

<p align="center"><a href="README.md">Português</a> &nbsp;·&nbsp; <a href="SensorDeGas.ino">Code</a> &nbsp;·&nbsp; <a href="#thresholds">Thresholds</a> &nbsp;·&nbsp; <a href="#technical-documentation">Setup</a></p>

> **Educational example only.** The labels are software categories. Raw ADC readings are not concentrations in ppm. No display message establishes that the air is safe. Do not rely on this prototype for gas, exposure or fire protection.

## Demonstration

In this simulation, the value rises from 2700 to 2701 and returns to 2700. Only the middle sample activates the buzzer.

![Simulated ADC readings of 2700, 2701 and 2700 send 0, 1 and 0 to GPIO 5.](assets/mq2.svg)

## Thresholds

| Raw ADC value | Display | Buzzer |
| --- | --- | --- |
| Up to 1500 | MUITO BOM | Off |
| 1501–2200 | BOM | Off |
| 2201–2700 | RUIM | Off |
| 2701 and above | PERIGO! | On |

## Results and lessons

I tested **8,192 simulated readings** from 0 to 4095 and back to 0. The LCD text and buzzer output matched the table in every case. This showed how small changes near a threshold can switch the alert on and off in consecutive readings.

## Technical documentation

<details>
<summary>Wiring, libraries and setup</summary>

Check voltage compatibility before connecting any analog signal. Open the sketch in the Arduino IDE, using a matching folder if prompted. Select ESP32 Dev Module and install LiquidCrystal_I2C. The example uses a 16×2 display at `0x27` with default SDA 21 and SCL 22.

Verify the board, port and circuit before uploading. Open the serial monitor at 9600 baud. Compare the value after `Leitura MQ-2` with the table. The program waits one second between cycles.

The firmware compiled for ESP32 Dev Module with Arduino-ESP32 2.0.17. LiquidCrystal I2C 1.1.2 declares AVR support and generated a compatibility warning. The simulation verified the messages produced by the program.

</details>
