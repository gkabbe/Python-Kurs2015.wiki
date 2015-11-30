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

  * Erstellen Sie einen komplexen Array z, der die selbe shape wie c hat.

  * 
    
    