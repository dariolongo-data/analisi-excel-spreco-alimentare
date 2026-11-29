# Piattaforma anti-spreco · Chi salva più cibo, e quanto fidarsi della classifica

**In breve:** su 300 righe di una piattaforma contro lo spreco alimentare ho risposto a 15 domande di business con funzioni dinamiche e tabelle pivot. Nei dati c'è anche un problema che cambia la classifica: 9 dei 10 ID con più kg salvati sono codici usati in due città diverse. Prima di qualsiasi classifica, la piattaforma ha bisogno di un ID univoco per attività.

*Individual Excel Advanced project for the start2impact Master in Data Science, Analytics and AI Agents: 15 business questions on 300 records of an anti-food-waste platform, answered with dynamic arrays (FILTER, UNIQUE) and 9 pivot tables. Graded 500/500.*

`Excel` `FILTRO` `UNICI` `Tabelle pivot` `DATA.DIFF` `MEDIA.SE` `CONFRONTA` `Pulizia dei dati`

## Il problema

Una piattaforma contro lo spreco alimentare raccoglie i dati delle attività commerciali che aderiscono: ordini, kg di cibo salvati, valutazione, abbonamento premium, anzianità di iscrizione e promozione del servizio su Instagram.

- **Domanda di business:** quali attività salvano più cibo, e cosa le distingue (premium, anzianità, promozione su Instagram)?
- **Contesto:** 300 righe, 284 attività, 19 regioni, 152.151 kg di cibo salvati in totale.

## Dati

- **Fonte:** dataset fornito nella traccia del corso Excel Advanced del Master, non dati di un'azienda reale.
- **Dimensione:** 300 righe e 11 colonne: ID attività, città, provincia, regione, ordini, kg di cibo salvati, data di nascita del titolare, valutazione, premium attivo, iscrizione da oltre un anno, post Instagram di promozione.
- **Copia di lavoro:** il foglio originale (`RawData`) è rimasto intatto e le formule sono nel foglio `Operative_Dario_Longo`, così un errore non cancella i dati di partenza.
- **Problemi trovati:**
  - 16 ID compaiono su due righe: le attività sono 284, non 300.
  - Alla riga 115 c'è il refuso "Molano" al posto di Milano.
  - Molise e Valle d'Aosta hanno una sola riga ciascuna.

## Metodo

| Domanda | Come | Perché |
| --- | --- | --- |
| Quante attività ci sono davvero? | `FILTRO` + `UNICI` + `CONTA.VALORI` | `CONTA.VALORI` da solo conta 300 righe; `UNICI` toglie gli ID ripetuti |
| C'è una città scritta male? | Pivot delle città in ordine alfabetico + `CONFRONTA` | In ordine alfabetico le varianti simili finiscono vicine; `CONFRONTA` restituisce la riga esatta |
| Quanti titolari hanno meno di 30 anni? | `DATA.DIFF` con `OGGI()` + `CONTA.SE` | Età esatta al giorno, come chiedeva la traccia |
| Chi salva più cibo? | 9 tabelle pivot: somme, medie, massimi, filtri combinati | Aggregano le righe dello stesso ID e si filtrano in un clic |
| La promozione su Instagram conta? | `MEDIA.SE` su "Sì" e "No" | Confronto diretto tra i due gruppi |

## Risultati

Le 15 risposte, con la formula e il processo di ognuna, sono nel foglio `Test` del file. Le tre più utili:

- **La promozione su Instagram non fa la differenza:** chi pubblica post di promozione salva in media 514 kg, chi non lo fa 501 kg (+2,6%).
- **La Lombardia è prima per kg salvati:** 34.561 kg su 56 righe. Il Molise è ultimo con 232 kg, ma è una sola riga e non si può confrontare.
- **L'attività con più kg salvati è l'ID 3028:** 1.584 kg sommando le sue righe, come chiedeva la traccia, con abbonamento premium e iscrizione da oltre un anno.

## Cosa c'è dietro i numeri

Tre cose che le risposte della traccia da sole non mostrano. Si ricavano tutte dalle tabelle pivot già presenti nel file.

- **Gli ID ripetuti sono in città diverse.** Tutti i 16 ID su due righe compaiono in due città diverse: l'ID 3028, per esempio, è sia a Reggio Emilia sia a Terracina. Probabilmente sono attività diverse con lo stesso codice. Sommare per ID ha senso solo se un ID corrisponde a una sola attività: nella classifica della domanda 7, 9 dei primi 10 ID sono proprio codici ripetuti, compreso il primo.
- **Per attività la Lombardia è terza.** Dividendo i kg per regione (domanda 13) per il numero di righe (domanda 4), la Lombardia fa 617 kg per riga: è dietro la Sardegna (676, ma su 5 righe) e il Piemonte (621). Il primato nei totali viene dal numero di attività.
- **Su Instagram, la media per riga è la scelta prudente.** Se gli ID ripetuti sono attività diverse, sommarli per ID mescolerebbe due negozi; confrontare le righe, come nella consegna, lo evita.

## Quindi?

- **Prima di qualsiasi classifica, un ID univoco per attività.** Oggi la classifica dei top dipende da codici ripetuti: premiare l'ID 3028 vorrebbe dire premiare due negozi in due regioni diverse. Il controllo va fatto all'iscrizione: un ID nuovo non deve esistere già in un'altra città.
- **Non puntare su Instagram per far salvare più cibo.** La differenza è del 2,6%. Per capire se la promozione funziona davvero serve un test: nello stesso periodo, alcune attività promuovono e altre no.
- **Confrontare le regioni sui kg per attività, non sui totali.** Per decidere dove intervenire, la Lombardia non è un caso a parte; lo sono le regioni sotto i 390 kg per attività (Calabria, Abruzzo, Liguria).

## Limiti

- I dati vengono dalla traccia del Master, non da un'azienda reale.
- Le regioni con una sola riga (Molise, Valle d'Aosta) non si possono confrontare.
- I kg salvati non hanno un periodo di riferimento: un'attività iscritta da più tempo ha avuto più tempo per accumularli.
- L'età è calcolata con `OGGI()`, quindi cambia nel tempo. Alla consegna (31 agosto 2026) nessun titolare aveva meno di 30 anni.
- La colonna "Ordini" è letta come ordini giornalieri, perché il dataset non ha date.

**Prossimo passo:** rifare i controlli in SQL, il corso che sto seguendo ora, con una query che segnala gli ID presenti in più città.

## Cosa c'è nel repo

| File | Contenuto |
| --- | --- |
| [Progetto_Excel_Advanced_di_Dario_Longo.xlsx](Progetto_Excel_Advanced_di_Dario_Longo.xlsx) | Il file consegnato: dati originali, foglio di lavoro con le formule, 9 tabelle pivot e le 15 risposte |

## Contesto

Progetto individuale del corso Excel Advanced del Master start2impact in Data Science, Analytics e Agenti AI, consegnato il 31 agosto 2026 e valutato 500/500. La sezione "Cosa c'è dietro i numeri" è stata aggiunta per questo portfolio e non faceva parte della valutazione. Ho scritto questo README con l'aiuto dell'AI; l'analisi, le formule e le tabelle pivot del file Excel sono mie.

## Autore

**Dario Longo**, Data Analyst in formazione · Master start2impact<br>
[LinkedIn](https://www.linkedin.com/in/dariolongo1) · [GitHub](https://github.com/dariolongo-data) · [Email](mailto:dariolongo1@gmail.com)
