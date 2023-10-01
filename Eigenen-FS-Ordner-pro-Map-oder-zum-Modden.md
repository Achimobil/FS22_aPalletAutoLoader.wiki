# Was ist gemeint?
Gemeint ist, dass man einen kompletten eigenen FS22 Ordner macht pro Map/Server ode fürs Modding.
Dies ist von Giants vorgesehen und nennt sich Profile.
# Was sind die Vorteile?
* Man hat nur die Mods im Modordner, die man auch für die Map benutzt
* Man hat in den Ordnern mit denen man Spielt nicht halbfertige oder eventuell Fehlerhafte Mods an denen man noch arbeitet
* Schnellere Ladezeiten vor allem beim Modding, da mit nur den zu Testenden Mods gearbeitet wird
* Bindings sind nicht von allen Mods überfüllt, da nur die verwendeten eingetragen sind
* Trennung bei Spezialmods. Beispiel die HofBergmann hat eine für deren Kompost angepasst PF Version, die auf anderen Karten nicht funktioniert
* Unterschiedliche Einstellungen für Auflösung etc. möglich
# Was sind die Nachteil
* Mods die man auf allen Karten/Servern verwendet muss man auch überall austauschen
* Bindings werden nicht überall geändert, muss man pro Ordner machen
* Updates von DLCs sind schwieriger
# Schritt für Schritt Anleitung
Vorbereitung:
Man erstellt sich einen Basisordner wo alle diese Profile rein packt. Ich meinem Beispiel nutze ich `E:\LS22Profile`
Es empfiehlt sich dies einfach zu halten und auf eine Schnelle SSD Platte zu machen.
Die weitere Vorgehensweise ist relativ simpel.
1. Kopiere den aktuelle Spiele Ordner dort hin. Dieser liegt im Standard in den eigenen Dokumenten unter `My Games\FarmingSimulator2022`. Den Ordner einfach ein mal kopieren nach `E:\LS22Profile.
2. Ordner umbenennen in den Verwendungszweck. Da ich jetzt eine Map namens Holzer bauen will, nenne ich meinen Ordner 'HolzerDev' Der neue Order ist dann `E:\LS22Profile\HolzerDev`.
3. Löschen der nicht benötigen sachen aus dem Ordner. Hierzu zählen die Ordner `mods`, 'modSettings' sowie alle cache und savegame order. Auch den screenshot ordner kann man löschen.
4. Erstelle eine Verknüpfung auf dem desktop um den LS mit diesem Profil zu starten. 
   * Hierzu kopieren wir die normale Verknüpfung auf dem Desktop und nennen diese 'HolzerDev'.
   * Mit rechtsklick auf die neue Verknüpfüng können wir die Eigenschaften öffnen und dort sehen wir dann dieses Fenster: 
![image](https://github.com/Achimobil/FS22_aPalletAutoLoader/assets/65055783/56adc02f-f928-489b-9b4e-ecac90108353)
   * Im Textfeld an der markierten Stelle ist der komplette Pfad eurer LS Installation in Anführungszeichen eingetragen. Dahinter fügen wir jetzt folgendes ein: ` -profile E:\LS22Profile\HolzerDev -skipStartVideos` so dass die Ganze Zeile in meinem Fall so aussieht: `"C:\Program Files (x86)\Farming Simulator 2022\FarmingSimulator2022.exe" -profile E:\LS22Profile\HolzerDev -skipStartVideos` und bestätigen die Anpassung mit OK.
Das war es schon. Wenn man jetzt den LS mit der Verknüpfung startet wird der `HolzerDev` Ordner benutzt und das Start Video übersprungen.

# Zusatztip
Wenn man oft mit einem bestimmten savegame arbeitet, so kann man in der Verknüpfung auch ein Savegame mit angeben. Hierzu einfach noch ` -autoStartSavegameId 1` angeben. 1 ist dabei die nummer des Savegames. 
