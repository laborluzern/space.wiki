# Hantarex

Power supply US250 
http://www.andysarcade.de/data/coinop/videogames/power_supplies/us250_us350_manual.pdf

CRT Hantarex MTC 9000
http://www.freeinfosociety.com/electronics/schemview.php?id=2245

Jamma Pinbelegung
http://www.wolfgangrobel.de/arcadetech/img_jamma/jamma.jpg

Projekt Fabio:

Rasperry PI mit Retro Image im Arcade zu Installieren.

Herausforderung:
Digitales HDMI Signal auf VGA/ Auflösung?
-> Konverter wird benötigt. **Update 27.03.18 Konverter Vorhanden**
->Red/Green/Blue/H-Sync/V-Sync von CRT Circuit durch Schalter von Originalzustand (Jamma IN/Arcade Module) in Input Rasperry PI Modus zu switchen
Buttons und Joystick mit Rasperry zu programmieren/schalten

**Update 27.03.18**

Habe bereits einen VGA Pin mit der CRT Treiber-PCB verbunden. Monitor reagiert nicht auf Test mit VGA-OUT von Notebook.

Mögliche Probleme:
- Zu lange Litzen, keine Isolation = Videosignal wird nicht erkannt?
- Ground problem von H- und V-Sync
- Da ich den Selfmade-VGA Connector an die bereits installierten Lüsterklemmen, welche im Originalzustand den Output von JAMMA-Connector zum CRT führen, angehängt habe, könnte es sein dass diese Verkabelung nicht für einen VGA-Input gemacht sind. Ich habe diese Vermutung weill auf der [JAMMA-Pinbelegung](http://www.wolfgangrobel.de/arcadetech/img_jamma/jamma.jpg)
kein H-Sync oder H-Ground vertreten ist. Möglicherweise könnte abhilfe durch direktes verlöten des  Selfmade-VGA connector auf CRT Treiber Platine geschaffen werden
## Links

Andy's Arcade (verschiede Kabinetten und Monitors): http://www.andysarcade.de/gen_unicab.html

https://console5.com/wiki/Category:Hantarex

https://console5.com/store/

https://console5.com/wiki/Category:Console

https://console5.com/report/?TESTREPORT

http://www.ebay.de/itm/Hantarex-Polo-2-Arcade-Monitor-Manuale-Service-Manual-Nuovo-NEW-/331685297242

http://sbrarcade.altervista.org/accessori/manuali/

http://www.jammaplus.co.uk/forum/forum_topics.asp?FID=42&title=technical-documents

https://forums.arcade-museum.com/

https://www.manualslib.com/manual/1002477/Hantarex-Mtc-9110.html

http://www.arcade-museum.com/manuals-monitors/Hantarex%20MTC9110%2025in%20and%2028in%20Color%20Monitor.pdf

https://www.manualslib.com/products/Hantarex-Mtc-9110-3968554.html

http://www.andysarcade.de/data/coinop/videogames/raster%20monitors/hantarex/various/hantarex9000_9110reparieren.pdf

http://www.gamoover.net/Forums/index.php?topic=28766.0

http://gros.niko.free.fr/telechargement/moniteur/hantarex/U250_U300.pdf

https://circuit-board.de/forum/index.php/Thread/12708-Hantarex-US250-pfeift/

http://www.arcadeinfo.de/showthread.php?1472-Belegung-der-Stecker-eines-Hantarex-US250

http://www.flippermarkt.de/community/forum/showthread.php?t=94796

http://www.arcadezentrum.com/forum/index.php?thread/25996-hantarex-us250-bl%C3%A4st-f2-sicherung/

http://www.thinkisemi.com/pdf/FMG22R-FMG24R.pdf

http://www.kec.co.kr/data/databook/pdf/KIA/Eng/KIA494AP_AF.pdf

Hantarex US250 bläst F2 Sicherung:
http://www.arcadezentrum.com/forum/index.php?thread/25996-hantarex-us250-bl%C3%A4st-f2-sicherung/
