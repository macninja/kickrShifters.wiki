## Teardown

Skiftegrebet er lavet så det kan simulere både et SRAM, Shimano og Campagnolo greb.

Er spændt fat på styret med umbraco #x.
Sidder **VOLD** godt fast.

Hvert greb har 6 kontakter.  

1 på indersiden ved tommel.

![IMG_3316](https://github.com/macninja/kickrSatelliteShifters/assets/873933/59a07a33-1947-4559-9b98-e76268d3bd2d)

2 på toppen (Hood)

![Hood](https://github.com/macninja/kickrSatelliteShifters/assets/873933/29ae9db7-4d3a-415e-883b-1b611a6bc68a)

1 i bremsen. Så den bremser når man klemmer den.

![IMG_3669](https://github.com/macninja/kickrSatelliteShifters/assets/873933/ce2d69e6-f4a3-4902-a6bb-54d6386a186c)

2 bag bremsen. En for hvert skiftegreb.

![IMG_3670](https://github.com/macninja/kickrSatelliteShifters/assets/873933/330bbaf4-1ede-452d-80cc-e21a2d620858)

Den inderste tangent, med mønster, trykker den inderste kontakt.
Den yderste, trykker den yderste kontakt.

Skruerne er T6 Torx

Bag dækslet ved tommelkontakten er den primære chip.

![IMG_3319](https://github.com/macninja/kickrSatelliteShifters/assets/873933/f04885f9-02f2-4c13-990b-6c93e9c8c6d5)

![IMG_3318](https://github.com/macninja/kickrSatelliteShifters/assets/873933/f07fd0ac-9d7d-4ea9-ad68-61e9380080f1)

Chippen på det første printboard er en Texas Instruments TCA8418
Der står PZ418 på chippen  
[TI](https://www.ti.com/lit/ds/scps215e/scps215e.pdf): 
[Local](../blob/main/Documentation/scps215e.pdf)

Under Hood dækslet er der et mindre board med de to knapper.

![IMG_3672](https://github.com/macninja/kickrSatelliteShifters/assets/873933/43f5a552-ffe7-447d-8226-256caf37a6c3)

Under det board er der kontakten som bremsen trykker på med en lille vippe kontakt.

![IMG_3673](https://github.com/macninja/kickrSatelliteShifters/assets/873933/3dacb85d-016b-4840-a549-01355256fc58)

Bremsegrebet vipper på en pal der er trykket ind. (Ikke forsøgt adskilt.... endnu)

## Stik

Bremsegrep er forbundet til junction boxen på cyklen med et 4 pols 2,5 microjack.

![IMG_3324](https://github.com/macninja/kickrSatelliteShifters/assets/873933/a6befc79-862c-4617-81c4-b03908c9c22b)

Der er 4 kabler fra junction boksen til bremsegreb
* `+` Rød - `PWR` (3.5v)
* `D` Hvid - `Data`
* `C` Grøn - `Clock`
* `-` Sort - `GND`

![Jack_Connector](https://github.com/macninja/kickrSatelliteShifters/assets/873933/f4934722-3500-44f4-9b02-1ce761d06780)

Forbindelsen i skiftegrebet fra cyklen er et ZHR-4  

![IMG_3320](https://github.com/macninja/kickrSatelliteShifters/assets/873933/e2f9f418-866a-45e3-bf15-a1a46c126c34)

![IMG_3321](https://github.com/macninja/kickrSatelliteShifters/assets/873933/937fbf30-0a74-4f66-974e-bba478f3dbf7)

Han stik [DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/ZHR-4/608643)

Forventer at forbindelserne i stikket er SZH-003T-P0.5  
Connectorer 28-32AWG [DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/SZH-003T-P0-5/608722)

Connectorer 26-28AWG [DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/SZH-002T-P0-5/527363)

På pcb er det et S4B-ZR-SM4A-TF
[DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/S4B-ZR-SM4A-TF/926602)

![IMG_3323](https://github.com/macninja/kickrSatelliteShifters/assets/873933/8f740bff-5456-4288-9d07-61d076b788c1)

![IMG_3322](https://github.com/macninja/kickrSatelliteShifters/assets/873933/fd9a1aa6-edcd-4312-a641-de7bfb6243be)

Alle er fundet hos Digikey.

Krimp tangen er bestilt hos Aliexpress.

![81nd2NDJBbL _AC_SX679_](https://github.com/macninja/kickrSatelliteShifters/assets/873933/ea4a4b38-752d-4047-95e7-9a05764b7a15)

[SN-2549](https://www.aliexpress.com/item/1005006226243404.html?spm=a2g0o.order_list.order_list_main.64.1a261802xRutnk)

## Schematics

![Left_Shift_Schematics](https://github.com/macninja/kickrSatelliteShifters/assets/873933/d7dd4aee-c963-4bfc-8272-16136517111d)

## Protocol

Gearskifterne er I2C enheder.
https://www.reddit.com/r/wahoofitness/comments/mtwcjy/satellite_shifter_hack_for_kickr_bike/

This description appears to outline the features and specifications of a particular integrated circuit (IC) or microcontroller. Here's a breakdown of the key points:

1. **Operating Power-Supply Voltage Range:** The IC can operate within a voltage range of 1.65 volts to 3.6 volts.
2. **Button Support:** It can support up to 80 buttons using 18 General Purpose Input/Output (GPIO) pins.
3. **QWERTY Keypad Operation:** The IC supports operation with a QWERTY keypad, a standard keyboard layout, and can also expand its functionality through GPIO.
4. **Low Standby Current Consumption:** The idle current consumption is very low, at just 3 microamps (μA), which is beneficial for power-saving applications.
5. **Fast Mode Plus I2C Bus Support:** It supports communication over the I2C bus at speeds up to 1 MHz.
6. **FIFO (First-In, First-Out) Buffer:** It has a 10-byte FIFO buffer to store the last 10 key presses and releases, which can be useful for processing inputs in a sequential manner.
7. **Interrupt Output:** It has an open-drain active-low interrupt output, which can be used to signal the host system when key events occur.
8. **Debounce Time:** Integrated debounce time of 50 microseconds (μs) helps to eliminate any noise or bouncing that may occur when buttons are pressed.
9. **Schmitt-Trigger Action:** This feature allows for better noise immunity and reliable operation with slow input transitions at the SCL and SDA inputs of the I2C bus.
10. **Latch-Up Performance:** It has a latch-up performance that exceeds 200 milliamps (mA) per JESD 78, Class II, ensuring robustness against electrical disturbances.
11. **ESD Protection:** The IC provides Electrostatic Discharge (ESD) protection exceeding certain standards (JESD 22) for both GPIO and non-GPIO pins, safeguarding against damage from static electricity.

Overall, this IC seems well-suited for applications requiring the management of a relatively large number of buttons or keypad inputs while maintaining low power consumption and robustness against electrical disturbances.

## Analyzing

For at forbinde og analysere kommunikationen har jeg købt probes som disse.

[Test Hoooks](https://www.aliexpress.com/item/1005003562332235.html?spm=a2g0o.order_list.order_list_main.11.1a261802xRutnk)
![20-30CM-Test-Hook-Clip-Logic-Analyzer-Cable-Gripper-Probe-Jumper-Wire-Clamp-Kit-Yellow-Red jpg_80x80 jpg_]
(https://github.com/macninja/kickrSatelliteShifters/assets/873933/38a75b64-bbe8-4fec-b119-6cc84bf78fd3)

Købte dem uden kabler. Dem køber jeg **ALDRIG** igen da de skal loddes. Det var et mareridt!
Men har nu 4 til at måle kredsløb og forbinde et greb til et breadboard.

![IMG_3674](https://github.com/macninja/kickrSatelliteShifters/assets/873933/c9b7f75f-63a1-4975-8812-0add14adff77)

