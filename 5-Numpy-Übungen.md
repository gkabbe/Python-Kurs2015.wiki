## Broadcasting ##

Gegeben sind die Positionen von 3 Atomen:

```python
import numpy as np

atoms = np.array([[0., 0., 0.],
                  [3., 3., 3.],
                  [2., 8., 7.]]
                 )
```

sowie ihre Massen:

```python
masses = np.array([1., 1., 5.])
```

* Verschieben Sie die Positionen aller 3 Atome um [1., 2., 3.]

* Berechnen Sie den Schwerpunkt der 3 Atome

## Inverse einer Matrix ##

* Schreiben Sie eine Funktion, die die Inverse einer 2D Matrix berechnet.

* Schreiben Sie eine Funktion, die die Adjunkte einer beliebigen (quadratischen) Matrix bestimmt

* Benutzen Sie die vorherige Funktion, um beliebige quadratische Matrizen zu invertieren

Hinweise:

* np.linalg.det berechnet die Determinante einer Matrix


## Apfel-Männchen ##

Gegeben ist eine rekursive Folge für komplexe Zahlen

```
z_{i+1} = z_i**2 + c 
```

mit z_0 = 0

Je nachdem wie man c wählt, bleibt diese Folge beschränkt (d.h. der Betrag der komplexen Zahl (np.abs) bleibt unter einer gewissen Grenze), oder sie divergiert.

* Erstellen Sie einen komplexen 2D-Array c, der die komplexe Ebene darstellen soll. Der Realteil soll dabei von -2 bis 2 verlaufen, der Imaginärteil von -i bis i.
 Dies erreichen Sie durch folgende Schritte:
  * Erstellen Sie einen Float-Array für den Realteil und einen für den Imaginärteil:
    
    ````python
    real = np.linspace(-2, 2, 100)
    imag = np.linspace(-1, 1, 50)
    ```

  * Mit folgendem Befehl machen Sie aus dem imag Array einen Spaltenvektor:
    
    ```python
    imag = imag[:, np.newaxis]
    ```

    Addieren Sie nun die beiden Vektoren, und Sie sollten einen zweidimensionalen Array erhalten, der Punkte der komplexen Ebene zwischen -2-1j und 2+2j enthält.

  * Erstellen Sie einen komplexen Array z, sowie einen Integer-Array counter, die beide die selbe shape wie c haben

  * Nun beginnt die Hauptschleife: berechnen Sie in 100 Schritten die Werte z_1 bis z_100, indem Sie ihren Array z immer wieder neu berechnen. Überprüfen Sie nach jeder Rechnung, welche Elemente des z-Arrays noch einen Betrag (np.abs) kleiner 10 haben (-> den resultierenden Boolschen Array können Sie zu counter hinzuaddieren. True wird dann als Wert 1, und False als Wert 0 aufgefasst).

  * Zum Schluss können Sie sich ein Bild des Counters ausgeben lassen. Dazu müssen Sie zu Beginn des Skripts folgendes Paket importieren:
    
    ```python
    from PIL import Image
    ```

    anschließend können Sie mit folgenden 3 Zeilen ein Bild speichern:

    ```python
    counter = np.array(counter/100. * 255, dtype=np.uint8)
    img = Image.fromarray(counter)
    img.save("mandelbrot.png") 
    ```

   * Experimentieren Sie auch mit anderen Grenzen des Arrays c. Sie können so weiter in das Apfelmännchen "zoomen".

    