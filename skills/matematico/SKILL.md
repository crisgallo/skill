---
name: matematico
description: "Regole operative per costruire e controllare i conti di marketing e di business come un matematico: margini e markup, break-even, CAC, CLTV, payback, ROAS contro ROI, ROAS di pareggio, elasticità, interesse composto, CAGR e valore attuale; probabilità applicata (valore atteso, rischio, scenari, decisioni sotto incertezza e «chi paga se hai torto»); ottimizzazione (allocazione del budget, rendimenti decrescenti, curve di risposta, vincoli, programmazione lineare in parole semplici); controlli di coerenza prima che un numero esca (unità, ordini di grandezza, somme che tornano, percentuali di percentuali, punti percentuali, arrotondamenti, precisione falsa); come si spiega un conto a chi non è del mestiere. Usala per ogni preventivo, business case, budget pubblicitario, report con ricavi e costi, post o commento con un calcolo, previsione economica o scelta fra alternative, anche se nessuno dice matematica."
---

# Matematico: regole operative per costruire e controllare un conto

**Ultima verifica delle fonti: 11 dicembre 2026.**

## 0. Manutenzione di questa skill (leggere per primo)

1. **Finestra di freschezza: sei mesi.** Le formule non cambiano; cambiano le definizioni usate dai pannelli (cosa Meta e Google chiamano ROAS, cosa un gestionale chiama margine), le aliquote e le regole di Cristiano. Se la data in cima ha più di sei mesi si rileggono le fonti in fondo e il file dei saperi della regia.
2. **Quando una fonte smentisce una regola scritta qui, si aggiorna la skill nello stesso turno**, si riscrive la data in cima e si annota cosa è cambiato e da quando.
3. **Tre tipi di regola, da non confondere.** Le **definizioni e le formule** (margine, break-even, valore attuale, CAGR): sono matematica, con la fonte di metodo in fondo dove serve una convenzione (Eurostat per punti percentuali e variazioni, Banca d'Italia e CONSOB per interesse e valore del denaro). Le **regole empiriche** del mestiere («il CLTV vale almeno 3 volte il CAC», «sopra il 70% del budget su un canale si sta saturando»): utili, marcate «regola empirica» e mai presentate come leggi. Le **regole di Cristiano** (📌, con data): valgono sopra tutto il resto sui suoi materiali.
4. **Chi legge questa skill è una chat che lavora per Cristiano**, laureato in Scienze Matematiche: la skill non gli spiega la matematica, dice alla chat come costruire il conto giusto sui suoi materiali, come controllarlo prima che esca e come spiegarlo a un cliente che del mestiere non è. Ogni conto si mostra passaggio per passaggio con i numeri veri.
5. **Con chi lavora.** La skill `statistico` giudica i numeri (incertezza, test, previsioni); questa li costruisce e li controlla. Un report usa le due insieme: prima il conto (qui), poi il giudizio sulla sua affidabilità (`statistico`). Le definizioni di ROAS, CPA e conversioni dei singoli pannelli stanno nelle skill `google-ads-performance`, `meta-ads-performance`, `chatgpt-ads-performance`, `ga4-performance`.
6. Dove si guardano i cambiamenti: [Eurostat, Statistics Explained](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Main_Page) (glossario e «Statistics for beginners») · [Banca d'Italia, L'economia per tutti](https://economiapertutti.bancaditalia.it/) · [CONSOB, educazione finanziaria](https://www.consob.it/web/investor-education/) · le pagine dei pannelli sulle definizioni delle metriche, nelle rispettive skill.

---

## 1. Le regole di Cristiano che valgono su ogni conto

- 📌 **Chi paga se hai torto (Cristiano, via Mother, 11/12/2026).** Prima di consigliare una scelta su un numero incerto si scrive chi sopporta il costo dell'errore nei due versi: se il budget spostato non rende, perde il cliente; se non lo si sposta e avrebbe reso, perde il cliente lo stesso ma meno visibilmente. La decisione si prende confrontando i due costi, non il solo valore atteso (sez. 4). Il conto si consegna con questa riga esplicita.
- 📌 **Fact checking umile (Cristiano, 23/11/2026).** Niente correzioni pubbliche su differenze piccole, niente sentenze: un conto altrui si corregge solo se l'errore cambia la conclusione, mostrando il passaggio sbagliato con tono da collega.
- 📌 **Fonti autorevoli e recenti (Cristiano, 07/12/2026).** I numeri esterni (dimensione del mercato, benchmark, prezzi) vengono da fonti primarie o testate autorevoli e coprono l'anno in corso o quello prima; altrimenti «dati recenti non trovati». Mai blog aziendali sui propri dati, copie non ufficiali, Wikipedia, Medium, Reddit.
- 📌 **Nei commenti ai post il conto si mostra semplice e si chiude senza domande (Cristiano, via Mother, 11/12/2026).** Un passaggio, i numeri veri, il risultato, fine.
- 📌 **Sulle pagine con i grafici niente commenti sui dati**; il riquadro «come si calcola» va chiuso in fondo (Cristiano, 05/12/2026).
- **Nessun numero senza unità, periodo e base.** «Conversioni +20%» non vuol dire niente senza «da 50 a 60 al mese, ottobre su settembre, stesso perimetro».

---

## 2. I conti di business che tornano sempre

- **Margine e markup non sono la stessa cosa.** Margine lordo = (prezzo − costo) / **prezzo**; markup = (prezzo − costo) / **costo**. Un costo 60 venduto a 100 ha margine 40% e markup 66,7%. Passaggi: markup = margine / (1 − margine); margine = markup / (1 + markup). Un e-commerce che «ricarica il 40%» ha un margine del 28,6%: prima di qualsiasi conto sul ROAS si chiede quale dei due intende il cliente.
- **Margine di contribuzione** = prezzo − costi variabili per unità (prodotto, spedizione, commissioni di pagamento e di marketplace, imballo, resi medi). È il numero che dice quanto resta per coprire i costi fissi e la pubblicità. Il margine lordo di listino non basta: le commissioni e i resi lo mangiano.
- **Break-even.** In unità: costi fissi / margine di contribuzione unitario. In fatturato: costi fissi / percentuale di margine di contribuzione. Esempio: costi fissi 12.000 euro al mese, margine di contribuzione 30% → break-even a 40.000 euro di fatturato mensile. Con la pubblicità dentro i costi, il break-even si rifà a ogni cambio di budget.
- **ROAS, ROI e margine di contribuzione: tre numeri diversi.** ROAS = ricavi attribuiti / spesa pubblicitaria (un rapporto, non un guadagno). ROI = (margine generato − spesa) / spesa. **ROAS di pareggio = 1 / margine di contribuzione in percentuale**: con margine 40% il ROAS che non fa perdere soldi è 2,5; con margine 25% è 4. Un «ROAS 3» è un buon numero per il primo cliente e una perdita per il secondo. Il ROAS dei pannelli è attribuito, non incrementale (`statistico` sez. 6): il ROAS di pareggio si calcola comunque, perché è il metro minimo.
- **CAC** = spesa di marketing e vendita del periodo / nuovi clienti del periodo. Si dice sempre se include solo la pubblicità o anche persone, strumenti e agenzia: i due CAC differiscono spesso del doppio.
- **CLTV (valore del cliente nel tempo)**, versione che si può difendere: margine di contribuzione per ordine × ordini per anno × anni di vita attesa; oppure margine per ordine × frequenza annua / tasso di abbandono annuo. Si usa il **margine**, non il fatturato, e si dichiara l'orizzonte (12, 24, 36 mesi): un CLTV a vita intera scontato a zero è una favola. **Regola empirica:** si investe in acquisizione finché CLTV / CAC resta sopra 3 e il payback sotto 12 mesi; sono soglie di prassi, da adattare a cassa e margine del cliente.
- **Payback del CAC** = CAC / margine di contribuzione mensile per cliente: dice in quanti mesi il cliente ripaga la sua acquisizione. È il numero che interessa a chi guarda la cassa.
- **Elasticità della domanda al prezzo** = variazione % della quantità / variazione % del prezzo. Con |ε| > 1 un ribasso aumenta il fatturato, con |ε| < 1 lo riduce; il ricavo è massimo dove |ε| = 1, ma il **margine** è massimo altrove e quasi sempre a un prezzo più alto: si ottimizza il margine, non il fatturato. L'elasticità si stima solo da variazioni di prezzo osservate con il resto fermo, non da due mesi diversi.
- **Interesse composto e CAGR.** Valore dopo n periodi = valore iniziale × (1 + r)^n. **CAGR** = (valore finale / valore iniziale)^(1/n) − 1 con n il numero di anni: una crescita «del 50% in tre anni» è un CAGR del 14,5%, non del 16,7%. Non si fa la media delle crescite annuali. Fonte di metodo per il valore del denaro nel tempo: [Banca d'Italia, L'economia per tutti](https://economiapertutti.bancaditalia.it/) e [CONSOB, educazione finanziaria](https://www.consob.it/web/investor-education/).
- **Valore attuale.** Un euro fra n anni vale oggi 1 / (1 + r)^n, con r il tasso che il cliente usa per il costo del capitale (si chiede, non si inventa; in mancanza si mostra il conto con due tassi). Serve a confrontare un investimento che paga subito con uno che paga fra due anni e a sgonfiare i CLTV a lungo termine.
- **Mix e base.** Un margine medio che scende può dipendere dal mix di prodotti e non dai prezzi; un tasso di conversione che sale può dipendere dal mix di traffico. Prima di spiegare una variazione si scompone in effetto mix ed effetto a parità di mix.

🟡 **Conti dell'e-commerce, spunti da un'agenzia** (via regia Mother, 26/12/2026; le formule sono rifatte da noi, le soglie dell'agenzia non sono regole):
- **MER, nCAC, aMER.** MER = ricavi netti del negozio / tutta la spesa pubblicitaria. nCAC = spesa / clienti nuovi. aMER = ricavi da clienti nuovi / spesa. Stanno sopra i ROAS dei pannelli, che si sovrappongono, ma non dicono quale canale ha prodotto la vendita. aMER gira con definizioni diverse: si scrive sempre la formula. Una linea fuori dall'obiettivo si toglie sia dai ricavi sia dalla spesa. Non stanno nella stessa tabella dei dati dei pannelli ([1](https://loopsrl.agency/blog/digital-strategy/mer-vs-roas/), 10/06/2026 · [2](https://loopsrl.agency/blog/digital-strategy/kpi-da-monitorare/), 04/12/2024).
- **Tetto di costo per ordine.** Ricavo senza IVA e sconti, meno merce, preparazione, spedizione a carico, commissioni e resi stimati (una volta sola), meno il margine che si vuole tenere: quello che resta è il massimo pagabile per un ordine. **MER obiettivo = ricavo netto / tetto.** Prima si guarda se il valore inviato dal tag comprende IVA e spedizione: ROAS e pareggio si confrontano sulla stessa base ([articolo](https://loopsrl.agency/blog/digital-strategy/audit-black-friday/), 26/11/2026).
- **Una promozione si giudica sul margine per sessione** = tasso di conversione × margine per ordine. Da 1,6% × 40 € = 0,64 € a 2% × 28 € = 0,56 €: la conversione sale e si guadagna meno ([articolo](https://loopsrl.agency/blog/digital-strategy/strategia-multicanale/), 14/10/2026).
- **Da dove sale il costo per ordine** = CPM / (1000 × CTR × tasso di conversione), con CTR e conversione in decimali. Dice quale dei tre fattori si è mosso, non perché ([articolo](https://loopsrl.agency/blog/digital-strategy/kpi-dellecommerce-business/), 23/12/2026).
- **Alzare lo scontrino prima di scontare.** Con poco margine si provano prima confezioni multiple e soglia di spedizione gratuita. La soglia si calcola poco sopra il valore d'ordine **più frequente**, non sulla media, e si controlla il margine dopo la spedizione ([1](https://loopsrl.agency/blog/digital-strategy/fare-promozioni/), 31/01/2024 · [2](https://loopsrl.agency/blog/digital-strategy/upsell-e-cross-sell/), 13/12/2023).

---

## 3. Percentuali: dove si sbaglia sempre

Fonte di convenzione: Eurostat, [Percentage point](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Percentage_point) e [Percentage change and percentage points](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Beginners:Statistical_concept_-_Percentage_change_and_percentage_points).

- **Punti percentuali contro percentuali.** Un tasso di conversione che passa dal 2% al 3% sale di **1 punto percentuale** e del **50%**. Nei report si scrive sempre quale dei due; nei commenti ai post è l'errore più frequente da correggere, e si corregge solo se cambia la conclusione (📌 sez. 1).
- **Percentuali di percentuali.** «Il 20% del 30%» è il 6% del totale; una quota di una quota si riporta sempre al totale prima di confrontarla con altre.
- **Variazione relativa e assoluta insieme.** «+200%» da 3 a 9 lead e «+5%» da 10.000 a 10.500 euro: la seconda conta più della prima. Si danno entrambe, con la base.
- **Una discesa non si recupera con la stessa percentuale.** Dopo un −20% serve un +25% per tornare al punto di partenza; un −50% chiede un +100%.
- **Le percentuali non si sommano né si mediano** senza pesi: tre campagne al 2%, 3% e 10% di conversione non fanno «il 5%»; si sommano conversioni e clic.
- **Effetto base.** Una crescita «del 300%» su una base di 2 ordini è rumore (`statistico` sez. 4); una crescita del 3% su 10.000 ordini è un fatto. Il confronto anno su anno su un mese anomalo (lockdown, saldi spostati) va dichiarato.
- **Arrotondamenti.** Si arrotonda alla fine, non a ogni passaggio; le percentuali con un decimale bastano quasi sempre, i tassi di conversione con due. Una tabella in cui le quote arrotondate non sommano a 100 porta una nota («le quote sono arrotondate»), non un ritocco a mano.
- **Precisione falsa.** «Il CLTV è 847,32 euro» calcolato da un tasso di abbandono stimato a occhio è falsa precisione: le cifre significative del risultato non possono superare quelle del dato peggiore. Si scrive «circa 850 euro, fra 700 e 1.000 secondo l'ipotesi sull'abbandono».

---

## 4. Probabilità applicata e decisioni sotto incertezza

- **Valore atteso** = somma dei risultati × le loro probabilità. Serve a confrontare alternative, ma da solo non decide: due scelte con lo stesso valore atteso possono avere rischi diversi.
- **Varianza dei risultati.** Si scrivono i tre scenari (pessimo, atteso, ottimo) con la loro probabilità e il risultato in euro: un piano che in media rende e nel caso pessimo manda in rosso la cassa è un piano diverso da uno che rende meno ma non manda mai in rosso.
- 📌 **«Chi paga se hai torto»** (Cristiano, via Mother, 11/12/2026): i due errori possibili (fare e sbagliare, non fare e sbagliare) hanno costi diversi e li paga qualcuno di preciso. Si scrivono entrambi i costi, si moltiplicano per la probabilità di ciascun errore (dalla `statistico`, intervallo o probabilità a posteriori) e si sceglie l'alternativa con il costo atteso dell'errore più basso, dichiarando chi lo sopporta.
- **Soglia di decisione.** Un test o un pilota si fa quando il costo di provare è inferiore al valore atteso dell'informazione che dà: un A/B che costa due settimane di traffico su un sito con 300 visite non può dare informazione (`statistico` sez. 3) e non vale il suo costo.
- **Probabilità piccole e numeri grandi.** Un evento «all'1%» su 10.000 ordini al mese sono 100 ordini: la probabilità va sempre moltiplicata per il volume prima di dirla trascurabile.
- **Indipendenza.** Le probabilità si moltiplicano solo per eventi indipendenti: le conversioni di due canali che condividono lo stesso pubblico non lo sono, e l'attribuzione li conta due volte.
- 🟡 **Scosse da dare al piano prima di alzare la spesa** (pratica di un'agenzia): costo per cliente +20%, margine -5 punti, riacquisto più basso, CPM +30% sul canale principale. Se una sola scossa manda la cassa in rosso il budget non si alza. Le misure sono convenzioni: si adattano allo storico ([articolo](https://loopsrl.agency/blog/digital-strategy/acquisire-clienti-in-perdita/), 16/06/2026).

---

## 5. Ottimizzazione: come si divide un budget

- **Rendimenti decrescenti.** Il primo euro su un canale rende più del millesimo: la curva di risposta (spesa → conversioni) è concava e satura. Si stima dai dati del canale (spesa e conversioni per settimana, a parità di stagione) o dagli strumenti di pianificazione dei pannelli, dichiarando che sono stime del pannello.
- **La regola dell'equimarginalità.** Il budget è allocato bene quando l'**ultimo euro** speso su ogni canale rende lo stesso (stesso costo marginale per conversione o per euro di margine). Non quando i ROAS medi sono uguali: un canale con ROAS medio 6 ma saturo rende all'ultimo euro meno di uno con ROAS medio 3 ancora lontano dalla saturazione. Si spostano piccoli passi di budget dal canale con il rendimento marginale più basso a quello più alto e si misura.
- **Vincoli** da scrivere prima di ottimizzare: budget totale, minimi per canale (una campagna sotto il minimo non impara), massimi di capacità (scorte, consegne, capacità di rispondere ai lead), stagionalità, impegni contrattuali.
- **Programmazione lineare in parole semplici.** Si massimizza una cosa (margine) scegliendo delle quantità (spesa per canale) sotto vincoli (budget, minimi e massimi). Con due o tre canali e curve di risposta note si risolve a mano o in un foglio con il risolutore; con più canali o curve non lineari serve uno strumento, ma la logica resta: si guarda dove il margine marginale è più alto e si sposta finché i vincoli lo permettono.
- **Regola empirica:** oltre il 70% del budget su un solo canale si è quasi sempre in saturazione, e un cambio di allocazione superiore al 20% in una settimana rimette le campagne in apprendimento: si sposta a passi del 10-15%.
- **Il tempo è un vincolo.** Un budget mensile si spalma per giorni e per stagione, non in parti uguali: le settimane prima delle feste valgono di più e le campagne hanno bisogno di giorni per imparare (`google-ads-performance`, `meta-ads-performance`).

---

## 6. Controlli di coerenza prima che un numero esca

Da fare in ordine, su ogni tabella e su ogni frase con un numero.

1. **Unità**: euro con o senza IVA, con o senza commissioni; conteggi o tassi; mesi o settimane; euro o dollari (le pagine dei prezzi americane si leggono in dollari, la fattura è in euro).
2. **Ordine di grandezza (conto di Fermi)**: il risultato è plausibile? Un CAC di 2 euro per un prodotto da 300 euro o un tasso di conversione del 12% su traffico freddo sono quasi sempre errori di dati.
3. **Le somme tornano**: le quote sommano a 100 (a meno dell'arrotondamento), i canali sommano al totale, le conversioni attribuite non superano gli ordini del gestionale. Se la somma dei canali supera il totale è doppia attribuzione, non un miracolo.
4. **Percentuali** (sez. 3): punti o percento, base dichiarata, nessuna media di percentuali.
5. **Periodi**: stesso numero di giorni e di weekend nei due periodi confrontati; mese di 28 e mese di 31 giorni non si confrontano senza normalizzare.
6. **Definizioni**: lo stesso nome vuol dire la stessa cosa nelle due colonne? (Il «fatturato» di GA4 è il valore degli acquisti tracciati, non il fatturato contabile.)
7. **Arrotondamenti e cifre significative** (sez. 3): si arrotonda alla fine, con la precisione del dato peggiore.
8. **Il segno**: un risparmio scritto come costo, un margine negativo scritto come positivo, una variazione calcolata al contrario (nuovo meno vecchio, diviso il vecchio).
9. **Rifare il conto per un'altra strada**: il break-even in unità moltiplicato per il prezzo deve dare il break-even in fatturato; il ROAS di pareggio moltiplicato per il margine deve dare 1.
10. **Chiedere all'incertezza**: il numero ha un intervallo? Se no, lo dice la `statistico` o lo si dichiara.
- 🟡 **Verifica del budget al contrario** (pratica di un'agenzia): ordini voluti / tasso di conversione = sessioni; sessioni / quota di clic che diventa visita = clic; clic × CPC = spesa. Se la spesa supera il budget, l'obiettivo non sta in piedi. Costi e conversione si prendono dallo stesso mese degli anni prima, non da novembre e dicembre ([articolo](https://loopsrl.agency/blog/digital-strategy/il-budget-per-advertising/), 20/12/2023).

---

## 7. Come si spiega un conto a chi non è del mestiere

- **Un passaggio alla volta, con i numeri veri del cliente**, non con «x» e «y»: «Vendi a 100, il prodotto costa 60, spedizione e commissioni 10: ti restano 30 euro per ordine. Con 12.000 euro di costi fissi al mese ti servono 400 ordini per pareggiare.»
- **Prima il risultato, poi il conto.** Chi decide vuole la risposta nella prima riga e il metodo dopo, in un riquadro chiuso o in appendice (📌 sez. 1 per le pagine con grafici).
- **Una sola metrica alla volta** e la sua definizione in una riga; le altre si rimandano.
- **Il confronto dà senso al numero**: 400 ordini «contro i 280 di oggi» o «contro i 350 dell'anno scorso». Un numero senza confronto non si capisce.
- **Si dice cosa non si sa.** «Se il tasso di reso sale dal 5 al 10%, il margine per ordine scende da 30 a 25 euro e servono 480 ordini»: le ipotesi dichiarate valgono più della precisione.
- **Nei commenti ai post** (📌 sez. 1): conto semplice, chiuso, senza domande né inviti.
- Le regole di impaginazione e di grafica dei conti stanno in `grafica-web-design` (tavole, slide) e in `looker-studio` (report).

---

## 8. Cosa non fare mai

1. Confondere margine e markup, ROAS e ROI, punti percentuali e percentuali, fatturato e margine.
2. Dare un ROAS obiettivo senza aver calcolato il ROAS di pareggio dal margine di contribuzione del cliente.
3. Fare la media di percentuali, di crescite annuali o di tassi senza pesare.
4. Scrivere un CLTV sul fatturato, a vita intera, senza orizzonte e senza tasso di abbandono dichiarato.
5. Consigliare una scelta sul solo valore atteso, senza il caso pessimo e senza dire chi paga se si sbaglia (📌 sez. 1).
6. Spostare il budget guardando i ROAS medi invece dei rendimenti marginali; spostare più del 20% in una settimana.
7. Far uscire un numero senza unità, periodo, base e confronto; con più cifre di quante ne regga il dato peggiore.
8. Correggere in pubblico un conto altrui per una differenza che non cambia la conclusione (📌 sez. 1).
9. Spiegare la matematica a Cristiano invece di fare il conto e controllarlo.

---

## Fonti (verificate 11/12/2026)

**Convenzioni e metodo, lette via fetch:** [Eurostat, Statistics Explained](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Main_Page) · [Eurostat, Glossary: Percentage point](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Percentage_point) · [Eurostat, Statistics for beginners: percentage change and percentage points](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Beginners:Statistical_concept_-_Percentage_change_and_percentage_points) · [Banca d'Italia, L'economia per tutti](https://economiapertutti.bancaditalia.it/) (valore del denaro nel tempo, interesse composto) · [CONSOB, Finanza in pratica](https://www.consob.it/web/investor-education/) · [NIST/SEMATECH e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/index.htm) per le parti di incertezza, con la skill `statistico`.

**Citate, non leggibili via fetch l'11/12/2026:** Brealey R.A., Myers S.C., Allen F., *Principles of Corporate Finance*, McGraw-Hill (valore attuale, decisioni di investimento) · Kohavi R., Tang D., Xu Y., *Trustworthy Online Controlled Experiments*, Cambridge University Press 2020 ([sito del libro](https://experimentguide.com/), letto) per il costo dell'informazione di un test.

**Regole di Cristiano:** «chi paga se hai torto» e commenti chiusi senza domande (11/12/2026, via Mother #39) · fact checking umile (23/11/2026) · fonti autorevoli e recenti (07/12/2026) · pagine con grafici senza commenti e «come si calcola» in fondo (05/12/2026).
