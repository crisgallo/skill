# Changelog sviluppo-web

## 26/12/2026
- 🟡 Sez. 2: classi CSS nuove senza contenitore che rompono blocchi vecchi; prova di CSS e JavaScript sulla pagina vera in WebKit prima della messa online (casi nostri del 25-26/12/2026, via regia Mother).

## 03/12/2026
- 🟡 Sez. 14: sapere via Mother (03/12): su Safari iOS 100vh supera la parte visibile, si aggiunge 100dvh e si prova sul telefono vero.

## 24/10/2026
- 🟡 Sez. 0: avviso informativo php.net del 23/10/2026 su session upload progress (CVE-2026-115560): nessuna release nuova, la mitigazione `session.upload_progress.enabled=0` del 21/10 resta al suo posto; riguarda solo chi cambia il serialize handler a runtime. Fonte aggiunta.

## 22/10/2026
- 🔴 Sez. 0 e 5: avviso di sicurezza php.net del 21/10/2026: due vulnerabilità critiche con RCE senza autenticazione (CVE-2026-109618, CVE-2026-109619, CVSS 9.2), corrette in 8.5.12, 8.4.27, 8.3.36 e 8.2.35, backport di sorgente per 7.4-8.1; aggiornare subito ogni sito, mitigazioni temporanee elencate.
## 09/10/2026
- 🟡 Sez. 0 e 5: PHP 8.6.0 RC 3 uscita l'08/10/2026, RC 4 prevista il 22/10 (php.net).
## 25/09/2026
- Data di verifica a 25 settembre 2026. Sez. 0 e 5: PHP 8.6 RC 2 del 24/09/2026 (RC 1 saltata, RC 3 l'08/10), release di sicurezza 8.2.34, 8.3.35 e 8.5.11 del 24/09/2026 (php.net).
## 20/09/2026
- Prima stesura da fonti ufficiali: php.net (supported versions, news 2026); wordpress.org requirements, make.wordpress.org (PHP compatibility, dropping PHP 7.2/7.3), developer.wordpress.org hardening; woocommerce.com server requirements e Developer Blog 08/09/2026 (PHP 8.1 dalla 11.5); PrestaShop devdocs v9; letsencrypt.org (FAQ, integration guide, rate limits, cert-lifetimes, post 22/01/2025 e 24/02/2026), CA/B Forum SC-081v3; MDN (HSTS, mixed content, 301, TTL, caching, authentication); Google Search Central (site move con e senza cambio URL, block-indexing, remove-information, robots intro, redirects, canonical, hreflang), Search Console 9008080 e 9205520, web.dev (vitals, LCP, INP, CLS, third-party JS), PSI about; GTM 14847097 e 6103696, GA4 12270356 e dev guide ecommerce; Gmail sender guidelines 81126 e Workspace SPF; gdpr-info art. 28, 32, 33; Garante data-breach e Linee guida cookie docweb 9677876; EUR-Lex direttiva 2019/882, Normattiva D.Lgs. 82/2022 (art. 1), AgID accessibilità e notizie EAA; git-scm tagging; ogp.me.
- Non verificato: testo integrale del D.Lgs. 82/2022 oltre l'art. 1 (esenzione microimprese, art. 21 vigilanza, art. 24 sanzioni 5.000-40.000 €: da Accessiway); numero e data della determinazione AgID delle Linee guida EAA (det. 38 del 04/03/2026 da fonti terze; pagina AgID letta indica pubblicazione 11/03/2026); regolamento di vigilanza AgID (tuteladigitale.it 11/08/2026); GA di PHP 8.6 al 19/11/2026 (php.watch, laravel-news; php.net mostra solo RC1 24/09/2026); post Let's Encrypt 02/12/2025 non letto direttamente (64 giorni dal 10/02/2027 e 45 dal 16/02/2028 ripresi da riassunto e da cert-lifetimes); profilo tlsserver a 45 giorni opt-in dal 13/05/2026 (community.letsencrypt.org); developer.woocommerce.com/docs/woocommerce-server-requirements (404); garanteprivacy.it/temi/databreach (404); analytics 9964640 (contenuto non pertinente); provvedimenti cookie del Garante giugno-settembre 2026: nessuno trovato.
