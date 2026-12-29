# AET-H743-AIR-PRO Flight Controller

The AET-H743-AIR-PRO is a flight controller designed and produced by AeroEggTech, based on the STM32H743 microcontroller.

## Features

- STM32H743 (480MHz) microcontroller
- Dual IMUs: ICM-45686 + BMI270 (SPI)
- AT7456E OSD
- 10 PWM / bidirectional DShot outputs and one WS2812 output
- 5 UARTs (USART1, USART2, USART3, UART4, UART5) + USB
- 1 CAN bus
- USB-C (virtual COM port)
- SPA06-003 barometer
- Onboard SD NAND (CSNP1GCR01-BOW, 128MB) for log storage
- 2 I2C buses
- Dual analog camera inputs with switch
- RGB status LED and WS2812 on PWM11
- Beeper
- Modular solder-free power board option

## Where to Buy

You can purchase the AET-H743-AIR-PRO from the [AeroEggTech Official Store](https://www.aeroeggtech.com/).

## Mechanical

- Dimensions: 55 x 33 x 21 mm
- Weight: 48g

## Pinout

![AET-H743-AIR-PRO overall](AET-H743-AIR-PRO_overall_preview.png)

![AET-H743-AIR-PRO top](AET-H743-AIR-PRO_pin_top.png)

![AET-H743-AIR-PRO side](AET-H743-AIR-PRO_pin_side.png)

![AET-H743-AIR-PRO front / PDB](AET-H743-AIR-PRO_pin_front.png)

![AET-H743-AIR-PRO power board](AET-H743-AIR-PRO_power_board.png)

## Power supply

Typical battery input is 3-6S LiPo (about 9-25.2V). Up to 8S (33.6V) is supported with the direct-plug power distribution board, but **8S requires an additional external capacitor**.

Onboard / power-board BEC outputs (manufacturer ratings):

- Flight-controller BEC: 5V 5A
- Video transmitter / camera BEC: 9V 3A
- Servo BEC: 5.5V 10A

Connect battery power through the modular power board or the manufacturer-specified power connector. Do not exceed the rated input voltage.

## UART Mapping

All UARTs are DMA capable. Only SERIAL0-5 exist on this board.

Several connectors share the same MCU UART nets. Connect **one device per UART** only.

| SERIAL | MCU    | Default protocol | Connectors / notes |
|--------|--------|------------------|--------------------|
| 0      | USB    | MAVLink2         | USB-C |
| 1      | USART1 | MAVLink2         | Telemetry / FM30 (TX1/RX1) |
| 2      | USART2 | GPS              | GPS / compass (TX2/RX2, with I2C1) |
| 3      | USART3 | RC input         | ELRS (TX3/RX3), SBUS header, HD VTX SBUS and Telemetry RX3 |
| 4      | UART4  | MAVLink2         | External tuning board (TX4/RX4) |
| 5      | UART5  | None             | Analog VTX (TX5) and HD VTX side connector (TX5/RX5) |

UART5 is shared. Choose one of these connections and leave the other disconnected.

- Analog VTX control on TX5 uses `SERIAL5_PROTOCOL` = 37 for SmartAudio or 44 for Tramp.
- HD VTX on TX5/RX5 uses `SERIAL5_PROTOCOL` = 42 for DisplayPort. Set `OSD_TYPE2` = 5 to use DisplayPort alongside the analog OSD.

## RC Input

SERIAL3 is configured for RC input. Connect only one receiver to RX3. The SBUS header, the SBUS signal on the HD VTX port, RX3 on the Telemetry connector and RX3 on the ELRS connector share the same input. TX1/RX1 on the Telemetry connector remain available for SERIAL1.

- For SBUS, use the SBUS header or another RX3 connection. The H7 detects inversion automatically.
- For ELRS/CRSF, connect both TX3 and RX3 on the ELRS connector.
- PPM is unsupported because there is no dedicated PPM input.
- For single-wire protocols such as FPort or SRXL2, set `SERIAL3_OPTIONS` for the protocol and pin used.

See [RC systems](https://ardupilot.org/plane/docs/common-rc-systems.html) for more detail.

## OSD Support

The AET-H743-AIR-PRO supports onboard analog OSD using an AT7456E chip. Connect the analog VTX video path to the VTX connector. The VTX connector provides analog video and 9V power; it is **not** a digital VTX control protocol by default (UART5 protocol defaults to None).

## PWM Output

PWM1 through PWM10 support PWM, DShot and bidirectional DShot. Use the same output protocol for all channels on a timer.

| Outputs | Timer | Function |
|---------|-------|----------|
| PWM1-3 | TIM8 | Motors or servos |
| PWM4-6 | TIM4 | Motors or servos |
| PWM7-10 | TIM5 | Motors or servos |
| 2812 (output 11) | TIM1 | WS2812 LED strip only |

## Battery Monitoring

The board has two voltage sensor inputs and two current sensor inputs (power-board and spare pads). Default parameters:

- `BATT_MONITOR` = 4 (Analog)
- `BATT_VOLT_PIN` = 10
- `BATT_CURR_PIN` = 11
- `BATT_VOLT_MULT` = 11.0
- `BATT_AMP_PERVLT` = 40.0

For a second analog voltage and current sensor, set `BATT2_MONITOR` = 4 and reboot. Check the following settings before calibration.

- `BATT2_VOLT_PIN` = 4
- `BATT2_CURR_PIN` = 9
- `BATT2_VOLT_MULT` = 11.0

The default voltage and current scales are for the AET power board. Calibrate `BATT_VOLT_MULT` and `BATT_AMP_PERVLT` for the installed sensors.

Voltage dividers are 1k:10k (0-36V range on the sense pins). For an external current sensor on battery 2, set `BATT2_AMP_PERVLT` to match your sensor.

## Compass

The AET-H743-AIR-PRO has no built-in compass. Use an external I2C compass on I2C1 (for example on the GPS connector). Autoprobing is enabled.

## Analog RSSI

Use the RSSI pin on the Telemetry connector. `RSSI_ANA_PIN` defaults to 8.

## Camera Switch

GPIO 81 controls the analog camera switch (CAM1/CAM2). Configure a relay if you want RC switching, for example:

- `RELAY1_FUNCTION` = 1
- `RELAY1_PIN` = 81
- `RCx_OPTION` = 34 (Relay1 Control)

## WS2812 LED (NeoPixel)

Board LED and NeoPixel notifications are enabled by default. Output 11 defaults to `SERVO11_FUNCTION` = 120 (NeoPixel).

1. Connect the WS2812 data line to the `2812` pin on the Buzzer connector.
2. Set `NTF_LED_LEN` to the number of LEDs.

## GPIOs

The motor/servo outputs and other pads are available as ArduPilot GPIOs (for relays, PINIO, etc.).

| Label           | GPIO |
|-----------------|------|
| PWM1            | 50   |
| PWM2            | 51   |
| PWM3            | 52   |
| PWM4            | 53   |
| PWM5            | 54   |
| PWM6            | 55   |
| PWM7            | 56   |
| PWM8            | 57   |
| PWM9            | 58   |
| PWM10           | 59   |
| 2812            | 60   |
| Beeper          | 32   |
| Camera switch   | 81   |

## I2C Buses

- I2C1: external devices (GPS compass, airspeed, etc.)
- I2C2: onboard barometer (SPA06-003)

## CAN Bus

The CAN connector uses CAN1. DroneCAN is disabled by default. Set `CAN_P1_DRIVER` = 1 and reboot to enable it.

## Storage

The board includes an onboard SD NAND chip (CSNP1GCR01-BOW, 1Gbit / 128MB) for data logging.

Flight logs are written to `/APM/LOGS/` on the onboard storage. `BRD_SD_SLOWDOWN` reduces the SPI transfer speed after initialization. It does not change the initialization clock.

## Firmware

Firmware for the AET-H743-AIR-PRO can be found [here](https://firmware.ardupilot.org) in sub-folders labeled `AET-H743-AIR-PRO` once the board is published.

## Loading Firmware

If the board has a compatible ArduPilot bootloader, load the `.apj` file for AET-H743-AIR-PRO using a supported ground station.
