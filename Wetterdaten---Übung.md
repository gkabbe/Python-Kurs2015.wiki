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
