In questo tutorial sono illustrati i passaggi per modellare la scrivania **LINNMON/FINNVARD** (ripiano/cavalletto).
All'inizio è illustrato il metodo seguito per creare i fori. 
I componenti di Finnvard (cavalletto) sono stati nominati dalla A alla F; mentre le viti sono indicate col loro codice. 

**FORI**: per la creazione dei fori si è seguito sempre lo stesso metodo, illustrato qui sotto. Nel tutorial si farà spesso riferimento a questi passaggi per evitare ripetizioni inutili.
-	Swift loop: aggiungo loop necessari per creare i fori (3 per foro)
-	Polygon mode: seleziono i 4 poligoni che si sono formati > uso inset per creare un “bordo” e cancello i 4 poligoni centrali
-	Edge mode: seleziono gli edge centrali e uso Loop Tools > Circle per dare forma circolare (nel caso, si può usare scale per ingradire o rimpicciolire il foro)
-	Estrudo gli edge centrali con move+shift per creare la profondità del foro (nel caso di fori “pieni” si usa poi border > cap per chiuderli)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/A/A%20(2).png)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/A/A%20(3).png)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/A/A%20(4).png)

**FINNVARD**

A:
-	Creo un box (misure: 70x9x2)
-	Edge mode: ne cancello metà (sfrutto la simmetry siccome sono 3 buchi da una parte e 3 dall’altra)
-	Imposto il crease a 1 su tutti i lati (“bordi”)
-	Uso il procedimento illustrato all’inizio del tutorial per creare i fori
-	Applico un symmetry modifier per completare la figura
-	Applico turbosmooth con 2 iterations
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/A/A%20(5).png)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/A/A%20(6).png)

B:
-	Creo un box (misure: 2x5,5x28)
-	Tolgo metà figura
-	Creo i fori con lo stesso procedimento illustrato all’inizio
-	Applico un symmetry modifier per completare la figura
-	Applico turbosmooth con 2 iterations
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/B/B%20(5).png)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/B/B%20(6).png)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/B/B%20(8).png)

C:
-	Creo un box
-	Polygon mode: tolgo faccia inferiore
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/C/2C.png)
-	Edge mode: seleziono edge in basso a sinistra > left view: con move+shift estrudo verso il basso e poi verso destra > seleziono edge verso l’interno e lo connetto a quello in basso usando bridge (diagonale)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/C/3C.png)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/C/4C.png)
-	Border mode: seleziono il trapezio “cavo” e uso cap per chiudere l’apertura 
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/C/5C.png)
-	Edge mode: seleziono tutti gli edge e imposto il crease a 1 
-	Per i fori utilizzo il solito procedimento illustrato. NB: meglio togliere metà oggetto e poi applicare symmetry con mirror axis: x e flip: on
-	Applico turbosmooth con 2 iterations
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/C/8C.png)

D:
-	Creo un piano (dimensioni: 7x2)
-	Creo un altro piano (dimensioni: 10x2)
-	Snap toggle: on (S) e avvicino i piani usando move (W)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/D/D%20(1).png)
-	Creo un altro piano (2x70) che ruoto di 90° in verticale e lo avvicino agli altri due 
-	Duplico il primo piano creato e lo avvicino al piano verticale nella parte superiore 
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/D/D%20(6).png)
-	Estrudo il piano inferiore fino al piano superiore (front view per aiutarmi)
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/D/D%20(7).png)
-	Creo i fori usando il solito procedimento illustrato
-	Applico turbosmooth con 2 iterations

E:
-	Creo un box (misure: 4x55x2)
-	Tolgo metà figura 
-	Creo i fori con lo stesso procedimento illustrato all’inizio
-	Applico un symmetry modifier per completare la figura
-	Applico turbosmooth con 2 iterations

F:
-	Creo un box (35x5,5x2)
-	Seleziono edge verticale per ottenere il fianco diagonale e il lato più corto. Mi aiuto con top view.
-	Aggiungo due loop con swift loop
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/F/F%20(4).png)
-	Polygon mode: seleziono faccia interna e la sposto verso il basso usando extrude 
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/F/F%20(5).png)
-	Tolgo metà figura
-	Creo i fori con solito procedimento illustrato
-	Applico un symmetry modifier per completare la figura
-	Applico turbosmooth con 2 iterations
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Finnvard/F/F%20(9).png)

**LINNMON**
-	Creo un box (misure: 150x75x3,5)
-	Edge mode: seleziono tutti gli edge ed imposto crease a 1
-	Top view: tolgo delle parti per lasciare solo un quarto del ripiano (sfrutto la symmetry)
-	Bottom view: creo i fori usando lo stesso procedimento illustrato all’inizio del tutorial 
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Linnmon/L%20(5).png)
-	Applico una symmetry con mirror axis: x e faccio collapse all
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Linnmon/L%20(8).png)
-	Applico un nuovo edit poly e una nuova symmetry con mirror axis: y per ottenere il ripiano completo
-	Applico turbosmooth con 2 iterations
![](https://github.com/claramarossa/labmod17_ex2/blob/master/img/tutorial/Linnmon/L%20(9).png)






