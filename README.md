# Heimnetzwerk (dLAN auf LAN umgestellt)

Kurze Doku zu unserem Netzwerk zu Hause. Das Haus hat drei Stockwerke (Keller, Erdgeschoss, Obergeschoss). Vorher lief die Verbindung über devolo dLAN, jetzt liegt eine feste Kabelverbindung.

## Aufbau

Der Hauptrouter steht im Keller am Hausanschluss. Von dort läuft ein Cat-7-Kabel (S/FTP) durch den stillgelegten Schornstein direkt hoch ins Obergeschoss an einen zweiten Router. Die RJ45-Stecker sind selbst gecrimpt. Das Erdgeschoss hängt einfach per WLAN mit dran.

```text
Obergeschoss   Zweiter Router (LAN/WLAN)
                  |
                  | Cat-7-Kabel (S/FTP) durch den Schornstein
Erdgeschoss       | (WLAN von oben/unten)
                  |
Keller         Hauptrouter (Hausanschluss)
```

## Kurz notiert

- Das feste Kabel ersetzt die alten Powerline-Adapter.
- Ich habe mich dabei mit Cat-7-Kabeln, dem Abisolieren und dem Crimpen von RJ45-Steckern beschäftigt.
- Das ist bewusst kein großes Projekt, sondern einfach mein erster Versuch, so einen Umbau mal sauber aufzuschreiben.

Hinweis: IP-Adressen, MAC-Adressen, WLAN-Namen oder Zugangsdaten habe ich hier absichtlich weggelassen.
