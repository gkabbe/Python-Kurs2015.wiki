# Übung: Wetterdaten #

Um etwas Übung im _Data-Crunching_ zu bekommen, analysieren wir heute diverse Wetterdaten, die uns vom Deutschen Wetterdienst online [kostenlos zur Verfügung gestellt werden](ftp://ftp-cdc.dwd.de/pub/CDC/observations_germany/).

## Aufgaben ##



## Hilfestellungen ##

### FTP und Zip ###

Die Daten werden vom Deutschen Wetterdienst über ftp (file transfer protocol) angeboten. Der einfachste Weg ist in diesem Fall, sie mithilfe des Browsers zu suchen, herunterzuladen und zu entpacken. 
Sie liegen unter ftp://ftp-cdc.dwd.de/pub/CDC/observations_germany/climate/daily/kl/historical/tageswerte_01957_19510101_20141231_hist.zip zum Download bereit.

Für Interessierte wird hier aber auch gezeigt, wie das ganze in Python bewerkstelligt werden kann.

Um auf die Daten mittels ftp zugreifen zu können, benutzen wir das Modul __ftplib__:

```python
from ftplib import FTP
```

kreieren ein FTP Objekt und loggen uns ein:
```python
ftp = FTP("ftp-cdc.dwd.de")
ftp.login()
```

Nun wechseln wir in das Verzeichnis, in der die gesuchten Messdaten liegen:

```python
filepath = "/pub/CDC/observations_germany/climate/daily/kl/historical/"
ftp.cwd(filepath)
```

und laden sie auf unseren Rechner:

```python
filename = "tageswerte_01957_19510101_20141231_hist.zip"
with open(filename, "wb") as f:
    ftp.retrbinary("RETR " + filename, f.write)
```

Um die Daten nun noch aus dem Zip-Archiv zu extrahieren, benutzen wir

```python
with zipfile.ZipFile(filename) as zf:
    zf.extractall()
```

Achtung, dabei werden die Daten direkt in das Verzeichnis entpackt, von dem der Python-Interpreter gestartet wurde!


## Auswertung mit Pandas ##

Pandas ist ein Modul, das viel Hilfsfunktionalität bringt, um diverse Datenformate auszuwerten. Auch für Zeitserien ist es sehr hilfreich.

* Öffnen Sie die Datei "produkt_klima_Tageswerte_19510101_20141231_01957.txt" mithilfe von Pandas unter dem Namen _data_. Benutzen Sie dafür die Methode pandas.read_csv. Denken Sie daran, den Delimiter festzulegen!

* Betrachten Sie nun die diversen Methoden und Attribute des neu erzeugten Objekts _data_. Betrachten Sie data.columns und vergleichen Sie mit den Spalten der csv Datei.

* Sie können auf einzelne Spalten über den Namen zugreifen. Das geht entweder mittels
  
  ```python
  data["Spaltenname"]
  ```

  oder

  ```python
  data.Spaltenname
  ```

  Betrachten Sie die Spalte LUFTTEMPERATUR. Beim Plotten der Werte wird Ihnen auffallen, dass einige davon fehlerhaft sind. Suchen Sie nach den fehlerhaften Werten mittels

  ```python
  bad_data = data.LUFTTEMPERATUR <= -500
  ```

  Die Syntax ist ähnlich zu der in Numpy. bad_data ist eine Serie (Instanz einer Panda-Klasse ähnlich zu einer Liste) mit boolschen Werten. Um auf alle Reihen von data zuzugreifen, für die die Lufttemperatur größer als -500 ist, schreiben wir dann

  ```python
  good_data = data[data.LUFTTEMPERATUR > -500]
  ```

* Testen Sie, ob Sie tatsächlich die richtigen Werte herausgefiltert haben, indem Sie die Lufttemperaturwerte plotten. Es sollten nun keine Ausreißer nach -999 vorhanden sein

* Um als x-Achse das Messdatum verwenden zu können, benutzen Sie die Funktion pandas.to_datetime, die Sie auf die Spalte "MESS_DATUM" anwenden. Mittels data.MESS_DATUM = pandas.to_datetime.... können Sie so aus den Integerwerten Datum-Objekte erstellen, die Matplotlib dann korrekt plotten kann.

* Benutzen Sie scipy.optimize.curve_fit, um einen Temperaturtrend zu fitten. Um wieviel Grad nimmt die Temperatur pro Jahrzehnt in etwa zu?

* In welchen Jahren hat es im Februar nicht geschneit? Sie können data.itertuples() benutzen, um über die Zeilen zu iterieren

* Bestimmen Sie die Höchsttemperaturen im August für alle Jahre

* Bestimmen Sie die Tiefsttemperatur jedes Januars

* In welchem Jahr war die Differenz zwischen Höchst- und Tiefsttemperatur am größten?

* In welchem Monat regnet es im Durchschnitt am meisten?

* In welchem Monat scheint durchschnittlich am längsten die Sonne

* An welchem Tag regnet es durchschnittlich am meisten?

* Schreiben Sie ein Skript, das für zwei Städtenamen die Daten vom Deutschen Wetterdienst herunterlädt und überprüft, in welcher Stadt der Niederschlag im Durchschnitt höher ist