## Teardown

Skiftegrebet er lavet så det kan simulere både et SRAM, Shimano og Campagnolo greb.

Er spændt fat på styret med umbraco #x.
Sidder **VOLD** godt fast.

Hvert greb har 6 kontakter.  

1 på indersiden ved tommel.

![Bremsegreb](https://github.com/macninja/kickrShifters/assets/873933/5abe27c7-6da4-4833-9a0e-210cc7c8b35c)

2 på toppen (Hood)

![Hood](https://github.com/macninja/kickrShifters/assets/873933/77cf2862-a6ca-49fd-af42-5e2b817077e9)

1 i bremsen. Så den bremser når man klemmer den.

![Greb](https://github.com/macninja/kickrShifters/assets/873933/22a7f07e-ad8c-4b25-86f4-00aa38c06478)

2 bag bremsen. En for hvert skiftegreb.

![Under tangent](https://github.com/macninja/kickrShifters/assets/873933/328730ac-62b4-4cd6-8660-38fa59b2a14d)

Den inderste tangent, med mønster, trykker den inderste kontakt.
Den yderste, trykker den yderste kontakt.

Skruerne er T6 Torx

Bag dækslet ved tommelkontakten er den primære chip.

![Primær board front](https://github.com/macninja/kickrShifters/assets/873933/2563ae32-f903-4f5c-86c9-2cbf3aa67bab)

![Primær board bag](https://github.com/macninja/kickrShifters/assets/873933/36381803-81c1-46b6-9497-8133e53f8399)

Chippen på det første printboard er en Texas Instruments TCA8418
Der står PZ418 på chippen  
[TI](https://www.ti.com/lit/ds/scps215e/scps215e.pdf): 
[Local](../blob/main/Documentation/scps215e.pdf)

Under Hood dækslet er der et mindre board med de to knapper.

![Hood board front](https://github.com/macninja/kickrShifters/assets/873933/255286dc-659e-4bad-b2ee-09816b025f82)

Under det board er der kontakten som bremsen trykker på med en lille vippe kontakt.

![Hood board bag](https://github.com/macninja/kickrShifters/assets/873933/4f660aad-ab85-499f-b0d9-2cfa8ea9925b)

Bremsegrebet vipper på en pal der er trykket ind. (Ikke forsøgt adskilt.... endnu)

## Stik

Bremsegrep er forbundet til junction boxen på cyklen med et 4 pols 2,5 microjack.

![Micro jack 2.5](https://github.com/macninja/kickrShifters/assets/873933/76b9a132-35e7-4cf4-93e1-685d95ed4d41)

Der er 4 kabler fra junction boksen til bremsegreb
* `+` Rød - `PWR` (3.5v)
* `D` Hvid - `Data`
* `C` Grøn - `Clock`
* `-` Sort - `GND`

![Jack_Connector](https://github.com/macninja/kickrShifters/assets/873933/bb4e8865-b75b-4c2b-a89c-7c2a7e864638)

Forbindelsen i skiftegrebet fra cyklen er et ZHR-4  

![ZHR-4](https://github.com/macninja/kickrShifters/assets/873933/51c7ebaf-976c-4441-9e77-b2df71dbde3a)

![ZHR-4](https://github.com/macninja/kickrShifters/assets/873933/256c3745-93ad-41a8-a3e6-e88f92213922)

Han stik [DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/ZHR-4/608643)

Forventer at forbindelserne i stikket er SZH-003T-P0.5  
Connectorer 28-32AWG [DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/SZH-003T-P0-5/608722)

Connectorer 26-28AWG [DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/SZH-002T-P0-5/527363)

På pcb er det et S4B-ZR-SM4A-TF
[DigiKey](https://www.digikey.dk/da/products/detail/jst-sales-america-inc/S4B-ZR-SM4A-TF/926602)

![S4B-ZR-SM4A-TF](https://github.com/macninja/kickrShifters/assets/873933/e250fd85-b66d-40a7-bea0-ada2e51df777)

![S4B-ZR-SM4A-TF](https://github.com/macninja/kickrShifters/assets/873933/8ab2009b-f3b8-499c-8af8-37b8997ce180)

Alle er fundet hos Digikey.

Krimp tangen er bestilt hos Aliexpress.

![SN-2549](https://github.com/macninja/kickrShifters/assets/873933/2fe3c4a2-2674-4f16-9a45-aeeb55eb8915)

[SN-2549](https://www.aliexpress.com/item/1005006226243404.html?spm=a2g0o.order_list.order_list_main.64.1a261802xRutnk)

## Schematics

![Left_Shift_Schematics](https://github.com/macninja/kickrShifters/assets/873933/ef9b44fa-5269-44fc-94ea-531036393995)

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

![Probes](https://github.com/macninja/kickrShifters/assets/873933/3a5d7fae-7d71-454a-a56c-00855b312242)

Købte dem uden kabler. Dem køber jeg **ALDRIG** igen da de skal loddes. Det var et mareridt!
Men har nu 4 til at måle kredsløb og forbinde et greb til et breadboard.

![Probes lodet](https://github.com/macninja/kickrShifters/assets/873933/dc90532f-98ae-436e-9d22-9dbbfcceedac)