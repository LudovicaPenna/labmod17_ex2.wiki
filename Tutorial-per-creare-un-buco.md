## STEP 1
![](https://github.com/LudovicaPenna/labmod17_ex2/blob/master/img/tutorial/N%201.JPG)
Avendo una forma vado a creare dei **loops** in modo che si crei una faccia quadrata

## STEP 2
![](https://github.com/LudovicaPenna/labmod17_ex2/blob/master/img/tutorial/N%202.JPG)
Elimino la faccia quadrata creata dai **loops** e creo un cilindro a 6 lati al quale elimino tutte le facce tranne una avente i 6 lati

## STEP 3
![](https://github.com/LudovicaPenna/labmod17_ex2/blob/master/img/tutorial/N%203.JPG)
Con **connect** creo un **loop** intermedio a due messi in precedenza e vado a porre la faccia esagonale al posto della faccia eliminata

## STEP 4
![](https://github.com/LudovicaPenna/labmod17_ex2/blob/master/img/tutorial/N%204.JPG)
Faccio **attach** unendo la faccia esagonale all'oggetto su cui stiamo lavorando.
Poi faccio **bridge** tra gli edges dell'esagono e gli edges della faccia precedentemente eliminata.
Dopo aver fatto tutti i bridges elimino la faccia esagonale.

## STEP 5
![](https://github.com/LudovicaPenna/labmod17_ex2/blob/master/img/tutorial/N%205.JPG)
Prendendo tutti gli edges rimasti dopo l'eliminazione della faccia esagonale, li estrudo all'interno della figura di una misura a scelta e chiudo l'estrusione con **cap**

## STEP 6
![](https://github.com/LudovicaPenna/labmod17_ex2/blob/master/img/tutorial/N%206.JPG)
Come ultimo passaggio da **crease** a 1,0 a tutti gli edges a inizio e fine estrusione del buco e con **turbosmooth** si otterrà il buco.