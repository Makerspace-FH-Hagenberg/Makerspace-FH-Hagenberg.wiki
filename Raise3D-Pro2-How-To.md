## Voraussetzungen
* Slicing Software [ideaMaker](https://www.raise3d.com/ideamaker/)
* Absolvierte Einschulung auf dem Raise3D 3D Drucker und somit Zugangsdaten zum Gerät

## Erstmaliges Starten von IdeaMaker
TODO

## Slicen einer Datei
Zuerst muss eine Datei (*.stl oder *.3mf-Format) in den Slicer importiert werden. Es können auch mehrere Dateien hinzugefügt werden.

![raise1](https://user-images.githubusercontent.com/42815353/166262694-f165a66e-2278-412d-9357-b384f1035d7a.png)

IdeaMaker platziert die Datei typischerweise in der Mitte. Die Datei kann auch auf einem anderen Bereich platziert werden -> damit wird das Druckbett nicht nur an einer Stelle abgenützt. Die Objektesollten so platziert sein, dass sie eine möglichst große Auflagefläche besitzen:

![image](https://user-images.githubusercontent.com/42815353/166264093-b0289ae1-1d35-4b6a-b3b7-7cdea8865ec1.png)

<details>
<summary>Anpassen der Orientierung</summary>

Manchmal wird ein Objekt nicht so eingefügt, wie es optimal wäre, in diesem Fall schafft das Rotationswerkzeug Abhilfe:

![2](https://user-images.githubusercontent.com/42815353/166263829-afbefa6c-e6d1-43c2-b903-d3bb1ed92a39.png)
</details>

<details>
<summary> Auswahl des Extruders</summary>

Standardmäßig wird ein Objekt immer mit dem linken Extruder gedruckt. Dies kann jedoch angepasst werden (Objekt muss ausgewählt sein) mit einem Klick auf die rechte Maustaste

![image](https://user-images.githubusercontent.com/42815353/166264586-afe317e9-aefb-4e92-952a-1d4ad0523a1c.png)

</details>


### Start des Slicing-Vorgangs
Mit einem Klick auf "Start Slicing" wird der Slicing-Vorgang gestartet:

![image](https://user-images.githubusercontent.com/42815353/166264881-6af7d548-1d34-4c60-8e4a-af3eea9075a2.png)

Es erscheint der Slicing-Dialog. In diesem Kann je nach Extruder ein anderer Filamenttyp eingstellt werden. Der Filamenttyp **muss** mit der Bezeichnung auf der Filamentrolle übereinstimmen.
Für Einsteiger ist es normalerweise ausreichend die Qualität auszuwählen (Die Detaillierten Einstellungen sind sehr umfangreich und komplex). 
Auch hier ist in den meisten Fällen `Standard` komplett ausreichend. Abschließend noch ein Klick auf `Slice` und der gcode wird erzeugt.

![image](https://user-images.githubusercontent.com/42815353/166267107-991dd23a-4027-4205-9c85-bec7db1b4786.png)


Das Slicen dauert ggf. einige Zeit und wird mit diesem Fenster abgeschlossen:

![image](https://user-images.githubusercontent.com/42815353/166267411-b9b60418-fc48-4961-ab66-c43dd85f1a03.png)

**Den `Estimated Price` bitte in die Makerspace-Kassa einzahlen, oder auf das Konto überweisen.**
Ein Klick auf `Preview` schadet nicht, da man hier eine Vorschau des Drucks erhält (Dauert ggf. etwas länger).
Hier noch einmal überprüfen, ob keine Artefakte gedruckt werden, die man nicht beabsichtigt. Die blaue Linie entsteht durch die einstellung `Skirt` und dient etwas Filament durch den Extruder zu fördern, bevor der Druck startet.
Ist man mit dem Preview zufrieden, so kann die Datei an den Drucker gesendet werden (`Upload to Printer`). **Wichtig: Immer die Datei mit der eigenen Matrikelnummer voran ergänzen sxxxxxxxxxx_**

![image](https://user-images.githubusercontent.com/42815353/166267857-68b4eb0a-2d56-4975-a9ad-428e320f6f47.png)






## Hinzufügen der custom Filament-Profilen
Zuerst muss der Slicing dialog geöffnet werden.

Ein Klick auf das Zahnrad
![filamentImport1](https://user-images.githubusercontent.com/42815353/166261501-d8b634f2-6418-4507-adf7-784de39011ea.png)

TODO
