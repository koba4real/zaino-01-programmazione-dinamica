 

# Il problema dello zaino 0/1 con la programmazione dinamica

Elaborato del corso di Algoritmi e Strutture Dati, a.a. 2025-26.

## Obiettivi

L'elaborato si articola nei tre compiti previsti dalla traccia:

1. **Compito 1, analisi teorica.** Descrivere il problema dello zaino 0/1, dimostrare l'applicabilità del paradigma della programmazione dinamica, scrivere lo pseudocodice di un algoritmo che calcola il valore di una soluzione ottima e di un secondo algoritmo che, sfruttando le informazioni salvate dal primo, costruisce una soluzione ottima, ed effettuare l'analisi asintotica del tempo di esecuzione e dell'occupazione di memoria del primo algoritmo.
2. **Compito 2, implementazione.** Codificare i due algoritmi e realizzarne alcune varianti volte a migliorare le prestazioni spaziali, così da estendere le dimensioni delle istanze elaborabili.
3. **Compito 3, sperimentazione.** Generare istanze di dimensioni diverse e calcolare le uscite corrispondenti, registrare per ogni esecuzione il tempo di esecuzione e l'occupazione di memoria e confrontarne la crescita empirica con quella attesa in base all'analisi asintotica.

Completano l'elaborato una relazione scritta, una presentazione dei punti salienti del progetto e una breve demo di esecuzione dei due algoritmi, in cui il contenuto delle tabelle prodotte è disponibile per l'ispezione.

## Il problema

Sono dati $n$ oggetti, ciascuno con un peso intero $w_i > 0$ e un valore $v_i > 0$, e uno zaino di capacità intera $W$. Si vuole scegliere un sottoinsieme di oggetti di peso complessivo non superiore a $W$ e di valore complessivo massimo:

```math
\max \sum_{i=1}^{n} v_i x_i \quad \text{soggetto a} \quad \sum_{i=1}^{n} w_i x_i \le W, \qquad x_i \in \{0, 1\} \text{ per } i = 1, \dots, n.
```

Indicato con $c[i, w]$ il valore massimo ottenibile con i primi $i$ oggetti e capacità $w$, vale la ricorrenza:

```math
c[i, w] =
\begin{cases}
0 & \text{se } i = 0 \text{ oppure } w = 0, \\
c[i-1, w] & \text{se } w_i > w, \\
\max\left( c[i-1, w],\; v_i + c[i-1, w - w_i] \right) & \text{altrimenti.}
\end{cases}
```

Il valore di una soluzione ottima è $c[n, W]$. Gli algoritmi considerati hanno complessità pseudo-polinomiale: il tempo di esecuzione è proporzionale al valore numerico di $W$, che si rappresenta con $\Theta(\log W)$ bit, e dunque cresce esponenzialmente rispetto alla dimensione della sua codifica. Ciò è coerente con il fatto che il problema, nella sua forma decisionale, è NP-completo.

## Algoritmi e varianti

L'algoritmo 1 (calcolo del valore di una soluzione ottima) riempie la tabella $c$ in modo iterativo; l'algoritmo 2 (costruzione di una soluzione ottima) ripercorre la tabella all'indietro, a partire da $c[n, W]$, in tempo $\Theta(n)$. Oltre alla versione di base sono previste tre varianti, l'ultima delle quali facoltativa, che riducono l'occupazione di memoria.

| Versione               | Descrizione                                                                                | Tempo                                     | Spazio                            | Ricostruisce la soluzione  |
| ---------------------- | ------------------------------------------------------------------------------------------ | ----------------------------------------- | --------------------------------- | -------------------------- |
| Versione di base       | Tabella completa $(n+1) \times (W+1)$ di interi                                          | $\Theta(nW)$                            | $\Theta(nW)$                    | Sì                        |
| Variante A             | Array monodimensionale di $W+1$ elementi, aggiornato scorrendo le capacità all'indietro | $\Theta(nW)$                            | $\Theta(W)$                     | No (solo il valore ottimo) |
| Variante B             | Tabella di bit delle scelte compiute, affiancata da un array monodimensionale              | $\Theta(nW)$                            | $nW$ bit e $\Theta(W)$ interi | Sì                        |
| Variante C (opzionale) | Divide et impera alla Hirschberg                                                           | $\Theta(nW)$, con costante circa doppia | $\Theta(n + W)$                 | Sì                        |

## Tecnologie

- Python 3.12
- NumPy, per la rappresentazione compatta delle tabelle
- matplotlib, per i grafici
- pandas, per l'elaborazione dei risultati sperimentali
- psutil, per la rilevazione delle caratteristiche della piattaforma di esecuzione
- LaTeX, per la relazione

## Struttura della repository

```text
.
├── README.md
├── requirements.txt
├── docs/                 documentazione di supporto (tracciabilità dei requisiti)
├── src/                  codice sorgente
├── istanze/
│   ├── piccole/          istanze di piccole dimensioni, usate anche nella demo
│   └── grandi/           istanze di grandi dimensioni, rigenerabili dal seme
├── risultati/
│   ├── csv/              misure grezze degli esperimenti
│   ├── tabelle/          tabelle di programmazione dinamica prodotte per l'ispezione
│   └── grafici/          grafici delle prestazioni
├── relazione/            relazione in LaTeX (sorgente .tex e PDF)
└── presentazione/        presentazione
```

## Stato del progetto

Lo sviluppo è organizzato in fasi, tracciate tramite issue, milestone e un GitHub Project: [board del progetto](https://github.com/users/koba4real/projects/13).

## Fasi

- Fase 0: Preparazione e configurazione
- Fase 1: Compito 1, analisi teorica
- Fase 2: Compito 2, implementazione
- Fase 3: Compito 3, sperimentazione
- Fase 4: Relazione, presentazione e consegna

## Utilizzo

Le istruzioni per l'esecuzione degli algoritmi, della sperimentazione e della demo verranno aggiunte a partire dalla Fase 2. L'ambiente si prepara come segue:

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # su Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Autore

[koba4real](https://github.com/koba4real)
