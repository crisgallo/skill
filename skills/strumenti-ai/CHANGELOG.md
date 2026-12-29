# Changelog strumenti-ai

## 29/12/2026
- 🟡 Sez. 5: `/big-bets` riscritta sulla pagina aggiornata: piani (Max, Ultra, posti premium di Team; non Pro né Enterprise), durata, allegati e connettori, avvio di un lavoro con il numero (letta il 29/12/2026).

## 28/12/2026
- 🔴 Claude Duet: uscito dall'anteprima il 10/12/2026 ma non disponibile per i piani fatturati nel SEE, quindi in Italia; corretta la voce che lo dava in beta privata su richiesta.
- 🔴 Modalità automatica di Claude Code: aggiornare entro il 16/02/2027 (Claude Code 2.1.345, Desktop 19.9903.1).
- 🟡 Browser di Claude: accessi salvati, modulo sicuro per PIN e chiavi, codici di verifica. File verso le app collegate e messaggi fra progetti.

## 25/12/2026
- 🟡 Sez. 1: output strutturati senza più garanzia di schema su Opus 5.6 e Sonnet 5.6, da controllare nelle app collegate all'API; sez. 4: l'advisor sperimentale di Claude Code si spegne il 05/01/2027 (changelog del 21/12/2026).

## 24/12/2026
- 🟡 Sez. 7: quick write (dettatura in qualsiasi app), voce in 50 lingue e traduzione dal vivo, post del 17/12/2026.
- 🟡 Sez. 1, correzioni: quattro modelli consigliati e non «sei correnti», consiglio di partenza aggiornato a Opus 5.6, fast mode di Opus 5.6 su entrambe le versioni Google Cloud e non sull'API di Claude.

## 23/12/2026
- 🟡 Sez. 3: skill condivise dai colleghi (spente finché non le si accende, già accese solo su Enterprise dopo i controlli automatici); sez. 2: casi di rimborso dei crediti comprati (pagine del centro assistenza lette il 23/12/2026).

## 22/12/2026
- 🔴 Sez. 1: Claude Opus 5.6 e Sonnet 5.6 (21/12/2026): ID, stessi prezzi dei 5.5, sforzo di default medio, conoscenza a ottobre 2026, ritiro non prima del 21/12/2027, Opus 5.6 con conservazione dati a 30 giorni salvo ZDR; Claude Code 2.1.354 li rende default e riparte da sforzo medio; tabella e intro aggiornate (release notes, modelli, prezzi, ritiri, changelog letti il 22/12/2026).
- 🟡 Sez. 5: pagina delle sessioni cloud riletta il 22/12/2026 (/big-bets in beta, sessione inattiva mentre aspetta un'approvazione MCP, settings.json letto solo con un repository).
- 🔴 Sez. 5: regola di Cristiano del 21/12/2026: le ore di get_session sono in UTC, si converte prima di dire da quanto una sessione è ferma; «needs_input» non è un permesso da dare.

## 19/12/2026
- 🟡 Sez. 1: pagina prezzi API riorganizzata: colonne della cache (scrittura 5 minuti 1,25×, 1 ora 2×, lettura 0,025-0,1×), residenza dei dati 1,1× con inference_geo, Fable 5.1 e Mythos 5.1 a 10/50; prezzi base invariati.

## 18/12/2026
- 🟡 Sez. 2: pacchetti di utilizzo scontati fino a 2.000 $ al mese su Pro, Max e Ultra e 3.000 $ sui Team, oltre senza sconto; saldo valido su Claude, Code, Cowork e prodotti di terzi (pagina del 18/12).
- 🟡 Sez. 7: pagina Cowork: sul Team Cowork e plugin Slack inclusi nei posti Standard e Premium; ordine di lavoro plugin, browser, schermo.

## 17/12/2026
- 🟡 Sez. 5: pagina delle sessioni cloud riletta il 17/12: un computer si collega a una sessione cloud su Pro, Max, Ultra e Team fuori dai progetti (Claude Desktop 5.11492.5 su macOS e Linux, 19.28495.0 su Windows x64 in distribuzione graduale; su Team l'Owner accende Remote Control e Remote tool calling), interruttore «Let cloud sessions use this computer» in Impostazioni > Code > Remote Control, in modalità auto comandi e modifiche senza conferma (regole deny in ~/.claude/settings.json, sandbox su macOS e Linux, niente sandbox su Windows); sessione ripresa nella modalità di permesso in cui era.
- 🟡 Sez. 6: connettori personalizzati: il server MCP deve essere raggiungibile da internet dagli IP di Anthropic (lista da mettere in allowlist sul firewall), altrimenti serve un MCP tunnel, solo Enterprise tramite l'account team e non per le organizzazioni HIPAA (pagina riletta il 17/12).

## 16/12/2026
- 🟡 Sez. 4: pagine memory, skills e costs di Claude Code rilette il 16/12: con CLAUDE_CONFIG_DIR i file in ~/.claude smettono di caricarsi dalla 2.1.347 (si aggiunge @~/.claude/CLAUDE.md e un symlink alle rules), percorsi import con barre dritte su Windows, skill sincronizzate omonime richiamate come /anthropic-skills:nome e approvate con Skill(anthropic-skills *), rimozione sincronizzata entro 10 minuti, /usage-credits e /rate-limit-options, «s» nel picker /model per la sola sessione.

## 15/12/2026
- 🟡 Sez. 3: registrazione di una skill (Pro, Max, Ultra e Team, solo Cowork su Mac: «+» → «Record a skill» o elenco skill → «Add» → «Record your screen», permessi Accessibilità e Registrazione schermo, Claude propone la skill da rivedere) e download di una skill caricata («...» → Download; le skill personali non migrano in un'organizzazione Team o Enterprise); elenco in tre sezioni su Team ed Enterprise (pagine del centro assistenza lette il 15/12).
- 🟡 Sez. 4: Claude Code 2.1.347: /eval-builder in beta sui piani a pagamento per provare /code-review sulle PR passate, in modalità auto il prompt per permettere un'azione bloccata (ctrl+x y sempre, ctrl+x o una volta), rifiuto di rm sulla home, le regole Bash allow non coprono più i comandi lanciati da xargs, attesa prima risposta 5 minuti su gateway e Bedrock/Vertex/Foundry.
- 🟡 Sez. 7: dal 14/12/2026 widget personali per iPhone, iPad e Android dall'app Claude (beta su Pro, Max e Ultra: una sola app collegata per widget, aggiornamento ogni 15-60 minuti anche ad app chiusa, pausa dopo 7 giorni senza aprire l'app, richieste contate nei limiti) e model router «Auto» in beta per Enterprise (Haiku, Sonnet o Opus 5.5 scelti dal primo messaggio).

## 14/12/2026
- 🔴 Sez. 7: dal 24/11/2026 un artefatto si installa come app per Mac e Windows dal menu Condividi («Install as app», beta su tutti i piani): account Claude senza chiave API, connettori, aggiornamento automatico, richieste contate nei limiti del piano, tre livelli di permesso richiesti di nuovo a ogni modifica, accesso completo solo ad app proprie o dell'organizzazione, Docs/Slides/Sheets esclusi, Team acceso di base, Enterprise dal proprietario (post Anthropic del 24/11, via Mother).

## 12/12/2026
- 🟡 Sez. 3: nomi riservati anthropic-skills per le skill sincronizzate, sincronizzazione spegnibile dall'organizzazione; Sez. 4: /config Project instructions, includeGitInstructions e attribution, avviso sopra 40.000 caratteri per file, /context all.

## 11/12/2026
- 🔴 Sez. 2: pagina prezzi dell'11/12: Fable sul Pro a crediti di utilizzo (Max e Ultra 50% dei limiti settimanali), «Hand off and schedule tasks» sui piani a pagamento, Claude Duet in beta privata inclusa in Pro, Max, Ultra e Team.

## 10/12/2026
- 🟡 Sez. 5: sessioni cloud: copia dell'ID di sessione, elenco delle archiviate, Auto-fix di una PR dal menu, da /autofix-pr o dall'app mobile.

## 09/12/2026
- 🟡 Sez. 4: pagina memory riletta il 09/12: @ fra backtick non importa, radice del filesystem saltata, CLAUDE.md delle sottocartelle caricati al primo file toccato, claudeMdExcludes.
- 🟡 Sez. 6: dall'elenco claude.com dell'08/12: Claude Tag per tutti in Slack, plugin QuickBooks di Intuit, standard Workload Authorization Grant [DA VERIFICARE].

## 08/12/2026
- 🟡 Sez. 3: pagina Using skills riletta l'08/12: in Cowork la directory dell'organizzazione si apre da «Customize» (o «Explore») nella barra laterale e poi «+».
- 🟡 Sez. 4: Claude Code 2.1.339: Haiku 5.5 su Bedrock, Vertex e Foundry; avviso al cambio di account; fine del controllo di sicurezza integrato della modalità auto.

## 07/12/2026
- 🔴 Sez. 3: il percorso per caricare una skill su claude.ai è l'indirizzo diretto claude.ai/customize/skills («+», «Upload a skill», con l'esecuzione del codice accesa), non una voce «Personalizza > Skill» del menu (Cristiano, 07/12/2026, via Mother; centro assistenza letto dalla regia).

## 05/12/2026
- 🟡 Sez. 6: guida ai connettori personalizzati riscritta (Custom > Web, Auto-connect, client OAuth CIMD/DCR/proprio con redirect, API key con «Send as», intestazioni extra), riletta il 05/12/2026.

## 04/12/2026
- 🟡 Sez. 4: Claude Code 2.1.336 (hook e status line dall'Enterprise Admin Console, ricerca in /help, BASH_DEFAULT_BACKGROUND_TIMEOUT_MS per le sessioni cloud, computer use macOS più stretto), changelog letto il 04/12/2026.

## 03/12/2026
- 🟡 Sez. 7: sapere via Mother (03/12): Claude for Small Business (plugin di Cowork; flussi e connettori [DA VERIFICARE], post Anthropic non leggibile) e conoscenza aziendale di ChatGPT (Business, Enterprise, Edu dal 23/10/2025, pagina OpenAI riletta).
- 🟡 Sez. 4: precedenza delle impostazioni di Claude Code (gestite, riga di comando, progetto, utente), riga Setting sources, impostazioni utente e locali ignorate nelle sessioni cloud (pagina riletta il 03/12/2026); Sez. 1: Claude Managed Agents su Bedrock in anteprima pubblica e Claude on premises via AWS AI Factories (02/12/2026).

## 01/12/2026
- 🔴 Sez. 1: Sonnet 4.5 ritirato dall'API il 30/11/2026 (errore sulle richieste), fast mode tolto su Opus 4.8; l'API non ha piano gratuito né crediti per gli account nuovi.
- 🔴 Sez. 2: crediti API mensili inclusi (Max 100 $, Ultra 200 $, Team fino a 500 $ in comune), Fable sul Team solo sui posti Premium a metà dei limiti, Enterprise self-serve e sales-assisted (pagina prezzi riletta il 01/12); 🟡 progetti nuovi in beta su Team ed Enterprise (30/11).
- 🟡 Sez. 6: connettori personalizzati con chiave API in intestazione («No sign in», nomi standard o «Custom header»).

## 25/11/2026
- 🟡 Sez. 1: Claude Opus 4.5 deprecato, ritiro dall'API il 22/01/2027 (release notes del 23/11/2026); script con il vecchio ID da migrare a Opus 5.5.

## 24/11/2026
- 🟡 Sez. 2: Claude Sheets, modifiche evidenziate cella per cella e sole funzioni di base, export .xlsx o CSV o Claude for Excel; Claude Data per i cruscotti, Sheets per i fogli da compilare (articolo riletto il 24/11/2026 via Mother).

## 23/11/2026
- 🔴 Sez. 2: crediti di utilizzo a consumo dopo i limiti (Impostazioni > Utilizzo, limite di spesa mensile, tariffe API, separati dai crediti API mensili) e pacchetti prepagati scontati (50/250/1.000 $ con 10/20/30%, tetto 2.000 $ al mese, 3.000 per i Team), articoli support.claude.com letti il 23/11/2026.

## 22/11/2026
- 🔴 Sez. 2: Claude Whiteboards e Sheets in beta e Claude Data (ex Dashboards) disponibile a tutti dal 10/11/2026 su tutti i piani a pagamento (articolo ufficiale letto il 22/11/2026): query certificate, condivisione live, cache, connettore dati necessario, default per Team ed Enterprise, connettori interattivi come app.

## 21/11/2026
- 🟡 Sez. 4: quando Claude Code legge AGENTS.md (quali CLAUDE.md contano, riga di avvio, sottocartelle, differenze sugli hook e sugli import), pagina memory riletta il 21/11/2026.

## 19/11/2026
- 🟡 Sez. 1: moltiplicatore 1,1x per l'inferenza solo negli Stati Uniti (inference_geo) dai modelli 4.6 in poi, prezzi di lettura dalla cache per modello (pagina prezzi riletta il 19/11/2026).

## 17/11/2026
- 🔴 Sez. 7: Competenze dell'app desktop solo da plugin o da Personalizza > Competenze > Carica una competenza, `~/.claude/skills` ignorata, percorsi assoluti, valide solo nelle chat nuove (verificato il 16/11). Sez. 8: regole di Cristiano del 10-16/11 (spiegare il task prima di eseguirlo salvo compiti da Mother; domanda con consiglio; pagine pubbliche nel browser integrato e login su Chrome; Cristiano parla con Mother).

## 14/11/2026
- 🟡 Sez. 0, 1, 2: Claude Code 2.1.325; raccomandazione ufficiale «start with Opus 5.5 for most workloads»; `/usage` con la ripartizione del consumo per skill, subagenti, plugin e MCP, `/insights`. Pagine di Claude Code aggiornate il 12/11 sera: regole riscontrate invariate. Data in cima al 14/11/2026.

## 13/11/2026
- 🔴 Sez. 8: due regole globali di Cristiano, «la chat fa dopo il permesso» (12/11/2026) e «la skill apposita si carica prima di ogni attività» (01/10, aggiornata il 12/11/2026: ricarica dopo la compattazione, skill sopra 20 KB a un sottoagente, Competenze su Cowork, controlli locali dal 01/11 e dal 12/11). 🟡 Sez. 6: caso Atlassian MCP v2 (v1 fino al 01/03/2027, connettori v1 su Claude da rifare, Trello escluso). Data in cima al 13/11/2026.

## 12/11/2026
- 🔴 Skill nuova, richiesta da Cristiano il 12/11/2026 dopo l'ingresso delle newsletter AI Builders Club fra le fonti. Nove sezioni: modelli e prezzi API (Fable 5.2 dal 09/11/2026 a 8/40 $, Opus 5.5 4/20, Sonnet 5.5 2/10, Haiku 5.5 0,10/0,50; contesto 1M, output 128K, batch a metà, fast mode doppio, date di ritiro); piani e limiti (Free, Pro 17/20 $, Max 100 $ 5x con 100 $ di crediti API, Ultra 200 $ 10x senza finestra di 5 ore, Team, Enterprise; due finestre di limite, cosa consuma, costi medi di Claude Code; dichiarazioni della newsletter su inclusione e reset marcate [DA VERIFICARE]); skill (specifica: nome 1-64 minuscolo uguale alla cartella senza «anthropic» né «claude», descrizione 1-1.024, corpo sotto 500 righe, tre livelli di caricamento; caricamento in Personalizza > Skill con zip a radice cartella, errori tipici, sincronizzazione in Claude Code 2.1.273+, campi solo Claude Code, 1.536 caratteri e 5.000/25.000 token dopo la compattazione; discrepanza del centro assistenza sui 200 caratteri); Claude Code (CLAUDE.md a quattro livelli concatenati sotto 200 righe, regole, import, memoria automatica, settings e precedenza, modalità dei permessi, resume, compact, osservazione di Cristiano sulla compattazione sopra 200.000 token e rotazione dalla quinta, riferimenti @ a 25.000 token, subagenti, worktree, lista per spendere meno); sessioni cloud e attività pianificate (piani, ambienti Default Limited, GitHub App, --cloud e teleport, routine che non fanno domande, scadenza, condivisione, Remote Control); connettori MCP (percorso, un solo connettore sul Free, autenticazione, infrastruttura Anthropic, avvertenze di sicurezza, modalità Ricerca); Cowork («now just Claude», solo desktop per le cartelle locali, computer use in anteprima); pratiche d'uso ufficiali e le sei regole della newsletter come segnale; cosa non fare mai. Fonti: 21 pagine ufficiali lette il 12/11/2026 (platform.claude.com, claude.com, support.claude.com, code.claude.com, agentskills.io, modelcontextprotocol.io, GitHub).
