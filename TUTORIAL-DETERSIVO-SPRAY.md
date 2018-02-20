##  PREPARAZIONE AREA DI LAVORO
Posiziono tre piani ortogonali assegnando come materiale a ognuno una fotografia di una vista dell'oggetto da modellare
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-01-08%20alle%2013.03.32.png)

# INIZIO MODELLAZIONE CORPO
Creo un cilindro da 16 lati e cancello i vertici della faccia superiore. Uso "Flip normals" per girare il poligono ottenuto, e usando Scale e Move nel vertex mode faccio in modo che i vertici seguano la sagoma della base del flacone. Applico Turbosmooth per verificare la somiglianza.![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-06%20alle%2015.47.31.png)

Estrudo il poligono verso l'alto e successivamente cancello la faccia superiore del solido ottenuto, per poter lavorare con gli edges superiori con più facilità.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-06%20alle%2015.51.19.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-06%20alle%2016.06.34.png)

Border sub object mode: Usando Scale e Move + shift estrudo gli edges seguendo la forma del flacone.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-06%20alle%2018.47.09.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-06%20alle%2018.47.41.png)

Applico Turbosmooth per seguire al meglio la forma (Con applicata la trasparenza ALT + X)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2013.58.25.png)

Regolo la dimensione degli edge usando Scale anche nella Left view
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2014.03.28.png)

Nel Vertex mode uso Scale per avvicinare e allontanare i vertici, in modo da creare le diverse curvature del lato del flacone.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2014.24.48.png)

Nella Top view sposto i vertici per fare in modo che l'attacco del tappo sia circolare.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2014.53.59.png)


Scelgo di rimuovere una metà del flacone, dato che la forma è simmetrica, e mi cdedico alla modellazione di una sola metà, che poi specchierò.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2014.54.png)

Per creare la rientranza nella base del flacone uso Inset e Bevel sul poligono inferiore, di cui poi sistemo la topologia.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2014.png)

### Intaglio 
Per ricreare la sporgenza sul davanti del flacone sposto i vertici in modo che gli edges seguano la sua curvatura, poi gli applico il Crease per aumentarne la resistenza all'algoritmo di suddivisione.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2017.10.17.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2018.01.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2018.02.52.png)

##  ATTACCO TAPPO SEMPLICE
Applico la simmetria per ottenere il flacone intero e poter procedere alla modellazione dell'attacco del tappo.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2018.40.01.png)

Il flacone da modellare ha all'attaccatura del tappo una pezzo con delle piccole scanalature, che però verrà modellato a parte in quanto altrimenti aggiungerebbe troppi loop superflui al flacone.
Per ora creo un sostituto più semplificato di questo pezzo, in un nuovo Edit Poly.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2018.51.32.png)

Usando Scale e Move + Shift estrudo il border superiore per creare il volume dell'attacco del tappo.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-18%20alle%2018.58.32.png)

## SECONDO INTAGLIO 
Il flacone nella parte bassa ha un intaglio orizzontale che crea una piccola sporgenza sulle facce frontale e posteriore.
La modello in un nuovo Edit Poly, aggiungendo due swift loop e muovendo i vertici in modo che si crei la sporgenza, senza modificare la curvatura del profilo.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2010.02.png)
