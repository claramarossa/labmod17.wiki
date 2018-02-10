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

