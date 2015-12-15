# Plotten mit Matplotlib #

## 1D-Plots ##

### Simples Beispiel ###

```python
import matplotlib.pylab as plt

x = [1, 2, 3, 4, 5]
y = [1, 2, 3, 4, 5]

plt.plot(x, y)
plt.show()
```

Resultat ist dann diese Linie:


<img src="https://raw.githubusercontent.com/gkabbe/Python-Kurs2015/master/images/matplotlib/figure_1.png" alt="Linie" width="400" height="300"/>

Möchten wir, dass Matplotlib keine durchgezogene Linie zeichnet, geben wir der plot-Funktion noch folgendes Argument mit:

```python
plt.plot(x, y, 'o')
```

Dann plottet Matplotlib nur die einzelnen Datenpunkte, ohne sie miteinander zu verbinden:

<img src="https://raw.githubusercontent.com/gkabbe/Python-Kurs2015/master/images/matplotlib/figure_1_dots.png" alt="Linie" width="400" height="300"/>

Das letzte Argument ist der Formatstring. Mit diesem können wir Farbe, Punkt- und Linienstil bestimmen.

Aufgabe:

Benutzen Sie 

```
help(plt.plot)
```

um mehr über die möglichen Formatoptionen zu erfahren. 
Zeichnen Sie das obige Beispiel mit

* einer grünen gestrichelten Linie

* einer gelben durchgezogenen Line und Dreiecken für die Datenpunkte


### Funktionen plotten ###

Numpy macht es uns einfach, mathematische Funktionen zu plotten.
Zuerst überlegen wir uns, in welchem x-Bereich wir plotten wollen.
Wir nehmen hier als Beispiel den Bereich von -2*pi bis 2*pi.
Mithilfe von np.linspace können wir nun einen Array mit oben genannten Grenzen erstellen:

```python
x = np.linspace(-2*np.pi, 2*np.pi)
```

Per Default erzeugt linspace einen Array mit 50 Datenpunkten. Wir können aber als drittes Argument auch eine andere Zahl von Datenpunkten festlegen.

Dank Numpys vektorisierbaren Funktionen, können wir die gewünschte mathematische Funktion, z.B. einen Sinus, einfach auf den x-Array anwenden und erhalten so die zugehörigen y-Punkte:

```python
y = np.sin(x)
```

Jetzt müssen wir das ganze nur noch plotten:

```python
plt.plot(x, y, "--")
plt.show()
```

Das Ergebnis ist ein Sinus mit zwei Perioden:

<img src="https://raw.githubusercontent.com/gkabbe/Python-Kurs2015/master/images/matplotlib/sinus.png" alt="Linie" width="400" height="300"/>

### Achsen beschriften ###

Da uns der Professor in regelmäßigen Abständen schon das Protokoll um die Ohren gehauen hat wenn die Achsenbeschriftung fehlte, wollen wir diesmal besonders ordentlich sein.

Achsenbeschriftungen fügen wir hinzu mittels:

```python
plt.xlabel("Time / seconds")
plt.ylabel("Amplitude / meters")
plt.plot(x, y)
plt.show()
```

# Noch mehr numerische Methoden mit Scipy #

Ein Blick in die [Dokumentation](http://docs.scipy.org/doc/scipy/reference/):

* 
