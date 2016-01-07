# Übung: Wetterdaten #

Um etwas Übung im _Data-Crunching_ zu bekommen, analysieren wir heute diverse Wetterdaten, die uns vom Deutschen Wetterdienst online [kostenlos zur Verfügung gestellt werden](ftp://ftp-cdc.dwd.de/pub/CDC/observations_germany/).

## Aufgaben ##



## Hilfestellungen ##

### FTP und Zip ###

Die Daten werden vom Deutschen Wetterdienst über ftp (file transfer protocol) angeboten. Der einfachste Weg ist in diesem Fall, sie mithilfe des Browsers zu suchen, herunterzuladen und zu entpacken. 
Sie liegen unter ftp://ftp-cdc.dwd.de/pub/CDC/observations_germany/climate/monthly/kl/historical/monatswerte_01957_19510101_20141231_hist.zip zum Download bereit.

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
filepath = "/pub/CDC/observations_germany/climate/monthly/kl/historical/"
ftp.cwd(filepath)
```

und laden sie auf unseren Rechner:

```python
filename = "monatswerte_01957_19510101_20141231_hist.zip"
with open("daten.zip", "wb") as f:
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

* Öffnen Sie die Datei "produkt_monat_Monatswerte_19510101_20141231_01957.txt" mithilfe von Pandas unter dem Namen _data_. Benutzen Sie dafür die Methode pandas.read_csv. Denken Sie daran, den Delimiter festzulegen!

* Betrachten Sie nun die diversen Methoden und Attribute des neu erzeugten Objekts _data_. Betrachten Sie data.columns und vergleichen Sie mit den Spalten der csv Datei.

* Sie können auf einzelne Spalten über den Namen zugreifen. Das geht entweder mittels
  
  ```python
  data["Spaltenname"]
  ```

  oder

  ```python
  data.Spaltenname
  ```