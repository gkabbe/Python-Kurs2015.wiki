# Module #

Nachdem wir in der letzten Woche gelernt haben, wie man den selbstgeschriebenen Code besser organisieren kann durch Einsatz von Funktionen und Klassen, wird heute gezeigt, wie man nun Dateien mit Code als sogenannte Module speichern kann.

## Beispiel ##

Die aus der letzten Woche bekannten Funktionen _write_file_ und _read_file_ haben wir in einer Datei _input_output_file.py_ gespeichert, und sind so von ihnen überzeugt, dass wir sie in Zukunft öfters benutzen möchten.

Sind wir im selben Ordner wie die Datei, ist es ganz einfach, von einer anderen Python-Datei aus auf den schon vorhandenen Code zuzugreifen: wir schreiben einfach

```python
import input_output_file # Achtung, die Endung .py nicht schreiben!
```

und können dann folgendermaßen auf die Funktionen (sowie Klassen und Variablen), die in der Datei _input_output_file.py_ geschrieben wurden, zugreifen:

```python
data = input_output_file.read_file("dateiname")
```

Wem es zu lästig ist, bei jedem Funktionsaufruf den Modulnamen zu schreiben, kann am Anfang folgendes tun:

```python
from input_output_file import read_file

data = read_file("dateiname")
```

Auf diese Weise wird aber auch nur die Funktion _read_file_ importiert. Wir können sie dann aber benutzen, ohne _input_output_file._ voranzustellen.

