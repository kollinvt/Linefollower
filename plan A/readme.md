# LineFollower - plan A

Plan A: dezelfde linefollower als plan B, maar alle breakout boards, jumper wires en breadboards worden vervangen door **één eigen printplaat (pcb)**. Ook de mechanische bevestigingen (batterijen, motoren, afstandhouders sensor) komen op de pcb en de pcb dient als **chassis**. Zie ook [plan B](../readme.md).

**Status:** ontwerpvoorstel. De componentkeuze, het schema en de maten moeten nog gecontroleerd worden (datasheets, ERC/DRC, leverancier). Zie de [bill of materials](bill%20of%20materials/readme.md).

## specifications

| | |
|---|---|
| **microcontroller** | ESP32-WROOM-32E (module, zelfde ESP32 als plan B) |
| **motors** | 2x N20 micro metal gear motor 6V |
| **h-bridge** | DRV8833PWPR (HTSSOP-16), VM 2,7..10,8 V |
| **sensors** | 8x QRE1113GR (reflectieve sensor, SMD) via een 74HC4051 analoge multiplexer |
| **batteries** | LiPo 1S 3,7 V, laden via TP4056 (USB-C), 3,3 V via AP2112K-3.3 |
| **wireless communication** | WiFi access point + webpagina (zoals plan B) |
| **pcb** | 2 lagen (onderlaag als groundplane), ± 90 x 110 mm, enkel pcb als chassis (past onder de chronobrug van 12 x 12 cm) |
| **distance sensor - motors** | ± 80 mm (sensoren vooraan op de onderkant, wielas achteraan) |
| **sensor array** | 8 sensoren op 12 mm = 84 mm breed, de robot is niet breder dan de array |
| **weight** | ± 140 g (schatting, te meten) |
| **speed** | doel minimum 0,5 m/s, streefwaarde 1 m/s (te meten na de test) |
| **kostprijs** | *te bepalen na controle van de prijzen in de bill of materials* |

## ontwerpproces

| stap | status | uitleg |
|---|---|---|
| elektronisch schema (uit werkend proof of concept) | voorstel, zie hieronder | vertrek van de schema's van plan B (DRV8833, ESP32, voeding) |
| keuze pcb-ontwerpsoftware | *in te vullen* | |
| componenten kiezen (SMD 0805/1206, castellated breakout boards, through hole) | voorstel | zie [bill of materials](bill%20of%20materials/readme.md) |
| pcb tekenen en controleren (ERC en DRC) | *nog te doen* | baanbreedte: vermogen min. 2,54 mm, 3,3 V min. 1,27 mm, signalen 0,5 mm |
| pcb bestellen | *nog te doen* | |
| solderen | *nog te doen* | |
| testen | *nog te doen* | |

## schema (voorstel)

Pinnen zoals in plan B voor de motoren, zodat de bestaande code zoveel mogelijk bruikbaar blijft.

| van | naar | net |
|---|---|---|
| LiPo + (vóór SW1) | TP4056 B+ | BAT+ (opladen, ook als de robot uit staat) |
| LiPo + via SW1 | AP2112K VIN, DRV8833 VM, 100 µF elco, 100 nF | VBAT (3,0..4,2 V) |
| AP2112K VOUT | ESP32 3V3, CH340C, 74HC4051, sensor-leds, DRV8833 nSLEEP | +3V3 |
| ESP32 GPIO26 / GPIO27 | DRV8833 AIN1 / AIN2 | linker motor |
| ESP32 GPIO25 / GPIO33 | DRV8833 BIN1 / BIN2 | rechter motor |
| 74HC4051 A, B, C | ESP32 GPIO18, GPIO19, GPIO23 | sensorselectie |
| 74HC4051 COM | ESP32 GPIO34 (ADC1, enkel ingang) | sensorwaarde |
| QRE1113GR phototransistor (8x) | 74HC4051 Y0..Y7, met pull-up 4,7..10 kΩ naar 3V3 | analoge sensorwaardes |
| CH340C TXD / RXD | ESP32 GPIO3 (RX0) / GPIO1 (TX0) | USB seriële poort |
| CH340C DTR / RTS | via 2 NPN transistors naar EN en GPIO0 | auto-reset bij uploaden |
| BOOT-knop | ESP32 GPIO0 naar GND | start/stop |
| RESET-knop | ESP32 EN naar GND, met 10 kΩ pull-up en 1 µF | reset |

Aandachtspunten: alle GND's samen op de groundplane, de motoren rechtstreeks uit VBAT, GPIO0 is een strapping pin (BOOT niet indrukken bij het opstarten) en de pinkeuze moet nog gecontroleerd worden in de ESP32-datasheet. De sensor-leds en de pull-ups stel je bij na meting.

## inhoud van deze map

| map | inhoud |
|---|---|
| [bill of materials](bill%20of%20materials/readme.md) | voorstel van alle onderdelen voor plan A |

*Wordt aangevuld tijdens het werken aan plan A: schema (pdf), pcb-bestanden (gerber), code, foto's, testresultaten.*

## testresultaten

| datum | parcours | vMax | Kp / Ki / Kd | rondetijd | gem. snelheid | opmerking |
|---|---|---|---|---|---|---|
| | | | | | | *in te vullen na het testen* |
