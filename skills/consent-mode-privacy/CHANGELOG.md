# Changelog consent-mode-privacy

## 16/12/2026
- 🟡 Sez. 12: pagina Google Ads 14218557 riscritta: tabella diagnostica di Tag Assistant (default troppo tardi, CMP che non manda l'update, tag bloccato dalla CMP), stato del consenso in Google Ads dopo 48 ore e fino a 2 settimane, badge in GA4 dopo 24-48 ore, banner di errore nella pagina Stream di dati.

## 12/12/2026
- 🟡 Sez. 11: sapere via Mother (12/12): la lettura del gtm.js non basta per dichiarare una violazione, serve la prova sulle tre scelte in browser pulito.

## 03/12/2026
- 🟡 Sez. 11: sapere via Mother (03/12): un pop-up promozionale con z-index più alto del banner impedisce di dare o negare il consenso; nell'audit il banner si prova col pop-up aperto.

## 02/12/2026
- 🔴 Sez. 6: dal 01/02/2027 Google Ads usa gli indirizzi IP raccolti dalle proprietà GA4 collegate per misurazione e personalizzazione in SEE, UK e Svizzera (email di servizio Google Analytics del 02/12/2026): informativa con il link alla pagina Google, troncamento dell'IP solo via sGTM, collegamento da togliere se non serve.

## 22/11/2026
- 🟡 Sez. 7: sapere via Mother (22/11): Complianz blocca Jetpack Stats fino al consenso, calo delle visite Jetpack da leggere con la data di attivazione della CMP.

## 17/11/2026
- 🔴 Sez. 7, 11 e 12: 14 saperi verificati in pratica dalle chat di progetto (via Mother #28): CMP sotto GTM e default negato come rete di sicurezza, Complianz gratuito senza Consent Mode e con il modello di Simo Ahava, prova dei tre stati, regole GTM per lingua, crollo degli Utenti attivi da CMP, script iniettato dal container, limiti del Complianz gratuito, Iubenda senza googleConsentMode, prove con Chrome headless, banner su iPhone, Modalità provvisoria, Iubenda senza evento di cambio consenso.

## 16/11/2026
- 🟡 Sez. CMP: pagina del programma partner riletta, tre livelli (Gold, Silver, Bronze), livelli dei CMP citati confermati, bollino App-ready.

## 20/09/2026
- Prima stesura da fonti ufficiali: developers.google.com/tag-platform (concetti consent mode, guida implementazione, debug Tag Assistant); Google Ads Help 10000067, 10548233, 14218557, 14522438, 13695607, 14009343, 16142339; Analytics Help 11161109, 14275483, 17016975; Tag Manager Help 10718549, 14546074, 14546767; EU user consent policy; Google Account Help 14202510 (DMA); cmppartnerprogram.withgoogle.com; Garante docweb 9677876 (Linee guida 10/06/2021), 9679893, 10118222, 10162286, 9782874, tema Cookie; EDPB pagina Linee guida 2/2023 e parere congiunto EDPB-EDPS 2/2026; blog Microsoft Advertising 31/03/2025 e 19/02/2026; Meta Business Tools Terms, doc pixel GDPR, doc data processing options (LDU).
- Non verificato: Google Ads Help 13554116, 13695824, 14319609 (404); Analytics Help 12334045 (solo glossario); nessuna pagina Help pubblica sull'uso degli IP per annunci in SEE dal 03/08/2026 (fonti terze: ppc.land, iubenda blog); data esatta del passaggio di `ad_personalization` e degli IP cifrati a Google Ads ("later this year"); pagina Help Microsoft su UET consent mode non leggibile, sintassi `uetq.push('consent', ...)` da fonti terze; support.cookiebot.com 403, mappatura categorie Cookiebot da documentazione terza; PDF EDPB Linee guida 2/2023 non letto; Meta business help 348535683460989 e 1076458978496976 non leggibili; lettura dei valori `gcs` (G100/G111) da documentazione terza; nessun provvedimento cookie del Garante trovato fra giugno e settembre 2026.
