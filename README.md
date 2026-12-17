# Strömung über eine rückwärtsgerichtete Stufe

Wie verändert die Stufenhöhe die Rückströmung hinter einer Stufe? Die interaktive Simulation vergleicht drei Kanalgeometrien zum selben Zeitpunkt. Sie berechnet eine zweidimensionale, inkompressible Strömung und stellt die Ergebnisse im Browser dar.

## Schnellstart

Python 3 installieren und im Projektordner die folgenden Befehle ausführen.

```bash
python -m pip install -r requirements.txt
python 00_pipeline.py
```

Die [lokale Weboberfläche](http://127.0.0.1:8765/) öffnet sich im Browser. Unter Windows lässt sich die Simulation nach der Installation auch mit `START_WEBSIMULATION.bat` starten. Zum Beenden im Terminal **Strg+C** drücken.

## Strömung untersuchen

Jede Ansicht zeigt die drei Stufenhöhen nebeneinander. Die Zeitleiste erlaubt den Vergleich bei gleicher Simulationszeit.

| Ansicht | Fragestellung |
|---|---|
| Geschwindigkeitsbetrag | Wo beschleunigt oder verlangsamt sich die Strömung? |
| Druckverteilung | Wie verteilt sich der Druck im Kanal? |
| Stromlinien | Wo bildet sich hinter der Stufe ein Rückströmungsgebiet? |
| Wandschubspannung | Wie ändert sich die Schubspannung entlang der Wände? |
| Wirbelstärke | In welchen Bereichen dreht sich das Fluid besonders stark? |
| Druckverlauf | Wie ändert sich der Druck längs des Kanals in einer festen Höhe? |

Für eine [Punktmessung](Anleitung_Punktmessung.txt) die Koordinaten eingeben und eine Messgröße wählen. Das Zeitdiagramm zeigt die Entwicklung am gewählten Ort. Die Parameterstudie vergleicht die Zeitpunkte *t* = 5, 10 und 20.

## Rechenmodell

| Größe | Standardwert |
|---|---|
| Reynolds-Zahl | 100 |
| Kanallänge × Kanalhöhe | 10 × 2 |
| Lage der Stufe | x = 2 |
| Stufenhöhen | h = 0,5 / 1,0 / 1,5 |
| Versetztes MAC-Gitter | 100 × 20 Zellen |

Das explizite Euler-Verfahren integriert die Impulsgleichungen in der Zeit. Das Verfahren der konjugierten Gradienten (CG) löst die Poisson-Gleichung für den Druck.

## Ergebnisse exportieren

Der folgende Befehl speichert die Messwerte aller neun Kombinationen aus Stufenhöhe und Zeitpunkt in einer CSV-Datei.

```bash
python 00_pipeline.py --zeitmatrix-csv Ergebnisse.csv
```

Für die Darstellung in ParaView stehen Skripte und VTK-Daten bereit. Die räumlichen Ansichten entstehen durch Extrusion der zweidimensionalen Felder. Die Rechnung selbst bleibt zweidimensional.

## Ergebnisse einordnen

Die Rückströmungsfläche wird über Fluidzellen mit negativer horizontaler Geschwindigkeit hinter der Stufe bestimmt. Damit lässt sich die geometrische Fläche eines einzelnen Wirbels nur näherungsweise beschreiben. Mit der Stufenhöhe ändern sich auch die freie Einlasshöhe und der Volumenstrom am Einlass. Das ist beim Vergleich der drei Geometrien zu berücksichtigen.

Die Ergebnisse stammen aus einer numerischen Studie. Eine experimentelle Validierung steht aus.
