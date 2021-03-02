# IoT system configuration

## Variables
* (N) Noise [decibels]
* (C) CO2 [ppm]
* (T) Temperature [ºC]
* (H) Humidity [%]
* (L) Light [lux]
* (S) Soil moisture [TBD]

## R/W cadence configuration (reads/writes per second)
* (R) Read: How often data is read from sensors
* (W) Write: How often data is stored in disk (SD-card) and uploaded into IoT platform.

| Cadence  | R | W |
| -------  | ------------- | ------------- |
| N  | 1 | 60 |
| C  | 10 | 60 |
| T  | 5*60 | 60 |
| H  | 5*60 | 60 |
| L  | 5*60 | 60 |
| S  | 5*60 | 60 |



## Scale
1. Very bad
2. Bad
3. Neither good nor bad (neutral)
4. Good
5. Very good

| Scale  | 1 | 2 | 3 | 4 | 5 |
| ----- | ----- | ----- | ----- | ----- | ----- |
| N | 100< | 80-100 | 79-70 | 69-40 | 0-40 |
| C | Content | Content | Content | Content | Content |
| T | Content | Content | 18-25 | Content | Content |
| H | Content | Content | Content | Content | Content |
| L | Content | Content | Content | Content | Content |
| S | Content | Content | Content | Content | Content |

N and C are inverted scales, the higher values the worse for well-being.
T is a complex rule, as it is bad for both higher and lower values.

## Display modes
* Fixed
* Carousel [delay in seconds]


![architecture](https://github.com/juanluismsancho/E-TEASPILS/blob/main/architecture.JPG)