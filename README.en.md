# ESP32 and MQ-2 analog monitor

[Português](README.md) · [Arduino sketch](SensorDeGas.ino)

An ESP32 reads an analog signal on GPIO 34, prints the raw value over serial and selects one of four LCD messages. GPIO 5 drives the buzzer.

> **Educational example only.** The labels are software categories. Raw ADC readings are not concentrations in ppm. No display message establishes that the air is safe. Do not rely on this prototype for gas, exposure or fire protection.

| Raw ADC value | Display | Buzzer |
| --- | --- | --- |
| Up to 1500 | MUITO BOM | Off |
| 1501–2200 | BOM | Off |
| 2201–2700 | RUIM | Off |
| 2701 and above | PERIGO! | On |

## Read the boundary cases

At 2700 the buzzer is off. At 2701 it turns on. Returning to 2700 switches it off on the next reading. There is no hysteresis. These examples describe code behavior, without gas exposure or calibration.

## Inspect the output

Check voltage compatibility before connecting any analog signal. Open the sketch in the Arduino IDE, using a matching folder if prompted. Select ESP32 Dev Module and install LiquidCrystal_I2C. The example uses a 16×2 display at `0x27` with default SDA 21 and SCL 22.

Verify the board, port and circuit before uploading. Open the serial monitor at 9600 baud. Compare the value after `Leitura MQ-2` with the table. The program waits one second between cycles.

Next steps include logging readings, simulating boundary cases and analyzing the labels in Python.
