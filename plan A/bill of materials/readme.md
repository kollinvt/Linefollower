# bill of materials - plan A

> **Voorstel, nog te controleren.** Componenten gekozen op basis van de eisen uit het leerpad (één pcb als chassis, SMD waar mogelijk). Aantallen zijn bij benadering en worden definitief na het schema. Prijzen en voorraad zijn nog niet nagekeken.

| ref | onderdeel | package | aantal | opmerking |
|---|---|---|---|---|
| U1 | ESP32-WROOM-32E (module) | module, pads aan de rand | 1 | zelfde ESP32 als plan B, voeding 3,0..3,6 V en min. 500 mA |
| U2 | AP2112K-3.3 (LDO 3,3 V, 600 mA) | SOT-23-5 | 1 | rechtstreeks op de 1S LiPo (ingang 2,5..6 V), LCSC C51118 |
| U3 | DRV8833PWPR (dubbele h-brug) | HTSSOP-16 PowerPAD | 1 | VM 2,7..10,8 V, 1,5 A RMS per brug, LCSC C50506. Alternatief: DRV8833 breakout op female headers (zoals plan B) |
| U4 | CH340C (USB naar UART) | SOP-16 | 1 | gevoed met 3,3 V |
| U5 | 74HC4051 (8-kanaals analoge multiplexer) | SOIC-16 | 1 | 8 sensoren op 1 ADC-ingang (controleer vrije ADC1-pinnen in de datasheet) |
| U6 | TP4056 laadmodule met beveiliging (USB-C) | module | 1 | zoals plan B. Alternatief: TP4056 + DW01A + FS8205A op de pcb |
| S1..S8 | QRE1113GR (reflectieve sensor, phototransistor) | SMD-4 gull wing | 8 | 12..15 mm tussenafstand, onderkant pcb vooraan, JLCPCB C232862 |
| J1 | USB-C connector 16-pin | SMD | 1 | op de rand van de pcb, kabelingang weg van het board |
| J2 | JST-PH 2.0 connector (batterij) | through hole | 1 | |
| BT1 | LiPo 1S 3,7 V (PKCELL LP785060 of gelijkaardig) | | 1 | zoals plan B |
| M1 M2 | N20 micro metal gear motor 6V | | 2 | achteraan, met motorbeugel en wiel 34 mm |
| | wiel 34 mm voor N20 (set van 2) + motorbeugel (set van 2) | | 1 + 1 | zoals plan B |
| | ball caster 12 mm + M3 afstandhouders | | 1 | draagt de voorkant |
| SW1 | schuifschakelaar (power) | SMD of SS12D00 | 1 | |
| SW2 SW3 | tactile knop (BOOT / RESET) | SMD | 2 | start/stop via BOOT (GPIO0) zoals plan B |
| Q1 Q2 | NPN transistor (bv. MMBT3904) | SOT-23 | 2 | auto-reset ESP32 via DTR/RTS |
| R | 5,1 kΩ (CC1, CC2 op USB-C) | 0805 | 2 | |
| R | 10 kΩ (EN pull-up, auto-reset, sensor pull-ups) | 0805 | ± 12 | sensor pull-up 4,7..10 kΩ, bij te stellen na meting |
| R | 330 Ω (sensor-leds) | 0805 | 8 | ± 6 mA per led bij 3,3 V, bij te stellen |
| R | 1 kΩ (power led) | 0805 | 1 | |
| D1 | led groen (power on) | 0805 | 1 | |
| C | 100 nF ontkoppeling | 0805 | ± 8 | bij ESP32, LDO, h-brug, mux, CH340C |
| C | 1 µF (EN) | 0805 | 1 | RC-vertraging op EN met 10 kΩ |
| C | 10 µF (3V3 en LDO) | 0805 | 2 | |
| C | 100 µF elco (VBAT, motorpieken) | SMD of through hole | 1 | zoals C1 in plan B |
