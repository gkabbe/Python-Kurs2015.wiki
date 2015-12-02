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

## Selektives Ändern eines Arrays ##

Gegeben ist folgender Array:

```python
riddle = np.array([[526, 560, 522, 508, 587, 564, 549, 524, 506, 551, 501, 347, 346, 383, 380, 557, 514, 512, 546, 594, 506, 518, 504, 505, 548, 579, 559, 540],
                  [543, 564, 515, 572, 520, 536, 594, 542, 384, 309, 341, 124, 124, 124, 124, 317, 421, 487, 516, 598, 510, 584, 507, 505, 551, 570, 538, 566],
                  [589, 532, 558, 598, 508, 596, 393, 302, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 361, 305, 508, 518, 518, 597, 542, 566, 569, 577],
                  [556, 558, 544, 579, 555, 329, 573, 532, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 302, 514, 583, 580, 556, 540, 591, 526],
                  [577, 599, 554, 592, 356, 508, 521, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 319, 526, 537, 549, 587, 554, 595],
                  [594, 543, 593, 329, 594, 537, 526, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 381, 566, 580, 560, 596, 555],
                  [538, 538, 522, 359, 572, 584, 506, 511, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 352, 543, 571, 556, 531, 551],
                  [594, 563, 331, 569, 599, 521, 566, 561, 502, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 346, 535, 588, 551, 513],
                  [571, 516, 357, 510, 535, 502, 562, 554, 514, 500, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 124, 355, 503, 555, 552, 571],
                  [567, 588, 363, 593, 598, 527, 554, 548, 513, 574, 516, 548, 124, 124, 124, 124, 124, 339, 335, 332, 321, 124, 124, 362, 573, 517, 531, 518],
                  [574, 389, 568, 566, 592, 327, 336, 521, 582, 506, 512, 556, 596, 526, 519, 301, 343, 478, 455, 314, 327, 343, 340, 124, 382, 524, 597, 518],
                  [574, 355, 504, 380, 397, 553, 591, 327, 551, 540, 502, 586, 526, 533, 364, 429, 408, 372, 363, 561, 566, 526, 534, 393, 306, 595, 575, 524],
                  [556, 359, 336, 502, 246, 271, 501, 502, 384, 595, 575, 589, 534, 310, 434, 379, 374, 108, 531, 502, 136, 562, 663, 325, 397, 517, 588, 582],
                  [542, 324, 290, 264, 410, 481, 629, 559, 341, 587, 538, 567, 338, 499, 389, 398, 108, 599, 582, 219, 267, 221, 205, 279, 635, 225, 507, 592],
                  [592, 286, 400, 401, 450, 485, 219, 573, 582, 317, 511, 552, 375, 327, 534, 307, 579, 227, 258, 215, 206, 286, 238, 230, 223, 253, 288, 546],
                  [205, 592, 475, 447, 422, 471, 475, 526, 207, 329, 565, 323, 498, 334, 366, 108, 240, 229, 226, 296, 260, 202, 200, 212, 273, 267, 244, 533],
                  [244, 460, 464, 477, 467, 108, 519, 448, 403, 316, 548, 582, 347, 348, 375, 108, 267, 298, 234, 277, 210, 503, 276, 229, 267, 291, 528, 537],
                  [519, 203, 268, 442, 108, 569, 531, 542, 437, 490, 403, 538, 371, 617, 659, 209, 285, 295, 531, 663, 606, 548, 689, 693, 551, 575, 541, 508],
                  [597, 511, 426, 408, 108, 542, 570, 483, 644, 671, 696, 479, 522, 478, 654, 243, 262, 569, 550, 608, 223, 670, 226, 625, 509, 589, 593, 508],
                  [545, 534, 551, 467, 108, 108, 491, 640, 679, 695, 681, 634, 422, 400, 593, 276, 287, 523, 673, 679, 204, 680, 280, 671, 631, 406, 551, 563],
                  [599, 568, 545, 418, 479, 108, 497, 668, 628, 682, 696, 613, 410, 581, 553, 279, 257, 297, 636, 662, 594, 579, 667, 656, 667, 453, 557, 548],
                  [573, 518, 568, 567, 481, 432, 108, 400, 659, 627, 621, 445, 108, 108, 108, 583, 219, 680, 637, 254, 444, 509, 538, 574, 574, 405, 504, 558],
                  [596, 525, 539, 502, 509, 440, 432, 483, 478, 476, 404, 108, 108, 354, 377, 218, 523, 508, 297, 254, 223, 285, 291, 238, 233, 292, 278, 538],
                  [523, 537, 566, 587, 588, 528, 415, 458, 451, 448, 108, 108, 108, 108, 108, 261, 515, 510, 639, 654, 293, 208, 284, 216, 241, 225, 593, 567],
                  [521, 572, 546, 523, 545, 520, 599, 402, 409, 604, 643, 476, 488, 481, 475, 410, 482, 539, 561, 538, 575, 587, 573, 498, 505, 519, 573, 589],
                  [530, 591, 567, 569, 549, 544, 510, 529, 582, 437, 459, 443, 419, 493, 423, 550, 561, 416, 400, 403, 441, 425, 454, 524, 543, 581, 579, 567],
                  [570, 591, 591, 519, 546, 564, 534, 572, 569, 507, 581, 552, 536, 577, 590, 592, 518, 594, 550, 518, 541, 545, 516, 562, 512, 576, 528, 509]])
```

Wandeln Sie den Array folgendermaßen um:

* Zahlen zwischen 200 und 300 -> 0
* Zahlen zwischen 300 und 400 -> 40
* Zahlen zwischen 400 und 500 -> 156
* Zahlen zwischen 600 und 700 -> 220

Speichern Sie den Ergebnisarray als Bild

```python
Image.fromarray(riddle).save("solution.png")
```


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

    