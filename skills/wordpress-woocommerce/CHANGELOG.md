# Changelog wordpress-woocommerce

## 02/01/2027
- 🟡 Sez. 4: carosello Owl fermo con libreria `async` e Autoptimize, ipotesi non ancora provata [DA VERIFICARE].

## 01/01/2027
- 🔴 Sez. 2: WooPayments, aggiornamento di sicurezza del 31/12/2026 per tutte le versioni dalla 1.2.0 alla 11.3.1, versione corretta 11.3.2 e correzioni per ramo; aggiornare WooCommerce non basta, è un plugin separato.

## 31/12/2026
- 🟡 Cache: la guida WooCommerce ora esclude dalla cache condivisa anche le pagine con blocchi Tutti i prodotti, Carrello o Checkout per chi ha una sessione, e le richieste con il parametro di sessione (riletta il 31/12/2026).

## 30/12/2026
- 🔴 Sez. 2: WooCommerce 11.4.2 (29/12/2026), patch di sicurezza con aggiornamento del database: checkout e pagamenti, permessi su ordini e clienti, chiavi REST API, Store API, importazione CSV, e-mail. Richiede WordPress 7.1; nessuna patch gemella per i rami 11.3 e precedenti al 30/12.
- 🟡 Sez. 2: WooCommerce Subscriptions 9.6.0 (24/12/2026), promemoria di rinnovo e modelli e-mail cambiati per tutti, avviso dei 14 giorni solo per il Regno Unito; WordPress 7.3 proposta per il 20/04/2027.

## 26/12/2026
- 🟡 Sez. 6: titolo e autore nel riquadro LinkedIn vengono dall'oEmbed di WordPress, correzione col filtro oembed_response_data e nome utente esposto (caso nostro del 24/12/2026, codice di WordPress letto il 26/12/2026).

## 24/12/2026
- 🟡 Sez. 2: aggiornare un plugin con admin-ajax e azione update-plugin, timeout che non vuol dire errore (caso nostro, via regia Mother; azione e nonce confermati sul codice di WordPress il 24/12/2026).

## 23/12/2026
- 🟡 Sez. 9: pagina delle imposte aggiornata (stima delle aliquote che corrispondono all'indirizzo del negozio, posizione predefinita del cliente, suffisso del prezzo sui prodotti variabili), letta il 23/12/2026.

## 18/12/2026
- 🔴 Sez. 1: requisiti server WooCommerce cambiati di nuovo il 18/12: WordPress richiesta 7.1 (era 7.0 dal 13/12, 6.9 prima); PHP e database invariati.
- 🔴 Sez. 2: WooCommerce 11.4 uscita il 17/12/2026, si installa direttamente la 11.4.1 (regressione nella modifica ordini corretta); aggiornamento del database dalla 11.3.x; copertura MCP allargata e AI tools, agentic commerce via UCP con interruttore acceso sui negozi nuovi e checklist di prontezza, filtri a tendina, MPN nativo, checkout senza pagamento preselezionato; non è una patch di sicurezza.
- 🟡 Sez. 8: documentazione Google for WooCommerce riscritta: WooCommerce 11.1+, CSS obbligatorio nel SEE (default quello di Google), un solo feed, account Google Ads da rivendicare entro 20 giorni, tre opzioni se l'URL è già rivendicato, sincronizzazione spedizioni che sostituisce quelle di Merchant Center.
- 🟡 Sez. 9: con HPOS Salute del sito controlla la dimensione della tabella dei metadati ordini (passata, insolitamente grande, non verificabile): stime nel brief, niente cancellazioni.

## 15/12/2026
- 🟡 Sez. 10: WordPress Agent a crediti IA mensili (Personal 10.000, Premium 30.000, Business e Commerce 100.000; ricarica 100.000 a 10 $; a zero l'Agente si ferma), email del 14/12 e pagina AI credits dell'11/12.

## 14/12/2026
- 🔴 Sez. 1: requisiti server WooCommerce riletti il 14/12 (pagina modificata il 13/12): WordPress richiesta da 6.9 a 7.0, PHP 8.3+ e MySQL 8.0+/MariaDB 10.6+ invariati; PHP 7.4 e MySQL 5.5.5 restano solo come ambiente legacy senza patch.

## 12/12/2026
- 🟡 Sez. 8: Google for WooCommerce non aggiornato non sincronizza più Merchant Center; l'aggiornamento passa alla Merchant API senza ricollegare.

## 11/12/2026
- 🔴 Sez. 2: WooCommerce 11.3.2 (10/12/2026), patch di sicurezza senza aggiornamento del database: avvisi del negozio e Mini-Cart protetti, blocco Checkout con cambio sessione, compatibilità PHP 8.5; si aggiorna in giornata.
- 🟡 Sez. 10: collegamento del sito WordPress.com a ChatGPT e Claude via MCP gratuito su tutti i piani (email del 10/12 e pagina wordpress.com/ai).

## 09/12/2026
- 🔴 Sez. 1 e 2: WordPress 7.2 «Vince» uscita l'08/12/2026: tema Ipsum, icone nuove dell'amministrazione, endpoint /?random con Random base nei permalink, Note con reazioni, stili dei moduli in Stili globali, supporto a PHP 8.6.

## 08/12/2026
- 🟡 Sez. 2: WooCommerce 11.3.1, sezione nuova del post ufficiale: i moduli di registrazione personalizzati che passano dal gestore di My Account vengono rifiutati se la creazione account nella pagina Il mio account è spenta; da provare dopo l'aggiornamento.

## 05/12/2026
- 🟡 Sez. 2: Stripe Gateway, la password nei metadati riguarda solo la 10.9.0 ma le altre falle toccano anche le versioni più vecchie, chiuse solo in 11.1.2 e 11.2.0 (risposta di Automattic del 04/12/2026).

## 02/12/2026
- 🟡 Sez. 1: WooCommerce 11.4 in beta dal 01/12/2026 (MPN nativo, collezioni e filtri, MCP abilities), rilascio nella settimana del 14/12/2026.

## 25/11/2026
- 🟡 Sez. 6: sapere via Mother (25/11): Redirection confronta la query in modo esatto, un URL rediretto con UTM o fbclid risponde 404; si testa con curl anche con una query finta.

## 24/11/2026
- 🟡 Sez. 1: WordPress 7.2 compatibile con PHP 8.6 dalla Beta 5 (nota del 23/11/2026: minimo resta 7.4; `.ttf` come `font/ttf`, `stream_flush()` obbligatorio negli stream wrapper, flip GD con `imageflip()`); la regola sull'hosting non cambia.
- 🟡 Sez. 10: Email Design di WordPress.com (Aspetto → Design dell'e-mail, anteprima email dall'editor, ripristino agli stili del sito; distribuzione a scaglioni), da email del 23/11/2026 e pagina di supporto.

## 22/11/2026
- 🟡 Sez. 7: sapere via Mother (22/11): Complianz blocca Jetpack Stats fino al consenso (visite Jetpack a un settimo delle sessioni GA4).
- 🟡 Sez. 1: date di supporto di PHP 8.6 (attivo fino al 31/12/2028, sicurezza fino al 31/12/2030), pagina php.net riletta il 22/11/2026.

## 21/11/2026
- 🟡 Sez. 2: dettagli della 11.3.1 dai commenti al post ufficiale (oltre 60 fix, due routine di database, hook della Store API rimosso senza deprecazione usato da PayPal Payments): staging prima su negozi con PayPal Payments o Store API personalizzata.

## 20/11/2026
- 🔴 Sez. 1 e 2: WooCommerce 11.3.1 del 19/11/2026, patch di sicurezza con aggiornamento del database (checkout, coupon, account, permessi Store API e REST, dati; template My Account, endpoint wc-admin con manage_woocommerce, Store API cross-origin con origine ammessa); PHP 8.6.0 del 19/11/2026 fuori dalla tabella di compatibilità WordPress, hosting fermo a 8.5 al massimo.
- 🟡 Sez. 2: note per gli sviluppatori di WordPress 7.2 del 19/11/2026 (e-mail alla creazione di una password per applicazione, WP_DEBUG di default in locale, menu).

## 17/11/2026
- 🔴 Sez. 2, 4, 5, 6, 7, 10 e 14: 33 saperi verificati in pratica dalle chat di progetto (via Mother #28): WP Super Cache, cache mobile del tema, prova dei form CF7 e Jetpack, Complianz, registro 404 di Redirection, AIOSEO (schema, sitemap, rotte REST, llms.txt), WP_DEBUG via WPCode, REST con X-WP-Nonce, aggiornamenti automatici, antispam dei moduli, PageSpeed, WordPress.com (newsletter, Publicize, pingback, theme.json, cache di bordo), wptexturize, tema a blocchi, ACF, editor dei temi, trappole WPCode, Jetpack immagini, GTM4WP.

## 14/11/2026
- 🔴 Sez. 1: requisiti raccomandati WordPress, MySQL 8.4 o superiore al posto di 8.0 (pagina ufficiale riletta il 14/11/2026). Data in cima al 14/11/2026.

## 12/11/2026
- 🔴 Sez. 2: patch di sicurezza del WooCommerce Stripe Gateway dell'11/11/2026 (11.2.0 o 11.1.2; acquisti fraudolenti; password in chiaro negli ordini con la 10.9.0, pulizia e avviso dalla 11.1.0; richiede WordPress 6.9 e WooCommerce 11.0; procedura di verifica e di downgrade controllato). 🔴 WooCommerce 11.3.0 dell'11/11/2026 (aggiornamento DB, On-Sale Badge, pagina Rimborsi e resi con dati strutturati, REST API e MCP). 🟡 CISA KEV del 03/11: CVE-2026-119977 di WordPress core sfruttata attivamente. Data in cima al 12/11/2026.

## 07/11/2026
- 🔴 Sez. 2: post Woo del 06/11/2026 sulla sicurezza: da WooCommerce 11.2 le release di sicurezza «richieste» delle estensioni del Marketplace si installano da sole sui negozi collegati con abbonamento attivo anche con gli automatici spenti; release di sicurezza dedicate (Critical/High nella patch successiva, Medium/Low dopo la minor); PHP 7.4 e 8.0 supportati fino alla 11.5, 11.6 (febbraio 2027) richiede 8.1+; controllo della versione dopo ogni patch, staging compresi.
- 🟡 Sez. 1: precisato che il PHP 8.3+ dei requisiti è il raccomandato, il minimo tecnico è più basso. Fonti e data in cima al 07/11/2026.

## 05/11/2026
- 🔴 Sez. 1: WooCommerce 11.2.2 del 04/11/2026, release di sicurezza con aggiornamento del database (Store API, chiavi REST, attributi, checkout, CSV, endpoint wc-admin); cosa fare e cosa può rompersi.
## 04/11/2026
- 🔴 Sez. 2: aggiornamento di sicurezza WooPayments del 03/11/2026 (funzione abbonamenti, estende la correzione di agosto), tabella delle versioni corrette e cosa fare su ogni negozio.
- 🟡 Sez. 0: calendario 7.2 riletto il 04/11 (Beta 3 il 28/10 con la 7.1.4, Beta 4 il 03/11, Beta 5 il 10/11, RC3 l'01/12); uscita confermata l'08/12/2026.
## 03/11/2026
- 🔴 Sez. 2: WordPress 7.1.4 del 28/10/2026, release di sicurezza a ciclo breve (esecuzione di codice remoto nella finestra di upgrade, XSS memorizzati multipli, DoS nell'Interactivity API, changeset del Customizer leggibili senza login): verificare 7.1.4 o successiva su ogni sito cliente, aggiornare il giorno stesso dove l'auto-update è spento. Sfuggita ai giri dal 28/10 perché la pagina della release non era fra gli URL fotografati.
## 27/10/2026
- 🟡 Sez. 1: WooCommerce 11.3 in beta dal 26/10/2026, rilascio nella settimana del 09/11; rimozione dell'endpoint MCP deprecato a favore del WordPress MCP Adapter (post del 21/10), avvisi su PHP < 8.1.

## 24/10/2026
- 🟡 Sez. 1: avviso informativo php.net del 23/10/2026 su session upload progress (CVE-2026-115560): nessuna release nuova, la mitigazione `session.upload_progress.enabled=0` del 21/10 resta al suo posto; riguarda solo chi cambia il serialize handler a runtime. Fonte aggiunta.

## 22/10/2026
- 🔴 Sez. 1: avviso di sicurezza php.net del 21/10/2026 (due RCE critiche senza autenticazione, CVSS 9.2): versioni corrette 8.2.35, 8.3.36, 8.4.27, 8.5.12; controllo della versione PHP in Salute del sito e aggiornamento immediato tramite l'hosting; siti su 8.1 o inferiore da spostare su 8.3 subito.
## 18/10/2026
- 🟡 Sez. 1: WooCommerce 11.2.1 del 09/10/2026 (non di sicurezza): indirizzo nel checkout classico e CAP nel checkout a blocchi.
## 14/10/2026
- 🟡 Sez. 0: calendario di WordPress 7.2 con le date ufficiali (Beta 1 20/10, RC1 17/11, code freeze 07/12, rilascio 08/12/2026).

## 10/10/2026
- 🟡 Sez. 0: WooCommerce 11.2.1 del 09/10/2026, correttiva (checkout classico senza campi indirizzo, CAP nel checkout a blocchi), senza fix di sicurezza né aggiornamento del database.
## 08/10/2026
- 🔴 Sez. 0: WooCommerce 11.2.0 del 07/10/2026 con fix di sicurezza (Cc/Ccn sulle email di account, link di download, permessi degli shop manager, Blueprint solo da super admin su multisito, tracking d'uso), aggiornamento del database richiesto, conflitto con PublishPress Future fino a 4.10.3; novità: email di recesso, CSV per GTIN, campi data nel checkout. Release notes ufficiali lette l'08/10/2026.
## 07/10/2026
- 🔴 Sez. 0: WordPress 7.1.3 del 06/10/2026, release di sicurezza con 7 falle (fra cui lettura senza login dei commenti di post privati, SQL injection nell'export WXR, XSS in Commenti e negli embed Imgur) e 4 bug; backport fino alla 4.7; su ogni sito cliente si verifica la 7.1.3 e si aggiorna il giorno stesso dove l'auto-update è spento.
## 01/10/2026
- 🔴 Sez. 7: regola di Cristiano (chat di manutenzione, `wordpress.md`, 01/10/2026): procedura per modificare uno snippet WPCode da Chrome senza rischiare il sito (controllo anti cache, copia in localStorage con somma di controllo, replaceRange su marcatore, CRLF, cache x-ac, form agganciati). Non verificata su editor diversi da CodeMirror.
- 🟡 Sez. 0: calendario WordPress 7.2 (Beta 1 20–22/10, RC1 17–19/11, code freeze 7–9/12, rilascio 8–10/12/2026) dalla pagina ufficiale; Gutenberg 24.1 del 30/09 (strumenti di design uniformi fra blocchi, nessuna regola cambia). Doc Google for WooCommerce riletta: invariata (3.8.1 per la Merchant API già scritto). Data di verifica al 01/10.
## 29/09/2026
- 🔴 Sez. 3: regola di Cristiano dalle chat Cowork del Blog (05-07/08/2026), promossa a sapere globale il 28/09/2026 (`feedback_wp_ereditare_stile_blocchi.md`): un blocco o un campo nuovo non eredita lo stile dei vicini, si copiano attributi e classi da un elemento fratello e si verifica lo stile calcolato. Fonti web e data di verifica invariate.
## 28/09/2026
- 🔴 Sez. 2: WordPress 7.1.2 del 22/09/2026, release di sicurezza di gravità critica (inclusione di file PHP locale nella risoluzione dei template, CVE-2026-87902), backport fino alla 4.7, auto-update in background: su ogni sito cliente si controlla la versione 7.1.2 o successiva. Trovata il 28/09 tramite la pagina del plugin Two-Factor (0.17.0, «tested up to 7.1.2») e confermata sul post ufficiale wordpress.org/news.
- 🟡 Fonti: pagina GTM 14842164 ora letta (un container per sito, nome = URL principale). Rilette senza cambi la doc Google Analytics for WooCommerce, il post di WordPress 7.1 e la pagina del plugin Two-Factor. Data di verifica al 28/09.
## 23/09/2026
- Sez. 1: WooCommerce 11.1.2 del 22/09/2026 (changelog ufficiale).
- Sez. 8: Google for WooCommerce almeno 3.8.1 per la Merchant API; Google Analytics for WooCommerce non dismesso (doc ufficiali).

## 22/09/2026
- Sez. 1: WooCommerce 11.2.0 in beta dal 21/09/2026 (email di recesso configurabili, CSV per GTIN); solo staging (changelog ufficiale). Data in cima riscritta.

## 20/09/2026

- Prima stesura da fonti ufficiali: wordpress.org (requisiti, Settings Reading, permalink, releases 2026 con 7.0 del 20/05, 7.1 del 19/08 e 7.1.1 di sicurezza del 17/09), make.wordpress.org (tabella PHP/WordPress del core handbook aggiornata 19/08/2026 con ritiro dell'etichetta "beta support" a maggio 2026, tabella del team hosting, sitemap 5.5, Site Health cache checks 6.1, schedule 7.2), developer.wordpress.org (upgrading e auto-update, hardening, migrating, wp search-replace, filtro xmlrpc_enabled, optimization), developer.woocommerce.com (changelog, release calendar, note di 11.0, 11.1 e 11.1.1, politica L-1, configurazione cache), woocommerce.com/document (server requirements, HPOS, Cart/Checkout blocks, Google for WooCommerce e setup, Google Analytics for WooCommerce, Meta for WooCommerce, WooPayments paesi, tasse), wordpress.com/support e blog (plan features, plugins su tutti i piani a pagamento dal 02/04/2026, changelog 08/05/2026, Google Analytics, sitemaps, feeds, staging, Blaze e crediti), php.net supported versions, Google (GA4 ecommerce, WooCommerce Google tag 12973528, Site Kit Tag Manager), iubenda, Complianz, Cookiebot su wordpress.org, issue GitHub #4047 di Meta for WooCommerce.
- Non verificato: pagina support.cookiebot.com sull'installazione WordPress (403); pagina Site Kit "managing Tag Manager" (404, usata la pagina supported-services); corpo della guida GTM "install web container" (14842164); guida "Update PHP" su developer.wordpress.org (404); pagina budget Blaze (404, dati da promote-a-post e blaze-credits); guida sync staging WordPress.com; doc WooCommerce sulle aliquote IVA UE digitali; elenco eventi standard di Meta for WooCommerce (assente dalla doc); deduplicazione GA4 su transaction_id nella stessa sessione; installabilità di Site Kit su piano Personal WordPress.com; plugin di fatturazione elettronica citati solo come fatti di prodotto dalle pagine dei produttori.
