# I numeri in pista · Statistica con la Formula 1 2026

Sito per il progetto di Probabilità e Statistica: sette lezioni del corso spiegate con dati reali della stagione 2026 di Formula 1, pensato per chi non segue le corse.

## Come aprirlo

Estrai tutta la cartella dallo zip, poi doppio clic su `index.html`. Funziona anche senza internet: font, fotogrammi dell'intro e dati sono tutti nella cartella.
Per pubblicarlo online basta caricare l'intera cartella su qualsiasi hosting statico (GitHub Pages, Netlify, Vercel).

## Contenuto della cartella

| File | A cosa serve |
| --- | --- |
| `index.html` | Il sito completo: stile, grafici interattivi e dati sono dentro questo file |
| `intro/` | I 228 fotogrammi del video dell'intro (WebP): lo scroll li disegna uno dopo l'altro, avanti e indietro, senza scatti |
| `katex/` | Libreria KaTeX (licenza MIT) per scrivere le formule come nelle slide |
| `fonts/` | Font Archivo (licenza SIL Open Font License, inclusa) |
| `data/*.csv` | I dati usati, in formato CSV |

## Le sezioni

0. **Intro**: la schermata di caricamento è il semaforo di partenza, disegnato in CSS: giro di formazione con la percentuale sul pannello a LED del portale, il pannello blu "PRE-START" introdotto nel 2026, le cinque luci rosse e il via. Dopo c'è il video guidato dallo scroll: scorrendo in giù la macchina entra ai box, scorrendo in su il video torna indietro.
1. **Quanto vanno veloci?** Dati, frequenze e classi: velocità media sul giro più veloce di ogni pilota, tabella di frequenza, istogramma, numero di classi a scelta.
2. **Quante volte cambiano le gomme?** Grafici, moda, mediana e media: scegli tu le gomme (Soft, Medium, Hard, Intermedia, Wet), strategia giro per giro di ogni pilota, frequenze delle mescole, cambi gomme per pilota.
3. **Sono tutti vicini o sparpagliati?** Percentili con la regola delle slide, quartili, campo di variazione, IQR, varianza, deviazione standard, CV; cambio di unità km/h, m/s, mph.
4. **Chi parte davanti arriva davanti?** Boxplot con valori anomali (regola 1,5 · IQR), simmetria, diagramma a dispersione partenza-arrivo, covarianza e correlazione, per pista o per tutta la stagione.
5. **Quante strategie sono possibili?** Disposizioni con ripetizione e complemento sulle strategie gomme, podi possibili (disposizioni, combinazioni), eventi con unione, intersezione, complemento e De Morgan.
6. **Chi parte in pole vince davvero?** Tabella a doppia entrata su 23 gare e 506 partenze, probabilità condizionata e indipendenza; simulatore "Se partissi 100 volte da qui" (probabilità frequentista) e probabilità di almeno una vittoria con il complemento.
7. **Quante gare vince su 10 chi parte in pole?** Variabili casuali di Bernoulli e binomiale: distribuzione del numero di successi in n gare, valore atteso, varianza, probabilità di almeno k successi e approssimazione normale.

## Fonti

- **F1DB** (github.com/f1db/f1db), aggiornato al 9 dicembre 2026: risultati, griglie, giri più veloci, soste ai box della stagione 2026.
- **OpenF1** (openf1.org): gomme per stint nelle gare di Monaco (sessione 11299), Monza (11361) e Abu Dhabi (11436).

Nessuna delle due fonti è affiliata alla Formula 1. I tracciati delle piste vengono da bacinger/f1-circuits (licenza MIT, vedi `LICENSE-f1-circuits.md`).

## Come sono calcolati i numeri

- **Velocità**: lunghezza della pista diviso il tempo del giro più veloce di ogni pilota, in km/h.
- **Cambio gomme**: ogni treno nuovo montato, ai box o durante una bandiera rossa; se dopo una bandiera rossa il pilota riparte con le stesse gomme non lo contiamo.
- **Griglia**: chi parte dalla pit lane è contato come ultimo.
- **Percentili e quartili**: regola delle slide, k = n · p; se è intero si fa la media fra il k-esimo e il (k+1)-esimo dato, altrimenti si arrotonda per eccesso.
- **Varianza e covarianza**: campionarie, divise per n − 1.
- **Valori anomali**: fuori da Q1 − 1,5 · IQR e Q3 + 1,5 · IQR.
- **Binomiale**: P(X = k) = C(n, k) · p^k · (1 − p)^(n − k), con p presa dalle frequenze del 2026 e le gare trattate come indipendenti.

È un'analisi descrittiva per un corso di statistica: i confronti non separano l'effetto del pilota da quello della macchina, delle gomme o della gara.
