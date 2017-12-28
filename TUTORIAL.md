# Modellazione anta
### Per la realizzazione delle ante dell’armadio ho creato un parallelepipedo 
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/ante/1.PNG)
### Ho realizzato i buchi in cui si inserisce la maniglia tramite i comandi chamfer e extrude.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/ante/2.PNG)
### Per la realizzazione dei fori dove si va a inserire la cernira dell’armadio ho creato prima i fori per le viti laterali con i comandi chamfer ed extrude poi successivamente ho realizzato la rientranza per il corpo centrale della cerniera. In particolare ho inserito dei loop (swift loop) in modo da ottenere un quadrato nella posizione desiderata poi con il comando inset ho creato un quadrato più piccolo all’ interno e ne ho eliminato la faccia. Ho poi selezionato il bordo e nella barra di controllo superiore ho selezionato:loop > loop tools > circle creando così il foro circolare. Ho infine sistemato i loop come nella foto ed estruso il tutto. 
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/ante/3.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/ante/4.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/ante/6.PNG)
### Ultimo passaggio è stato quello di inserire loop di supporto per far si che gli spigoli fossero più netti.
# Modellazione asta per appendere gli abiti
### per la modellazione dell’asta sono partita da un cilindro che ho poi reso cavo (inset > extrude). L’ho successivamente tagliato a metà e ho alzato (comando sposta) i vertici della parte superiore per fa si che la sezione dell’oggetto diventasse ovale. Ho infine applicato la simmetria e aggiunto loop di supporto.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/asta/1.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/asta/2.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/asta/3.PNG)
# Modellazione elemento di aggancio dell’asta
### Per la realizzazione di questo elemento sono partita da un cilindro che ho suddiviso a metà e allungato.
Ho poi applicato la simmetria e eliminato le facce centrali e gli spicchi superiori.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/1.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/2.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/3.PNG)
### Estrudendo diversi poligoni ho ottenuto una struttura di questo tipo:
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/5.PNG)
### Per la parte retrostante ho estruso i poligoni della parte inferiore, ho aggiunto diversi loop paralleli e li ho scalati in modo da ottenere una struttura tondeggiante.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/7.PNG)
### Per quanto riguarda la parte anteriore ho creato un ottagono con il comando chamfer, ho cancellato le facce ottagonali e unito i bordi con il comando bridge in modo da ottenere il foro. Ho infine inserito dei loop all’interno di quest’ultimo e estruso i cerchi in modo da ottenere una struttura di questo tipo:
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/8.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/10.PNG)
### Come ultimo passaggio ho creato la sporgenza presente sotto l’elemento tramite con i comandi chamfer ed extrude. Ho infine inserito un loop e scalato l’estremità.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elemento%20asta/11.PNG)
# Modellazione pannello di fondo
### Per la modellazione del retro dell’armadio sono partita da un parallelepipedo. 
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/1.PNG)
### Ho inserito una serie di loop.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/2.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/3.PNG)
### All’estremità superiore ho unito i vertici del quadrato formatosi con i loop e con il comando chamfer ho ottenuto un ottagono.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/4.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/5.PNG)
### Ho cancellato poi la parte superiore in modo da ottenere solo metà ottagono.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/6.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/7.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/10.PNG)
### Per la zigrinatura ai lati ho inserito una serie di loop paralleli e ravvicinati.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/11.PNG)
### Selezionando in modo alternato i vertici e spostandoli verso il basso ho creato la zigrinatura.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/retro/12.PNG)
# Modellazione della maniglia
### Per la modellazione della maniglia sono partita da un parallelepipedo di cui ho scalato i vertici nella parte destra in modo da ottenere una struttura di questo tipo:
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/1.PNG)
### Ho aggiunto una serie di loop e ho collegato i vertici dei quadrati che si sono formati. Con il comando chamfer ho ottenuto degli ottagoni che sono andata poi ad estrudere per creare le sporgenze che permettono di fissare la maniglia all’ anta. Infine ho usato inset all’ estremità e estruso l’ottagono per creare il buco per la vite.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/3.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/4.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/6.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/11.PNG)
### Ho applicato la simmetria, ho ruotato l’elemento superiore e ho fatto si che i vertici degli estremi rimanessero allineati in verticale.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/7.PNG)
### Ho eliminato i poligoni e unito i bordi con il comando bridge.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/8.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/9.PNG)
### Ho aggiunto loop di supporto e con il comando target weld ho unito i vertici in determinati punti e eliminato i loop non necessari.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/maniglia/Nuova%20cartella/10.PNG)
# Modellazione elemento laterale dell’armadio
### Per realizzare questo elemento sono partita da un parallelepipedo. Per creare la rientranza che permette di inserire il retro dell’armadio ho inserito due loop all’estremità. 
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elementi%20laterali/1.PNG)
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elementi%20laterali/2.PNG)
### Con il comando extrude ho ottenuto la rientranza.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elementi%20laterali/3.PNG)
### Ho inserito loop di supporto.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elementi%20laterali/4.PNG)
### Con il comando target weld ho unito i vertici come in foto e infine ho rimosso i lool in eccesso.
Ho infine realizzato i fori per le viti sulla superficie.
![](https://raw.githubusercontent.com/EleonoraCampana/labmod17_ex2/master/img/tutorial/elementi%20laterali/5.PNG)
# Modellazione del piano di copertura
### Seguendo lo stesso procedimento dell’elemento laterale ho realizzato la copertura dell’armadio.
# Modellazione della base, della mensola interna e degli elementi sotto la base
### Questi elementi sono semplici parallelepipedi sui quali sono stati realizzati dei fori per le viti (chamfer, extrude)

