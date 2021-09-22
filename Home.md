# IoT system configuration
[home][[chatbot](https://github.com/juanluismsancho/E-TEASPILS/wiki/Chatbot)][[schema](https://github.com/juanluismsancho/E-TEASPILS/wiki/schema)]

https://github.com/juanluismsancho/E-TEASPILS/blob/main/IMG_7440.JPG

## Display modes
### Oled LCD
* Fixed
* Carousel [delay in seconds]
### LED
* Red: Cannot read/write into SD card. Clock error.
* Blue: No connection to IoT platform.
* Yellow: No connection to internet.

## Variables
* (N) Noise [decibels]
* (C) CO2 [ppm]
* (T) Temperature [ºC]
* (H) Humidity [%]
* (L) Light [lux]
* (S) Soil moisture [TBD]

### R/W cadence configuration (reads/writes per second)
* (R) Read: How often data is read from sensors
* (W) Write: How often data is stored in disk (SD-card) and uploaded into IoT platform.

| Cadence  | R | W |
| -------  | ------------- | ------------- |
| N  | TBD | 60 |
| C  | TBD | 60 |
| T  | TBD | 60 |
| H  | TBD | 60 |
| L  | TBD | 60 |
| S  | TBD | 60 |


### Scale
1. Very bad
2. Bad
3. Neither good nor bad (neutral)
4. Good
5. Very good

| Scale  | 1 | 2 | 3 | 4 | 5 |
| ----- | ----- | ----- | ----- | ----- | ----- |
| N | 100< | 80-100 | 79-70 | 69-40 | 0-40 |
| C | TBD | TBD | TBD | TBD | TBD |
| T | TBD | TBD | 18-25 | TBD | TBD |
| H | TBD | TBD | TBD | TBD | TBD |
| L | TBD | TBD | TBD | TBD | TBD |
| S | TBD | TBD | TBD | TBD | TBD |

N and C are inverted scales, the higher values the worse for well-being.
T is a complex rule, as it is bad for both higher and lower values.


![architecture](https://github.com/juanluismsancho/E-TEASPILS/blob/main/architecture.JPG)