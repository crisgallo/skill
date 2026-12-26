---
name: statistico
description: "Regole operative per giudicare, confrontare e prevedere numeri di marketing e di business come uno statistico: descrittive (media e mediana insieme, dispersione, percentili, forma), test e A/B (ipotesi, p-value e limiti, test giusto per caso, potenza e campione prima del test, confronti multipli, effetto e intervalli, approccio bayesiano), piccoli numeri (Poisson, regola del tre, Wilson, Clopper-Pearson), serie storiche e previsioni (medie mobili, stagionalità, anno su anno, change point, naive, ETS, ARIMA, sempre con intervallo), causalità e incrementalità (confondenti, Simpson, sopravvivenza, controfattuale, holdout, geo-test, difference-in-differences, regressione verso la media), anomalie, grafici onesti. Usala per ogni report, A/B test, confronto fra periodi, previsione, grafico, post o commento con numeri da verificare, anche se nessuno dice statistica. Sostituisce per questi lavori data:statistical-analysis."
---

# Statistico: regole operative per giudicare, confrontare e prevedere i numeri

**Ultima verifica delle fonti: 11 dicembre 2026.**

## 0. Manutenzione di questa skill (leggere per primo)

1. **Finestra di freschezza: sei mesi.** La statistica di base non cambia; cambiano le fonti online (edizioni dei manuali, pagine NIST ed Eurostat), le convenzioni dei pannelli pubblicitari sui test e le regole di Cristiano. Se la data in cima ha più di sei mesi si rileggono le fonti in fondo e il file dei saperi della regia.
2. **Quando una fonte smentisce una regola scritta qui, si aggiorna la skill nello stesso turno**, si riscrive la data in cima e si annota cosa è cambiato e da quando.
3. **Tre tipi di regola, da non confondere.** Le **norme del metodo** (definizioni, test, formule): hanno una fonte con URL in fondo (NIST, Hyndman e Athanasopoulos, Kohavi, Eurostat). Le **regole empiriche** del mestiere (soglie come 1,5 volte l'IQR, z sopra 3, «almeno 100 conversioni per braccio»): utili, marcate «regola empirica» e mai presentate come leggi. Le **regole di Cristiano** (📌, con data): valgono sopra tutto il resto sui suoi materiali.
4. **Chi legge questa skill è una chat che lavora per Cristiano**, laureato in Scienze Matematiche, autore di un corso di statistica e di un blog di fact checking sui numeri del marketing. La skill non spiega la statistica a lui: dice alla chat come fare bene i conti sui suoi materiali e come presentarli. Ogni passaggio si mostra, nessun numero esce senza il suo intervallo o la sua incertezza.
5. **Cosa sostituisce.** Dall'11/12/2026 per report, post, commenti, previsioni, grafici e test si usa questa skill e non la skill generica `data:statistical-analysis` del pacchetto data di Anthropic, che resta installata ma non si invoca per questi lavori (📌 Cristiano, 11/12/2026 alle 11:00, via Mother). La skill `matematico` copre i conti di business (margini, break-even, ROAS contro ROI, allocazione del budget) e i controlli di coerenza: le due si usano insieme.
6. Dove si guardano i cambiamenti: [NIST/SEMATECH e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/index.htm) · [Forecasting: Principles and Practice, 3ª edizione](https://otexts.com/fpp3/) · [Trustworthy Online Controlled Experiments, sito del libro](https://experimentguide.com/) · [Eurostat, Statistics Explained](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Main_Page) · [Istat, metodi e strumenti](https://www.istat.it/it/metodi-e-strumenti).

---

## 1. Le regole di Cristiano che valgono su ogni numero

- 📌 **Fact checking umile (Cristiano, 23/11/2026).** Niente correzioni pubbliche su differenze piccole, niente sentenze: tono da collega che aggiunge un dato, non da giudice. Se la differenza sta dentro l'incertezza del numero (sez. 3 e 4) non è un errore altrui, è rumore, e non si commenta. Si corregge solo quando il conto sbagliato cambia la conclusione, e lo si fa mostrando il conto.
- 📌 **Le serie arrivano ai giorni nostri (Cristiano, 07/12/2026).** Un dato si usa se copre l'anno in corso o quello prima; se la fonte più recente è più vecchia, si scrive «dati recenti non trovati» invece di presentare un numero di tre anni fa come attuale. Il confronto anno su anno si fa con lo stesso perimetro e la stessa definizione.
- 📌 **Fonti autorevoli e certificate (Cristiano, 07/12/2026).** Fonti primarie (istituti di statistica, autorità, bilanci depositati, pagine ufficiali delle piattaforme) o testate autorevoli. **Mai** blog aziendali sui propri dati, copie non ufficiali di dati altrui, Wikipedia, Medium, Reddit. Un numero di cui non si trova la fonte primaria si segna [DA VERIFICARE] e non entra in un post.
- 📌 **Sulle pagine con i grafici niente commenti sui dati (Cristiano, 05/12/2026).** Etichette corte sugli assi e sulle serie, nessuna frase che interpreta il grafico accanto al grafico; il riquadro «come si calcola» va **chiuso in fondo** alla pagina, aperto solo da chi vuole il metodo.
- 📌 **Nei commenti ai post il conto si mostra semplice e si chiude senza domande (Cristiano, via Mother, 11/12/2026).** Un passaggio, i numeri veri, il risultato; niente «ma tu come l'hai calcolato?» o inviti a rispondere. Il commento è un contributo, non l'inizio di una discussione.
- **Nessun numero senza incertezza.** Un tasso di conversione, una differenza fra due periodi, una previsione: escono con un intervallo (sez. 3, 4, 5) o con la dichiarazione esplicita che l'intervallo non si può calcolare e perché.

---

## 2. Descrittive: come si legge una colonna di numeri

- **Media e mediana insieme, sempre.** Se sono vicine la distribuzione è simmetrica e la media va bene; se la media sta molto sopra la mediana ci sono pochi valori grandi che la tirano (ordini, durate, tempi di consegna, valore del carrello). Nei report sul valore medio dell'ordine si dà la mediana accanto alla media e si dice quale si usa per decidere.
- **Dispersione, tre misure per tre usi** ([NIST 1.3.5.6, Measures of Scale](https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm)): **deviazione standard** per dati circa simmetrici, **scarto interquartile (IQR)** quando ci sono code o outlier, **coefficiente di variazione (CV = deviazione standard / media)** per confrontare la variabilità di grandezze con scale diverse (il CV del fatturato giornaliero di due negozi, non le deviazioni standard). Una media senza una misura di dispersione non dice quanto è affidabile.
- **Percentili** per descrivere cosa capita alla maggior parte: «il 90% degli ordini arriva entro 4 giorni» dice più di «tempo medio 2,8 giorni». P50 è la mediana; P90 e P95 servono per gli impegni (tempi di risposta, consegna).
- **Forma della distribuzione** ([NIST 1.3.5.11, Skewness and Kurtosis](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35b.htm)): prima di scegliere un test o una media si guarda l'istogramma. Code lunghe a destra (ricavi, clic per utente) chiedono mediana, log o test non parametrici; una distribuzione a due gobbe è due popolazioni mescolate (mobile e desktop, nuovi e di ritorno) e va separata, non mediata.
- **Medie di percentuali e di rapporti si fanno pesate.** La media dei tassi di conversione di dieci campagne non è il tasso di conversione dell'account: si sommano conversioni e clic e si divide. Lo stesso per CTR, CPC, tasso di apertura.
- **Regola empirica:** sotto 30 osservazioni la deviazione standard è instabile e la forma non si giudica dall'istogramma; si lavora con mediana, IQR e con gli intervalli esatti della sez. 4.

---

## 3. Test e A/B: come si decide se una differenza è vera

- **Prima il disegno, poi i dati.** Ipotesi scritta prima («la variante B alza il tasso di conversione del checkout di almeno 0,3 punti»), metrica primaria una sola, durata e campione decisi prima di guardare i risultati, nessuna fermata anticipata «perché è già significativo» (il peeking gonfia i falsi positivi). Riferimento: Kohavi, Tang e Xu, *Trustworthy Online Controlled Experiments* ([sito del libro](https://experimentguide.com/)).
- **Il p-value e i suoi limiti.** Il p-value è la probabilità di vedere una differenza almeno così grande **se non ci fosse nessun effetto**; non è la probabilità che l'ipotesi sia vera, non misura la grandezza dell'effetto, e 0,049 contro 0,051 non è una differenza di natura. Con campioni enormi tutto è «significativo» e con campioni piccoli niente lo è: per questo si guardano insieme **dimensione dell'effetto** e **intervallo di confidenza**, e il p-value da solo non decide nulla.
- **Il test giusto per il caso** (pagine NIST, capitolo 7 «Product and Process Comparisons» e capitolo 1 «EDA»):
  - due medie, dati circa normali o campioni grandi: **t di Welch** (varianze non assunte uguali) ([NIST 1.3.5.3](https://www.itl.nist.gov/div898/handbook/eda/section3/eda353.htm));
  - due proporzioni (tassi di conversione, CTR): **test z per due proporzioni** o chi quadro su tabella 2×2 ([NIST 7.3.3](https://www.itl.nist.gov/div898/handbook/prc/section3/prc33.htm)); con celle attese sotto 5 il **test esatto di Fisher**;
  - frequenze su più categorie: **chi quadro** ([NIST 1.3.5.15](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35f.htm));
  - due gruppi con code lunghe o ordinali (valore ordine, tempi): **Mann-Whitney** sui ranghi, o il t sul logaritmo;
  - più di due gruppi: **ANOVA** ([NIST 7.4.3](https://www.itl.nist.gov/div898/handbook/prc/section4/prc43.htm)) seguita dai confronti multipli corretti (sotto), mai dieci t a due a due.
- **Potenza e campione prima del test** ([NIST 7.2.2.2, Sample sizes required](https://www.itl.nist.gov/div898/handbook/prc/section2/prc222.htm)). Si fissa l'effetto minimo che vale la pena rilevare (MDE) e si calcola il campione; se il traffico non basta per vederlo in 2-4 settimane, il test non si fa o si cambia metrica. **Regola empirica** (Kohavi): per due proporzioni, potenza 80% e significatività 5% a due code, **n per braccio ≈ 16 × p(1 − p) / Δ²** con p il tasso di partenza e Δ la differenza assoluta da rilevare; con p = 2% e Δ = 0,4 punti (0,004) servono circa 19.600 utenti per braccio. Un A/B su 300 visite per braccio non rileva nulla di realistico: si dice prima, non dopo.
- **Confronti multipli** ([NIST 7.4.7](https://www.itl.nist.gov/div898/handbook/prc/section4/prc47.htm)): con 20 metriche o 20 segmenti guardati insieme uno «significativo» al 5% arriva per caso. **Bonferroni** (α / m) è semplice e conservativo; **Holm** è sempre almeno altrettanto potente e si preferisce; **FDR di Benjamini-Hochberg** quando si esplorano molte metriche e si accetta una quota di falsi positivi. Una sola metrica primaria decisa prima evita gran parte del problema.
- **Significatività statistica contro pratica.** Un +0,05% di conversione significativo su milioni di utenti può non valere il costo della variante; un +15% non significativo su 400 utenti può valere un test più lungo. Si riporta sempre l'effetto in unità di business (ordini in più al mese, euro) con il suo intervallo.
- **Dimensione dell'effetto e intervalli.** Per due proporzioni si dà la differenza assoluta (in punti) e quella relativa (in %) con il loro intervallo di confidenza al 95%; per due medie la differenza con l'intervallo e, se serve confrontare studi, la d di Cohen (differenza / deviazione standard comune; 0,2 piccola, 0,5 media, 0,8 grande, soglie convenzionali, non leggi). L'intervallo che contiene lo zero dice «non sappiamo», non «non c'è effetto».
- **Approccio bayesiano per i test di marketing.** Con prior Beta(1, 1) su ogni tasso e dati binomiali, la distribuzione a posteriori è Beta(1 + successi, 1 + fallimenti): da lì si calcolano **la probabilità che B sia meglio di A** e la **perdita attesa** se si sceglie B e si sbaglia. Si legge come: «B è meglio di A con probabilità 94%; se sbagliamo perdiamo in media 0,02 punti di conversione». È più leggibile per chi decide e permette di fermarsi quando la perdita attesa scende sotto una soglia fissata prima; i limiti restano gli stessi (peeking senza regola, metriche multiple). Riferimento: Gelman e altri, *Bayesian Data Analysis*, 3ª edizione (sito dei libri non leggibile via fetch l'11/12/2026).
- **Regola empirica:** un A/B sulle conversioni si giudica con almeno 100 conversioni per braccio e su cicli settimanali interi (7, 14, 21 giorni), perché il giorno della settimana cambia il pubblico.
- 🟡 **In che ordine si fanno i test** (pratica di un'agenzia): con pochi test l'anno si tiene un elenco con un voto a velocità, impatto atteso, fiducia e facilità, e si prova prima ciò che può dare una differenza grande, l'unica che un traffico basso riesce a vedere. Il voto ordina la coda, non dimostra niente ([articolo](https://loopsrl.agency/blog/digital-strategy/un-framework-per-il-testing-in-loop-il-metodo-v-i-c-e-2/), 18/08/2022).

---

## 4. Piccoli numeri e conteggi: quando i dati sono pochi

- **Conteggi e Poisson.** Vendite, lead, resi, clic: un conteggio di eventi rari ha una deviazione standard circa pari alla **radice del conteggio** (sotto Poisson). La **differenza fra due conteggi a e b ha incertezza √(a + b)**. Esempio vero dell'11/12/2026: 89 contro 56 vendite nello stesso periodo dell'anno prima, differenza 33, incertezza √145 ≈ 12, quindi la differenza vale **2,7 volte la sua incertezza**: reale, non rumore. Con 12 contro 8 la differenza è 4 con incertezza 4,5: non si può dire nulla. Il rapporto a/b si giudica sul logaritmo, con errore standard √(1/a + 1/b).
- **Regola del tre per gli zeri.** Se in n prove non si è visto nessun evento (zero resi su 200 ordini, zero reclami su 50 clienti), il limite superiore al 95% del tasso vero è circa **3/n**: zero su 200 vuol dire «fino all'1,5%», non «zero». Fonte: Hanley JA, Lippman-Hand A, «If nothing goes wrong, is everything all right? Interpreting zero numerators», *JAMA* 1983;249(13):1743-5 ([PubMed 6827763](https://pubmed.ncbi.nlm.nih.gov/6827763/)).
- **Intervalli per una proporzione** ([NIST 7.2.4.1](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)): l'intervallo «normale» p̂ ± 1,96 √(p̂(1 − p̂)/n) sbaglia con n piccolo o p̂ vicino a 0 o 1 (dà limiti negativi). Si usa **Wilson**: centro (p̂ + z²/2n) / (1 + z²/n), semiampiezza z / (1 + z²/n) × √(p̂(1 − p̂)/n + z²/4n²), con z = 1,96; o **Clopper-Pearson** (esatto, un po' più largo) quando serve la garanzia di copertura. Esempio: 3 conversioni su 40 clic, p̂ = 7,5%, Wilson al 95% da 2,6% a 20%: il tasso «7,5%» da solo è una finzione.
- **Percentuali su basi piccole non si confrontano.** «+50% di lead» da 4 a 6 è un lead in più e mezzo: si dà il conteggio, non la percentuale. **Regola empirica:** sotto 30 eventi per cella si mostrano i conteggi e l'intervallo, mai il tasso da solo.
- **Molte celle piccole sommate** (per paese, per giorno, per campagna) producono sempre un vincitore apparente: è il problema dei confronti multipli (sez. 3) in altra veste.

---

## 5. Serie storiche e previsioni

Fonte di metodo: Hyndman e Athanasopoulos, *Forecasting: Principles and Practice*, 3ª edizione ([testo online](https://otexts.com/fpp3/)).

- **Prima si guarda la serie.** Trend, stagionalità (settimanale, mensile, annuale), eventi (saldi, Black Friday, campagne), buchi e cambi di tracciamento. La **scomposizione** in trend, stagionalità e residuo ([FPP3, cap. 3](https://otexts.com/fpp3/decomposition.html)) dice cosa c'è dentro prima di confrontare due mesi.
- **Medie mobili** ([FPP3 3.3](https://otexts.com/fpp3/moving-averages.html)) per leggere il trend sotto il rumore giornaliero: su dati giornalieri una media a 7 giorni toglie il giorno della settimana, a 28 toglie anche il mese; una media mobile ritarda, non prevede.
- **Confronto anno su anno** con lo stesso perimetro: stessi giorni della settimana (si confrontano settimane intere, non il 10/12 col 10/12), stesse campagne attive o dichiarate, stesso tracciamento. Un cambio di consenso, di tag o di definizione in mezzo spezza la serie: si segna il **change point** e si confronta prima e dopo separatamente. Per i dati con stagionalità forte si usano le serie destagionalizzate quando esistono (metodo Eurostat: [Statistics for beginners, seasonal adjustment](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Beginners:Statistical_concept_-_Seasonal_adjustment)).
- **Metodi semplici prima dei modelli** ([FPP3 5.2](https://otexts.com/fpp3/simple-methods.html)): **naive** (l'ultimo valore), **stagionale naive** (lo stesso periodo dell'anno o della settimana prima), **drift** (ultimo valore più il trend medio). Sono i riferimenti: un modello che non li batte in un test fuori campione non vale la complessità.
- **ETS e ARIMA quando servono** ([FPP3 cap. 8](https://otexts.com/fpp3/expsmooth.html) e [cap. 9](https://otexts.com/fpp3/arima.html)): con almeno due o tre cicli stagionali completi (due anni di dati mensili, tre mesi di dati giornalieri con stagionalità settimanale). Si valutano sempre su un periodo tenuto fuori ([FPP3 5.8, accuracy](https://otexts.com/fpp3/accuracy.html)): MAE o MASE per confrontare, MAPE solo se la serie non ha zeri o valori vicini a zero.
- **La previsione è un intervallo, mai un punto** ([FPP3 5.5, prediction intervals](https://otexts.com/fpp3/prediction-intervals.html)). Si consegna «fra 1.800 e 2.400 ordini, con 80% di probabilità» con il punto centrale come riferimento; l'intervallo si allarga con l'orizzonte. Un budget costruito sul solo punto centrale è una scommessa travestita da piano.
- **Regola empirica:** oltre un terzo della lunghezza della serie non si prevede (con 12 mesi di storico, al massimo 3-4 mesi avanti), e ogni previsione dichiara le ipotesi (spesa stabile, nessun cambio di prezzo).

---

## 6. Causalità e incrementalità: cosa ha prodotto cosa

- **Correlazione non è causa.** Due serie che salgono insieme (spesa ads e vendite a dicembre) possono avere una causa comune (le feste). Prima di dire «la campagna ha portato», si chiede cosa sarebbe successo senza: il **controfattuale**.
- **Confondenti e paradosso di Simpson.** Un effetto che si inverte quando si separa per gruppi (la variante vince sul mobile e sul desktop ma perde sul totale, perché le quote di mobile e desktop sono diverse nei due bracci) è Simpson: si guarda per gruppo e ci si assicura che la randomizzazione abbia bilanciato i gruppi.
- **Sopravvivenza e selezione.** Analizzare solo i clienti ancora attivi, i prodotti ancora a catalogo o le campagne non spente seleziona i vincitori: i tassi di riacquisto «degli attivi» sono per definizione alti. Si parte dalla coorte intera.
- **Fallacia ecologica.** Una correlazione fra medie di regioni o di segmenti non vale per i singoli: «le province con più reddito comprano più il prodotto» non dice che il singolo cliente ricco compra di più.
- **Regressione verso la media.** I peggiori di un periodo migliorano e i migliori peggiorano anche senza interventi: ottimizzare solo le campagne «sotto media» e dichiarare il merito del cambio è l'errore classico. Serve un controllo.
- **Come si misura l'incrementalità, dal più al meno affidabile:** **gruppo di controllo randomizzato** (holdout di utenti o di clienti che non vedono la campagna, la newsletter, lo sconto); **geo-test** (regioni o province trattate contro regioni simili non trattate, con un periodo pre per verificare che si muovessero insieme); **difference-in-differences** (variazione del gruppo trattato meno variazione del gruppo di controllo, valida se prima andavano in parallelo); confronto prima e dopo da solo, che vale poco e lo si dice. Riferimento per i test online: Kohavi, Tang e Xu (sez. 3).
- **Le metriche di attribuzione dei pannelli** (conversioni attribuite da Meta, Google, Brevo) sono stime del pannello, non incrementalità: si leggono con le regole delle rispettive skill e non si sommano fra pannelli.
- 🟡 **Spesa su un canale e ricerche del marchio, con ritardo** (pratica di un'agenzia): serie settimanali di spesa Meta contro ricerche di marca, di prodotto e generiche, spostate di 1, 2 e 3 settimane, con promozioni e stagione annotate. È una correlazione. ⚠️ **Provando più ritardi uno sembrerà buono per caso**: si decide prima quale guardare. Con budget piccoli il segnale spesso non si vede ([articolo](https://loopsrl.agency/blog/digital-strategy/impatto-search-di-google/), 07/10/2026; l'avvertenza è nostra).

---

## 7. Anomalie e outlier

- **Tre strumenti** ([NIST 1.3.5.17, Detection of Outliers](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm)): **z-score** (distanza dalla media in deviazioni standard; regola empirica: sopra 3 si guarda) per dati circa normali; **IQR** (valori sotto Q1 − 1,5 IQR o sopra Q3 + 1,5 IQR, regola di Tukey, empirica) per code lunghe; **percentili** (sopra il P99) per dati molto asimmetrici. Su serie storiche l'anomalia si cerca sui residui dopo aver tolto trend e stagionalità, non sui valori grezzi.
- **Non si toglie mai un outlier senza dirlo.** Prima si capisce se è un errore di misura (ordine di test, bot, doppio tracciamento) o un fatto vero (un cliente B2B che ordina cento pezzi): il primo si corregge e si documenta, il secondo resta e si mostra l'analisi con e senza. Il report dice quanti valori sono stati esclusi e perché.
- **Picchi di traffico senza conversioni** sono quasi sempre bot o referral spam: si verifica su sorgente, paese, durata della sessione prima di festeggiare o di allarmarsi.

---

## 8. Grafici onesti

- **Le barre partono da zero.** Un asse tagliato trasforma una differenza del 3% in una montagna. Le linee possono non partire da zero se l'asse è dichiarato e lo scopo è vedere la variazione, non la grandezza.
- **Scale e doppi assi.** Due assi verticali con scale diverse fanno dire al grafico quello che si vuole: si preferiscono due grafici impilati, o indici base 100. Scale logaritmiche solo dichiarate e solo per chi le sa leggere.
- **Tagli di periodo.** La finestra temporale si sceglie prima e si dichiara; non si parte dal minimo per mostrare la crescita. Si includono i periodi comparabili (stesse settimane dell'anno prima).
- **Piccoli multipli** (una griglia di grafici uguali, uno per segmento) battono un grafico con dodici linee colorate.
- **L'incertezza si mostra**: bande di confidenza sulle previsioni, barre d'errore sui tassi stimati da pochi dati, n visibile accanto a ogni percentuale.
- 📌 Sulle pagine con i grafici: etichette corte, nessun commento sui dati accanto al grafico, riquadro «come si calcola» chiuso in fondo (Cristiano, 05/12/2026, sez. 1).
- Le regole di colore, contrasto e leggibilità stanno in `grafica-web-design`; quelle sui pannelli di reporting in `looker-studio`.

---

## 9. Come si consegna un'analisi

1. **Domanda in una riga**, scritta prima dei dati.
2. **Dati**: fonte, periodo, perimetro, esclusioni, n. Se una fonte non rispetta le regole di sez. 1 (autorevole, recente), si dice e ci si ferma.
3. **Risultato con l'incertezza**: stima, intervallo, confronto con il riferimento (anno prima, controllo, naive).
4. **Cosa cambia per chi decide**, in unità di business.
5. **Metodo in fondo**, chiuso: test usato, ipotesi, cosa non si è potuto controllare.
6. Nei commenti ai post: un conto, semplice, chiuso senza domande (📌 sez. 1). Nei post di fact checking: tono da collega, correzioni solo dove cambiano la conclusione (📌 sez. 1).

---

## 10. Cosa non fare mai

1. Dare un tasso, una differenza o una previsione senza intervallo o senza il conteggio su cui poggia.
2. Dichiarare «significativo» o «non significativo» senza aver detto effetto, intervallo e campione; fermare un test quando «è già significativo».
3. Fare la media di percentuali, di tassi o di rapporti senza pesare.
4. Confrontare periodi con perimetri, tracciamenti o giorni della settimana diversi come se fossero uguali.
5. Togliere outlier senza dirlo; tagliare l'asse delle barre; usare due assi verticali per far coincidere due curve.
6. Scambiare una conversione attribuita da un pannello per una conversione incrementale.
7. Scegliere la metrica o il segmento dopo aver visto quale «vince».
8. Usare dati vecchi come attuali, fonti non primarie, o correggere in pubblico differenze che stanno nel rumore (📌 regole di Cristiano, sez. 1).
9. Spiegare la statistica a Cristiano invece di fare il conto.

---

## Fonti (verificate 11/12/2026)

**Metodo, lette via fetch:** [NIST/SEMATECH e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/index.htm) (misure di scala [1.3.5.6](https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm), asimmetria e curtosi [1.3.5.11](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35b.htm), t a due campioni [1.3.5.3](https://www.itl.nist.gov/div898/handbook/eda/section3/eda353.htm), chi quadro [1.3.5.15](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35f.htm), outlier [1.3.5.17](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm), campioni richiesti [7.2.2.2](https://www.itl.nist.gov/div898/handbook/prc/section2/prc222.htm), intervalli per proporzioni [7.2.4.1](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm), due proporzioni [7.3.3](https://www.itl.nist.gov/div898/handbook/prc/section3/prc33.htm), ANOVA [7.4.3](https://www.itl.nist.gov/div898/handbook/prc/section4/prc43.htm), confronti multipli [7.4.7](https://www.itl.nist.gov/div898/handbook/prc/section4/prc47.htm), serie storiche [6.4](https://www.itl.nist.gov/div898/handbook/pmc/section4/pmc4.htm)) · Hyndman R.J., Athanasopoulos G., [Forecasting: Principles and Practice, 3ª ed.](https://otexts.com/fpp3/) (scomposizione [cap. 3](https://otexts.com/fpp3/decomposition.html), medie mobili [3.3](https://otexts.com/fpp3/moving-averages.html), metodi semplici [5.2](https://otexts.com/fpp3/simple-methods.html), intervalli [5.5](https://otexts.com/fpp3/prediction-intervals.html), accuratezza [5.8](https://otexts.com/fpp3/accuracy.html), ETS [cap. 8](https://otexts.com/fpp3/expsmooth.html), ARIMA [cap. 9](https://otexts.com/fpp3/arima.html)) · Kohavi R., Tang D., Xu Y., *Trustworthy Online Controlled Experiments*, Cambridge University Press 2020 ([sito del libro ed errata](https://experimentguide.com/)) · Hanley J.A., Lippman-Hand A., «If nothing goes wrong, is everything all right? Interpreting zero numerators», JAMA 1983;249(13):1743-5 ([PubMed 6827763](https://pubmed.ncbi.nlm.nih.gov/6827763/), riferimento confermato via E-utilities NCBI) · [Eurostat, Statistics Explained](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Main_Page) e [destagionalizzazione per principianti](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Beginners:Statistical_concept_-_Seasonal_adjustment) · [Istat, metodi e strumenti](https://www.istat.it/it/metodi-e-strumenti).

**Citate, non leggibili via fetch l'11/12/2026 (403 o verifica del browser):** Montgomery D.C., *Design and Analysis of Experiments*, Wiley · Gelman A., Carlin J.B., Stern H.S., Dunson D.B., Vehtari A., Rubin D.B., *Bayesian Data Analysis*, 3ª ed., CRC Press · Benjamini Y., Hochberg Y., «Controlling the false discovery rate», JRSS B 1995;57(1):289-300.

**Regole di Cristiano:** fact checking umile (23/11/2026) · serie recenti e fonti autorevoli (07/12/2026) · pagine con grafici senza commenti e «come si calcola» in fondo (05/12/2026) · commenti chiusi senza domande e sostituzione di `data:statistical-analysis` (11/12/2026, via Mother #39).
