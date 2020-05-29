## Space Invaders Wiki

Per la creazione di "Space Invaders" è stato usato il programma NetBeans.

Il primo passo è stato la creazione della intro del gioco.

All'avvio del programma, appare in un angolo la scritta "Space Invaders" con il sottotitolo "by Lorenzo Battistutta", che si sposta gradualmente verso la parte in alto - a destra della finestra.
Per creare una Intro animata si comincia inizializzando un contatore che all'interno di un ciclo for viene decrementato rimpicciolendo così anche la grandezza della scritta. Usando il metodo repaint() all'interno dello stesso ciclo riusciamo a creare anche una successione di finestre che daranno l'impressione di "movimento".
Dopo che la scritta si è fermata, cominciano ad apparire una serie di quadrati bianchi sullo schermo, i quali rappresentano le "stelle" nello "spazio".

**NB: attualmente l'intro ha problemi di sfarfallio e le stelle non sono uniformemente distribuite sulla finestra.**

_**Aggiornamento: il problema dello sfarfallio è stato risolto aggiungendo un oggetto di tipo BufferStrategy, che "riempie" gli spazi vuoti durante il movimento della intro.**_