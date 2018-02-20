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
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2010.03.png)

# TAPPO SPRAY
Per modellare lo spruzzino parto da un piano in cui con Cut ritaglio una forma che segue il contorno desiderato. 
Questo dopo aver progettato su carta dove posizionare i vertici per fare in modo di creare una topologia corretta e compatibile con il modello del flacone, dato che andranno uniti.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2010.05.png)
https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2010.13.11.png

Uso Connect e Insert Vertex per creare la maglia di quadrangoli, dopodiché la modifico perché mi sono accorta che posso rimuovere dei loop superflui per ridurli al minimo.
In tutto questo uso Move per spostare i vertici e creare una topologia uniforme e soddisfacente.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2010.26.19.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2013.10.59.png)

Aggiungo un nuovo Edit Poly in cui modellerò la volumetria generale del tappo, e procedo con l'estrusione dei poligoni ottenuti dal piano.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2013.48.16.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2013.50.22.png)

Nella Top View sposto i vertici per creare la curvatura desiderata, poi aumento il Crease degli edges che corrispondono alla rientranza sulla parte superiore del tappo.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2015.48.53.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2015.50.png)

Applico il Turbosmooth e sistemo il Crease in alcuni punti per ottenere un risultato uniforme.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2016.25.51.png)

Aggiungo un nuovo Edit Poly per modellare la parte della punta con il foro.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2016.45.31.png)

Per procedere con la modellazione Specchio La metà modellata fino ad ora, dato che dovrò creare un tondo per il foro.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2016.52.12.png)

Inset sui poligoni "frontali", poi estrudo gli edges usando Move + Shift e rendo i vertici complanari usando Scale.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2018.57.07.png)

Uso Scale + Shift per estrudere gli edges e sposto i vertici per creare una forma circolare che mi faccia da base per la modellazione della punta con il foro, che modello successivamente usando Move + Shift e Scale + Shift nel Border mode.
Aggiungo il crease agli edge che voglio mantenere definiti.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2019.52.25.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2020.01.15.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2020.25.14.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2021.13.21.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2021.35.07.png)

**Aggiungo un nuovo Edit Poly per modellare il "grilletto" dello spray**
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2021.36.33.png)

Aggiungo due Swift Loop nella rientranza prima del pezzo con il foro, per poter poi cancellare i poligoni ed estrudere gli edges per iniziare a modellare il grilletto.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2021.52.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2021.56.40.png)

Con Scale, Move e Rotate + Shift estrudo gli edges seguendo la sagoma del pezzo, poi applico il turbosmooth per verificare la somiglianza.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2023.30.20.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2023.37.31.png)

Stringo gli Edges nella Left view e ho finito la modellazione del grilletto.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2023.43.22.png)![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2023.58.18.png)

**Procedo con un'altra componente del tappo, una sorta di pistone dietro al grilletto, che modello in un nuovo Edit Poly**
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-19%20alle%2023.59.02.png)

Per creare il sottile spessore dei lati del tappo, e avere una base da cui estrudere il cilindro del pistone uso inset sui poligoni centrali, che poi estrudo verso l'interno.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.03.27.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.09.41.png)

Uso Chamfer per aprire un buco nei poligoni, poi con connect Creo un ottagono e mantengo la maglia quadrangolare.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.10.34.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.13.42.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.16.03.png)

Dopo averlo opportunamente scalato, estrudo gli edges del foro creando il cilindro. Poi con Move + Shift e Scale creo la punta finale. 
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.34.24.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.37.50.png)

Aggiungo dei loop sul grilletto per poter raccordarvi il cilindro.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.39.17.png)

Estrudendo i poligoni sul retro del grilletto creo la sporgenza per l'innesto del cilindro, in cui inserisco dei vertici per raccordarla con l'ottagono dell'altro componente.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2000.40.44.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2001.14.00.png)

Apro un foro della sporgenza, poi con lo Snap "Vertex" attivo unisco i vertici del cilindro e del grilletto.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2001.16.38.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2001.18.36.png)

**Aggiungo un nuovo Edit Poly per creare la forma di raccordo sulla base del tappo, per unirla al flacone**
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2001.23.56.png)

Inset sulle facce inferiori, cancello i poligoni e poi con gli Snap attivi faccio combaciare i vertici con quelli del cerchio in cima al flacone.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2002.01.49.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2002.10.00.png)

## TAPPO SCANALATO
Per la modellazione del tappo scanalato creo un cilindro con 64 lati (il numero delle scanalature), grande come il pezzo cilindrico di raccordo creato in precedenza.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2015.10.53.png)

Cancello tutte le facce tranne due, e utilizzo Bevel su uno dei due poligoni per creare una sporgenza a cui applico il crease.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2015.17.01.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2015.20.56.png)

Estrudo gli edges alla base per creare la sporgenza nella parte inferiore del pezzo.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2016.12.49.png)

Finita la modellazione della singola scanalatura, attivo l'angle snap a 11,25 gradi, e con Rotate + Shift creo 32 copie del pezzo, così da creare l'intero giro del cilindro scanalato.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2016.14.55.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2016.34.49.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2016.41.32.png)

Uso Attach e Weld per unire le 32 copie in un unico pezzo
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2016.44.49.png)

Uso Cap sui Border superiore e inferiore per chiuderli e poi inset sui due poligoni ottenuti.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2017.00.27.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2017.02.34.png)

# ASSEMBLAGGIO
Posiziono il pezzo sopra al suo sostituto semplificato, uso Attach per unire i tre elementi, applico infine Turbosmooth dopo aver sistemato con cura il crease di ogni edge, ed ottengo il risultato finale.
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2017.04.04.png)
![](https://github.com/LuciaRatti/labmod17_ex1/blob/master/img/tutorial/Tutorial%20detersivo%20git/Schermata%202018-02-20%20alle%2017.09.42.png)

# FINE