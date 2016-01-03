# Güte eines Fits #

Haben wir eine Funktion an unsere Messdaten gefittet, ist die nächste wichtige Frage, die wir uns stellen müssen, wie gut unsere Fit-Funktion eigentlich die Daten beschreibt.

Um die Güte zu bestimmen gibt es dabei verschiedene Methoden.

## Bestimmtheitsmaß ##

Das [Bestimmheitsmaß](https://de.wikipedia.org/wiki/Bestimmtheitsma%C3%9F) ist definiert als:

R² = 1 - (Summe der quadratischen Abweichungen des Fits von den Messwerten) / (Varianz der Messwerte) 

Falls der Fit keine Abweichung von den Messwerten zeigt, ist R² = 1.
Im anderen Extremfall ist die Abweichung des Fits von den Messwerten so groß wie die Varianz der Messwerte selbst. In diesem Fall besteht kein linearer Zusammenhang und R² = 0.

* Gegeben seien

  ```python
  x = np.linspace(0, 10, 51)
  y = np.array([  0.52691411,   0.15337663,   1.43856168,   2.40676542,                                                                                                                                                                    
                3.39139498,   3.45232301,   4.37507344,   3.42645346,                                                                                                                                                                    
                4.04379333,   5.39198639,   6.99364368,   7.50859895,                                                                                                                                                                    
                7.69962232,   8.30130309,   8.27225713,   9.15863628,                                                                                                                                                                    
                9.39810611,  11.0523773 ,  10.46304528,  12.20255932,                                                                                                                                                                    
               11.70786975,  12.23490009,  13.2744774 ,  14.46828046,                                                                                                                                                                    
               14.67572454,  15.88850194,  15.03465002,  16.63086629,                                                                                                                                                                    
               16.35790349,  17.79372946,  18.81870178,  18.53822878,                                                                                                                                                                    
               19.42759411,  20.00532161,  21.03680116,  20.0965816 ,                                                                                                                                                                    
               21.61260744,  21.63133823,  22.8952802 ,  24.07572217,                                                                                                                                                                    
               23.94384869,  24.94396931,  25.81434391,  26.41242246,                                                                                                                                                                    
               25.413351  ,  27.44888064,  28.09184088,  27.54036923,                                                                                                                                                                    
               29.35779925,  28.6853119 ,  29.61227889])  
  ```

  Fitten Sie eine lineare Funktion an die Messdaten und bestimmen Sie R².