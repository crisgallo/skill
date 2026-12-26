# Changelog google-cloud

## 26/12/2026
- 🔴 Sezione BigQuery: avviso di limite superato sull'export GA4, pausa dopo 6 giorni consecutivi o subito se lo sforamento è forte, e cosa fare (email di servizio del 25/12/2026 e pagina 9823238).

## 24/12/2026
- 🟡 Sez. 11: contatti essenziali Security e Technical richiesti a organizzazioni e progetti autonomi oltre i 90 giorni (release notes del 22/12/2026).

## 22/12/2026
- 🟡 Sez. 10: panoramica delle quote riletta il 22/12/2026 (fatturazione non iscrive al livello Scaled, rifiuti automatici alle richieste dal livello Standard, Cost estimator).

## 19/12/2026
- 🟡 Sez. 4: pagina della prova gratuita riscritta: un credito per cliente, pre-autorizzazione fra 0 e 1 $, credito residuo spendibile dopo l'upgrade entro i 90 giorni originali, dati marcati per la cancellazione nei 30 giorni di grazia, crediti nella colonna «Altri risparmi» del report.

## 18/12/2026
- 🔴 Sez. 11: dal 18/12/2026 gli avvisi di sicurezza che richiedono un'azione (prefisso [Act Now]) arrivano solo ai Security Essential Contacts, non in documentazione né release notes, con 21 giorni di preavviso di norma e meno in emergenza, e le esclusioni di manutenzione possono essere scavalcate: filtro e inoltro sulle mail di CloudPlatform-noreply@google.com con [Act Now], contatto di sicurezza su un gruppo monitorato con roles/advisorynotifications.viewer (email di servizio Google Cloud del 18/12).
- 🟡 Sez. 8 e 12: approvazione Explorer per la Google Ads API arrivata in giornata su un progetto del Collettivo (17/12): gratuita, 2.880 operazioni al giorno più 15.000 verso account di test, funzioni limitate, oltre serve Basic.

## 17/12/2026
- 🟡 Sez. 3: pagina billing-access riscritta con la tabella dei ruoli predefiniti (Billing Account Creator, Administrator, User, Viewer, Costs Manager, Project Billing Costs Manager limitato ai progetti con accesso ai costi, Project Billing Manager) e gli scenari tipo, compreso quello dell'agenzia di sviluppo.

## 15/12/2026
- 🔴 Sez. 8: pagina Google Ads API access levels aggiornata il 14/12: per il livello Basic serve la verifica del brand OAuth (Google Auth Platform → Branding, Verification Center), il modulo tiene l'avviso anche a verifica fatta, l'upgrade può scattare da solo all'invio, il livello vale per progetto Cloud e l'esito arriva per email all'account che ha fatto domanda; ReachPlanService con allowlist a parte.
- 🟡 Sez. 3: pagina budget riscritta il 14/12: budget gestibili anche con i soli permessi di progetto (resourcemanager.projects.get, billing.resourceCosts.get, billing.resourcebudgets.read e write) un progetto alla volta, ruolo Project Billing Costs Manager in anteprima per più progetti, «Visualizza report» con i filtri del budget già applicati.

## 12/12/2026
- 🟡 Sez. 8: pagina Developer token riscritta: domande Basic in attesa chiuse al 09/09, livelli trasferiti ai progetti usati nei 90 giorni precedenti, nuova domanda dalla pagina Overview.
- 🟡 Sez. 6: GA4 Data API, indicazioni contro i 429: concorrenza con margine (i 504 tengono lo slot), jitter nei ritenti.

## 09/12/2026
- 🔴 Sez. 11: Essential Contacts, categorie Technical e Security, alias di gruppo monitorato e ruolo Advisory Notifications Viewer; revisione chiesta da Google entro il 09/12/2026 (email di servizio dell'08/12, pagina Manage Essential Contacts).
- 🟡 Sez. 6: quota errori del server della GA4 Data API conta solo 500, 503 e 504 e, esaurita, blocca il progetto su quella proprietà; ritenti con attesa esponenziale.

## 08/12/2026
- 🟡 Sez. 10: tools-safety riletta l'08/12: requisiti dell'eccezione per uso interno (stessa organizzazione, super amministratore, OAuth interno o account di servizio, nessun accesso a terzi).

## 02/12/2026
- 🟡 Sez. 10: pagina tools-safety riletta il 02/12: agenti esterni su REST API fermi alle quote Standard dal 01/02/2027, eccezione per uso interno, iscrizione prima della fatturazione.

## 01/12/2026
- 🟡 Sez. 10: panoramica quote riletta il 01/12: cruscotto Cloud Quotas integrato con Cloud Monitoring, avvisi a soglia o a rapporto sulle quote.

## 27/11/2026
- 🟡 Sez. 10: dal 01/02/2027 gli agenti passano dai server MCP di Workspace o dalla Workspace CLI (pagina tools-safety riletta il 27/11/2026).

## 25/11/2026
- 🔴 Sez. 10: API Workspace e server MCP, livelli Standard (5.000 richieste al giorno per progetto e prodotto, gratis) e Scaled dal 24/11/2026; aumenti di quota solo con Scaled; MCP obbligatorio per gli agenti dal 01/02/2027; fatturazione e ritorno alle quote Standard dal 01/04/2027 (email di servizio del 24/11 e pagina tools-safety). 🟡 Sezione 17 dei Service Specific Terms dal 01/01/2027.

## 20/11/2026
- 🟡 Sez. 6: export della fatturazione, un dataset per tipo di export e viste autorizzate per limitare i costi visibili per progetto (pagina riletta il 20/11/2026).

## 19/11/2026
- 🔴 Sez. 8: tipo di pubblico OAuth «Personal» (solo l'account creatore, senza verifica, senza tetto dei 100 utenti né scadenza a 7 giorni, scelta una tantum, errore client_user_mismatch), pagina 15549945 riletta il 19/11/2026.

## 17/11/2026
- 🔴 Sez. 5 e 6: 2 saperi verificati in pratica (via Mother #28): accesso BigQuery a tempo per un assessment (Data Viewer, Job User, Metadata Viewer, Resource Viewer; oppure Service Account Admin e Project IAM Admin), eventi GA4 esclusi dall'export da dichiarare per iscritto.

## 13/11/2026
- 🟡 Sez. 5: prezzi del Data Transfer Service riletti (connettori Alphabet gratuiti, terzi a slot-ora, anteprime gratuite, Google Play 25 $). Data in cima al 13/11/2026.

## 30/10/2026
- 🟡 Sez. 0 e 7: rimando aggiornato alla skill `gtm` (fino al 30/10/2026 `gtm-server-side`).
## 27/10/2026
- 🔴 Prima stesura su richiesta di Cristiano in chat («vorrei aggiungere la skill di google cloud»), 13 sezioni: progetti e organizzazione (Gmail consumer vs Cloud Identity), fatturazione (tipi di account, profilo pagamenti non modificabile, IVA Italia con Google Cloud Italy S.r.l. e e-fattura, ruoli, budget che non fermano la spesa, export su BigQuery), prova gratuita e Free Tier con i numeri, ruoli IAM minimi, account di servizio e chiavi API, BigQuery per GA4 e Search Console (limite di 1 milione di eventi al giorno, posizione del dataset, prezzi letti dal sorgente, controllo dei costi), Cloud Run per il server GTM (2 istanze, circa 45 $ al mese per server, prezzi), OAuth (100 utenti di test, scadenza a 7 giorni, verifica), Google Ads API senza developer token dal 09/09/2026 (Test, Explorer, Basic, Standard), quote Apps Script consumer vs Workspace, quote e supporto, igiene di un progetto ereditato, meccanica del pannello da verificare, cosa non fare mai. Fonti ufficiali lette il 27/10/2026; marcati [DA VERIFICARE] i punti non letti.
