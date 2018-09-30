## Ultimaker

- verstellt sich waehrend des Druckens (hauptsaechlich X-Achse).  Irgend ein Zahnrad lose?

## Delta
http://deltaprinter/

ssh: labor@deltaprinter

### Konfiguration
- Arduino Mega 2560
- [RAMPS 1.4 E_B](https://reprap.org/wiki/RAMPS_1.4)
- [Gadgets3D LCD](https://reprap.org/wiki/RAMPS_1.3/1.4_GADGETS3D_Shield_with_Panel) (Achtung: nicht das ReprapDiscount Smart LCD pinout!)
- Klipper Firmware

### TODO: Lueftersteuerung
- Layer fan via D9
- Hotend fan via BD139 & servo1
- dazu muessen die manuellen luefter-schalter von high side auf low side geaendert werden