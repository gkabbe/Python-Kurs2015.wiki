### Python als Interpreter Sprache ###

Python ist im Gegensatz zu Programmiersprachen wie C, C++ oder Fortran eine _Interpretersprache_.
Das bedeutet, dass geschriebener Python-Code nicht kompiliert werden muss. Stattdessen wird der Code zur Laufzeit des Programmes vom Python Interpreter abgearbeitet.

Wenn wir ein Programm mit dem Namen hello_world.py starten möchten, müssen wir in der Konsole daher einfach nur
~~~bash
python3 hello_world.py
~~~
eingeben.


### Hello World ###

Um einen ersten Eindruck einer Programmiersprache zu geben, beginnen die meisten Tutorials mit einem simplen Programm, das nur die Worte "Hello World" ausgibt. Auch dieses Tutorium macht da keinen Unterschied:

~~~python
print("Hello World")
~~~
Das "Hello World" Programm zeigt schon gut, worin Pythons große Stärke liegt: die gute Lesbarkeit des Quellcodes!
In nur einer Zeile steht alles, was nötig ist, um das Programm auszuführen.

Was passiert hier genau? In dem Programm wird die print Funktion aufgerufen. Als Argument bekommt sie eine Zeichenkette (einen sogenannten String) geliefert. Dieser String wird dann schließlich beim Ausführen des Programms ausgegeben.


Zum Vergleich "Hello World" in Java:
~~~java
class Main{
    public static void main(String[] args){
        System.out.println("Hello World");
    }
}
~~~
### Datentypen und Variablen ###

In Python können wir mit folgenden grundlegenden Datentypen arbeiten:

* Integer: ganzzahlige Zahlen
* Float: Gleitkomma-Zahlen
* String: Zeichenketten
* Boolean: Logische Werte, können True oder False sein



### Operatoren ###