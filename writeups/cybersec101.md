Zusammenfassung von THM-Raum cybersec101

<img width="321" height="241" alt="Baby2" src="https://github.com/user-attachments/assets/03f937e7-3ea9-418f-ac3c-b621e6bfdd57" />

wget -> download files from the web via http
scp -> secure copy man kann damit files zwischen 2 Computer kopieren durch den ssh protocol
<img width="849" height="478" alt="grafik" src="https://github.com/user-attachments/assets/e2558d95-ae6f-4cdc-9ed8-a0f53c0376ab" />

Dateitransfer
Eine Datei von einem Linux-Host (`linux3`) auf eine andere Maschine (`10.112.70.4`) übertragen und prüfen.

Vorgehen
Auf der Zielmaschine `python3 -m http.server` gestartet (lauscht im Vordergrund auf Port 8000, blockiert den Prompt bis `Strg + C`).
Auf dem anderen Host per `wget http://10.112.145.136:8000/.task.txt` abgerufen.

Datei öffnen mit "nano dateiname" oder "cat dateiname"

ps -> zeigen welche Prozesse laufen -> minimal auswahl
ps aux -> zeigen von allen prozessen
top -> real time statistics about the process running
kill -> kill a process -> kill PID_NUMBER -> zb kill 1337

systemctl start apache2
          stop
          enable
          disable
          status

prozesse können im foreground und background laufen
standartmäßig foreground aber mit ctrl + z -> backgorunding

----Automation----
<img width="1093" height="543" alt="grafik" src="https://github.com/user-attachments/assets/582f53b2-8ab5-4297-8296-f174c2541d1b" />
crontab -e -> zum bearbeiten dieser

----Windows Fundamentals----
permissions to files and folders:
<img width="900" height="465" alt="grafik" src="https://github.com/user-attachments/assets/a00b7327-2fe1-469f-b503-26e0be08a8cc" />





