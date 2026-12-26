<h1 align="center">ESP32 and MQ-2 analog monitor</h1>

<p align="center">A raw ADC reading selects one of four LCD messages and controls a buzzer.</p>

<p align="center"><a href="README.md">Português</a> &nbsp;·&nbsp; <a href="SensorDeGas.ino">Open sketch</a> &nbsp;·&nbsp; <a href="#thresholds">Thresholds</a> &nbsp;·&nbsp; <a href="#inspect-the-output">Setup</a></p>

<p align="center"><code>ESP32</code> &nbsp; <code>ADC</code> &nbsp; <code>LCD 16×2</code> &nbsp; <code>I²C</code></p>

> **Educational example only.** The labels are software categories. Raw ADC readings are not concentrations in ppm. No display message establishes that the air is safe. Do not rely on this prototype for gas, exposure or fire protection.

## Why does a single count matter?

The sketch checks `valorGas > 2700`. A reading of 2700 leaves the buzzer off, 2701 switches it on, and a return to 2700 switches it off. Both transitions use the same threshold.

![Simulated ADC readings of 2700, 2701 and 2700 send 0, 1 and 0 to GPIO 5.](assets/mq2.svg)

## Thresholds

| Raw ADC value | Display | Buzzer |
| --- | --- | --- |
| Up to 1500 | MUITO BOM | Off |
| 1501–2200 | BOM | Off |
| 2201–2700 | RUIM | Off |
| 2701 and above | PERIGO! | On |

## Test without gas

A simulated `analogRead` swept 0 through 4095 and 4095 back to 0. The LCD text and GPIO matched the table for all **8,192 simulated readings**. Physical calibration remains undocumented.

The sketch compiled for ESP32 Dev Module with Arduino-ESP32 2.0.17. LiquidCrystal I2C 1.1.2 declares AVR support and generated a warning. Display operation on the hardware still needs checking.

## Inspect the output

Check voltage compatibility before connecting any analog signal. Open the sketch in the Arduino IDE, using a matching folder if prompted. Select ESP32 Dev Module and install LiquidCrystal_I2C. The example uses a 16×2 display at `0x27` with default SDA 21 and SCL 22.

Verify the board, port and circuit before uploading. Open the serial monitor at 9600 baud. Compare the value after `Leitura MQ-2` with the table. The program waits one second between cycles.

Next steps include logging readings, exploring hysteresis and analyzing the labels in Python.

---

<p align="center"><a href="https://github.com/ViniciusCavassani">Vinicius Cavassani</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/estudos-python/blob/main/README.en.md">Python exercises</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/Projects/issues/new">Open an issue</a></p>
