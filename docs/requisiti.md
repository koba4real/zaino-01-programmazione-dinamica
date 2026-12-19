# Tracciabilità dei requisiti

La tabella seguente collega ciascuna richiesta della traccia dell'elaborato alla soluzione adottata e alla fase di sviluppo in cui viene affrontata. I riferimenti indicano la sezione della traccia in cui la richiesta compare.

| Requisito della traccia | Riferimento nella traccia | Come viene soddisfatto | Fase |
|---|---|---|---|
| Descrivere un problema risolvibile con la programmazione dinamica | Compito 1 | Definizione formale del problema dello zaino 0/1 (pesi e capacità interi), con un esempio e cenni alla sua collocazione in letteratura | 1 |
| Dimostrare l'applicabilità del paradigma della programmazione dinamica | Compito 1 | Dimostrazione della proprietà di sottostruttura ottima e della presenza di sottoproblemi ripetuti; derivazione della ricorrenza per $c[i, w]$ | 1 |
| Pseudocodice dell'algoritmo che determina il valore di una soluzione ottima e dell'algoritmo che costruisce una soluzione ottima | Compito 1 | Pseudocodice di KNAPSACK-VALUE (algoritmo 1: riempimento iterativo della tabella) e di KNAPSACK-SOLUTION (algoritmo 2: ricostruzione all'indietro a partire da $c[n, W]$, in tempo $\Theta(n)$) | 1 |
| Analisi asintotica del tempo di esecuzione e dell'occupazione di memoria del primo algoritmo | Compito 1 | Analisi che porta a $\Theta(nW)$ sia per il tempo sia per lo spazio, con discussione della natura pseudo-polinomiale della complessità | 1 |
| Codifica dei due algoritmi | Compito 2 | Implementazione in Python 3.12: una versione con cicli espliciti, fedele allo pseudocodice, e una versione vettorizzata con NumPy, verificate tramite test di equivalenza | 2 |
| Varianti volte a migliorare le prestazioni spaziali | Compito 2 | Variante A (array monodimensionale, spazio $\Theta(W)$, solo valore ottimo); variante B (tabella di bit delle scelte, $nW$ bit, e array monodimensionale, ricostruisce la soluzione); variante C opzionale (divide et impera alla Hirschberg, spazio $\Theta(n + W)$, tempo $\Theta(nW)$ con costante circa doppia) | 2 |
| Generazione di istanze di dimensioni diverse e calcolo delle uscite | Compito 3 | Generatore di istanze casuali con seme esplicito; tre serie di esperimenti ($W$ fisso e $n$ crescente, $n$ fisso e $W$ crescente, entrambi crescenti); salvataggio delle uscite e verifica che tutte le varianti forniscano lo stesso valore ottimo | 3 |
| Registrazione del tempo di esecuzione e dell'occupazione di memoria per ogni esecuzione | Compito 3 | Tempo misurato con `time.perf_counter` (un'esecuzione di riscaldamento e cinque ripetizioni, con calcolo della mediana); memoria teorica delle strutture dati e picco misurato con `tracemalloc` in esecuzioni separate; risultati salvati in file CSV | 3 |
| Confronto della crescita empirica con quella attesa dall'analisi asintotica | Compito 3 | Grafici del tempo in funzione di $n \cdot W$ con retta di tendenza e coefficiente $R^2$, andamento del tempo per cella, cioè del rapporto tra tempo e $n \cdot W$, confronto della memoria misurata con quella attesa per ciascuna variante e individuazione dei limiti dimensionali della tabella completa | 3 |
| Svolgimento dei tre compiti | Richieste | Fasi 1, 2 e 3 del progetto | 1-3 |
| Relazione scritta succinta | Richieste | Relazione scritta in LaTeX, con compilazione in PDF | 4 |
| Presentazione dei punti salienti del progetto | Richieste | Presentazione di breve durata (circa 8-10 slide) in formato PowerPoint o PDF | 4 |
| Demo di esecuzione dei due algoritmi, con tabelle disponibili per l'ispezione | Richieste | Script di demo che, su istanze di piccole dimensioni, stampa e salva le tabelle prodotte da ciascuna variante (per la variante A, il contenuto dell'array dopo l'elaborazione di ogni oggetto) | 2, 4 |
| Relazione: trattazione di ciascuno dei quattro punti del Compito 1 | Relazione | Una sezione per ciascun punto, nell'ordine della traccia | 4 |
| Relazione: scelte tecnologiche e implementative | Relazione | Descrizione di ambiente di sviluppo, linguaggio, librerie e delle scelte implementative rilevanti, con indicazione di eventuale software riutilizzato | 4 |
| Relazione: documentazione della sperimentazione e caratteristiche della piattaforma di esecuzione | Relazione | Descrizione degli esperimenti, dei risultati e delle specifiche hardware e software della macchina utilizzata | 4 |
| Relazione: indicazioni per l'utilizzo degli algoritmi e per ulteriori sperimentazioni | Relazione | Istruzioni d'uso, formato delle istanze, rigenerazione delle istanze dal seme e riesecuzione degli esperimenti | 4 |
| Relazione: limitazioni riscontrate nelle prove di esecuzione | Relazione | Sezione dedicata ai limiti osservati (ad esempio esaurimento della memoria per la tabella completa e tempi di esecuzione per valori elevati di $W$) | 4 |
| Requisiti non funzionali del software | Requisiti non funzionali | Elaborazione batch con ingresso e uscita da e verso file, senza interfaccia grafica; indicazione nella relazione dell'eventuale software riutilizzato | 2 |
| Consegna della relazione in formato sorgente e PDF | Consegna | Sorgenti LaTeX (`.tex`) e PDF compilato nella cartella `relazione/` | 4 |
| Consegna del codice sorgente e, possibilmente, del codice eseguibile | Consegna | Sorgenti Python nella cartella `src/`, eseguibili direttamente tramite l'interprete, con istruzioni per l'esecuzione e dipendenze elencate in `requirements.txt` | 4 |
| Consegna dei file usati per valutare gli andamenti delle prestazioni | Consegna | File Excel con dati, grafici e linee di tendenza, insieme ai CSV dei risultati | 3, 4 |
| Consegna della presentazione entro il giorno precedente la prova orale | Consegna | File della presentazione nella cartella `presentazione/`, caricato insieme al resto del materiale o successivamente, entro il giorno precedente la prova orale | 4 |
| Consegna tramite Moodle con nota identificativa | Consegna | Caricamento della cartella elettronica su Moodle, con nota contenente nome, cognome e numero di matricola | 4 |
| Prova orale: presentazione del lavoro e demo degli algoritmi | Prova orale | Presentazione e demo preparate nella Fase 4; discussione entro la sessione d'esame autunnale di novembre 2027 (inclusa) | 4 |
