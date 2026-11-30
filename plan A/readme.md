# LineFollower - plan A

Plan A: dezelfde linefollower als plan B, maar alle breakout boards, jumper wires en breadboards worden vervangen door **één eigen printplaat (pcb)**. Ook de mechanische bevestigingen (batterijen, motoren, afstandhouders sensor) komen op de pcb en de pcb dient als **chassis**. Zie ook [plan B](../readme.md).

**Status:** componentkeuze is een voorstel dat nog gecontroleerd moet worden (schema, datasheets, leverancier). Zie de [bill of materials](bill%20of%20materials/readme.md).

## specifications

| | |
|---|---|
| **microcontroller** | ESP32-WROOM-32E (module, zelfde ESP32 als plan B) |
| **motors** | 2x N20 micro metal gear motor 6V |
| **h-bridge** | DRV8833PWPR (HTSSOP-16), VM 2,7..10,8 V |
| **sensors** | 8x QRE1113GR (reflectieve sensor, SMD) via een 74HC4051 analoge multiplexer |
| **batteries** | LiPo 1S 3,7 V, laden via TP4056 (USB-C), 3,3 V via AP2112K-3.3 |
| **wireless communication** | WiFi access point + webpagina (zoals plan B) |
| **pcb** | *in te vullen: aantal lagen, afmetingen, bestelde fabrikant* |
| **distance sensor - motors** | *in te vullen* |
| **weight** | *in te vullen* |
| **speed** | *in te vullen na de test* |
| **kostprijs** | *in te vullen (zie bill of materials)* |

## ontwerpproces

| stap | status | uitleg |
|---|---|---|
| elektronisch schema (uit werkend proof of concept) | *in te vullen* | vertrek van de schema's van plan B |
| keuze pcb-ontwerpsoftware | *in te vullen* | |
| componenten kiezen (SMD 0805/1206, castellated breakout boards, through hole) | voorstel | zie [bill of materials](bill%20of%20materials/readme.md) |
| pcb tekenen en controleren (ERC en DRC) | *in te vullen* | baanbreedte: vermogen min. 2,54 mm, 3,3 V min. 1,27 mm, signalen 0,5 mm |
| pcb bestellen | *in te vullen* | |
| solderen | *in te vullen* | |
| testen | *in te vullen* | |

## inhoud van deze map

| map | inhoud |
|---|---|
| [bill of materials](bill%20of%20materials/readme.md) | voorstel van alle onderdelen voor plan A |

*Wordt aangevuld tijdens het werken aan plan A: schema, pcb-bestanden (gerber), code, foto's, testresultaten.*

## testresultaten

| datum | parcours | vMax | Kp / Ki / Kd | rondetijd | gem. snelheid | opmerking |
|---|---|---|---|---|---|---|
| | | | | | | *in te vullen na het testen* |
