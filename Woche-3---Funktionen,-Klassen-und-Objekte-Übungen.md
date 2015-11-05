### Sichtbarkeit von Variablen in Funktionen ###

* Was gibt folgender Code aus?
    
    ```python
    x = 1
    def f():
        print x    
    f()
    ```

* Was passiert jetzt?

    ```python
    x = 1
    def f():
        x = 5
        print x
    f()
    print x
    ```

* Und hier?

    ```python
    def f():
        x = 5
    f()
    print x
    ```

* Verschachtelt:

    ```python
    x = 1
    def f_aussen():
        x = 5
        def f_innen():
            print x
        return f_innen
    f_innen()
    ```
Versuchen Sie, die Resultate der einzelnen Code-Fragmente zu erklären!        


### Aufgabe max ###

* Schreiben Sie eine Funktion die für zwei gegebene Zahlen die größere zurückgibt
* Schreiben Sie eine Funktion, die für eine Liste von Zahlen die größte zurückgibt

### Aufgabe Palindrom ###

Schreiben Sie eine Funktion _palindrom_, die überprüft, ob ein String ein Palindrom ist (also vorwärts und rückwärts gelesen das gleiche ergibt).

Implementieren Sie diese Funktion sowohl iterativ, als auch rekursiv!

### Zahlen von 1 bis n ###

Schreiben Sie eine Funktion, die bei Eingabe einer natürlichen Zahl n die Zahlen von 1 bis n ausgibt.
Jedoch ohne eine Schleife zu benutzen!

### Matrix Multiplikation ###

Schreiben Sie eine Funktion mat_mul(matrix_a, matrix_b), die zwei Matrizen als Eingabe nimmt und ihr Produkt ausgibt.

### Aufgabe Cäsar Verschlüsselung ###

Die _Cäsar Verschlüsselung_ ist eine Verschlüsselung, bei der jeder Buchstabe des zu verschlüsselnden Textes mit einem anderen Buchstaben ersetzt wird, dessen Position im Alphabet um _n_ verschoben ist.  
Beispielsweise könnte man jeden Buchstaben um 4 Positionen verschieben:  
```
a -> e
b -> f
...
z -> d 
```

* Schreiben Sie eine Funktion, die für Wörter, die aus Kleinbuchstaben bestehen, die sogenannte _ROT13_ Verschlüsselung implementiert (also die Cäsar Verschlüsselung für n=13).

```python
rot13("hallo welt")
```
Ausgabe:

```
'unyyb jryg'
```
  
  * Hierfür ist es hilfreich, ein Dictionary zu erstellen, das jedem Buchstaben seinen "verschlüsselten" Buchstaben zuweist
  * Kleine Hilfe:
   
    ```python
    alphabet = 'abcdefghijklmnopqrstuvwxyz'
    ```

* Wie sieht die Funktion aus, die verschlüsselten Text wieder entschlüsselt?

### Aufgabe  Student ###

Schreiben Sie eine Klasse Student mit folgenden Eigenschaften:

* Ein neues Studenten-Objekt wird erstellt, indem man dem Konstruktor (d.h. der __init__ Funktion Namen und Vornamen des Studenten übergibt:
  ```python
  student = Student(name="Müller", vorname="Heinz")
  ```

* Die Klasse soll eine Objektvariable _noten_liste_ besitzen, die zu Beginn eine leere Liste ist, sowie eine Methode _neue_note_, die der _noten_liste_ eine neue Note hinzufügt

* Schreiben Sie eine Methode _durchschnitts_note_, die den Durchschnitt aller Noten in _noten_liste_ bildet
