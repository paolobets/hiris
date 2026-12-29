# **L'immagine di base e' fissata per IMPRONTA** (reperto D-3, 23/09/2026),
# e sta QUI e non in `build.yaml` per una ragione misurata sulla casa vera.
#
# Il pin nacque in `build.yaml` con la 3.64.0 e **ne ruppe l'aggiornamento**.
# Il Supervisor valida `build_from` con `RE_DOCKER_IMAGE_BUILD`
# (`supervisor/apps/validate.py`), che non ammette `@` -- quindi non ammette
# un'impronta. E non si ferma: stampa un WARNING e **prosegue coi default**,
# cioe' `ghcr.io/home-assistant/base:latest`, che e' Alpine nuda senza Python.
# La costruzione moriva tre passi piu' sotto con `/bin/ash: pip3: not found`,
# exit 127, e l'errore non nominava la causa. Un cancello che avvisa e tira
# dritto e' peggio di uno che manca: sposta il guaio lontano da dove sta.
#
# Nel Dockerfile Docker l'impronta la accetta -- ed e' anche dove il
# Supervisor stesso chiede di mettere i parametri di costruzione: «App uses
# build.yaml which is deprecated. Move build parameters into the Dockerfile
# directly», stampato a ogni giro.
#
# Uno stadio per architettura e l'ultimo `FROM` sceglie il suo. BuildKit pota
# gli stadi che non servono, quindi la base dell'altra architettura non viene
# nemmeno scaricata -- **verificato su Docker vero** (29.4.3, buildx 0.33.0)
# prima di rilasciare, con la stessa riga di comando che usa il Supervisor.
#
# **`BUILD_ARCH` non ha un default, ed e' deliberato**: senza, una costruzione
# che non lo passasse prenderebbe in silenzio l'architettura sbagliata invece
# di rompersi. Il Supervisor lo passa sempre (`--build-arg BUILD_ARCH=amd64`).
#
# **Cosa costa, detto per intero**: le patch della base non arrivano piu' da
# sole, comprese quelle di sicurezza. Aggiornarla e' un atto deliberato di chi
# rilascia, e `scripts/verifica_componenti.py` guarda queste righe a ogni giro
# perche' «fissato per impronta» non diventi «fermo da un anno».
#
# Come si ribumpano:
#   1. scegliere l'etichetta nuova (es. 3.14-alpine3.22)
#   2. risolverla in impronta:
#      docker buildx imagetools inspect ghcr.io/home-assistant/<arch>-base-python:<etichetta>
#   3. cambiare impronta E commento -- l'etichetta resta scritta sopra perche'
#      un'impronta da sola non dice quale Python ci sia dentro
ARG BUILD_ARCH

# 3.13-alpine3.21
FROM ghcr.io/home-assistant/amd64-base-python@sha256:35d1dcdc69a44fdaaea2f3e14cf762176f03d4cadd6a8c77e8cafa8d2644848b AS base-amd64
# 3.13-alpine3.21
FROM ghcr.io/home-assistant/aarch64-base-python@sha256:de1321d958f9f2ab1ea15c478285a602c0750111a8e4ee11dcb7f250ccf6c590 AS base-aarch64

FROM base-${BUILD_ARCH}

# Install Python dependencies
COPY requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir -r /tmp/requirements.txt

# Chat via abbonamento (Piano 2B): node + Claude CLI. Alpine/musl -> ripgrep di
# sistema (il ripgrep bundle di claude e' glibc). Node 22+ e' in Alpine 3.21.
#
# La CLI e' pinnata a una versione ESATTA, non a un major. Il pin al major
# (`@2`) non rendeva riproducibile un bel niente: risolveva all'ultima 2.x
# pubblicata al momento del build, quindi due immagini della STESSA versione
# di HIRIS potevano contenere due CLI diverse -- e se il ponte cambiava
# comportamento fra una consegna e l'altra, non c'era un colpevole leggibile.
# Con la versione esatta l'immagine costruita oggi e quella costruita fra sei
# mesi contengono la stessa CLI.
#
# Cosa costa, detto per intero: le patch della CLI non arrivano piu' da sole.
# Si resta su questa riga finche' qualcuno non la cambia a mano, comprese le
# correzioni di sicurezza. Aggiornare la CLI diventa un atto deliberato di chi
# rilascia, non un effetto collaterale del build: e' il prezzo del pin, ed e'
# la ragione per cui la riga va guardata a ogni giro di rilascio.
#
# Come si bumpa:
#   1. `npm view @anthropic-ai/claude-code version` -> l'ultima pubblicata
#   2. cambiare il numero nella riga `npm install -g` qui sotto
#   3. bumpare `config.yaml` (il Supervisor offre l'aggiornamento solo se la
#      versione dell'add-on cambia) e scrivere la voce nel CHANGELOG
#   4. dopo il deploy, la CLI che gira DAVVERO si rilegge da
#      `GET /api/health`, campo `ponte.cli`: e' li' che si verifica che il pin
#      sia arrivato fino al container, invece di fidarsi di questo file.
#      Il campo e' `null` finche' nessun turno e' passato -- «non ancora
#      visto», che non e' «assente»: basta una domanda in chat e poi
#      rileggere. Lo stesso oggetto porta `ponte.apiKeySource`, che vale
#      `none` quando si sta usando l'abbonamento e non una chiave a consumo.
#   5. rifare la misura B25 sulla CLI nuova, dal PC: una domanda oltre il
#      tetto (`CLAUDE_CODE_MAX_OUTPUT_TOKENS` basso) e un turno di
#      controllo. La ripresa al tetto deve ancora arrivare come evento `user`
#      con `isSynthetic: true`: e' da li' che `agent/runner.read_stream` conta
#      le riprese e dichiara il turno troncato (Tappa 8, Task 11). Se la CLI
#      cambia forma, il ponte torna a chiamare «riuscito» la coda di una
#      risposta. Ultima misura dal vivo: 2.1.300, 15/10/2026 (P7). Sui finti
#      della nuvola: 2.1.316, 01/11/2026. Dal PC: 2.1.358, 29/12/2026.
# 29 dicembre 2026 — alzata da 2.1.316 a **2.1.358**, per scelta del
# proprietario prima di pubblicare la 3.83.2 («aggiorna anche i componenti»).
# `npm view` da' la 2.1.358 come ultima pubblicata.
#
# Cercate nel CHANGELOG ufficiale della CLI (il 29/12/2026, dalla 2.1.317 alla
# 2.1.358) le righe che nominano le opzioni che il ponte usa. Quelle che contano:
#   - 2.1.353: con `--tools ""` il modello non scrive piu' chiamate e risultati
#     inventati;
#   - 2.1.327: `claude -p` non resta piu' appeso prima della prima richiesta
#     quando le impostazioni di un modello non arrivano;
#   - 2.1.333 e 2.1.337: `--tools` e `--allowedTools` fermano l'avvio su certi
#     elenchi dati come piu' valori (il ponte da' un valore solo);
#   - 2.1.332: i gettoni possono portare `oat02-` oltre a `oat01-`;
#   - 2.1.347 (rompe): con `CLAUDE_CONFIG_DIR` le istruzioni di `~/.claude` non
#     si caricano piu' (il ponte non ne usa).
# Misurato il 29/12/2026 dal PC, col modello vero (`sonnet`), l'argv di
# `_chat_claude_args` e un server MCP finto con il catalogo di HIRIS, sulla
# 2.1.316 e sulla 2.1.358:
#   - server `hiris` `connected`, dodici strumenti, tutti `mcp__hiris__`, una
#     chiamata a `mcp__hiris__search` arrivata al server, `num_turns` 2;
#   - senza strumenti: nessun server, nessuno strumento, rc 0, zero riprese;
#   - al tetto di token: un evento `user` con `isSynthetic: true` per ogni
#     ripresa, tre sulle due versioni; `read_stream` ne conta 3. Con le riprese
#     esaurite: rc 1, `is_error` vero, `terminal_reason` `api_error`;
#   - nell'evento `result` due chiavi in piu', `credential_expires_at` e
#     `written_at`, che `agent/runner` non legge.
# L'avvio della CLI su Alpine lo prova la costruzione dell'immagine.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.358 da `GET /api/health`.
#
# 1 novembre 2026 — alzata da 2.1.308 a **2.1.316**, per scelta del
# proprietario prima di pubblicare la 3.83.0 («Aggiorna la cli»). `npm view`
# dava 2.1.309, .310, .311, .312, .314, .315 e .316 (31/10/2026 alle 00:42
# UTC), l'ultima pubblicata; la 2.1.313 non e' stata pubblicata.
#
# Letto il CHANGELOG ufficiale della CLI (github.com/anthropics/claude-code,
# CHANGELOG.md, il 01/11/2026), dalla 2.1.309 alla 2.1.316. Le righe che
# nominano `-p` o cio' che il ponte usa:
#   - 2.1.314: `claude -p` che non riesce a partire non esce piu' con 0 e
#     niente in uscita: stampa l'errore ed esce con 1 (per `agent/runner` e'
#     l'esito «rc diverso da 0», non piu' un turno vuoto);
#   - 2.1.311: `claude -p` e le sessioni SDK non salvano piu' i messaggi del
#     transcript fuori ordine;
#   - 2.1.311: `stream-json` scrive i caratteri di controllo DEL, C1 e di
#     formato Unicode dentro le stringhe come `\uXXXX`; i valori letti da un
#     parser JSON non cambiano;
#   - 2.1.310: una chiamata MCP che scade in una sessione non interattiva
#     mentre il server aspetta una risposta dice a Claude di non ripeterla
#     (`/api/mcp` non chiede risposte);
#   - 2.1.309: le scritture automatiche non possono piu' cambiare il file
#     passato con `--mcp-config`; un server MCP spento non si riconnette con
#     una richiesta di permesso nelle sessioni `-p`;
#   - 2.1.314: dietro un gateway che rifiuta i blocchi `tool_reference` della
#     ricerca degli strumenti la richiesta si rimanda una volta senza (il
#     ponte non imposta `ANTHROPIC_BASE_URL`).
# Nessuna riga cambia l'evento `system/init`, `--mcp-config` come lo passa il
# ponte o la ripresa al tetto di token.
# Misurato il 01/11/2026 nel contenitore della nuvola (argv di produzione,
# `chiusura/fm-cattura` con il finto che risponde `max_tokens` per i casi del
# tetto), sulla 2.1.308 e sulla 2.1.316:
#   - stesso `init` (il server `hiris` `connected`, dodici strumenti, tutti
#     `mcp__hiris__`), con una chiave in piu' sulla 2.1.316,
#     `ultrathink_available`; nell'evento `result` una chiave in piu',
#     `model_usage_since_last_result`. `agent/runner` non legge nessuna delle
#     due;
#   - stesso prompt di sistema di 5.779 caratteri, gli stessi dodici
#     strumenti di HIRIS con gli schemi interi, `max_tokens` 128000, una
#     chiamata a `mcp__hiris__search` arrivata al server; nella richiesta
#     all'API cambiano l'intestazione di fatturazione, la cartella temporanea
#     e il blocco dell'ambiente («Shell: unknown» diventa «Shell: bash», 903
#     caratteri contro 849);
#   - la ripresa al tetto: un evento `user` con `isSynthetic: true` per ogni
#     ripresa; una ripresa e rc 0, oppure tre e rc 1, `is_error` vero,
#     `terminal_reason` `api_error`, `num_turns` 4, sulle due versioni.
#     Letti da `agent/runner.read_stream`, i due stream contano 1 e 3
#     riprese, e i due di controllo 0;
#   - lo stdout di un turno senza strumenti: 4.520 byte sulla 2.1.308, 5.085
#     sulla 2.1.316; con una chiamata 5.642 e 6.212.
# Il passo 5 dal vivo, con il modello vero, resta da fare dal PC.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.316 da `GET /api/health`.
#
# 22 ottobre 2026 — alzata da 2.1.306 a **2.1.308**, per scelta del
# proprietario prima di pubblicare la 3.81.0 («aggiorna la cli»).
# `npm view` dava la 2.1.307 (21/10/2026 alle 20:47 UTC) e la 2.1.308
# (22/10/2026 alle 04:19 UTC), l'ultima pubblicata.
#
# Letto il CHANGELOG ufficiale della CLI (github.com/anthropics/claude-code,
# CHANGELOG.md, il 22/10/2026). La 2.1.308 dice solo «Bug fixes and
# reliability improvements». Le righe della 2.1.307 che nominano `-p` o cio'
# che il ponte usa:
#   - le chiamate a uno strumento MCP via HTTP non si ripetono piu' quando
#     la connessione si chiude a meta': si riprovano solo gli strumenti
#     dichiarati di sola lettura o idempotenti. Il catalogo di `/api/mcp`
#     non dichiara annotazioni (letto il 22/10/2026: ogni strumento porta
#     solo `name`, `description` e `inputSchema`), quindi nessuno strumento
#     di HIRIS viene riprovato, `execute` compreso;
#   - una chiamata a uno strumento che non si riesce a leggere si riprova
#     fino a due volte prima di chiudere il turno con un errore;
#   - l'intestazione beta `prompt-caching-scope` non si manda piu' dietro un
#     `ANTHROPIC_BASE_URL` personalizzato, che il ponte non imposta.
# Nessuna riga cambia `--output-format stream-json`, l'evento `system/init`,
# `--mcp-config` o la ripresa al tetto di token.
# Misurato il 22/10/2026 nel contenitore della nuvola, come il 20 e il 21/10
# (argv di produzione, `chiusura/fm-cattura` con il finto che risponde
# `max_tokens` per i casi del tetto), sulla 2.1.306 e sulla 2.1.308:
#   - stesso `init` (il server `hiris` `connected`, dodici strumenti, tutti
#     `mcp__hiris__`), stesso prompt di sistema di 9.168 caratteri, gli stessi
#     dodici strumenti di HIRIS con gli schemi interi, una chiamata a
#     `mcp__hiris__search` arrivata al server; la richiesta all'API e' la
#     stessa a parte l'intestazione di fatturazione e la cartella temporanea;
#   - la ripresa al tetto: un evento `user` con `isSynthetic: true` per ogni
#     ripresa; una ripresa e rc 0, oppure tre e rc 1, `is_error` vero,
#     `terminal_reason` `api_error`, `num_turns` 4. Passati a `agent/runner`,
#     i due stream escono «troncati» sulle due versioni, e i due di controllo
#     «riusciti»;
#   - il transcript di un turno senza strumenti: 113.715 byte sulla 2.1.306,
#     113.680 sulla 2.1.308; con una chiamata 118.283 e 117.811.
# Il passo 5 dal vivo, con il modello vero, resta da fare dal PC.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.308 da `GET /api/health`.
#
# 21 ottobre 2026 — alzata da 2.1.304 a **2.1.306**, per scelta del
# proprietario prima del rilascio della 3.80.0 («Aggiorna la cli e poi
# rilascia la 3.80»). `npm view` dava la 2.1.305 (20/10/2026 alle 19:29 UTC)
# e la 2.1.306 (21/10/2026 alle 02:28 UTC), l'ultima pubblicata.
#
# Letto il CHANGELOG ufficiale della CLI (github.com/anthropics/claude-code,
# CHANGELOG.md, il 21/10/2026), 2.1.305 e 2.1.306. Le righe che nominano
# `-p` o cio' che il ponte usa:
#   - 2.1.305: corretta una regressione della 2.1.304, ogni richiesta fallita
#     quando l'endpoint o un gateway rifiuta la ricerca degli strumenti, o
#     quando `ToolSearch` manca da `--tools`: ora la CLI riprova senza. Il
#     ponte passa `--tools ""` ma non imposta `ANTHROPIC_BASE_URL`, e la
#     ricerca degli strumenti si accende di serie solo dietro quello (voce
#     del 20/10 qui sotto);
#   - 2.1.305: un server MCP passato dall'SDK non viene piu' sostituito da
#     uno con lo stesso nome nelle impostazioni. Il ponte passa
#     `--strict-mcp-config`;
#   - 2.1.306: `claude -p` dentro le sessioni nella nuvola non dice piu' «Not
#     logged in»; un errore dell'API non diventa piu' «prompt is too long»
#     nelle sessioni con molti strumenti MCP.
# Nessuna riga cambia `--output-format stream-json`, l'evento `system/init`,
# `--mcp-config` o la ripresa al tetto di token.
# Misurato il 21/10/2026 nel contenitore della nuvola, come il 20/10 (argv di
# produzione, `chiusura/fm-cattura` con il finto che risponde `max_tokens`
# per i casi del tetto), sulla 2.1.304 e sulla 2.1.306:
#   - stesso `init` (il server `hiris` `connected`, dodici strumenti, tutti
#     `mcp__hiris__`), stesso prompt di sistema di 9.168 caratteri, gli stessi
#     dodici strumenti di HIRIS con gli schemi interi, una chiamata a
#     `mcp__hiris__search` arrivata al server; la richiesta all'API e' la
#     stessa a parte l'intestazione di fatturazione e la cartella temporanea,
#     `DeferredToolPlaceholder` compreso (sparisce con
#     `ENABLE_TOOL_SEARCH=false` anche sulla 2.1.306);
#   - la ripresa al tetto: un evento `user` con `isSynthetic: true` per ogni
#     ripresa; una ripresa e rc 0, oppure tre e rc 1, `is_error` vero,
#     `terminal_reason` `api_error`, `num_turns` 4. Passati a `agent/runner`,
#     i due stream escono «troncati» sulle due versioni, e i due di controllo
#     «riusciti»;
#   - il transcript di un turno senza strumenti: 114.141 byte sulla 2.1.304,
#     113.714 sulla 2.1.306; con una chiamata 118.629 e 118.283. Due giri
#     della stessa 2.1.304, il 20 e il 21/10, differiscono di 427 byte.
# Il passo 5 dal vivo, con il modello vero, resta da fare dal PC.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.306 da `GET /api/health`.
#
# 20 ottobre 2026 — alzata da 2.1.300 a **2.1.304**, per scelta del
# proprietario dentro la 3.80.0 («aggiorna il ponte e rilascia»). `npm view`
# dava la 2.1.304 (19/10/2026 alle 19:47 UTC) come ultima pubblicata; in mezzo
# la 2.1.301, la 2.1.302 e la 2.1.303.
#
# Letto il CHANGELOG ufficiale della CLI (github.com/anthropics/claude-code,
# CHANGELOG.md, il 20/10/2026), dalla 2.1.301 alla 2.1.304. Le righe che
# nominano `-p` o cio' che il ponte usa:
#   - 2.1.304: la ricerca degli strumenti e' accesa di serie dietro un
#     `ANTHROPIC_BASE_URL` diverso dal predefinito. Il ponte non lo imposta
#     (nessun file di `hiris/` lo nomina): in produzione non cambia niente;
#   - 2.1.302: `claude -p` senza modalita' dei permessi parte in `default`
#     sui provider terzi, e i subagenti «fork» sono accesi di serie in
#     `claude -p`. Il ponte passa `--tools ""`: la CLI non offre al modello
#     nessuno strumento suo;
#   - 2.1.302: corretti i server MCP che negoziano il protocollo 2026-07-28
#     senza `resultType`, `ttlMs` o `cacheScope`.
# Nessuna riga cambia `--output-format stream-json`, l'evento `system/init`,
# `--mcp-config` o la ripresa al tetto di token.
# Misurato il 20/10/2026 nel contenitore della nuvola, con l'argv di
# produzione e un'API e un MCP finti in locale (`chiusura/fm-cattura`, con il
# finto che risponde `max_tokens` per i casi del tetto), sulla 2.1.300 e sulla
# 2.1.304:
#   - stesso `init` (il server `hiris` `connected`, dodici strumenti, nessuno
#     della CLI), stesso prompt di sistema di 9.168 caratteri, gli stessi
#     dodici strumenti di HIRIS con gli schemi interi, e una chiamata a
#     `mcp__hiris__search` arrivata al server;
#   - la richiesta all'API cambia solo per il tredicesimo strumento
#     `DeferredToolPlaceholder` (`defer_loading`), che sparisce con
#     `ENABLE_TOOL_SEARCH=false`: e' la ricerca degli strumenti accesa dal
#     `ANTHROPIC_BASE_URL` del finto;
#   - la ripresa al tetto: un evento `user` con `isSynthetic: true` per ogni
#     ripresa, sulle due versioni. Con un tetto la CLI riprende una volta e
#     chiude rc 0; con il tetto a ogni risposta riprende tre volte e chiude
#     rc 1, `is_error` vero, `terminal_reason` `api_error`, `num_turns` 4.
#     Passati a `agent/runner`, i due stream escono «troncati» sulle due
#     versioni, e i due di controllo «riusciti»;
#   - il transcript di un turno senza strumenti passa da 113.509 a 113.714
#     byte, quello di un turno con una chiamata da 118.078 a 117.857.
# Il passo 5 dal vivo, con il modello vero, resta da fare dal PC.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.304 da `GET /api/health`.
#
# 15 ottobre 2026 — alzata da 2.1.299 a **2.1.300**, per scelta del
# proprietario per il secondo rilascio della Chiusura dello sprint (3.79.1).
# `npm view` dava la 2.1.300 (14/10/2026 alle 14:27 UTC) come ultima
# pubblicata il 15/10/2026.
#
# Letto il CHANGELOG ufficiale della CLI (github.com/anthropics/claude-code,
# CHANGELOG.md, il 15/10/2026): nessuna riga della 2.1.300 cambia `-p`,
# `--output-format stream-json`, l'evento `system/init`, `--tools` o
# `--mcp-config`. La riga che tocca il ponte e' quella per cui il 14/10 non
# era stata presa: i transcript locali registrano anche il prompt di sistema,
# gli strumenti e i parametri di ogni richiesta, e i transcript del ponte
# stanno in `/data/claude` (`CLAUDE_CONFIG_DIR`, `run.sh`), uno per turno.
# Il proprietario l'ha voluta sapendolo: quanto pesano dopo un giorno si
# annota nelle verifiche dal vivo del rilascio.
# Misurato il 15/10/2026 nel contenitore della nuvola, con l'argv di
# produzione e un'API e un MCP finti in locale (`chiusura/fm-cattura`), sulla
# 2.1.299 e sulla 2.1.300: stessa risposta (rc 0, `result` `success`),
# l'evento `init` con `claude_code_version`, `apiKeySource`, il server `hiris`
# `connected` e gli stessi dodici strumenti, nessuno della CLI; il prompt di
# sistema di 9.168 caratteri arrivato intero, in un blocco suo dopo i due che
# la CLI premette, e una chiamata a `mcp__hiris__search` arrivata al server. Il transcript di un
# turno senza strumenti passa da 72.619 a 113.504 byte, quello di un turno con
# una chiamata da 75.109 a 118.073.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.300 da `GET /api/health`.
#
# 14 ottobre 2026 — alzata da 2.1.296 a **2.1.299**, nella Chiusura dello
# sprint (fetta F12): al rilascio della 3.79.0 il cancello dei componenti e'
# stato scavalcato perche' era uscita la 2.1.299. `npm view` dava 2.1.297 e
# 2.1.298 mai pubblicate (la 2.1.299 e' del 14/10/2026 alle 00:23 UTC).
#
# Letto il CHANGELOG ufficiale della CLI (github.com/anthropics/claude-code,
# CHANGELOG.md, il 14/10/2026): la 2.1.299 e' l'unica voce dopo la 2.1.296, e
# nessuna sua riga cambia `-p`, `--output-format stream-json`, l'evento
# `system/init`, `--tools` o `--mcp-config`. Toccano il ponte solo da
# vicino, e da guardare nella batteria dopo il rilascio: le chiamate MCP nelle
# sessioni headless che potevano fallire o partire due volte quando una
# riconnessione chiudeva la connessione (corretto), le connessioni MCP via
# HTTP appese 30 secondi su una risposta senza fine (corretto), e le regole
# `mcp__<server>` che ora valgono solo per il server che nominano: il ponte
# permette i nomi interi (`mcp__hiris__search`), e il server `hiris` non ha
# `__` nel nome.
# Misurato il 14/10/2026 nel contenitore della nuvola, con l'argv di
# produzione e un'API e un MCP finti in locale, sulla 2.1.296 e sulla 2.1.299:
# stessa risposta (rc 0, `result` `success`), l'evento `init` con
# `claude_code_version`, `apiKeySource`, il server `hiris` `connected` e gli
# stessi dodici strumenti, il prompt di sistema arrivato intero, la domanda
# letta da stdin, e una chiamata a `mcp__hiris__search` arrivata al server.
#
# **Non salita alla 2.1.300** (14/10/2026 alle 14:27 UTC, uscita durante la
# fetta): il suo CHANGELOG scrive nei transcript locali il prompt di sistema,
# gli strumenti e i parametri di ogni richiesta, e i transcript del ponte
# stanno in `/data/claude` (`CLAUDE_CONFIG_DIR`, `run.sh`), uno per turno:
# misurato con la stessa prova, un turno da una
# richiesta passa da 72.620 a 113.933 byte con un prompt di 9.168 caratteri.
# La decide il proprietario (decisa il 15/10/2026: la voce qui sopra).
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.299 da `GET /api/health`.
#
# 13 ottobre 2026 — alzata da 2.1.286 a **2.1.296**, nella Chiusura dello
# sprint (fetta F5b, decisione D5 del proprietario): entra nel primo rilascio
# della Chiusura. `npm view` e `scripts/verifica_componenti.py` davano la
# 2.1.296 come ultima pubblicata il 13/10/2026.
#
# Uscite saltate: 2.1.287-2.1.295 (patch). Letto il CHANGELOG ufficiale della
# CLI (github.com/anthropics/claude-code, CHANGELOG.md) dalla 2.1.287 alla
# 2.1.296: nessuna voce cambia `-p`, `--output-format stream-json` o l'evento
# `init` che il ponte legge. Le voci sul `-p` toccano i comandi in background
# alla fine del turno (ora attesi), l'avvio dei server MCP HTTP/SSE (il primo
# turno non aspetta piu' `resources/list`) e il SIGTERM con SIGCONT: da
# guardare nella batteria della chat dopo il rilascio, non da supporre.
# Misurato il 13/10/2026 sulla 2.1.296, nel contenitore della nuvola, con
# un'API finta in locale: la domanda letta da stdin quando `-p` non porta
# argomento, il prompt di sistema di `--system-prompt-file` arrivato intero
# (un file di 150.019 byte), l'evento `init` con `claude_code_version` e
# `apiKeySource` -- i tre fatti su cui il ponte si regge.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026), finche' il passo 4 non legge la 2.1.296 da `GET /api/health`.
#
# 1 ottobre 2026 — alzata da 2.1.285 a **2.1.286**, col rilascio della 3.72.1,
# secondo la regola del proprietario (07/09): il cancello pre-push l'ha
# segnalata a rilascio della 3.72.0 gia' in corso, la 3.72.0 e' uscita con
# `HIRIS_COMPONENTI_OK=1` e la CLI sale nel rilascio successivo. La suite
# intera gira dopo il salto (passo 5 di `release.py`).
#
# Uscite saltate: nessuna (un salto di patch).
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026). Il 01/10/2026 `GET /api/health` firmata, sulla 3.72.0, dava
# ancora `ponte: null`: la CLI si dichiara solo dopo un turno sul ponte, e
# nessuna delle 2.1.284-2.1.285 e' stata ancora letta.
#
# **Passo 4 da saldare**: la 2.1.286 si legge dentro il container alla prima
# verifica dal vivo dopo il rilascio, con un turno di chat e una GET firmata.
#
# 30 settembre 2026 — alzata da 2.1.284 a **2.1.285**, col rilascio della
# 3.71.0, secondo la regola del proprietario (07/09): il cancello pre-push l'ha
# segnalata a rilascio della 3.70.1 gia' in corso, la 3.70.1 e' uscita con
# `HIRIS_COMPONENTI_OK=1` e la CLI sale nel rilascio successivo. La suite
# intera gira dopo il salto (passo 5 di `release.py`).
#
# Uscite saltate: nessuna (un salto di patch).
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (28/09/2026): la 2.1.284 non e' stata riletta con `GET /api/health` dopo il
# rilascio della 3.70.0 (la rotta vuole ora un client firmato).
#
# **Passo 4 da saldare**: la 2.1.285 si legge dentro il container alla prima
# verifica dal vivo dopo il rilascio, con un turno di chat e una GET firmata.
#
# 29 settembre 2026 — alzata da 2.1.283 a **2.1.284**, col rilascio della
# 3.70.0, su decisione del proprietario: il cancello pre-push l'ha segnalata a
# rilascio gia' in corso e il proprietario ha scelto di salire qui invece di
# rimandarla. La suite intera e' rigirata dopo il salto.
#
# Uscite saltate: nessuna (un salto di patch). Pubblicata il 28/09/2026.
#
# **Ripiego dichiarato: la 2.1.283**, l'ultima LETTA dentro il container
# (`GET /api/health`, `ponte.cli: "2.1.283"`, 28/09/2026 alle 13:31).
#
# **Passo 4 da saldare**: la 2.1.284 non e' ancora letta dentro il container.
# Si salda alla prima verifica dal vivo dopo il rilascio, con un turno di chat
# e una GET.
#
# 28 settembre 2026 — alzata da 2.1.281 a **2.1.283**, col rilascio della
# 3.69.1, su decisione del proprietario. Era rimandata dalla 3.67.1 (tre
# rilasci: 3.67.1, 3.68.0, 3.69.0), sempre con `HIRIS_COMPONENTI_OK=1`
# dichiarato nel BACKLOG.
#
# Uscite saltate: 2.1.282 (due salti di patch con la .283). Non provate una
# per una.
#
# **Ripiego dichiarato: la 2.1.281**, l'ultima LETTA dentro il container
# (`GET /api/health`, `ponte.cli: "2.1.281"`, 24/09/2026 alle 18:56).
#
# **Passo 4 SALDATO il 28/09/2026 alle 13:31** (`ponte.cli: "2.1.283"`,
# `apiKeySource: "none"`, v3.69.1). Nota originale: la 2.1.283 non era ancora letta dentro il
# container. Si salda alla prima verifica dal vivo dopo il rilascio, con un
# turno di chat e una GET.
#
# 24 settembre 2026 — alzata da 2.1.276 a **2.1.281**, col rilascio della
# 3.66.0. **E' il rilascio che il backlog aspettava**: la voce «La CLI del
# ponte sale...» era stata rimandata ELEVEN volte, e la condizione scritta la'
# era «il prossimo rilascio che NON porti una fetta di sicurezza». Lo sprint
# sicurezza e' chiuso dalla 3.65.0, questa e' la fetta delle misure, e la
# condizione e' esigibile: o sale qui, o la voce si chiudeva dichiarando la
# 2.1.276 come pin scelto.
#
# Uscite saltate: 2.1.277, .278, .279, .280 (cinque salti in tutto con la
# .281). Non sono state provate una per una -- non lo sono mai state -- e
# questo e' esattamente il prezzo del rimando ripetuto: piu' si aspetta, piu'
# grande e' il salto che si prende in una volta.
#
# **Ripiego dichiarato: la 2.1.276**, che e' l'ultima ad aver girato davvero
# su questa casa (dal 18/09, e lo dice `GET /api/health` campo `ponte.cli`).
#
# **Passo 4 SALDATO il 24/09/2026 alle 18:56** (`ponte.cli: "2.1.281"`,
# `apiKeySource: "none"`). Nota originale: la 2.1.281 non era ancora letta dentro il
# container. Si salda alla prima verifica dal vivo dopo il rilascio, con un
# turno di chat e una GET -- e a add-on appena riavviato `ponte` e' `null`,
# perche' quel numero nasce da un turno, non dall'avvio.
#
# 28 agosto 2026 — alzata da 2.1.241 a 2.1.251 (otto uscite, tutte patch).
# 4 settembre 2026 — alzata da 2.1.251 a 2.1.260 (cinque uscite: 252, 257,
# 258, 259, 260; le altre non sono mai state pubblicate). Alzata SUBITO dopo
# il rilascio della 3.21.0, che portava la 2.1.251: e' il cancello
# `scripts/verifica_componenti.py` ad averla segnalata al push, e la scelta
# fu di non infilare una dipendenza non provata dentro un pacchetto provato.
# Questa riga e' quella decisione mantenuta -- il bump vive qui, da solo,
# fino al prossimo rilascio.
#
# **La 2.1.251 E' STATA VERIFICATA, e questa e' la prima volta che succede.**
# Il 04/09, add-on gia' sulla 3.21.0, un turno di chat e poi
# `GET /api/health`: `ponte.cli` ha risposto `"2.1.251"` (con
# `apiKeySource: "none"`, cioe' abbonamento). Il pin arriva davvero fino
# dentro il container -- cosa che fino a oggi era una speranza, non un fatto:
# ne' la 2.1.241 ne' la 2.1.234 erano mai state lette (vedi il paragrafo qui
# sotto). Il passo 4 non e' piu' un proposito, e' una lettura che qualcuno ha
# fatto.
#
# Resta da fare per la 2.1.260, e vale la stessa riga: dopo il rilascio, un
# turno e una GET.
#
# **Ne' la 2.1.241 ne' la 2.1.234 prima di lei erano mai state verificate su
# questo container.** Il 24 agosto la verifica fu rimandata «al prossimo
# giro» e cinque giorni dopo non era ancora stata fatta -- non per pigrizia,
# ma perche' l'unico modo di farla era leggere una riga di log **mentre** un
# turno passava. Un fatto che si puo' osservare solo di sfuggita e' un fatto
# che prima o poi nessuno osserva.
#
# Da questa versione quel fatto e' una lettura ripetibile: `GET /api/health`,
# campo `ponte.cli` (passo 4 qui sopra). Il pin continua a garantire la
# RIPRODUCIBILITA', non che la versione funzioni -- ma adesso la differenza
# fra le due si misura in un secondo, invece che aspettando il momento giusto.
#
# **La 2.1.260 E' STATA VERIFICATA il 07/09/2026**, add-on sulla 3.22.1:
# `GET /api/health` ha risposto `ponte.cli: "2.1.260"` (con
# `apiKeySource: "none"`). La riga «resta da fare» qui sopra e' quindi saldata:
# e' la seconda volta di fila che il pin viene letto dentro il container invece
# che sperato.
#
# 7 settembre 2026 — alzata da 2.1.260 a 2.1.263 (due uscite: 261 e 263; la
# 262 non e' mai stata pubblicata). Il cancello l'aveva segnalata durante il
# rilascio della 3.22.0, e per la regola del proprietario -- «se la CLI aumenta
# di una versione minima possiamo includerlo nell'aggiornamento; se il cancello
# lo segnala, nel prossimo lo aggiorniamo» -- il salto e' stato tenuto fuori da
# quel pacchetto ed entra qui, deciso PRIMA che la suite girasse.
#
# Resta da fare per la 2.1.263, e vale la stessa riga: dopo il rilascio, un
# turno e una GET.
#
# 9 settembre 2026 — alzata da 2.1.263 a 2.1.266 (due uscite: 265 e 266; la
# 264 non e' mai stata pubblicata). Il cancello l'aveva segnalata due volte --
# durante il rilascio della 3.23.2 e al push successivo -- e per la regola del
# proprietario il salto entra nel rilascio in preparazione (la 3.23.4),
# deciso PRIMA che la suite girasse.
#
# **La 2.1.263 E' STATA VISTA, e la nota qui sopra e' saldata.** L'annotazione
# precedente diceva «non e' mai stata VISTA girare in questo container»: era
# vera quando fu scritta e ha smesso di esserlo il **09/09/2026 alle 18:02**,
# quando `GET /api/health` sull'add-on 3.23.2 ha risposto
# `ponte.cli: "2.1.263"` (con `apiKeySource: "none"`, cioe' abbonamento).
# Riletta il 10/09/2026: il passo 4 non e' piu' in sospeso da due salti, ne
# resta in sospeso uno solo.
#
# 10 settembre 2026 — alzata da 2.1.266 a 2.1.267 (un'uscita sola). Il cancello
# l'aveva segnalata durante il rilascio della 3.24.0, che e' uscita con
# `HIRIS_COMPONENTI_OK=1`; il proprietario ha poi deciso di alzarla **subito**,
# dentro la 3.24.1, e non di rimandarla ancora. Decisa PRIMA che la suite
# girasse, come chiede la regola.
#
# **La 2.1.267 E' STATA VERIFICATA il 10/09/2026 alle 20:21**, add-on sulla
# 3.24.1: `GET /api/health` ha risposto `ponte.cli: "2.1.267"` (con
# `apiKeySource: "none"`, cioe' abbonamento). Il passo 4 e' saldato **lo stesso
# giorno** in cui il pin e' salito -- non «al prossimo giro», che e' il modo in
# cui questa nota e' rimasta in sospeso per due salti di fila.
#
# Se la 2.1.267 desse problemi si torna alla **2.1.263**: e' l'ultima versione
# PRECEDENTE di cui esista una lettura vera dentro questo container
# (`ponte.cli` il 09/09/2026), ed e' uscita con la 3.23.0. La 2.1.266 non e'
# mai stata confermata -- e' stata scavalcata prima di girare -- e un ripiego
# che non si e' mai visto funzionare non e' un ripiego.
#
# 11 settembre 2026 — alzata da 2.1.267 a **2.1.268** (un'uscita sola), col
# rilascio della 3.26.0, come chiede la regola: il cancello ha parlato durante
# questa fetta e il pin sale col rilascio in cui ha parlato, non al giro dopo.
#
# **La 2.1.268 E' STATA VERIFICATA l'11/09/2026 alle 11:03**, add-on sulla
# 3.26.0: `GET /api/health` ha risposto `ponte.cli: "2.1.268"` (con
# `apiKeySource: "none"`, cioe' abbonamento), dopo un turno di chat. Il passo 4
# e' saldato **il giorno dopo** il rilascio, alla prima verifica dal vivo della
# 3.26.0 -- non «al prossimo giro», che e' il modo in cui questa nota e'
# rimasta in sospeso per due salti di fila.
#
# Se la 2.1.268 desse problemi il ripiego e' la **2.1.267**, che e' stata letta
# davvero dentro questo container il 10/09/2026 alle 20:21.
#
# 12 settembre 2026 — alzata da 2.1.268 a **2.1.269** (un'uscita sola), col
# rilascio della 3.29.0: il cancello dei componenti ha parlato durante la fetta
# delle operazioni e il pin sale col rilascio in cui ha parlato, non al giro
# dopo.
#
# **Il passo 4 di questa nota e' APERTO**: la 2.1.269 non e' ancora stata letta
# dentro il container. Si salda alla prima verifica dal vivo della 3.29.0,
# leggendo `ponte.cli` da `GET /api/health` dopo un turno di chat. Finche' quel
# numero non e' stato letto davvero, questa riga dice «pin alzato», non
# «versione verificata»: sono due fatti diversi, e confonderli e' come questa
# nota e' rimasta in sospeso per due salti di fila.
#
# Se la 2.1.269 desse problemi il ripiego e' la **2.1.268**, verificata
# l'11/09/2026 alle 11:03 (vedi sopra).
#
# 13 settembre 2026 — alzata da 2.1.269 a **2.1.270**, col rilascio della
# 3.30.0: il cancello dei componenti ha parlato di nuovo, e il pin sale col
# rilascio in cui parla.
#
# **Due pin di fila non verificati, e va detto invece che lasciato intuire.**
# La 2.1.269 e' uscita con la 3.29.0 di ieri e **non e' mai stata letta dentro
# il container**: la 3.29.0 e' stata pushata ma l'add-on non e' stato ancora
# aggiornato. Quindi il ripiego di oggi **non e' la 2.1.269** -- una versione
# mai vista girare non e' un ripiego -- ma la **2.1.268**, che e' l'ultima con
# una lettura vera di `ponte.cli` da `GET /api/health` (11/09/2026, 11:03).
#
# Il passo 4 resta APERTO per tutte e due: si salda alla prima verifica dal
# vivo della 3.30.0, leggendo `ponte.cli` dopo un turno di chat. Finche' quel
# numero non e' stato letto, queste righe dicono «pin alzato», non «versione
# verificata»: sono due fatti diversi.
#
# **14 settembre 2026 — il passo 4 e' SALDATO**: `ponte.cli` letto da
# `GET /api/health` sulla casa vera, **2.1.270**. Il debito di due pin non
# verificati e' chiuso, e da qui il ripiego torna a essere l'ultima versione
# davvero letta girare.
#
# 15 settembre 2026 — alzata da 2.1.270 a **2.1.272**, col rilascio della
# 3.46.0. Il cancello ne aveva parlato durante la 3.45.0, che parlava d'altro:
# **il pin sale nel rilascio successivo a quello in cui il cancello parla**, e
# questo e' quello. Ripiego: la **2.1.270**, l'ultima letta dentro il
# container. Il passo 4 torna APERTO per la 2.1.272 e si salda al primo turno
# di chat dopo l'aggiornamento -- a add-on appena riavviato `ponte` e' `null`,
# perche' quel numero nasce da un turno, non dall'avvio.
#
# 18 settembre 2026 — alzata da 2.1.272 a **2.1.276**, col rilascio della
# 3.49.0, **per decisione esplicita del proprietario**. E' un'eccezione alla
# regola della riga sopra: il cancello ha parlato durante la 3.48.x, e la
# regola avrebbe mandato il pin al rilascio dopo questo. Il proprietario ha
# chiesto di aggiornarlo adesso, e questa riga registra chi l'ha deciso invece
# di far sembrare che la regola dicesse cosi'. Ripiego: la **2.1.272**, il pin
# che questa riga sostituisce (la **2.1.270** resta l'ultima davvero letta
# dentro il container). Il passo 4 e' APERTO per la 2.1.276 e si salda al primo
# turno di chat dopo l'aggiornamento.
# **Un percorso FISSO e una prova** (reperto D-4, 22/09/2026).
#
# **`--ignore-scripts` NON si puo' usare qui, ed e' misurato.** La 3.61.0 lo
# aveva aggiunto: la costruzione e' fallita con
#
#     Error: claude native binary not installed.
#
# `@anthropic-ai/claude-code` **ha bisogno** del proprio script di
# post-installazione, che mette a posto il binario nativo. Il costo di vietarlo
# non era zero: era la CLI che non esiste. Resta su `npm ci` nel CI, dove i
# pacchetti sono altri e dove funziona.
#
# **Il `--version` qui sotto l'ha preso al momento della costruzione**, che e'
# il punto per cui esiste: non e' uscito niente di rotto verso nessuno. La
# stessa rete che al reperto A-2 era mancata.
#
# Il COLLEGAMENTO: fino a oggi il sottoprocesso si invocava come `claude` e
# chi lo esegue lo cercava in `PATH`, che non e' una cosa che questo
# prodotto controlla. Adesso c'e' un percorso nostro, accanto al prodotto.
#
# E il `--version` nella STESSA istruzione: spegnere gli script di
# post-installazione e' una cosa che nessuna suite puo' provare. Se
# rompesse la CLI, a rompersi qui e' la COSTRUZIONE DELL'IMMAGINE, e non
# esce niente verso nessuno -- e' la rete che il 22/09 e' mancata al
# reperto A-2, dove una verifica non provabile e' arrivata in produzione.
RUN apk add --no-cache nodejs npm libgcc libstdc++ ripgrep \
    && npm install -g @anthropic-ai/claude-code@2.1.358 \
    && npm cache clean --force \
    && mkdir -p /usr/lib/hiris \
    && ln -sf "$(command -v claude)" /usr/lib/hiris/claude \
    && /usr/lib/hiris/claude --version
ENV USE_BUILTIN_RIPGREP=0

# Copy application source, manifest, and entrypoint
COPY app/ /usr/lib/hiris/app/
COPY config.yaml /usr/lib/hiris/config.yaml
COPY run.sh /usr/lib/hiris/run.sh
RUN chmod +x /usr/lib/hiris/run.sh && \
    find /usr/lib/hiris -name __pycache__ -type d -exec rm -rf {} + 2>/dev/null || true

# Internal port — accessed only via HA Supervisor Ingress
EXPOSE 8099

WORKDIR /usr/lib/hiris
CMD ["/usr/lib/hiris/run.sh"]
