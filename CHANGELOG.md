# HIRIS — Changelog

## [3.83.2] — HIRIS si avvia anche con le librerie nuove (2026-12-29)

### Perché

L'add-on si costruisce in casa e prende le librerie del giorno. Dal 30/11 una di queste, `httpx2`,
rifiuta il timeout che HIRIS le passava: con OpenAI, OpenRouter o Ollama configurati, un add-on
ricostruito non si sarebbe avviato.

### Fixed

- **HIRIS si avvia anche con `httpx2` dalla 2.17.0 in poi.** Il timeout prende il tipo che la
  libreria di OpenAI dichiara. Provato con le versioni di oggi e con le più vecchie ammesse.
- **Il collegamento con Home Assistant si chiude sempre quando glielo si chiede.** Su Python 3.11 una
  chiusura arrivata insieme a una risposta andava persa, e le prove restavano appese per sei ore.
  L'add-on in casa usa Python 3.13, dove il difetto non si presenta.

### Changed

- **La CLI del ponte passa dalla 2.1.316 alla 2.1.358.** Provata con il modello vero: strumenti,
  turno semplice e risposta fermata al tetto si leggono come prima.
- **`cryptography` passa alla 51**, che verifica le firme dei canali esterni.

### Security

- `jsdom` 29, usata solo nelle prove: `npm audit` passa da tre vulnerabilità a nessuna.

## [3.83.1] — Un'integrazione spenta non resta fra le notifiche (2026-11-06)

### Perché

Nella settimana dal 25/10 al 01/11, AVE era spenta e la notifica «integrazioni ferme» è stata
scritta o ritirata 59 volte. Quando la chiudevi a mano, tornava a ogni riscrittura.

### Fixed

- **Un'integrazione spenta da una persona si dice una volta sola, con la push agli amministratori.**
  La notifica persistente in Home Assistant tiene solo le integrazioni in errore. Spegnere
  un'integrazione è una scelta di qualcuno, e Home Assistant la mostra già nella sua pagina delle
  integrazioni. La push resta, perché chi la riceve può non essere chi l'ha spenta.
- **La push di un'integrazione spenta non rimanda più alla notifica.** Prima, se la notifica
  c'era già per un'altra integrazione in errore, la push diceva «Lo trovi anche fra le notifiche di
  Home Assistant» anche per quella spenta, che lì non compare.

## [3.83.0] — Il Brain si legge, e ognuno ha la sua parte di HIRIS (2026-11-01)

### Perché

La pagina dell'osservatore diceva molto e si capiva poco: adesso si chiama Brain e si legge. Le
persone che usano HIRIS senza amministrarlo prima vedevano troppo, oppure niente. Adesso ognuno ha
i suoi ricordi e i suoi limiti, e i nomi delle persone non arrivano più ai modelli.

### Added

- **La pagina Brain.** Prende il posto della pagina dell'osservatore, sulla rotta `#/brain`; i vecchi
  indirizzi (`#/osservatore`, `#/watcher`) portano lì. Le schede sono quattro, e la quarta si chiama
  «Come lavoro». Sotto il titolo c'è scritto «Non tocca la casa senza il tuo sì.»
  - **Il giorno.** Le misure che non si sono potute calcolare si raggruppano per causa, e i nomi
    stanno dietro «Dettaglio».
  - **Cosa fare.** La domanda («Perché l'ho guardata») e la risposta («Si spiega con», oppure
    «Non so ancora spiegarlo») hanno una riga ciascuna, e il resto sta dietro «Tutta la
    spiegazione». Accanto ci sono lo stato di adesso, con l'ora in cui è stato letto, e la novità.
  - **Come lavoro.** Ogni tentativo dice quante decisioni ha preso, su quante entità e da quale
    porta.
  - **Sapere.** «Da sapere subito» si corregge dalla pagina: sì, no, o un elenco di stati.
- **Ognuno legge i suoi ricordi.** Chi non amministra vede e usa solo ciò che ha detto lui: nella
  chat, nelle promesse e nella pagina Memoria. Un giro del Brain li legge tutti, e un turno che non
  dice chi è non ne legge nessuno.
- **La Memoria nella barra della chat**, per tutti, dopo gli Impegni. Chi non amministra la trova
  col titolo «I tuoi ricordi», chi amministra con «Ciò che le persone hanno detto a HIRIS».
- **Un tetto di turni al giorno per chi non amministra**, nelle Impostazioni della chat. Di fabbrica
  vale 0, cioè spento. Quando si raggiunge, la chat lo dice, e una promessa che deve chiedere si
  ferma spiegando perché. I turni delle promesse contano per chi le ha chieste.
- **Lo storico dice quando un termostato lavora.** Un termostato in `auto` non cambia stato per tutto il giorno, e lo storico che HIRIS chiedeva a Home Assistant lasciava fuori gli attributi: il 01/11 la chat ha risposto «non posso confermarlo» mentre il dato era in Home Assistant. Adesso, per i termostati, lo storico degli stati legge anche `hvac_action` e porta accanto l'`attivita`: quante accensioni, quanti minuti, e i periodi più recenti. Un termostato che non espone l'azione lo dice, invece di risultare spento. Sono i conti del comando del termostato: non dicono la caldaia.

### Changed

- **Chi non amministra comanda solo i servizi che hanno un bersaglio**, più le notifiche. Home
  Assistant non dice da nessuna parte quali servizi riserva agli amministratori, e HIRIS lo chiama
  col proprio token di amministratore. Per questo vale una regola: un servizio passa solo se la sua
  definizione dichiara un `target`. La stessa regola vale per la chiamata di una promessa «fai».
  Misurato sul sorgente il 30/10/2026: nel nucleo di Home Assistant 2026.10.4 nessun servizio
  riservato dichiara un `target`. In Spook v5.11.1 se ne chiudono 14 dei 17 che prima passavano;
  i 3 con `target` restano, e sono scritti nel BACKLOG.
- **I nomi delle persone escono coperti, ovunque compaiano.** Prima l'osservatore li copriva solo
  nelle righe delle presenze, e le ricette non li coprivano per niente. Adesso osservatore, ricette
  e analista coprono la domanda intera con la stessa maschera, e la risposta torna agli id veri
  prima di ogni controllo.
- **Le pagine si aprono già con i permessi giusti.** Cosa una persona può configurare o costruire
  lo dice il server nella pagina stessa. Prima il browser lo ricordava da una volta all'altra, una
  volta per browser e non per persona, e la pagina di configurazione si rimontava in ritardo.
- **Le risposte degli strumenti della chat dicono come si leggono.** La legenda accompagna solo le
  chiavi che compaiono davvero, ed è la stessa per la chat e per i giri del Brain. Le regole di
  `execute` stanno in un posto solo; prima due copie si contraddicevano sul caso «niente è
  cambiato».
- **Il nucleo della casa è più corto.** Esce «Cosa si può chiedere alle cose di casa», perché le
  capacità le dà già la ricerca nel dettaglio. Le pseudo-aree dicono il loro totale e come
  chiederle.
- Le frasi delle ricette hanno gli accenti veri. I pulsanti della pagina Brain, sul telefono, sono
  grandi 44 px.

### Removed

- **La pulizia totale.** Escono l'opzione `pulizia_totale` della pagina dell'add-on e il codice che
  la faceva. La pulizia in casa è stata fatta il 28/10/2026.

### Componenti

- CLI del ponte **2.1.316** (dalla 2.1.308), per scelta di Paolo del 01/11/2026.
  - Letto il CHANGELOG ufficiale dalla 2.1.309 alla 2.1.316 (la 2.1.313 non è uscita). Nessuna voce cambia l'evento `system/init`, `--mcp-config` come lo passa il ponte o la ripresa al tetto.
  - Dalla 2.1.314, `claude -p` che non riesce a partire esce con 1 e dice l'errore, invece di uscire con 0 senza niente.
  - Dalla 2.1.311, `stream-json` scrive alcuni caratteri di controllo come `\uXXXX`: per chi legge il JSON i valori non cambiano.
  - Misurata sui finti nella nuvola il 01/11/2026, accanto alla 2.1.308: stesso server `hiris` connesso con dodici strumenti, la stessa richiesta al modello a parte il blocco dell'ambiente, la stessa ripresa al tetto letta dal ponte. La prova col modello vero si fa dal PC dopo il rilascio.

### Da sapere

- La cartella `/data/accantonati-2026-10-23/` con le copie **resta**. HIRIS non la cancella finché
  non decidi tu.
- Il tetto di turni è spento finché non gli dai un numero.

### Per chi sviluppa

- Le parole del ripiego dal ponte alla catena («manca il token», «scadenza», «tetto giornaliero»)
  sono scritte una volta sola. Una prova verifica che ogni chiave di `_DOWNGRADE_REASONS` compaia
  come letterale una volta sola nel prodotto.
- Un cancello verifica che nessuna frase del contesto fisso stia in due posti.
- L'avviso sul vocabolario delle classi passa a `verifica_componenti.py`, che al rilascio legge la
  versione della casa e avvisa senza bloccare.

## [3.82.0] — Una pulizia per ripartire, e risposte più giuste sulla casa (2026-10-25)

### Perché

Il Brain nuovo deve partire da archivi vuoti. Quelli vecchi però non si raggiungono dal PC: stanno in `/data` dell'add-on. Per questo la pulizia la fa HIRIS, una volta sola, quando gliela chiedi.

La batteria di domande di prima ha mostrato anche quattro modi in cui la chat sbagliava sulla casa. Questa versione corregge quelli che toccano il prodotto.

### Added

- **La pulizia totale, una volta, con l'opzione `pulizia_totale`.** Nella pagina dell'add-on, alla voce «Avanzate · pulizia totale (una volta)», è spenta di fabbrica.
  - Se la accendi e riavvii, HIRIS lavora prima di aprire qualunque archivio. Copia osservazioni, sapere, chat e ricordi (`osservazioni.db`, `sapere.db`, `chat_history.db`, `memoria.db`, con il loro diario) in `/data/accantonati-2026-10-23/`, poi verifica ogni copia: integrità e righe per tabella. Toglie gli originali solo se tutte le copie tornano, e riparte con quegli archivi vuoti.
  - Se una copia non torna, HIRIS non tocca niente e lo scrive nel registro.
  - Lo fa una volta sola. `MANIFESTO.json`, nella cartella, impedisce che si ripeta agli avvii dopo.
  - Se la pulizia si ferma a metà, la completa al prossimo avvio con l'opzione accesa. Se nel frattempo un archivio ha ricevuto dati, non toglie niente e lo scrive nel registro.
- **Le automazioni e gli script dicono cosa fanno.** Quando la chat li cerca, accanto al nome trova la `descrizione` scritta in Home Assistant. Se la descrizione manca, trova un `riassunto` degli inneschi e dei passi, letto dalla configurazione stessa (compresi gli inneschi annidati).
- **Dopo un riavvio di Home Assistant, l'ora del riavvio.** Un'entità ricaricata al riavvio ha come «ultimo cambio» l'ora del riavvio, e la chat la scambiava per l'inizio di un guasto. Adesso, quando l'ultimo cambio cade dopo il riavvio, la risposta porta accanto `riavvio_home_assistant`, con la nota che l'inizio vero va chiesto allo storico. Se l'add-on non ha visto il riavvio, l'ora la prende da `sensor.uptime`.
- **Le osservazioni dell'analista nominano le entità di cui parlano.** Ogni osservazione porta i suoi `soggetti`, gli entity_id che la frase riguarda. Se un soggetto manca o non esiste nella casa, la risposta dell'analista si rifiuta.
- **Le analisi arrivano con il loro giorno e con lo stato di adesso.** Ogni analisi porta il `giorno` in cui è stata scritta, e ogni osservazione, accanto ai suoi soggetti, il loro stato di `adesso`: la chat vede insieme cosa fu detto e cosa è oggi.

### Changed

- `avvio_home_assistant` esce dalla vista di un'integrazione. L'ora del riavvio adesso ha un posto solo, `riavvio_home_assistant`.

### Da sapere

- **Prima di accendere `pulizia_totale` fai il backup dell'add-on.** La copia in `/data/accantonati-2026-10-23/` resta dopo la pulizia, e HIRIS non la cancella.
- Dopo la pulizia la chat riparte senza conversazioni passate e senza ricordi, e il Brain riparte senza osservazioni né sapere.
- L'opzione `pulizia_totale` e il codice che la fa esistono solo in questa versione: escono con la prossima.

### Per chi sviluppa

- Il cancello dei doppioni non ammette più un elenco di noti: escono `--noti` e `scripts/doppioni_noti.json`.
- Il pre-push non chiede più di guardare i componenti quando il commit di versione è già su `master`.
- `release.py` scrive la versione vera nei titoli del BACKLOG delle voci uscite.
- La batteria delle misure ha `--domande-isolate`, che apre una conversazione nuova per ogni domanda. I criteri che cambiano con la casa ora si misurano al momento.

## [3.81.0] — Gli avvisi restano anche in Home Assistant (2026-10-22)

### Perché

Le push agli amministratori, quelle sulle integrazioni ferme e sulle proposte importanti, hanno un limite. Quando la tocchi, apre Home Assistant e sparisce, e il testo non si ritrova più.

### Added

- **Gli avvisi agli amministratori restano anche fra le notifiche di Home Assistant.** Accanto alla push c'è una notifica persistente, che dice com'è la casa adesso:
  - **Integrazioni ferme.** C'è una notifica sola, con una riga per ogni integrazione ferma da almeno due giri. Si riscrive quando l'elenco cambia, e si toglie quando l'ultima integrazione torna a funzionare. C'è anche se la push non è arrivata a nessun telefono.
  - **Proposte importanti.** C'è una notifica per ogni proposta in attesa. Si toglie entro un'ora dalla decisione o dalla scadenza.
  - La push finisce con «Lo trovi anche fra le notifiche di Home Assistant.», ma solo se la notifica c'è davvero.
  - **Una notifica chiusa a mano resta chiusa** finché il suo testo non cambia: se l'elenco delle integrazioni ferme cambia, la notifica torna con il testo nuovo.

  HIRIS chiede a Home Assistant, a ogni giro, quali notifiche sta mostrando. Dopo un riavvio di Home Assistant le notifiche tornano da sole. HIRIS tocca solo le notifiche sue: quelle di Home Assistant e delle integrazioni restano come sono.

### Componenti

- CLI del ponte **2.1.308** (dalla 2.1.306), per scelta di Paolo del 22/10/2026.
  - Letto il CHANGELOG ufficiale della 2.1.307 e della 2.1.308. Nessuna voce cambia `stream-json`, `system/init`, `--mcp-config` o la ripresa al tetto.
  - Dalla 2.1.307, una chiamata a uno strumento di HIRIS non si ripete più quando la connessione si chiude a metà: la CLI riprova solo gli strumenti dichiarati di sola lettura o idempotenti, e HIRIS non ne dichiara nessuno.
  - Misurato nella nuvola con l'argv di produzione e un'API finta, sulla 2.1.306 e sulla 2.1.308. Gli strumenti e il prompt sono gli stessi, e la ripresa al tetto arriva nella stessa forma: il turno esce «troncato» anche sulla 2.1.308.
- Libreria `anthropic` **2.1.0** (dalla 1.x; pavimento 2.1.0, tetto sotto la 3.0.0), per scelta di Paolo del 22/10/2026.
  - Lette le note di migrazione ufficiali della versione 2026-10-21 dell'API. Nessuna delle cose che toglie è usata da HIRIS: niente `temperature`, `top_p` o `top_k`, niente documenti nei messaggi dell'assistente, niente citazioni nei messaggi dell'utente. Il codice non cambia, cambiano solo il requisito e due commenti.
  - La catena manda ora `anthropic-version: 2026-10-21` e la chiave in `Authorization: Bearer`. Tempo, ritentativi e campi dei consumi, cache compresa, restano gli stessi.
  - Misurato nella nuvola con un'API finta: la risposta normale, il tetto («troncato»), un 429 seguito da una risposta buona (due richieste) e un 529 ostinato (tre richieste, poi l'avviso di errore temporaneo). Con l'API vera di Claude non è stato provato: manca il credito.

### Da sapere

- Le notifiche persistenti di Home Assistant le vede ogni utente di Home Assistant, non solo gli amministratori.
- HIRIS ricorda le notifiche chiuse a mano solo finché l'add-on è acceso: dopo un riavvio dell'add-on, una notifica chiusa a mano ricompare una volta.
- Al primo giro dopo l'aggiornamento compare la notifica delle integrazioni ferme, se in quel momento ce n'è qualcuna.

## [3.80.0] — Le integrazioni ferme si dicono, la ripresa al tetto si vede: la chiusura vera dello sprint (2026-10-20)

### Perché

Lo sprint «Una fonte sola di verità» si chiudeva con tre cose aperte:
- un'integrazione con 61 dispositivi era stata spenta, e nessuno lo diceva;
- sul ponte, un turno fermato dal tetto di token risultava «riuscito», con in mano solo l'ultimo pezzo della risposta;
- un rifiuto 403 del provider si raccontava con una causa che il provider non aveva dato.

Questa versione le chiude.

### Added

- **Le integrazioni ferme si dicono una volta.** Un'integrazione può fermarsi perché spenta o perché in errore. Se resta ferma per due giri di fila, parte una push agli amministratori. La push dice:
  - quale integrazione è ferma e perché: «è stata spenta», oppure «è in errore» con lo stato;
  - quanti dispositivi restano senza;
  - in quali stanze stanno.

  Quando l'integrazione torna, arriva una riga. La prima volta, le integrazioni già ferme arrivano in una push sola. Ciò che è già stato detto resta in memoria, quindi un riavvio non lo ripete. Se la push non arriva a nessun telefono, si riprova al giro dopo. Le integrazioni che hai scelto di ignorare restano fuori.
- **La chat dice anche le integrazioni spente**, non solo quelle rotte. Anche aprendo un'integrazione si vede perché è ferma.

### Fixed

- **Sul ponte, un turno fermato dal tetto di token esce «troncato».** Prima risultava «riuscito», con in mano solo l'ultimo pezzo della risposta. Ora:
  - in chat compare l'avviso di troncatura;
  - gli attori (osservatore, ricette, analista, proponente) non leggono una risposta spezzata;
  - il freno conta il turno.

  Misurato sulla CLI 2.1.300.
- **Un rifiuto 403 cita il provider** (per esempio «Key limit exceeded») invece di dire «la chiave non è accettata»: OpenRouter usa il 403 anche per la chiave oltre il suo tetto di spesa.
- **I lavori periodici hanno di nuovo il loro nome** nel registro dell'add-on. Dalla 3.79.0 comparivano tutti come «partial».

### Componenti

- CLI del ponte **2.1.306** (dalla 2.1.300), per scelta di Paolo del 20 e del 21/10/2026.
  - Letto il CHANGELOG ufficiale dalla 2.1.301 alla 2.1.306: nessuna voce cambia `stream-json`, `system/init`, `--mcp-config` o la ripresa al tetto. La ricerca degli strumenti accesa dietro un indirizzo dell'API diverso non tocca il ponte, che non lo imposta.
  - Misurato nella nuvola con l'argv di produzione e un'API finta, sulla 2.1.304 e sulla 2.1.306: stessi strumenti e stesso prompt, e la ripresa al tetto arriva nella stessa forma, quindi il turno esce «troncato» anche sulla 2.1.306.

### Da sapere

- Al primo giro dopo l'aggiornamento, l'osservatore apre una condizione per ogni integrazione spenta: oggi sono due.
- La prima push riassuntiva, con i conti di oggi, avrà tre voci: due integrazioni spente e una in `setup_retry`.
- Nasce la tabella `integration_notice` in `mind.db`. Non serve nessuna migrazione.

## [3.79.1] — `server.py` spezzato, una fonte sola fino in fondo: la Chiusura di «Una fonte sola di verità», rilascio 2 (2026-10-15)

### Perché

Il rilascio 1 ha portato i cambi di comportamento della Chiusura. Questo porta il resto:
- `server.py` registrava le rotte, ma ospitava anche i giri del cervello, l'avvio, la consegna e
  il governo del ponte, in più di quattromila righe. Ora registra e avvia, e basta;
- le ultime voci del registro dei doppioni sono chiuse;
- i documenti descrivono il codice che c'è.

Con questa versione lo sprint «Una fonte sola di verità» è chiuso: nel registro non resta nessuna
voce aperta.

### Cosa cambia per chi usa HIRIS

- **Aprire la chat, l'elenco delle conversazioni o gli impegni non scrive più niente.**
  L'assegnazione al proprietario delle chat di prima della divisione la fa la chat una volta,
  all'apertura, con una richiesta propria.
- **La pagina Costruzioni chiede al server cosa fare di ogni costruzione**, come già Impegni: le
  parole degli stati non sono più scritte nella pagina. Non cambia niente di ciò che mostra.
- **La credenziale del ponte vive il doppio del turno più lungo ammesso**, così un turno lungo non
  resta senza credenziale a metà.
- **I resoconti del giorno portano l'ora in cui sono stati chiesti**, non quella del disco: il
  recupero e la riparazione d'avvio scrivono l'istante giusto.
- **La riparazione d'avvio in `/api/health`** apre con `stato` e `perche`, come il ponte e
  l'istantanea.
- **L'indirizzo di OpenAI** si legge dalla tabella dei provider, come per gli altri.

### Componenti

- CLI del ponte **2.1.300** (dalla 2.1.296), per scelta di Paolo del 15/10/2026.
  - Letto il CHANGELOG ufficiale fino alla 2.1.299: nessuna voce cambia `-p`, `stream-json`,
    `system/init`, `--tools` o `--mcp-config`. Misurato nella nuvola con l'argv di produzione.
  - La 2.1.300 scrive nei transcript il prompt di sistema di ogni richiesta: i transcript del
    ponte crescono (misurato un turno da 72.620 a 113.933 byte). Si prende sapendolo.

### Da sapere

- **Il proponente resta fermo.**
- **`server.py` registra e avvia, e basta.** I giri del cervello, i resoconti, i giri della casa e
  delle condizioni sono usciti:
  - in `mind/`;
  - in `home_space/rounds.py`;
  - in `startup.py`.

  Il governo del ponte sta in `agent/bridge_governor.py`, la consegna in `reasoning/consegna.py`.
  Le chiavi dell'app sono `web.AppKey`, dichiarate da chi possiede il valore, e i valori che
  cambiano dopo l'avvio stanno in un `LiveValue`. La fotografia delle porte è rimasta identica a
  ogni passo dello spostamento.
- **Il fuso della casa si legge in un posto solo**, e «oggi/ieri» li risolve sempre
  `historian.resolve_day`.
- **Le prove passano anche sul PC di sviluppo (Windows) e con qualunque fuso della macchina.**
  Erano rosse sul PC ma non nella nuvola: tre per le barre dei percorsi e il fuso, sei per
  «oggi» letto in due istanti diversi. Ora prova e codice leggono lo stesso istante
  (`tests/_oggi_fermo.py`). Il prodotto non cambia.
- **I documenti** (`CLAUDE.md`, `README.md`, BACKLOG, la spec) descrivono il codice che c'è. Le
  rotte del README si confrontano con il router avviato.

## [3.79.0] — L'ora della casa, una chat sola su catena e ponte, la terza porta finita: la Chiusura di «Una fonte sola di verità», rilascio 1 (2026-10-14)

### Perché

Lo sprint «Una fonte sola di verità» ha lasciato nel registro più di cento voci fatte a metà o mai
chiuse. Questo rilascio porta quasi tutte quelle che cambiano il comportamento. Le pagine
scrivevano le ore col fuso del dispositivo, e la stessa ora poteva uscire in cinque forme. La chat
si componeva in due modi diversi sulla catena e sul ponte. La voce di menu e la card parlavano con
Home Assistant per conto proprio, fuori dalle tre porte. Ora ogni fatto ha una casa sola. Lo
spezzettamento di `server.py` e i documenti arrivano nel rilascio 2.

### Cosa cambia per chi usa HIRIS

**L'ora è quella della casa**

- **Le ore e le date di tutte le pagine sono quelle della casa**, non del dispositivo da cui le
  guardi. Se il dispositivo è in un altro fuso, sotto il titolo compare «Gli orari sono quelli
  della casa (Europe/Rome), non del tuo dispositivo.».
- **Una forma sola per gli istanti**: «oggi alle 14:30», «ieri alle 14:30», «12/10, 14:30»,
  «12/10/2025, 14:30». La virgola è l'unico separatore fra giorno e ora (prima «12/10 14:30» e
  simili).
- **Osservatore**: gli intervalli si leggono «ieri alle 03:12 → 03:19» (prima «dalle … alle …»),
  l'ultima prova «l'ultima: …», e «Letto alle» è l'ora della casa. Negli elenchi dei tentativi
  non compare più «… fa». «Ieri» e «oggi» del selettore li decide la casa.
- **Chat**: l'ora delle bolle e «oggi/ieri» della barra delle conversazioni sono quelli della casa,
  anche per una risposta appena arrivata. Il saluto resta sull'ora del tuo dispositivo.

**La chat**

- **Un compositore solo per catena e ponte**: la stessa domanda arriva al modello con lo stesso
  contesto sulle due strade, e l'ora del turno sta in coda al messaggio invece che nel nucleo.
- **Dopo uno strumento che scrive, la chat non passa al modello successivo**: si ferma con una
  frase, invece di rischiare di ripetere la scrittura.
- **Gli errori della chat sono in italiano**, compreso «Il messaggio è troppo lungo: al massimo
  4000 caratteri.».
- **Il conto dei turni lo dà il server**, lo stesso del tetto della conversazione.
- **Dopo un guasto la cronologia segue una regola sola**: la domanda resta, la risposta solo se
  c'è.
- **Il nucleo guasto si dichiara con una frase sola** in chat, nelle promesse e su
  `GET /api/briefing`, che prima rispondeva 500.
- **Un valore infinito nelle impostazioni della chat non ferma più l'avvio.**

**Il ponte**

- **Il ponte non offre al modello gli strumenti della CLI**: solo i dodici di HIRIS. La richiesta
  si accorcia; quanto, lo dice la batteria dopo il rilascio.
- **Quando la CLI fallisce, il log dice perché**: la riga porta l'esito vero del turno invece
  dell'inizio della risposta.
- **Una consegna normale non scrive più avvisi nel log.**

**Le pagine**

- **Impegni** chiede al server se una promessa si può disdire, e dichiara quante righe mostra.
  Anche **Costruzioni** lo dichiara.
- **La domanda del risveglio di una promessa** dice «Quando me l'hai chiesto (istante), Nome (id)
  era …», con il nome dell'entità e l'istante della misura.
- **Il sapere** porta il nome del dispositivo su ogni riga.
- **L'albero della casa**: i segni di ciò che sta «fuori» li manda il server.
- **Cancellare un ricordo che non esiste** risponde «non trovato» invece di un errore.
- **Le lettere accentate** sono tornate dove c'erano apostrofi.
- **La pagina delle proposte** si chiama «Proposte» ovunque.
- **Il gruppo «Accendibile» esce**: era un giudizio scritto a mano, non qualcosa che Home Assistant
  dichiara.
- **I nomi delle integrazioni** vengono dal loro manifesto, e **i calendari** dallo specchio
  della casa.

**Scrivere su Home Assistant**

- **La voce di menu e la card passano dalla terza porta** (`action/installation.py`) e dal client
  di Home Assistant: nessun'altra parte dell'add-on apre più connessioni proprie. Dopo la
  disinstallazione della card resta un segno in `/data`, così non si ritenta a ogni avvio.
- **Un ripristino chiesto dalla chat si rifiuta** con la sua ragione: rimettere una configurazione
  vecchia è un gesto tuo.
- **La descrizione della porta dell'add-on dice la verità**: HTTP in chiaro sulla rete di casa, e
  fuori dall'ingress risponde solo un servizio accoppiato che firma ogni richiesta.

**Gli archivi e gli attori**

- **Una riga guasta in un archivio non ferma più l'elenco**: si salta e si dice una volta nel log.
- **L'osservatore descrive bene la storia di Home Assistant**: il dettaglio si tiene per i giorni
  della sua pulizia, le statistiche orarie restano.
- **Lo storico si legge un pezzo alla volta**: il primo che fallisce ferma gli altri.

### Componenti

- CLI del ponte **2.1.296**.
- `ruff` fino a `<0.18.0`.

### Da sapere

- **Il proponente resta fermo**, come nella 3.78.0.
- **`GET /api/usage` non porta più `timezone`**: il fuso sta in `orologio.fuso`, che ora
  accompagna ogni risposta con un istante.
- **`POST /api/chat` non porta più `debug` né `thinking_blocks`**: nessuna pagina li leggeva.
- **Ogni lettura apre la sua connessione WebSocket**, ora contata (A-28, scelta di Paolo del
  14/10).
- **La pagina Modelli salva tutto insieme**: con due schede aperte vince l'ultima che salva. È
  nel BACKLOG (C-21).

## [3.78.0] — L'analista che indaga, gli archivi che seguono la casa, una resa per oggetto: la Tappa 7, la Tappa 8 e la Tappa 9 di «Una fonte sola di verita'», e gli attori, strati 3 e 4 (2026-10-13)

### Perche'

L'analista guardava la casa senza poterla interrogare, e l'attuatore era in pausa dalla 3.72.2 perche' le sue proposte non servivano. Gli archivi ricordavano entita' e dispositivi che la casa non ha piu', con parole diverse da un archivio all'altro. E la stessa entita' usciva in forme diverse dalla chat, dalla pagina della casa e dagli attori. Questo rilascio da' all'analista gli strumenti, prepara il **proponente** che prendera' il posto dell'attuatore (resta fermo finche' l'analista nuovo non e' misurato dal vivo), fa seguire la casa agli archivi e da' a ogni oggetto una resa sola.

### Cosa cambia per chi usa HIRIS

**Gli attori**

- **L'analista indaga.** Riceve un indice della casa invece di trenta colonne, legge la casa con gli strumenti della chat (senza i nomi delle persone, sostituiti da un segnaposto) e ricorda le sue analisi precedenti: «nuova» la decide il codice, e la stessa osservazione con la stessa prova non si ripete. Una risposta rifiutata si scrive, e il giro dopo la corregge.
- **Le ricette sanno sommare due misure** e calcolare al volo, e la presenza si misura dagli stati.
- **Il proponente c'e', ma resta fermo.** Prende il posto dell'attuatore: per ogni osservazione costruisce una proposta, ne scrive una da fare a mano, o dice «niente». Ogni proposta porta un livello; serrature e allarme sono sempre `alto`, lo impone il codice, e per un `alto` parte una notifica a ogni amministratore di Home Assistant, ritentata finche' arriva. **In questa versione il suo giro orario non parte**: si accende in un rilascio successivo, dopo la misura dal vivo dell'analista nuovo (piano degli attori, «uno strato per rilascio»).
- **«Rifalla»** e' un turno del proponente, e funziona anche col giro fermo perche' e' un tuo gesto: stessa porta e stesse regole, su un'osservazione sola. Sul ponte la pagina aspetta l'esito e lo mostra.
- **«Rendila automatica»** sulle proposte da fare a mano, anche questo un tuo gesto: il proponente compone un'automazione, che arriva fra le costruzioni con anteprima e conferma. Su serrature, allarme, script, scene, automazioni o servizi scritti come modello si rifiuta.
- **Togli e rimetti dallo scope** dell'osservatore, dalla sua scheda. L'analista puo' chiedere di rimettere solo entita' che la casa ha davvero.
- **La pagina dell'osservatore mostra gli esiti del proponente** sotto ogni analisi.

**Gli archivi**

- **Gli archivi seguono la casa.** Dopo ogni ricostruzione dell'anagrafe escono dallo scope le entita' che Home Assistant non conosce piu', e dal sapere le ricette dei dispositivi tolti. Non succede se la casa non e' stata letta bene, o se Home Assistant non si e' dichiarato avviato.
- **Ogni archivio dichiara per quanto tiene**, e una potatura sola alle 03:00 li pota tutti (prima erano otto, con quattro inneschi diversi). La coda del ponte si pota anche a ponte spento.
- **Le stesse parole per gli stati** di promesse, costruzioni e proposte: `in_attesa`, `disdetta` per il tuo «no», `fallita` per un guasto. La frase leggibile la manda il server, e una disdetta si legge «annullata da te».
- **Leggere non scrive piu'**: aprire le Costruzioni o i Servizi non cancella ne' cambia niente.
- **Il dato fermo si affina**: una misura istantanea (temperatura, umidita') perde solo le ore ferme, non il giorno intero. Il resoconto dice quali ore ha escluso.
- **I resoconti dicono con quali regole sono stati misurati**, e citano l'obiettivo riga per riga.
- **Un file d'impostazioni rovinato non ferma piu' l'avvio**: vale il predefinito del campo, e il registro lo dice.

**La chat e la casa**

- **Ogni oggetto della casa si descrive in un modo solo**: entita', dispositivo, area, integrazione, automazione, script e ricordo escono con gli stessi campi dalla chat, dalla pagina della casa e dagli attori.
- **`search` trova anche ricordi e integrazioni** per nome, e apre un oggetto disabilitato quando lo si nomina per id esatto. **Esce lo strumento `fetch`**: i ricordi legati a un oggetto arrivano con la sua scheda. Nella chat restano dodici strumenti.
- **Le risposte di `search` e `history` hanno un tetto**, uguale alla risposta piu' grande misurata sulla casa (39.134 e 29.376 caratteri). Sopra il tetto si toglie dettaglio e poi voci intere, mai a meta', e la risposta dice quante ne restano.
- **Gli appuntamenti escono come `dal`/`al`**, con `al` escluso; una durata e' un numero di ore.
- **L'entita' dice il suo ruolo nella dashboard Energia.**
- **La pagina della casa** mostra lo stato accanto al nome, i segni «disabilitata», «nascosta in Home Assistant» e «di servizio», l'integrazione e le etichette col nome, e il confronto con Home Assistant. Quando un registro e' caduto dice da quando vale la copia conservata.
- **Nella pagina Memoria** il nome di un'ancora e' sempre il nome vivo, e quando manca lo dice.

**Modelli, consumi, permessi**

- **La chat distingue un credito o una quota finiti da un errore temporaneo**, e cita la causa detta dal provider invece di inventarne una.
- **Le pagine Modelli e Consumi usano gli stessi nomi**, presi da una tabella sola dei provider. Il piano in abbonamento si chiama `subscription`, e le sue righe dei consumi migrano da sole.
- **Ogni rotta ha il suo gesto** (leggere, comandare, amministrare), controllato per ogni soggetto. Il log dell'add-on registra ogni rifiuto a un servizio firmato.
- **Un servizio firmato e' riconosciuto dalla sua chiave**, non dal nome: due servizi con lo stesso nome hanno due fili. Fili, promesse, costruzioni, ricordi e sapere di prima migrano all'avvio.
- **Dopo una riconnessione a Home Assistant** i cambi persi nella finestra di scollegamento entrano nel grezzo.
- **Una costruzione di cui HIRIS non sa se e' stata scritta** si mostra come `incerta` e si puo' rimettere, invece di risultare rifiutata.

### Da sapere

- **Un servizio firmato `utente` non configura piu'**: modelli, impostazioni della chat, obiettivo, azzeramento dei consumi e ricordi rispondono 403. Serve un servizio `amministratore`.
- **`supervisor_ingress_cidr` e' vuoto di fabbrica**: vuoto vuol dire «decide HIRIS», con la rete del Supervisor. Chi ha gia' scritto un valore lo tiene.
- **All'avvio HIRIS cancella i file che nessuno legge piu'** in `/data`: `agents.json`, `chatbots.json`, `casa.db` e i contatori `usage*.json` gia' importati, piu' undici file di installazioni precedenti scelti da te l'08/10. Il registro dice nome e dimensione di ognuno. `reference_frame.json` resta. Il backup dell'08/10 e' ancora in Home Assistant.
- **Escono le 9 proposte da fare a mano del vecchio attuatore** (7 in attesa, 2 rifiutate), con gli esiti che le citavano. Le misure del proponente (spec dell'attuatore §8) partono dal rilascio che lo accendera', non da questo.
- **Migrazioni degli archivi**: osservazioni, costruzioni (v7), consumi (v6), promesse. Sono idempotenti e dicono nel registro quante righe hanno spostato.
- L'autoconsumo dell'inverter resta da verificare sui numeri veri, come diceva la 3.77.0.

## [3.77.0] — Il dato fermo e la dashboard Energia: gli attori, strati 1 e 2 (2026-10-06)

### Perche'

Il resoconto della casa scriveva come vere delle misure fatte su una fonte bloccata: il 30/09
l'inverter si e' fermato per un giorno e mezzo e HIRIS ha scritto «produzione 0 kWh», con copertura
piena. E le ricette di energia indovinavano i ruoli (produzione, prelievo, batteria) dai nomi,
mentre Home Assistant li dichiara nella dashboard Energia. Questo rilascio fa vedere il blocco e
fa leggere i ruoli dove HA li dichiara.

### Cosa cambia per chi usa HIRIS

- **Il dato fermo.** Quando tutte le entita' di un dispositivo si fermano insieme mentre il resto
  della casa si muove, e a quell'ora non era mai successo nei giorni prima, le misure di quel
  tratto non si calcolano: il resoconto dice «ferma», dalle … alle …, in ora della casa, invece di
  un numero falso. Un contatore che si blocca e recupera prima di sera tiene il suo totale. Sui 30
  giorni veri della casa la regola ha preso tutti i 58 blocchi, e ne ha trovato uno che non si
  conosceva.
- **La dashboard Energia di Home Assistant entra nelle ricette.** Le ricette di energia citano i
  ruoli che la dashboard dichiara (rete, solare, batteria, stato di carica) e ricordano contro quale
  dashboard sono state scritte: se la cambi, si riscrivono. Una dashboard vuota non cambia niente.
- **Le ricette si possono leggere intere** dalla pagina del sapere: con quali entita' e quali passi
  e' scritta ognuna.

### Da sapere

- L'autoconsumo dell'inverter oggi esce piu' basso del vero (0,34–0,38 contro 0,78–0,97 nei giorni
  dal 03 al 05/10), perche' la ricetta usa un contatore che toglie l'energia mandata in batteria. Si
  corregge quando le ricette si riscrivono coi ruoli della dashboard, dopo questo aggiornamento: la
  voce resta aperta finche' non e' verificata sui numeri veri.
- La batteria non dichiara la capacita', e la casa non dichiara acqua ne' gas: queste voci restano
  fuori.

## [3.76.0] — Una resa, gli strumenti, il ponte: le Tappe 4, 5 e 6 di «Una fonte sola di verità», e la cronaca riparata (2026-10-05)

### Perche'

Dopo la casa (Tappa 3), lo sprint ha messo in ordine cio' che HIRIS restituisce: la stessa cosa
deve arrivare con la stessa forma alla pagina, al modello e alle prove (Tappa 4); gli strumenti
della chat diventano una tabella, una riga per strumento (Tappa 5); il turno verso il modello ha
una strada sola, dal ponte come dalla catena (Tappa 6). Insieme arriva il primo strato degli
attori: la cronaca dell'osservatore e le ricette smettono di raccontare cose false.

### Cosa cambia per chi usa HIRIS

- **La cronaca dell'osservatore dice il vero.** Un'entita' che Home Assistant non conosce piu'
  (disabilitata o sparita) non resta «accesa» per giorni: il suo episodio si chiude, e la voce dice
  perche'. Un episodio comincia da quando e' cominciato davvero, non dalla riga di ritorno dopo un
  buco, e un dispositivo uscito dallo scope non rientra. Sui giorni dal 30/09 al 04/10 della casa
  del proprietario, le 85 voci sbagliate misurate spariscono. Dopo l'aggiornamento HIRIS rifa' da
  se' la cronaca dei giorni passati ancora coperti dai dati grezzi, un giorno ogni cinque minuti.
- **Le ricette dicono perche' una misura non si calcola**, con una causa precisa (la fonte spenta,
  sparita, senza statistiche...), e una ricetta che non funziona si ripara nel suo stesso giro.
- **Gli orari sono nell'ora della casa**, al secondo, ovunque: nelle pagine e verso il modello.
- **Gli errori nelle pagine hanno una forma sola**, e agenda, proposte e osservatore non mostrano
  piu' un elenco vuoto quando sono guasti.
- **Il calendario rifiuta periodi oltre 365 giorni**, come gli altri strumenti di durata; l'agenda
  dichiara quante promesse non mostra.
- **Gli argomenti degli strumenti si controllano contro il loro schema**: un argomento sbagliato
  viene rifiutato con il motivo, invece di produrre una risposta sbagliata.
- **Il ponte del Piano Max**: la domanda passa su stdin e le istruzioni da un file protetto, cosi' le
  domande lunghe non si rompono piu'; la chat passa avanti agli attori nella coda; gli attori sul
  ponte usano il modello scelto; una risposta da cui uno strumento e' «scappato» ha un esito suo.
- **Riservatezza:** le persone e i tracker arrivano al modello dell'osservatore con un segnaposto,
  senza nome.
- **Da sapere all'aggiornamento:** i turni gia' in coda senza un modello vengono rifiutati una
  volta; una promessa che era in coda in quel momento si chiude come «fallita».

### Cosa cambia dentro

- La chiave d'errore segue il confine: `error` su HTTP, `errore` verso il modello.
- Un istante si legge in un posto e si scrive in una forma sola (`historian.instant_out`).
- Le utilita' del frontend scritte una volta (`static/common.js`); gli orari dello scheduler, i nomi
  delle misure e «in sospeso» li decide il server.
- Gli strumenti della chat sono una tabella; un lettore solo per le risposte JSON dei modelli.
- La coda del ponte, il filo degli archivi e il tetto del ponte hanno una casa ciascuno.
- Nuove regole del progetto: un intervallo di righe in una prova si chiede a un'ancora di testo; il
  conteggio delle prove JS si confronta col giro prima.

## [3.75.0] — La casa: un oggetto, una risposta. La Tappa 3 di «Una fonte sola di verità» (2026-10-05)

### Perche'

La stessa domanda sulla casa — come si chiama questa entita', dove sta, la si guarda o no, ha
statistiche, perche' non risponde — aveva risposte diverse a seconda di chi la faceva: la chat,
l'osservatore, le ricette, la pagina della casa. Ognuno si rifaceva la casa a modo suo dall'anagrafe,
e due copie della stessa regola potevano dire due cose diverse. Questa tappa mette la casa in un
oggetto solo, letto una volta per turno, a cui tutti chiedono.

### Cosa cambia per chi usa HIRIS

- I nomi delle entita' sono quelli che vedi in Home Assistant: spesso «dispositivo + nome»
  («Echo Cucina Announcements» invece di «Announcements»).
- Per ogni entita' HIRIS sa da dove viene il suo stato e perche' manca: spenta da te, spenta da
  Home Assistant, istanza ferma, ripristinata dopo un riavvio, senza valore. Un'entita' spenta
  insieme alla sua integrazione o al suo dispositivo risulta spenta da te, se l'hai spenta tu.
- Un comando su un'entita' che hai disabilitato ora dice che e' disabilitata, invece di «non esiste
  in questa casa».
- La scheda di un'entita' dice dove sta (area, anche ereditata dal dispositivo, piano, dispositivo,
  integrazione) e perche' e' nascosta o disabilitata.
- Le ricette e l'osservatore non guardano piu' le entita' disabilitate, nascoste o di servizio.
- Le ricette conoscono la dashboard Energia di Home Assistant: per un dispositivo ne citano i ruoli
  (consumo, produzione, rete), con l'unita' viva.
- Quando un'entita' non ha statistiche, le ricette dicono il motivo vero; un guasto delle
  statistiche orarie non si scrive piu' come «serie vuota».
- Nella storia, «per mano di HIRIS» compare solo per le azioni che HIRIS ha davvero eseguito.
- L'etichetta di data delle conversazioni passate e' nel fuso della casa, non in UTC.
- La ricerca trova aree, piani e integrazioni anche scritti con maiuscole o accenti diversi.

### Cosa cambia dentro

- Un oggetto `House` per turno: gerarchia, dove, nome, visibilita' con la causa, tipo, fonte. Lo
  specchio dello stato ha una forma sola.
- L'anagrafe non congela piu' classe e unita': si chiedono vive. «Ha statistiche?» e' cio' che Home
  Assistant tiene, dall'elenco del recorder.
- Il fuso della casa e «oggi» hanno una casa sola; i vocabolari degli stati e delle costanti di
  Home Assistant stanno in un posto.
- Gli attori compongono la casa invece di scorrere l'anagrafe; un cancello ferma chi torna a farlo.

### Da sapere

Le misure a freddo della tappa sono in `docs/misure/2026-10-tappa-3.md`.

## [3.74.0] — Un solo lettore di Home Assistant: la Tappa 2 di «Una fonte sola di verità» (2026-10-04)

### Perche'

HIRIS leggeva Home Assistant da molte porte, ognuna a modo suo: sette modi diversi di dire «è
andata?», la casa intera riletta da percorsi che ne usavano una ventina di righe, una connessione
nuova per ogni automazione da controllare, e copie della casa che invecchiavano per cinque minuti.
Questa tappa fa passare ogni lettura da un client solo, con una forma sola per l'esito, e chiede
ogni fatto alla sua fonte invece di tenerne una copia.

### Cosa cambia per chi usa HIRIS

- Un'automazione che spegni o rinomini in Home Assistant risulta disabilitata, o col nome nuovo, in
  HIRIS dal primo evento, non fino a cinque minuti dopo.
- Se cambi la lingua della casa, le parole degli stati arrivano nella lingua nuova subito, senza
  aspettare il giro dei cinque minuti.
- Lo stato delle integrazioni arriva da Home Assistant per evento, appena cambia, invece che dal
  giro dei dieci minuti.
- Quando Home Assistant rifiuta una lettura, HIRIS conserva il motivo vero invece di una frase
  generica, e la configurazione o l'elenco delle statistiche non tacciono più su un guasto. Gli
  strumenti della chat (storia, statistiche, tracce, registro degli errori) passano al modello la
  causa del guasto, non solo una frase.
- All'avvio HIRIS si mette in ascolto dei cambi della casa prima di aprire la connessione a Home
  Assistant: se la connessione arriva subito, nessuna copia della casa perde l'avviso.
- Un registro di Home Assistant che non risponde non svuota più la sua tabella: HIRIS tiene quella
  di prima e lo dichiara (gli alias non spariscono tutti per un comando fallito).
- Se l'autenticazione del WebSocket fallisce, la connessione riprova da sola invece di restare giù
  fino al riavvio dell'add-on.
- Lo specchio dello stato, se una rilettura fallisce, riprova entro un paio di minuti invece di
  aspettare la riconnessione successiva.
- La ricerca e la storia trovano area, piano e integrazione anche se li scrivi con maiuscole,
  accenti o spazi diversi da come li scrive Home Assistant.
- I titoli d'errore dell'osservatore passano dal sigillo dei segreti, anche quelli già archiviati
  (sigillati all'avvio; il registro dell'add-on dice quanti).

### Cosa cambia dentro

- Un solo invio WebSocket e una sola busta d'errore (`errore`, `causa`, `codice`) per tutte le
  letture; i registri si leggono uno per uno; lo stato per id dallo specchio.
- All'avvio la casa si legge una volta: gli stati 1 volta invece di 4, i registri 1 invece di 3.
- I giri non rileggono ciò che non usano: le tracce delle automazioni in una raffica sola, l'elenco
  delle statistiche una volta per giro e solo se serve, la finestra di memoria solo quando si usa.
- Lo storico dettagliato si chiede a pezzi quando gli identificatori sono tanti, e i calendari
  insieme invece che uno alla volta.
- Nelle prove, ogni finta di Home Assistant è diventata una casa finta sotto il client vero; un
  cancello ferma le finte nuove, e un altro vuole un solo modulo per ogni lettura del client.

### Da sapere

La fotografia a freddo delle porte è identica a quella della 3.73.2: i cambi qui sopra agiscono nel
tempo (un evento, una riconnessione, un registro caduto) e li sorvegliano le loro prove.

Con Home Assistant spento, l'avvio di HIRIS aspetta fino a dieci secondi la prima connessione prima
di leggere la casa.

## [3.73.2] — Le prove smettono di leggere il testo: la Tappa 1 di «Una fonte sola di verità» (2026-10-03)

### Perche'

121 prove leggevano il testo di `server.py` per sapere cosa facesse l'avvio: ne fissavano l'ordine
delle righe, la presenza di una stringa, o ne ritagliavano un pezzo per eseguirlo. Spostare codice
le avrebbe rotte senza che niente cambiasse, e le tappe che vengono ora spostano proprio il codice
fuori da `server.py`. Prima di cominciare, quindi, le prove imparano a chiedere all'app.

### Cosa cambia per chi usa HIRIS

Niente. La fotografia a freddo delle porte e' identica a quella della 3.73.1.

### Cosa cambia dentro

- Le prove avviano l'app davvero e chiedono a lei: quali lavori periodici ci sono e quando girano,
  quali rotte esistono, quale oggetto e' collegato a quale, cosa scrive il registro all'avvio.
- I cancelli che guardavano un file solo (il soffitto delle rotte che scrivono, gli archivi da
  chiudere, i compiti in background, le rotte della fotografia) guardano il router vero o tutto il
  prodotto: quando il codice uscira' da `server.py`, continueranno a vederlo.
- Un cancello nuovo ferma ogni prova che torni a leggere il testo di `server.py`; ne resta ammessa
  una, che lo legge solo come termine di paragone.
- Nel prodotto, una sola modifica: la consegna delle risposte del ponte nella chat esce
  dall'avvio in una funzione propria, con lo stesso codice e chiamata dallo stesso punto.

### Da sapere

La suite e' piu' lenta: circa 18 minuti contro 12, perche' molte prove avviano l'app intera. Un
terzo di ogni avvio e' la risoluzione di un nome di rete; e' annotato per la tappa che tocca l'avvio.

## [3.73.1] — Una modifica fatta a mano non si perde, e il corpo delle automazioni resta a chi amministra (2026-10-03)

### Perche'

L'analisi dello sprint «Una fonte sola di verita'» ha trovato due difetti che toccano dati e
permessi. Il proprietario ha deciso di correggerli subito, in un rilascio a se', prima delle tappe
che spostano il codice.

### Corretto

- **Una proposta confermata non sovrascrive piu' una modifica fatta a mano** (S-17). Una proposta
  di costruzione vive fino a sette giorni, e prima la conferma scriveva il corpo calcolato allora
  anche se nel frattempo qualcuno aveva cambiato l'automazione in Home Assistant: quella modifica
  andava persa. Adesso, prima di scrivere, HIRIS rilegge l'oggetto e lo confronta con com'era alla
  proposta. Se e' cambiato, se e' stato cancellato, o se una chiave nuova nel frattempo e' stata
  occupata, non scrive niente e dice perche': la proposta va rifatta. Un guasto di rete durante la
  rilettura resta un guasto di rete (la pagina risponde «non raggiungibile», non «e' cambiato»), e
  come per un guasto durante la scrittura la proposta va rifatta.
- **«Rimetti com'era» non porta via una modifica fatta dopo.** Il ripristino passa dalla stessa
  conferma, quindi eredita lo stesso controllo: se dopo la costruzione l'oggetto e' cambiato ancora,
  non si rimette niente. Rimettere com'era una cancellazione ricrea l'oggetto, salvo che qualcuno
  l'abbia gia' rifatto a mano.
- **`GET /api/home-space` non consegna piu' il corpo delle automazioni a chi non amministra.** Un
  servizio firmato con ruolo «lettore» o «utente» riceveva tutti i corpi, mentre lo strumento della
  chat li negava a chi non amministra. Adesso la regola e' una, nello stesso posto, e la chiamano
  tutte e due le porte: chi non amministra vede nome e tipo dell'automazione, non cosa fa. Gli script
  restano visibili a tutti, perche' Home Assistant non li riserva. Chi amministra non vede differenze.

### Dentro

Le tre letture della configurazione dell'officina passano da un metodo solo, e un cancello della
fonte unica ha un'eccezione in meno.

### Prove

Cominciata la Tappa 1 dello sprint («le prove smettono di leggere il testo»): le prove che
leggevano il sorgente dell'avvio per sapere cosa fa lo chiedono all'app avviata davvero, e i
cancelli sul soffitto, sugli archivi da chiudere e sui compiti in background guardano tutto il
prodotto e non un file solo. Niente cambia per chi usa HIRIS.

## [3.73.0] — Si toglie e si prepara: la Tappa 0 di «Una fonte sola di verità» (2026-10-02)

### Perche'

L'analisi del 01/10/2026 ha registrato, voce per voce, i punti in cui HIRIS sa la stessa cosa in
due posti, tiene codice che nessuno chiama, o scrive una frase che il codice smentisce. Prima di unire le copie
serviva togliere cio' che e' morto e costruire la rete che dice, a ogni passo, se una risposta e'
cambiata. Questo rilascio fa solo quello: **nessun comportamento voluto cambia**. La fotografia a
freddo delle porte (cio' che HIRIS risponde, su ingressi registrati dalla casa) e' identica a
quella della 3.72.2 dopo ogni passo.

### Cosa esce, e chi lo vede

- **L'MCP esterno**: `GET /api/entities` non esiste piu'. Il ponte interno (`/api/mcp`, la coda dei
  turni) resta, e `/api/mcp` accetta solo la credenziale di un turno del ponte.
- **Lo streaming della chat**: `POST /api/chat` risponde sempre in JSON. Nessuna pagina di HIRIS
  chiedeva lo streaming.
- **Le due opzioni dell'embedder** (`memory.embedding_provider`, `memory.embedding_model`) escono
  dalla pagina di configurazione dell'add-on: dalla 2.1.0 nessun percorso calcolava un embedding. Un
  valore gia' salvato non ferma l'add-on. La pagina Modelli non le nomina piu'.
- **Il giudizio `notevole`**: la pagina «Cosa ho capito» non lo mostra e la porta dei giudizi non lo
  accetta. Dal 29/09/2026 impostarlo non cambiava niente. Una migrazione del sapere toglie le righe
  gia' scritte (`notevole` e `direzione:*`) e le nomina una per una nel registro dell'add-on.
- **Il resoconto in forma di documento**: `GET /api/mind/report?formato=documento` torna il JSON di
  sempre.
- **Undici annunci all'avvio** sugli archivi dismessi: dicevano «il file resta su disco» un attimo
  prima che il file venisse cancellato. La cancellazione non cambia.
- **Sette variabili d'ambiente** di prima della 3.0.0, che un'installazione nuova leggeva ancora
  una volta: via Supervisor non arrivavano gia' piu'.
- **Codice senza chiamanti**, circa 5.300 righe in meno nel prodotto: `chat_stream`, `simple_chat`,
  l'embedder, `Lookup.find`, la semina delle opzioni, una trentina di residui piccoli. Il censore
  dei tipi esce dall'immagine e diventa un attrezzo (`scripts/censore_tipi.py`).

### Cosa nasce (attrezzi, non entrano nell'immagine)

- Il registro dei doppioni letto da un programma (`scripts/registro.py`): una voce si chiude con un
  comando, e i conti si chiedono.
- La porta degli attrezzi verso la casa, di sola lettura (`scripts/casa.py`); la sonda di parita';
  la fotografia delle porte; due batterie di misura (chat e attori) con la prima misura in token e
  tempi (`docs/misure/2026-10-tappa-0.md`).
- Quattro cancelli nel pre-push e nella CI: registro leggibile, nessun doppione nuovo, nessun codice
  morto nuovo, nessuna lettura o regola ricopiata fuori dalla sua casa.

### Corretto

- Decine di commenti e docstring che nominavano moduli usciti o dicevano il contrario del codice, riscritti
  leggendo il codice di oggi; `CLAUDE.md` e `README.md` riletti allo stesso modo.
- I due messaggi d'avvio su `giorni_conservazione` non parlano piu' di una «migrazione».

### Deciso dal proprietario

I numeri di R18 (i costi fissi che lo sprint deve far scendere) sono nella spec. Le dieci operazioni
costruite per le sette domande del proprietario restano nel codice, per il refactor degli agenti
che seguira' lo sprint.

### Aperto

Due difetti su dati e permessi trovati dall'analisi (S-17 e `GET /api/home-space` a un «lettore»)
escono in un rilascio a se', subito dopo questo. Il registro conta 370 voci aperte: sono il lavoro
delle tappe 1-8.

## [3.72.2] — L'attuatore va in pausa (2026-10-01)

### Perche'

Un audit degli attori sulla casa vera, controverificato su Home Assistant, ha misurato che
l'attuatore non faceva il suo lavoro: il suo turno parte senza strumenti di lettura, quindi
nessuna delle dodici indagini dal 28/09 al 01/10 riporta un fatto letto dalla casa; nessuna delle
nove proposte che ha messo in coda era utile (quattro con una premessa falsa, cinque vaghe); e le
riparazioni delle ricette si ripetevano a ogni giro senza che nessuno guardasse se la misura
tornava a calcolarsi. Il proprietario ha deciso di fermarlo finche' non avra' gli strumenti.

### Cosa cambia

Il lavoro orario dell'attuatore (`hiris_mind_actuator`) non e' piu' registrato allo schedulatore:
i lavori periodici scendono da diciassette a sedici, e il README lo dichiara. Si ferma tutto cio'
che girava in quel giro: le indagini, le proposte automatiche e la riparazione automatica delle
ricette. Osservatore, resoconto e analista continuano come prima. Le proposte gia' in coda restano
dove sono, e «Rifalla» continua a funzionare perche' e' un gesto di chi amministra la casa.

Il codice dell'attuatore resta: lo riaccende la fetta che gli dara' gli strumenti di lettura.
Nella scheda «Cosa fare» le osservazioni dell'analista compaiono senza esito sotto.

### Aperto nel BACKLOG

La rotta per rimettere in piedi gli attori, uno strato per rilascio: la fonte sana, le misure
dell'obiettivo, l'analista, l'attuatore con gli strumenti -- voce «Gli attori si riparano dal
basso, e l'attuatore e' in pausa».

## [3.72.1] — Escono i bilanci che non seminavano niente (2026-10-01)

### I bilanci dell'energia

Dal 15/09/2026 la semina automatica delle ricette di bilancio (`build_balances`) non faceva piu'
niente: il suo unico chiamante le passava una mappa vuota di direzioni, nessun dispositivo
diventava candidato, e il commento accanto alla chiamata diceva il contrario. Verificato dal vivo
il 01/10/2026: tutti e sette i dispositivi con contatori di energia hanno gia' la loro ricetta, e
il resoconto notturno le calcola. Esce quindi tutto il percorso morto -- `build_balances`, la
semina delle ricette di bilancio, il corpo del bilancio, le direzioni dell'energia che solo lui
leggeva e il loro seme -- circa 2.000 righe. Le ricette esistenti e le operazioni che usano
(`somma_periodo`, `per_ora`, `quota`, `differenza_fra`) restano; un dispositivo di energia nuovo
riceve la sua ricetta dal modello, come gia' successo il 15/09. Una prova nuova fa girare il
lavoro notturno fino al resoconto.

Le righe «direzione» gia' scritte nel sapere di una casa restano, non lette: compaiono solo come
conteggio nella pagina del sapere.

### La guardia dei nomi di `rinomina.py`

L'elenco dei metodi del client di Home Assistant che lo script di rinomina non deve toccare
torna uguale al sorgente (uscivano `logbook` e `statistics`, mancavano `traces`, `trace`,
`behavior_configs` e altri dodici), e una prova lo confronta col sorgente.

### La CLI del ponte sale alla 2.1.286

Segnalata dal cancello pre-push durante il rilascio della 3.72.0, sale qui secondo la regola del
proprietario. Ripiego dichiarato nel `Dockerfile`.

### Aperto nel BACKLOG

Il 30/09 l'inverter non ha mandato dati per un giorno: Home Assistant ha tenuto gli ultimi
valori, l'integrazione non ha dato errori, e il resoconto ha calcolato zeri con copertura piena.
Riconoscere un dato «fermo» mentre la casa vive e' una domanda aperta.

## [3.72.0] — La storia, con la stessa forma (2026-09-30)

### Perche'

Quattro strumenti per il tempo, quattro forme di domanda e quattro di risposta, e nessuno sapeva
scegliere DI CHI parlare coi filtri di `search`. Misurato sul registro dei turni (30/09/2026):
`logbook` restituiva 22.000-35.000 caratteri di tutta la casa senza potersi restringere;
«perche' sono partite le automazioni dei rifiuti» costava cinque chiamate ad `automation_trace`;
la #14 («consumo di oggi contro ieri») restava incompleta su tutte e due le strade.

### `history` al posto di `trend`, `logbook`, `automation_trace` e `system_log`

Uno strumento solo, con un `genere`: **stati**, **valori**, **esecuzioni**, **errori**. Il catalogo
passa da 15 a **12** strumenti, e la descrizione pesa 3.327 caratteri contro i 7.449 delle quattro.

- **Di chi**: gli stessi filtri di `search` (nome anche per radice e alias, tipo, classe, area,
  piano, integrazione, nascoste, servizio), scelti dalla STESSA funzione (`select_subjects`).
- **Quando**: `ore` (default 24), oppure `da`/`a` con un istante o «oggi»/«ieri» nel fuso della
  casa -- giusti anche nei giorni del cambio d'ora, dove una finestra contata sugli orologi
  sbagliava di un'ora.
- **Quanto**: la profondita' la decide lo strumento (1 soggetto completa, fino a 10 media, oltre
  corta), al massimo 50 righe con `oltre`; nella corta prima i soggetti che nella finestra sono
  cambiati davvero.
- **Valori**: primo, ultimo, minimo, massimo, media pesata sul tempo e consumato, dichiarati come
  conti di HIRIS (`conti`). Il consumato dei contatori segue le regole del recorder di Home
  Assistant: un azzeramento solo sotto il 90% del valore precedente, un piccolo calo si sottrae.
  Oltre le 24 ore si usano le statistiche orarie di Home Assistant, e l'ora in corso -- che Home
  Assistant non ha ancora compilato -- si dichiara (`al`).
- **Esecuzioni**: piu' automazioni e script in UNA chiamata; chi non si puo' leggere e' nominato
  (`non_letti`, `non_lette_in_tutto`), mai un elenco vuoto che sembri «mai partita».
- **Errori**: il registro di Home Assistant filtrato per integrazione e livello; la finestra dice
  da dove il registro, che ne tiene poche, copre davvero.
- Chi non amministra resta escluso da esecuzioni ed errori, come prima.

### Riservatezza e segreti

La storia di persone e dispositivi che si spostano dice solo in casa / fuori casa, anche dentro
le tracce delle esecuzioni -- compreso l'esito delle condizioni di stato, dove Home Assistant
scrive il valore vivo senza dire di chi. Il registro di sistema passa dal sigillo dei segreti sia
nel messaggio sia nell'eccezione (prima solo il messaggio), e il sigillo riconosce un segreto
anche accanto a un punto, dentro un indirizzo o in una query.

### Pulizia, e un guasto che si nascondeva

Escono i lettori rimasti senza chiamanti (il diario, le statistiche a giorni, la traccia
singola, due metodi del client mai usati) e un `except` irraggiungibile attorno alle chiamate
WebSocket in otto punti. Togliendolo e' venuto fuori un difetto vero: con Home Assistant
irraggiungibile, la rilettura dei corpi delle automazioni rispondeva «nessuna configurazione»;
adesso lo dichiara. Il cancello dei nomi guarda tutto `hiris/app`, anche nella forma
`mcp__hiris__<nome>`, e l'avviso dei nomi vecchi manda i quattro a `history`.

### Cosa resta

Da verificare dal vivo (`docs/BACKLOG.md`): la lettura dello storico a blocchi con la casa vera,
il costo di un `history()` senza filtri, il peso di una traccia lunga, la #14 e la #26. Scoperto e
registrato come debito: la semina dei bilanci energetici e' ferma dal 15/09/2026.

## [3.71.1] — Il totale con le escluse, il nucleo intero (2026-09-30)

Due correzioni emerse dalla verifica dal vivo della 3.71.0, lo stesso giorno.

### Un numero senza le escluse non e' un totale

Nella batteria il modello ha risposto «74 non disponibili in totale» (catena) e «72 in tutto»
(ponte). Il numero era vero, ma erano solo le entita' visibili: `search` aveva dichiarato in
`escluse` altre 179 e 203 entita', di servizio e nascoste, e la descrizione diceva gia' «leggi
sempre `escluse`». Adesso, quando le escluse ci sono, la risposta porta una `nota` col totale vero
(«in tutto sono 275 (72 trovate, 190 di servizio, 13 nascoste)»), e la descrizione chiede di
nominarle quando si da' un numero. Non e' un riepilogo: dichiara cio' che non e' stato dato, come
`escluse`.

### Il nucleo porta tutte le automazioni

Sulla casa vera il nucleo ne portava 16 su 17: a meno di cento caratteri dal tetto, restava fuori
«Controllo aggiornamenti sistema». Le righe del comportamento ripetevano il genere
(«(automazione)», «(script)») che l'id dice gia': tolto, il tetto di 6.800 caratteri resta com'e'.

## [3.71.0] — Una porta sola per la casa (2026-09-30)

### Perche'

La batteria del 29/09/2026 (28 domande sulla casa) ha dato sul ponte 13 risposte giuste, 5
incomplete e 6 sbagliate; sulla catena 15, 2 e 7. L'archivio era completo: **tutti** i difetti
erano di consegna al modello. Il modello non poteva interrogare la casa per attributi (`search`
cercava per nome, `view` apriva un contenitore alla volta), cosi' ogni domanda di scansione
camminava area per area. Le luci di servizio accese, nascoste e senza area, non le vedeva nessuna
strada. L'area Telecamere (287 entita', ~64k caratteri) superava il tetto dei risultati MCP del
ponte. Lo specchio degli stati restava stantio dopo un riavvio di Home Assistant (15 entita' diverse
il 29/09). E il nucleo tagliava 5 automazioni su 17.

### `search` e' l'unica porta che legge la casa

`search` e `view` diventano un solo strumento: trovare, contare, elencare, filtrare e il dettaglio
di una cosa (con `riferimento`). I filtri sono tutti facoltativi e si combinano: `nome` (anche per
radice e per alias: «rifiuti» trova «rifiuto», «luci» trova «Luce»), `genere`, `riferimento`,
`tipo`, `stato`, `classe`, `area`, `piano`, `integrazione`, `fermo_da`, `cambiato_da`, `sopra`,
`sotto`, `in_esecuzione`, `includi_nascoste`, `includi_servizio`, `ordina`, `limite`, `salta`.

- **La profondita' la decide lo strumento**: con un solo risultato il dettaglio completo, da 2 a 10
  righe medie, oltre righe corte, al massimo 50, con `oltre` e `salta`. Anche il dettaglio completo
  di un'area, di un dispositivo o di un'integrazione si ferma a 50 righe e dice come restringere.
- **Ogni esclusione e' dichiarata** in `escluse` (nascoste, di servizio, disabilitate), e un
  registro che non si e' potuto leggere si dice, non si tace. HIRIS non riassume al posto del
  modello.
- **Un filtro che non vale per un genere risponde con un errore**, mai ignorato in silenzio. Un
  riferimento che non esiste risponde `esiste: false` con un suggerimento.
- Per le automazioni e gli script conta l'ultima esecuzione; quelle mai eseguite vengono prima in
  `ordina=ultimo_cambio`.
- Il catalogo passa da 16 a **15** strumenti. `view` esce da ogni testo che il modello legge (guide,
  suggerimenti, rifiuti, nucleo), e un cancello lo sorveglia. L'avviso dei vecchi nomi dice
  `view → search` e `guarda → search`.

### Riservatezza in tutte le profondita'

Un solo punto di filtro (`home_space/privacy.py`), applicato anche alle righe annidate del
dettaglio: le credenziali mai; di una persona o di un dispositivo che si muove solo «in casa» o
«fuori casa», senza coordinate ne' nome della zona; le coordinate restano solo a `zone.home`. Chi
non amministra continua a non vedere il corpo delle automazioni.

### Il nucleo porta cio' che e' stabile

«Notevole adesso» esce dal nucleo: la #18 («come sta la casa») era stata risposta senza strumenti, e
sbagliata, dalla fotografia del momento. Le automazioni entrano tutte finche' c'e' spazio; se il
tetto morde cadono prima le capacita', e l'avviso dice quante voci mancano e come chiederle a
`search`.

### Lo specchio si rilegge a ogni riconnessione

A ogni riconnessione con Home Assistant, prima compresa, lo specchio degli stati si rilegge per
intero. Gli eventi che arrivano durante la rilettura si tengono da parte e si riapplicano sopra la
fotografia nuova; due riletture sovrapposte si mettono in fila. Chi legge nel frattempo vede lo
specchio di prima.

### Il registro dei turni salva gli argomenti

`turn.tool_args` porta gli argomenti di ogni chiamata, allineati agli strumenti, sulla catena e sul
ponte: il 29/09 non si e' potuto sapere quale ricerca avesse perso l'Indifferenziato. I valori
lunghi si accorciano, i segreti delle chiamate ai servizi (`code`, `pin`, `user_code`, `usercode`,
`alarm_code`, token…) si mascherano e le posizioni si tolgono. Il testo libero non si maschera.

### Pulizia

Via la vecchia ricerca per nome (`queries.search`) e la cache che serviva solo a lei, i parametri
di `compose` che nessuno leggeva piu', `is_notable`, i candidati di piani ed etichette dell'indice.
Nessuno strumento risolve piu' un'etichetta dal nome: le etichette si passano per id.

### La CLI del ponte sale alla 2.1.285

Segnalata dal cancello pre-push durante il rilascio della 3.70.1, sale qui secondo la regola del
proprietario. Ripiego dichiarato nel `Dockerfile`.

### Migrazione e ripiego

`consumi.db` passa allo schema 3 con `ALTER TABLE turn ADD COLUMN tool_args`: le righe gia' scritte
restano NULL. Un ripiego alla 3.70.x resta sicuro: la colonna resta, inosservata.

### Cosa resta

In `docs/BACKLOG.md`: la fetta «la storia, con la stessa forma»; il tetto del dettaglio e' sulle
righe, non sui caratteri (50 righe ricche ~33k caratteri, ~13k token, sotto il tetto MCP); qualche
residuo della ricerca per radice («casi» trova «case»); la domanda al proprietario sul campo
`notevole` dei giudizi, che non ha piu' lettori. La batteria si rifa' dal vivo dopo questo rilascio.

## [3.70.1] — I giri veri del ponte (2026-09-30)

Correzioni emerse dalla verifica dal vivo della 3.70.0, il 29/09/2026.

### I giri del ponte si contano dallo stream

`iterations` sul ponte valeva `num_turns` della CLI: con gli strumenti in parallelo, 17 per un
turno che al modello era arrivato **5** volte (turno `og7xwGjc4Yji`, «Quali luci sono accese»;
la somma dei 5 `message.id` coincide al token con l'`usage` totale). Adesso i giri sono i
`message.id` dello stream, cioe' le chiamate al modello, come sulla catena. `num_turns` resta solo
come ripiego quando lo stream non ne porta.

### La chat sulla catena dice il modello vero

I turni di chat sulla catena si registravano con `model: ignoto`, perche' i due punti della chat
non passano il modello. Ora i runner lo consegnano insieme ai token del giro, e `misura_turno` lo
usa quando il chiamante tace.

### La batteria delle misure

`scripts/batteria_misure.py` fa girare una batteria di domande sulla casa (le domande e i criteri
restano fuori dal repo) e registra gli esiti; `scripts/misure.py` guadagna il catalogo senza
`ToolSearch`, i canali letti dai turni, i token e la batteria. Gli script usano una firma sola
(`misure.intestazioni_firmate`).

## [3.70.0] — Il ponte si pesa (2026-09-28)

### La CLI del ponte sale alla 2.1.284

`@anthropic-ai/claude-code` passa da 2.1.283 a **2.1.284**, su decisione del proprietario: il
cancello pre-push l'ha segnalata a rilascio gia' in corso, e invece di rimandarla col
`HIRIS_COMPONENTI_OK=1` si e' scelto di salire qui, con la suite intera rigirata dopo il salto.
Ripiego dichiarato nel `Dockerfile`: la 2.1.283, l'ultima letta davvero dentro il container. Si
verifica dal vivo con `GET /api/health`, campo `ponte.cli`.

Chiude la prima meta' del tema «Ottimizzazione: base dati, chiamate e consumo di token»
(`docs/BACKLOG.md`): non ottimizza niente, **rende decidibili** le leve. Le misure del 24/09/2026
si erano fermate su una premessa falsa; questa fetta la corregge e pesa il ponte per tutte e sei
le specie.

### Cosa mancava, e perche'

`agent/runner.py::_measure_turn` dichiarava che «i pesi per giro non esistono da questa parte» —
il CHANGELOG della 3.67.0 lo ripeteva. Era falso: lo stream della CLI porta `message.usage` a ogni
evento, raggruppato per `message.id` — un giro e' un `message.id`, non un evento — e il ponte lo
leggeva solo per gli strumenti, scartando l'uso. Il registro, cosi' com'era, non poteva rispondere:
**70 turni dal 24/09 al 28/09**, di cui 55 di chat — 40 dalla porta di sviluppo, 13 senza soggetto,
**solo 2 del proprietario** — e tutti i 96 carichi misurati fermi al 24/09, l'ultimo giorno passato
sulla catena prima che tutto si spostasse sul ponte.

### Cosa si scrive adesso

Il registro dei giri (`payload`) guadagna `input_tokens`, `cache_read_tokens`, `cache_write_tokens`
e `cache_ttl` (`5m`, `1h`, `misto`); il registro dei turni guadagna `output_tokens`. La catena
consegna i token con una **seconda consegna sullo stesso giro**, dopo la risposta — stesso
raccoglitore, nessun secondo gancio.

Sul ponte tre punti di cattura, legati dallo stesso `exchange_id`: la **composizione** (guida,
nucleo, cronologia, domanda) a ogni giro — non solo il primo, o il ponte sembrerebbe piu' leggero
per costruzione; **definizioni e risultati** su `/api/mcp`, le definizioni sul giro in cui
`tools/list` e' stata servita, i risultati su ogni giro che li rispedisce; i **token** dallo
stream, un giro per `message.id`. Vale per tutte e sei le specie — chat, promessa, osservatore,
analista, attuatore, ricette.

**«La riga del costo», chiesta dal proprietario a esecuzione avviata**: `turn.list_cost_usd` e'
quanto sarebbe costato il turno a consumo, come lo dichiara la CLI (`result.modelUsage[*].costUSD`).
**Non e' un costo pagato** — sul ponte il turno e' compreso nell'abbonamento — e per questo ha una
colonna sua, mai unita a `payload.cost_usd`: due cose diverse, due colonne.

### Cambiato durante la costruzione

- Un fallimento del ponte si registra ora `outcome: "fallito"`, non piu' come se avesse risposto.
- Un turno **rifatto dopo un primo tentativo** non lega piu' i carichi MCP dell'invocazione scartata
  a quella che ha risposto: passa un `exchange_id` vuoto, cosi' l'annotazione orfana resta orfana
  invece di attribuirsi al giro sbagliato.
- Un valore di token malformato (una stringa, un dizionario) diventa **NULL alla fonte**
  (`usage/giro.py::_int_or_none`), non un'eccezione che fa cadere il turno.
- Se la CLI non dichiara `num_turns`, i giri del turno sul ponte prendono il conto dello stream —
  mai uno zero che dica «nessun giro» di un turno che ne ha fatti; se i due conti divergono, il log
  porta entrambi i numeri.
- La misura su `/api/mcp` (`handlers_mcp.py::_annota_risultato`) non toglie mai gli strumenti alla
  CLI: un guasto del registro si logga e la chiamata risponde lo stesso. Un errore JSON-RPC senza
  `result` pesa `error.message`, non zero — e' comunque cio' che il modello riceve.

### Cosa resta dichiarato, non inventato

L'**uscita** esiste solo per turno sul ponte, mai per giro: e' un limite della CLI, non del
registro. I **caratteri dicono cio' che HIRIS ha fornito, i token cio' che il modello ha ricevuto**:
la CLI aggiunge il proprio contorno (il suo prompt di base, `ToolSearch`, i riepiloghi degli
strumenti in differita), e lo scarto fra i due e' la sola misura che esista di quel contorno.

**Resta aperto, segnalato al proprietario e non chiuso in questa fetta**: un turno con `rc 0` e
`result.is_error: true` si registra ancora `riuscito` — il registro non guarda dentro il testo
dell'esito. Voce in `docs/BACKLOG.md`, «In attesa».

### Migrazione e ripiego

`usage/store.py` passa da schema v1 a v2 con `ALTER TABLE ... ADD COLUMN`, come le altre
migrazioni del progetto: righe scritte prima di questa versione restano NULL sulle colonne nuove
(un'assenza e' una risposta, non uno zero). Un ripiego alla 3.69.x resta sicuro: le colonne nuove
restano nella tabella, inosservate dal codice vecchio.

## [3.69.1] — L'attuatore sul ponte (2026-09-28)

### La CLI del ponte sale alla 2.1.283

`@anthropic-ai/claude-code` passa da 2.1.281 a **2.1.283** (salta la 2.1.282), su decisione del
proprietario: era rimandata dalla 3.67.1. Ripiego dichiarato nel `Dockerfile`: la 2.1.281, l'ultima
letta davvero dentro il container. Si verifica dal vivo con `GET /api/health`, campo `ponte.cli`.

### L'attuatore sul ponte

**Cosa non funzionava.** Dalla 3.56.0 (21/09/2026), con il piano attivo, l'attuatore **non ha mai
prodotto niente**. Ogni ora HIRIS accodava al ponte la sua domanda (`attuazione`), e il ponte la
scartava: sapeva ragionare chat, promesse, osservatore, ricette e analista, non l'attuatore. Nel
registro dell'add-on restava una riga — «job non-chat in coda: nessun ramo lo ragiona piu'» — e la
risposta vuota veniva raccolta come «niente da fare». Misurato dal vivo il 28/09/2026 sulla 3.69.0.

Dietro ce n'era un secondo, mai visto perché il primo lo copriva: anche con una risposta, la
raccolta dal ponte **non archiviava le proposte** e non passava le costruibili all'officina. Le
scriveva nell'attuazione e basta.

**Cosa cambia.**
- Il ponte ragiona il turno dell'attuatore, **senza strumenti** come sulla catena: l'attuatore non
  tocca la casa, e sul ponte non riceve `execute`. Il registro dei turni lo conta come `attuatore`.
- Catena e ponte finiscono nella **stessa coda**: proposte da fare a mano in archivio, costruibili
  all'officina, attuazione scritta dentro l'analisi.
- Un nuovo cancello ricava dal codice **ogni specie che HIRIS accoda** al ponte e pretende che il
  ponte la sappia ragionare e che il registro la sappia nominare: è la seconda volta che una specie
  nasce senza (le ricette il 13/09, l'attuatore il 21/09), e la prossima la ferma la suite invece
  del registro.

**Cosa resta fuori.** Sul ponte l'attuatore non ripara le ricette rotte: lo fa solo la catena.
È una voce di `docs/BACKLOG.md` («In attesa»).

## [3.69.0] — HIRIS per chi non amministra (2026-09-28)

Chi installa HIRIS può ora **aprirlo agli utenti di Home Assistant che non sono amministratori**,
con un'opzione dell'add-on e senza toccare codice. E da questa versione HIRIS **controlla da sé chi
entra**: fino a oggi lo faceva solo la voce di menu, che non è un controllo d'accesso.

### L'opzione `non_admin_access`

Nella configurazione dell'add-on, sezione «Chi usa HIRIS»: **«Consenti HIRIS agli utenti non
amministratori»**, **spenta per difetto**. Si legge una volta all'avvio: dopo averla cambiata, si
riavvia l'add-on.

- **Accesa**: chi non è amministratore vede HIRIS nel menu e usa **la chat, le sue conversazioni, i
  suoi Impegni e le sue memorie in sola lettura**. Non vede la configurazione.
- **Spenta**: HIRIS lo rifiuta, **da qualunque parte arrivi** — anche aprendo la sessione ingress a
  mano, cosa che Home Assistant concede a ogni utente loggato (verificato il 27/09/2026 su Core
  2026.9.3 e Supervisor 2026.09.2).

**La voce di menu segue l'opzione.** All'avvio, appena Home Assistant risponde, HIRIS chiede lo
slug al Supervisor, scrive l'override della propria voce con `frontend/update_panel` (visibile a
tutti con l'opzione accesa; override tolto con l'opzione spenta), la rilegge e ne scrive lo stato
vero nel registro. Il comando esiste da **Home Assistant 2026.3**: su una versione precedente la voce
resta ai soli amministratori e il registro lo dice; l'accesso lo decide comunque HIRIS. L'override lo
conserva Home Assistant e sopravvive anche alla disinstallazione: chi toglie HIRIS dopo averla
accesa, la spegne e riavvia l'add-on prima.

### Il cancello al confine

Ogni richiesta di una persona arrivata dall'ingress passa ora da **un cancello** (`api/admission.py`),
subito dopo che HIRIS ha riconosciuto chi è. Il ruolo si legge da Home Assistant con la sua regola
(proprietario, oppure attivo e nel gruppo `system-admin`), una volta per richiesta, al massimo vecchio
di un minuto.

- **Un amministratore passa ovunque**, come prima.
- **Chi non lo è** passa solo sulle rotte di una **lista di ammissione** scritta a mano, ognuna con
  la sua ragione: i due gusci e i loro asset, ciò che chiamano all'avvio, la chat e le conversazioni,
  gli Impegni, la Memoria in lettura. Tutto il resto risponde 403, e una rotta nuova nasce chiusa.
- **Nel dubbio si chiude**: un utente che Home Assistant non riconosce (una persona anonima
  dell'ingress compresa) o che non ha gruppi è rifiutato; se Home Assistant non dice i ruoli,
  **sono rifiutati tutti, amministratori compresi**, con un testo che lo dice e una pagina che si
  ricarica da sola.
- **Il rifiuto** è un JSON 403 per le rotte `/api`, una pagina semplice per i gusci, e dice solo il
  perché: opzione spenta, pagina riservata, ruoli illeggibili, persona non riconosciuta. Nel registro
  il modello della rotta e la chiave di chi chiedeva, mai il nome.
- **Servizi firmati, ponte e sviluppo** non passano dal cancello: hanno le loro regole, invariate.

### Sei rotte che erano aperte a chiunque passasse dall'ingress

**Correzione di sicurezza.** `PUT /api/models/config`, `PUT /api/chat-settings`,
`POST /api/mind/objective`, `POST /api/usage/reset`, `PATCH` e `DELETE /api/memories/{id}` non
chiedevano il ruolo: si dava per scontato che a `/config` arrivassero solo amministratori, ed era
falso — un utente non amministratore loggato poteva raggiungerle aprendo la sessione ingress a mano.
Ora sono **riservate agli amministratori per costruzione**: non sono nella lista, e il cancello le
chiude a chiunque altro, con l'opzione accesa o spenta.

### Dentro la chat, mai più di quanto Home Assistant concede

La lista dice dove si entra; il soffitto dice cosa si fa lì. Un quarto gesto, **`amministrare`**
(toccare ciò che Home Assistant riserva agli amministratori), è solo dell'amministratore:

- `system_log` e `automation_trace` rifiutano per chi non amministra; `view` dice che
  un'automazione c'è e come si chiama, ma non ne mostra il corpo; l'anteprima di `propose` non
  descrive com'è adesso un'automazione o una scena. Gli script restano visibili: Home Assistant non
  li riserva.
- `execute` nel dominio `homeassistant`, per chi non amministra, chiama solo `turn_on`, `turn_off`,
  `toggle` e `update_entity`: riavviare, fermare o ricaricare la configurazione no.
- Un utente del gruppo **`system-read-only`** di Home Assistant è ora `lettore`: legge, non comanda
  e non costruisce.
- **I turni delle promesse** portano il soffitto di chi le ha chieste, riletto al risveglio, sia
  sulla strada sincrona sia sul ponte: prima l'orologio leggeva per tutti col token di HIRIS.
- **Il proprietario della casa fuori dal gruppo `system-admin`** ora è amministratore anche per
  HIRIS, come per Home Assistant; e un utente disattivato non lo è più, anche se è nel gruppo.
  Prima contava solo il gruppo.

### Cosa vede chi non amministra

- **`GET /api/memories`**: solo i ricordi che ha detto lui (`said_by`), col conto dei suoi. La
  memoria che la chat usa **resta condivisa** — rischio dichiarato, in BACKLOG.
- **`GET /api/pending`** porta `can_configure` accanto a `can_build`, e per chi non configura
  `configure_refusal`, il testo del rifiuto del cancello.
- **`GET /api/health`**: solo stato, versione e impronta del guscio. **`GET /api/chat-settings`**:
  solo nome dell'assistente e tetto dei turni.
- **`GET /api/executions/{id}`**: un comando dato in chat da un altro è un 404, come un id che non
  c'è.
- **Nella chat** spariscono il riquadro dei consumi e il link «Configurazione» (e il giro dei
  consumi non parte). **Nel guscio `/config`** restano Impegni — la sua pagina d'atterraggio — e
  Memoria, senza i pulsanti per correggere e cancellare; una pagina di configurazione aperta per
  indirizzo non chiede i suoi dati e mostra il rifiuto del server con un link agli Impegni.

**Per un amministratore su un browser che non ha mai aperto HIRIS**, le voci di configurazione del
menu compaiono dopo la prima risposta del server (un giro di rete), e il guscio `/config` aspetta
quella risposta — fino a tre secondi — prima di scegliere la pagina. Poi il browser lo ricorda.

### Cosa resta fuori

Dichiarato in `docs/BACKLOG.md`, voce per voce: la memoria condivisa in chat, nessun tetto di spesa
per persona, i servizi firmati con ruolo `utente` o `lettore` (scrivono la configurazione e leggono
tutte le memorie), i servizi riservati di altri domini con un bersaglio, `can_configure` vero in
sviluppo, «ogni utente è fidato» per gli altri add-on, il ricordo di `can_configure` su un browser
condiviso, la Memoria raggiungibile dalla chat solo dagli Impegni, il testo della pagina non
concessa, il ridisegno per una risposta tardiva.

## [3.68.0] — Una chat per ciascuno (2026-09-26)

Due fette insieme: **le chat divise** (ognuno ha il suo filo, e HIRIS sa chi gli parla) e **il
loro seguito** (promesse, pagina Costruzioni, testi, più conversazioni).

### Le chat divise

Fino a oggi la chat era **una sola per costruzione**: `chat_sessions` non aveva colonna per chi
scrive, la sessione attiva era «l'ultima che ha parlato, chiunque fosse», e `clear()` cancellava
la cronologia di tutti. Il ponte (`/api/mcp`) costruiva il dispatcher senza soffitto né soggetto:
sul ponte il ruolo di chi chatta non limitava gli strumenti. I ricordi non sapevano chi li avesse
detti davvero — l'autore era un parametro che il modello poteva compilare a piacere.

### Un filo per chi parla, una memoria per la casa

Ogni chat ora vive in un **filo**, la coppia `(subject_key, entry_point)` — chi parla e da dove
è entrato (`hiris/app/chat_thread.py::ChatThread`). Archivio, coda del ragionamento, poll della
risposta, rotta MCP e officina delle costruzioni lo calcolano tutti nello stesso modo. Ognuno
legge solo il proprio filo, amministratore compreso; il 409 «risposta in arrivo» e il poll sono
ora per filo, non per casa. La cronologia di prima della fetta resta orfana (`subject_key IS
NULL`) finché non arriva la prima richiesta del proprietario dal pannello, che la adotta una
volta sola.

La **memoria resta di HIRIS, condivisa**: ogni ricordo sa chi l'ha detto (`said_by`, dal soggetto
del turno — non più un argomento che il modello poteva scrivere) e il modello sa chi gli sta
parlando («Chi ti sta parlando», in testa a ogni contesto), così può decidere a chi riproporre
un'informazione invece di scoprire di essersela inventata.

### Il ponte porta chi parla fino agli strumenti

Un job di chat manda `X-HIRIS-Chat: <job_id>` a `/api/mcp`, verificato contro un job `claimed`
(come già `X-HIRIS-Promessa` per le promesse): il dispatcher del ponte riceve soffitto, soggetto
e frase, la stessa costruzione del ramo sincrono. Un'intestazione **presente ma non più valida**
chiude la chiamata invece di ricadere sul dispatcher senza soffitto — fail closed, per non
riaprire la porta di scrittura che l'intestazione esiste per chiudere. Il registro dei turni
porta finalmente il soggetto anche sul ponte.

`confirm` è del filo: una proposta nata nel filo di una persona non si conferma dal filo di
un'altra, e il rifiuto non la nomina. La pagina Costruzioni, riservata agli amministratori,
resta l'eccezione dichiarata — non è un filo, conferma per id qualunque proposta.

### Il seguito delle chat divise

Fino a oggi una promessa non sapeva chi l'avesse chiesta: ogni persona in casa vedeva e disdiceva
quelle di chiunque, e il suo esito partiva come push su un `recapito` che era il **modello** a
scegliere a parole («es. `notify.mobile_app_x`», trovato con `search`). La pagina Costruzioni non
aveva un cancello sulle sue due rotte di lettura: chiunque passasse dall'ingress vedeva le
proposte di tutti i fili, anche se non poteva più agire su di esse. Ogni giudizio del sapere (una
correzione al genere di un'entità, a un notevole...) si registrava come se l'avesse scritto sempre
lo stesso «proprietario» — anche una persona non amministratrice che oggi può avere una
conversazione sua. I prompt e le descrizioni degli strumenti parlavano ancora de «l'utente», al
singolare, o riferivano una scoperta «al proprietario, che è l'unico che può decidere» — come se in
casa parlasse sempre la stessa persona. E una chat restava un filo solo per soggetto: nessun modo
di aprirne una nuova restando nello stesso filo, né di riprenderne una vecchia.

### Le promesse tornano a chi le ha chieste

Una promessa porta ora il filo di chi l'ha chiesta (`subject_key`, `entry_point`, come la chat):
l'agenda, il badge e la disdetta lavorano solo sul proprio filo, un id di un altro risponde come
inesistente. Il `recapito` **esce dallo strumento**: chi chiede una promessa non sceglie più a
parole a chi arriverà, ed è HIRIS a risolverlo — al **risveglio**, non alla nascita — dai
dispositivi `mobile_app` della `person` di Home Assistant collegata a chi ha chiesto, mai da un
nome supposto. Se la persona non ha un telefono collegato, o le sue notifiche non sono attive, lo
dice con un motivo leggibile invece di restare muta.

L'esito di un «chiedi» (e il racconto di un «fai» concluso) entra ora nel filo di chi l'ha chiesto
come messaggio di HIRIS, **oltre** alla push quando un recapito esiste. Un «fai» invece **non
manda mai push**, solo il racconto in chat — una decisione di prodotto, non un buco. Il
testo di una push non può diventare un comando eseguito dall'app Home Assistant Companion al posto
di un messaggio letto: le parole che l'app esegue invece di mostrare (verificate sulla
documentazione ufficiale) diventano «l'esito è nella tua chat.». Ogni promessa spinge al più tre
servizi; non c'è ancora un freno sul totale delle notifiche che la casa manda.

Le promesse pendenti da prima di questa fetta passano al proprietario della casa, nel suo filo dal
pannello: alla sua prima apertura, insieme alla cronologia della chat, oppure — se una matura prima
— al suo risveglio.

### La pagina Costruzioni è di chi costruisce

Un cancello solo (`api/soffitto.py::require_builder`) protegge ora **ogni** rotta della pagina
Costruzioni, delle proposte a mano e dei giudizi del sapere — comprese le due letture che prima ne
erano fuori. Chi non costruisce non vede più la voce «Proposte» nel menu, e `GET /api/pending`
gli conta zero proposte; chi costruisce vede, per ogni proposta, **chi l'ha chiesta** — il nome,
mai la chiave interna. `GET /api/mind/knowledge` (la lettura del sapere) resta aperta a chiunque:
solo la sua scrittura è riservata.

Un giudizio sul sapere porta ora l'**autore vero**, nome e chiave, invece del letterale
`"proprietario"` fisso: la sezione «Le tue correzioni» diventa «Correzioni», con chi. I giudizi
scritti prima di questa fetta restano attribuiti al proprietario — per loro è ancora vero.

### I testi parlano a chi sta parlando

I prompt e le descrizioni degli strumenti non dicono più «l'utente» al singolare, ma **«chi ti sta
parlando»** — o «la persona», quando il testo riguarda un'impostazione di Home Assistant e non
necessariamente chi sta chattando in quel momento. Una scoperta nel materiale letto si riferisce a
chi ti sta parlando, ma la decisione sulla casa resta a **chi la amministra**. Il motivo di un «no»
su una proposta è ora una costante sola («rifiutata dalla pagina»), letta anche dalla pagina
invece di essere ricopiata a parole.

### Più conversazioni, nello stesso filo

La barra laterale porta ora **«Nuova conversazione»** e l'elenco delle conversazioni del proprio
filo (titolo, data relativa, quella attiva evidenziata); si può riaprire una conversazione vecchia
o cancellare quella aperta, senza toccare le altre. Ogni scrittura (nuova, riprendi, cancella)
risponde 409 se nel filo c'è già una risposta in arrivo — vale anche **durante** un turno
sincrono, non solo per quello del ponte. `DELETE /api/chat/history` **esce**, sostituita da
`DELETE /api/chat/conversations/{id}`.

### Da sapere

- Una promessa «fai» non ha mai mandato push, e continua a non mandarne: solo il racconto in chat.
- Nel filo di sviluppo (senza token), una «fai» non si esegue al suo risveglio: senza un ruolo da
  rileggere, si chiude nel dubbio.
- Per ricevere le notifiche di una promessa, la propria persona va collegata al proprio utente in
  Home Assistant (Impostazioni → Persone): il legame diretto fra un utente e un dispositivo
  dell'app non è un dato che le API di Home Assistant espongano.
- Una promessa di prima di questa fetta che si sveglia prima che il proprietario apra il pannello
  va a lui se Home Assistant dice chi è il proprietario, **uno e uno solo**: si mantiene come ogni
  altra — il soffitto riletto, l'esito nella sua chat, la push ai suoi telefoni. Se Home Assistant
  non risponde in quel momento, o i proprietari non sono esattamente uno, si chiude nel dubbio: una
  «fai» non agisce, l'esito di una «chiedi» resta solo nella pagina «Impegni». La cronologia della
  chat di prima passa invece solo alla prima apertura del pannello.

## [3.67.1] — «Trovare qualcosa» non è «trovare ciò che si cercava» (2026-09-24)

La verifica dal vivo della 3.67.0 ha detto due cose. Il ponte **scrive davvero** nel registro
(`canale=ponte`, `provider=subscription`, `modello=claude-opus-5-5`) e l'automazione disabilitata
**si dichiara** («è spenta dal 19/09» invece di essere segnalata come guasta). Ma la taverna no.

### Il ripiego non partiva mai

Il modello non cerca «taverna»: cerca **«luce della taverna»**, la frase intera. `find()` ci trova
dentro «Luce» — la luce del bagno, che si chiama proprio così — quindi il risultato non era vuoto
e il ripiego, che partiva solo sul vuoto, non si accendeva. HIRIS ha ripetuto «non c'è nessuna
luce chiamata taverna» con la correzione già installata.

Era un difetto del disegno, non del modello: **«trovare qualcosa» non è «trovare ciò che si
cercava»**. Il ripiego guarda ora le parole che `find()` **non ha consumato**, e si affianca a
`find()` invece di aspettare che fallisca.

Le parole funzionali restano fuori — sulla casa vera «della» compare in 11 nomi, «di» in 68 —
usando l'elenco che già vieta una giuntura italiana dentro un identificatore. L'elenco si è
**spostato** da `tests/` a `memory/resolver.py`, perché ora serve anche al prodotto: un cancello
chiede il suo elenco, non se ne tiene una seconda copia.

### Gli strumenti avevano due nomi

Il primo turno misurato del ponte li scriveva `mcp__hiris__search`; la catena scrive `search`.
Due nomi per la stessa cosa, e la domanda «quali strumenti non vengono mai usati» — quella che
aveva già prodotto una risposta sbagliata il 23/09 — sarebbe tornata a contare due volte lo stesso
catalogo. Il prefisso è un dettaglio del trasporto e si toglie al confine. `ToolSearch` e gli
altri strumenti propri della CLI restano come sono: è un attore diverso.

## [3.67.0] — Quattro difetti che le misure hanno trovato (2026-09-24)

Trentadue domande vere alla casa, prima sulla catena e poi sul ponte, hanno trovato quattro cose
rotte. Tre erano **dati che la casa aveva e che al modello non arrivavano**: è esattamente la
domanda per cui le misure esistono.

### Il ponte non finiva nel registro dei turni

Trentadue domande all'abbonamento Max hanno prodotto **zero righe**. Il registro ne aveva 37,
tutte della catena, e la colonna `canale` conteneva un valore solo. La chat sul ponte passa dalla
coda del ragionamento, che non tocca `misura_turno`: metà del prodotto era invisibile, e sopra
quel buco ci avevo già costruito un confronto che appaiava le domande del ponte ai turni della
catena di un'ora prima.

Adesso il ponte scrive la propria riga dall'imbuto di `_reply` — sei rami di ritorno, un punto
solo. I **carichi per giro restano assenti**, e non a zero: la CLI fa il proprio ciclo di
strumenti dentro di sé e quei pesi da questa parte non esistono. Un'assenza è una risposta, uno
zero sarebbe una bugia.

### «Ignoto» su ogni turno della catena

`misura_turno` chiede al runner chi ha risposto; il runner è `LLMRouter`, un proxy, che non lo
diceva. Lo sapeva benissimo — `backend_name`, nel ciclo di ripiego — e lo usava solo per il
registro degli esiti. Ora lo dichiara, su una ContextVar per non mescolare turni paralleli, e nel
ramo del modello chiesto per nome oltre che nel ciclo.

*Nota:* i sette `canale="catena"` letterali **non erano bugie**. Stanno tutti sul ramo catena di
un bivio il cui altro ramo è la coda. La colonna aveva un valore solo perché l'altro ramo non
veniva misurato.

### «Accendi la luce della taverna» → «non esiste nessuna taverna»

Le due luci esistevano — «Taverna 1» e «Taverna 2», vive, nell'area Cantina. `Lookup.find()`
cerca **i termini dell'indice dentro la frase**: «taverna 1» non è contenuto in «taverna», quindi
zero candidati. Catena e ponte si arrendevano uguale: non era il modello.

`search` ha ora un ripiego, `Lookup.names_containing()`, che cerca nel verso opposto. `find()`
**non cambia**: ancora i nomi nella prosa, e allargarlo farebbe agganciare a «ho pulito la cucina»
le 22 entità che portano quella parola.

Il primo disegno aveva una soglia sul numero di candidati. Misurata sulla casa vera (869 nomi, 604
parole) avrebbe buttato via le parole **più** utili — «cucina» 22, «giardino» 28, «luci» 21 —
mentre il rumore vero («reolink», «trackmix», «poe» a 166) non si distingue contando. Il tetto sta
in `search`, che dichiara sempre quando taglia.

### Un'automazione disabilitata segnalata come guasta

HIRIS diceva «Gestione antimosche ferma da undici giorni» di un'automazione che il proprietario
aveva spento lui. Lo stato arrivava dentro `behavior_states` e veniva buttato via. Ora le voci di
comportamento portano `attiva`, e la riga del nucleo dice «disabilitata».

**Solo per le automazioni**: per uno script `off` vuol dire «non sta girando adesso», che è vero
quasi sempre.

### Il divieto al posto del consiglio

Il testo di `search` a vuoto diceva già «non è detto che la cosa non esista», e il modello lo
ripeteva fedelmente — finché non aveva un compito da portare a casa. Suggeriva poi «riprova col
nome esatto», che si dice a chi il nome ce l'ha. Ora vieta la frase e indica cosa fare davvero.

## [3.66.3] — L'impronta che misurava se stessa (2026-09-24)

**La prima lettura vera dei registri ha trovato un difetto nei registri**, ed è il modo giusto in
cui doveva andare.

Il verdetto sulla leva del prefisso diceva, per la chat: *«3 impronte diverse su 3 turni →
INTERVENIRE: la cache non può colpire»*. Troppo netto per essere vero — e infatti era un artefatto
della misura.

Sulla catena il nucleo **non è un blocco a sé**: `system_parts.append(context_str)` lo infila
dentro l'unico messaggio di sistema. L'impronta lo comprendeva, il nucleo porta l'ora, quindi
cambiava a ogni turno **per costruzione**. Una misura che sembra funzionare e non misura niente —
e che avrebbe mandato la fetta successiva a cercare un colpevole dentro un prefisso che magari è
stabilissimo.

Le prove sull'impronta esistevano **solo per il percorso Anthropic**, dove il nucleo è un blocco
separato e il problema non si pone. Adesso hanno il loro gemello per la catena, e due mutazioni le
tengono oneste.

Corretta anche la sonda di sviluppo che firmava il percorso **con la query**: il server verifica
`request.path`, che la query non ce l'ha, e `/api/misure?giorni=7` prendeva 401 su una richiesta
legittima. La nota era già scritta in `scripts/misure.py`; la sonda non la seguiva.

## [3.66.2] — La rotta temporanea, perché una misura che nessuno legge non c'è (2026-09-24)

I due registri della 3.66.0 scrivevano, e **nessuno poteva leggerli**. `consumi.db` vive in
`/data` dentro il contenitore dell'add-on; `scripts/misure.py` vuole quel file; su Home Assistant
non c'è un ambiente Python in cui farlo girare.

«Zero superficie di prodotto» era stato difeso come un pregio fino a perdere il deliverable.

**`GET /api/misure?giorni=7`** restituisce i turni della finestra col carico di ognuno **legato al
suo turno** — non due liste da ricongiungere, perché una giunzione fatta due volte diverge.

**È temporanea, e lo dice tre volte**: nel modulo, nella riga che la registra, e **dentro la
risposta stessa** — chi la trova fra sei mesi deve sapere che non è un'interfaccia. Esce quando la
fase delle misure ha deciso le tre leve; la voce è nel backlog. Una prova difende la
dichiarazione, come per la riserva di «Notevole adesso»: è il solo modo perché «provvisorio» non
diventi «permanente per dimenticanza».

**Sta dietro il perimetro**, e ci deve restare: i turni portano `subject_json`, cioè chi ha
chiesto. Una prova verifica che la rotta non compaia fra le eccezioni del middleware.

`scripts/misure.py` adesso prende `--url` e `--chiave`, e **importa** `materia_firmata` da
`api/canali.py` invece di riscriverla: se le due parti divergessero, ogni firma legittima verrebbe
rifiutata e nessuno capirebbe perché.

Sei mutazioni eseguite, tutte rosse. Il cancello delle preposizioni ne ha presi due
(`GIORNI_DI_DEFAULT`, `_leggi_dalla_rotta`).

## [3.66.1] — Il bit che su Windows non si vede (2026-09-24)

`scripts/misure.py` nasce con uno shebang e **senza il bit di esecuzione**: su Windows il permesso
non esiste, `ruff` locale non dice niente, e il CI su Linux risponde `EXE001`. È la trappola che
questo progetto ha già scritto una volta — *«zero in locale non è zero, il CI comanda»* — e ci sono
ricascato dieci minuti dopo aver dichiarato tutti i cancelli verdi.

Il bit si mette **nell'indice di git** (`git update-index --chmod=+x`), che è l'unico posto dove
conta: il filesystem di Windows non lo porta. Gli altri quattro script eseguibili di `scripts/` lo
hanno già, e adesso sono cinque su cinque.

## [3.66.0] — Le misure: due registri, e tre cose che non avevano bisogno di aspettarli (2026-09-24)

Questa fetta **non ottimizza niente**. Costruisce gli strumenti per decidere *cosa* ottimizzare, e
sistema tre cose che non avevano bisogno di un numero per essere giuste.

Parte da una domanda del proprietario — «passiamo tanto ai modelli, forse troppo» — e da una
misura fatta sulla casa vera prima di scrivere una riga di disegno.

### Cosa si è misurato, e perché serviva un registro

Tre domande vere, cronometrate sulla casa:

| domanda | tempo | risposta |
|---|---:|---:|
| «che temperatura c'è in camera da letto?» | 5,9 s | 9 token |
| «quali luci sono accese in casa adesso?» | **69,1 s** | 35 token |
| «riassumimi cosa non va in casa oggi» | **132,3 s** | 391 token |

Non è la generazione. **Ogni chiamata a uno strumento è un giro completo al modello, e ogni giro
rispedisce tutto da capo** — le sedici definizioni (~13.000 token), la mappa della casa (~2.000),
la guida, la cronologia, e i risultati degli strumenti accumulati fino a lì. Il tetto è
`MAX_TOOL_ITERATIONS = 50`.

Quindi **ogni leva sui token è anche una leva sulla latenza**, moltiplicata per il numero di giri:
tagliare 8.000 caratteri non fa risparmiare 8.000, ne fa risparmiare 8.000 × N.

E non si poteva sapere quanti giri: il registro dell'add-on dice soltanto che la richiesta HTTP è
durata 69 secondi.

### I due registri

**Il turno**: specie, provider, modello, **canale**, **chi ha chiesto**, durata, **giri**, quali
strumenti e in che ordine, esito. Alimentato da `last_tool_calls`, che esisteva già in tutti e due
i runner e veniva letto soltanto per una riga di avviso quando le cinquanta iterazioni si
esaurivano. **Non si è costruito un registro: si è smesso di buttarlo.**

**Il carico, per iterazione e non per turno**: strumenti, guida, nucleo, cronologia, e **risultati
accumulati** — l'unico che cresce di giro in giro, e che nessuno aveva mai visto crescere. Una
media per turno ne avrebbe nascosto la curva.

Conservazione **30 giorni, dichiarata**: un registro di misura che cresce per sempre è il difetto
che il reperto C-6 ha chiuso ieri.

**Mai gli argomenti degli strumenti.** Un `view` porta il nome di una stanza, un `execute` un
valore impostato: sono dati personali, e questo archivio entra nei backup di Home Assistant.

### Le sei specie, che erano quattro e ne nascondevano due

Al runner arriva `agent_type`, che ha quattro valori e serve a **scegliere il modello**. Ma
`mind/observer.py` e `mind/recipe_turn.py` passano tutti e due `"observer"`: misurando su quello,
l'osservatore e le ricette sarebbero stati indistinguibili — proprio la distinzione che la fetta
esiste per vedere.

Il vocabolario giusto c'era già, ed è quello che il registro dei ripieghi usa da ieri: sei nomi,
adesso in un posto solo. E `recipe_turn.ask` ne serve **due** — le ricette e la riparazione
dell'attuatore — quindi la specie la dichiara il chiamante.

### I quattro controlli che dicono dove intervenire

Le regole di decisione sono state scritte **prima** di guardare i numeri, apposta: decidere dopo
averli visti vuol dire farsi convincere di ciò che si pensava già.

- **`prefix_hash`** — l'impronta di ciò che dovrebbe restare uguale fra un turno e l'altro. Sulla
  catena il 74% della materia in ingresso si paga a prezzo pieno, e quel caching è implicito e per
  prefisso: se l'impronta cambia, la cache non può colpire e il colpevole è dentro. Se resta
  uguale, non è roba nostra. Una domanda che oggi è un'ipotesi, e domani sarà una riga.
- **`tools_sent`** — quante definizioni spedite, contro quante usate. La differenza × i giri **è**
  lo spreco, calcolabile prima di toccare niente.
- **`channel`** — quale dei **quattro** composer ha spedito. Sono già divergiti una volta
  (`tests/test_composition_order.py`), e senza questa colonna «ponte e catena mandano la stessa
  cosa?» resta una speranza.
- **`subject_json`** — chi ha chiesto, con la stessa forma del soggetto della cronaca. Oggi la chat
  è una sola; quando ne arriverà una seconda — Retro Panel accanto alla propria — `species="chat"`
  le avrebbe schiacciate insieme.

E **`scripts/misure.py`**, che stampa i verdetti invece dei numeri, con le soglie in chiaro: la
domanda si calcola sempre allo stesso modo, e il giorno in cui dirà «non intervenire» non si potrà
far finta di niente. Zero superficie di prodotto: nessuna rotta, nessuna pagina.

### «Notevole adesso» non è più vuota per costruzione

Il nucleo della casa vera chiudeva così:

    Il nucleo superava il tetto di 6800 caratteri:
    19 elementi notevoli non inclusi; 2 voci di comportamento non incluse.

E la sezione che dovrebbe dire *cosa sta succedendo adesso* era **vuota**. Non un guasto: gli
elementi notevoli sono i primi a essere tagliati, e su una casa di quella taglia il tetto morde
sempre — quindi quell'intestazione prometteva una cosa che non arrivava mai.

Adesso ha una **riserva minima** che il taglio non tocca, sul modello di quella che la mappa aveva
già. **Il numero è dichiarato provvisorio e non è misurato**: quanto valga davvero lo diranno i
registri che partono con questa stessa fetta, e una prova impedisce che «provvisorio» diventi
«permanente per dimenticanza».

**Il prezzo è scritto**: a tetti strettissimi quei tre posti battono i ricordi. Al tetto vero di
6.800 non succede.

### Gli archivi dismessi se ne vanno

Undici file erano dichiarati morti nel codice, annunciati a ogni avvio e tenuti per sempre, per una
regola scritta: «mai dati utente in `/data`».

Ma quella regola era già stata contraddetta ieri, da noi: `vault.db` è stato cancellato con la
fetta 7. Due politiche per la stessa situazione, e nessun criterio che le separasse.

Eccolo, e adesso è scritto: **un archivio che nessun codice legge più non è un dato dell'utente, è
un residuo** — e un residuo entra nei backup di Home Assistant, che non sono cifrati se non ci
metti una password. Il reperto C-4 ne ha escluso il solo `claude`; il C-6 ha dichiarato la
conservazione delle sette tabelle **vive**, e questi file non sono tabelle di nessun archivio vivo:
non avevano né una dichiarazione né un cancellatore.

Dieci su undici se ne vanno, dicendo quale file e quanto era grande. **`chatbots.json` resta**, per
decisione del proprietario: contiene il prompt personalizzato salvato sul bot di default, e va
guardato prima. Un residuo si cancella quando è morto **e** quando qualcuno ha deciso.

### Confermare non costa più tre turni

Ogni conferma di una costruzione costava **tre turni invece di due**, sistematicamente. La catena,
tutta osservata:

1. al turno N `propose` restituisce `proposta_id` **in un risultato di strumento**;
2. la cronologia della chat salva solo testo, quindi al turno N+1 l'id **non c'è più**;
3. nessuno strumento elencava le proposte in sospeso, quindi era irrecuperabile;
4. il modello rigenerava la proposta, che nasceva **in quel turno**;
5. il cancello del consenso la rifiutava — correttamente — perché era lo stesso turno.

Il codice lo sapeva già, scritto per un'altra ragione: *«la cronologia porta solo messaggi
utente/assistente, un `proposta_id` non ci arriva mai»*. Nessuno aveva tirato la conclusione.

Il pattern che funziona era nello stesso catalogo: `cancel` dice «prendi l'id da `agenda`», e
`agenda` esiste. Per le proposte non era mai stata costruita.

**La via scelta è la più economica**: l'id diventa facoltativo. Senza, si conferma l'unica proposta
in sospeso nata in un turno precedente; con più d'una, **il rifiuto le elenca** — l'elenco arriva
quando serve e costa zero quando non serve. Nessun diciassettesimo strumento, che si sarebbe pagato
a ogni turno per sempre.

### La CLI del ponte, finalmente

Da **2.1.276 a 2.1.281**. Era stata rimandata **undici volte**, e la condizione scritta nel backlog
era «il prossimo rilascio che non porti una fetta di sicurezza»: lo sprint è chiuso, questa è la
fetta delle misure, e la condizione è diventata esigibile.

Quattro uscite saltate (277, 278, 279, 280) — è il prezzo del rimando ripetuto: più si aspetta, più
grande è il salto che si prende in una volta. **Il cancello dei componenti tace per la prima volta
da undici rilasci**: questo push non porta `HIRIS_COMPONENTI_OK=1`.

### Le prove

**Quarantasei mutazioni eseguite.** Undici sono sopravvissute al primo giro, e i modi in cui le
prove sbagliavano si ripetono — sono gli stessi di ieri:

- **guardare il file invece del comportamento**: una prova contava le occorrenze di `frase=` nel
  sorgente, e togliendone una ne restavano comunque due. Adesso si guarda l'**albero sintattico**;
- **provare i pezzi e non il filo**: l'archivio sapeva scrivere e i runner sapevano contare, ma
  nessuna prova li attraversava — togliere l'inoltro non faceva cadere niente;
- **una prova che si misura su sé stessa**: «la riserva è piccola» confrontava con la costante che
  doveva controllare, quindi alzandola si alzava anche il limite;
- **cercare una parola invece di un'affermazione**: la prova che difende «provvisorio» passava
  anche cancellando la dichiarazione, perché la stessa parola compariva in una frase accanto;
- **uno scenario che non distingue più**: la prova sul taglio raggruppato chiedeva che l'escluso
  fosse un multiplo — vero solo finché la sezione veniva svuotata *per intero*. Adesso verifica
  l'invariante: quello che resta più quello che manca fa il totale.

E due cose che il codice ha insegnato a chi lo stava scrivendo:

- il raccoglitore della misura era posato su un attributo del runner — che è **costruito una volta
  e vive quanto l'add-on**: due turni in parallelo si sarebbero sovrascritti a vicenda. La cura era
  già scritta in quel file per `last_tool_calls`, con una `ContextVar` di modulo, e il commento che
  la spiega era lì da leggere. Adesso c'è una prova che fa girare due turni insieme;
- il cancello dei doppioni ha preso **due funzioni identiche con due nomi diversi** al primo giro,
  scritte a dieci minuti di distanza da chi credeva di stare attento.

`4786 passed, 3 skipped` · `512 JS pass`. Il censimento sale da 38 a **39**, e il reperto è
dichiarato: `payloads()` è un lettore il cui unico consumatore è uno script, e il perimetro del
censimento è `hiris/app/` — resterà così finché nessuna pagina leggerà le misure.

### Cosa NON c'è dentro, e perché

Le tre leve vere restano fuori, e si decidono coi numeri: **il sottoinsieme degli strumenti per
specie** (il più grosso su entrambi gli assi), **la potatura della mappa**, **il prefisso della
catena al 74%**. Toglierle al buio significa spegnere un turno che serviva.

E resta fuori la domanda grossa — *serve un'altra tecnologia per la base dati?* La risposta
provvisoria è **no**: l'architettura mappa + strumenti è già quella che un «second brain» o un
grafo servirebbero a ottenere, e i difetti misurati non sono difetti di tecnologia. Ma quella
risposta dipende da un dato che non esiste ancora — **se `search` e `view` trovano la cosa giusta
al primo colpo** — e adesso c'è il registro che lo produrrà.

## [3.65.1] — Il filo che si spezzava proprio dove toglie (2026-09-23)

Trovato **verificando dal vivo la 3.65.0**, non da una prova.

`Workshop.restore` accettava un soggetto e **non lo passava ad `apply`**: ogni ripristino scriveva
in cronaca una riga senza chi l'aveva chiesto. Il parametro arrivava fin lì e si fermava.

La scheda A-1 del registro dei rischi dichiarava il contrario, ed è chiusa dal 21 settembre: «il
filo arriva dal confine fino all'atto: `execute`, `apply`, **`restore`** e i loro rami di
fallimento». Era vero per due su tre.

E pesa proprio dove pesa di più: **disfare è l'atto su cui «chi è stato?» conta davvero**, perché
toglie qualcosa che c'era.

### Perché nessuna prova lo vedeva

Le prove del soggetto esercitavano il `Journal` **da solo**: gli passavano un soggetto e
controllavano che lo scrivesse. È necessario, e non basta — un archivio che sa scrivere una colonna
non dice niente su chi gliela passa. Il filo, da un capo all'altro, non lo percorreva nessuno.

L'ha trovato un **ripristino vero sulla casa vera**: disfatta l'automazione di prova della
verifica di B-5, e letta la riga che ne era uscita. `soggetto: null`.

Adesso c'è una prova che parte da `propose`, applica, ripristina, e va a leggere la cronaca — il
filo invece dei suoi pezzi. Due mutazioni eseguite, tutte e due rosse.

## [3.65.0] — Il consenso, e lo sprint sicurezza chiuso davvero (2026-09-23)

Ottava fetta, e l'ultima. Un reperto solo — **B-5** — che non era stato rimandato: era stato
**saltato**. Venticinque reperti nel registro, ventiquattro con una nota di chiusura o di ritiro,
e uno senza niente. Se n'è accorto il conto fatto per rispondere alla domanda «cosa serve per
chiudere lo sprint».

### «In mezzo c'è stato un turno» non è «in mezzo c'è stato un sì»

Il cancello dell'officina verifica che una conferma arrivi in un turno **diverso** da quello in cui
la proposta è nata. Non verifica che tu abbia detto di sì, e **non può**: `confirm` è uno strumento
del modello. Turno N propone, al turno N+1 tu scrivi «grazie», il modello chiama `confirm`, e
l'oggetto viene scritto.

Il registro dei rischi proponeva due vie e lasciava la scelta al proprietario, perché **qui la
restrizione costa qualcosa**. La scelta è caduta sulla seconda: la cronaca registra
`confirm_phrase`, cioè **la frase su cui l'oggetto è nato**.

Non impedisce niente, ed è il punto. Un'autoconferma resta possibile e smette di essere invisibile:
«grazie» scritto accanto a un'automazione appena creata è una domanda che si pone da sola. L'altra
via — togliere `confirm` al modello e confermare solo dalla pagina — era la difesa forte, e costava
un uso vero: HIRIS non avrebbe più potuto completare una costruzione dentro la conversazione.

Tre dettagli che il disegno ha deciso, e nessuno è cosmetico:

- **si chiama `confirm_phrase`, non `frase`**, perché `propose` ha già un campo `frase` ed è *la
  frase che ha chiesto la costruzione*. Due fatti diversi non condividono una parola: si separano
  alla fonte, mai a valle. In inglese perché `action/` è un ambito già convertito — il cancello
  della rinomina ha preso il nome italiano al primo giro, che è il suo mestiere;
- **l'assenza non si finge.** Dalla pagina la chiave non c'è, perché il clic *è* il sì; da una
  promessa notturna o da un servizio via MCP non c'è, perché non c'è nessuna persona che parli. E
  «non c'è» non è `""`, che si leggerebbe come «ha detto niente»;
- **la frase si taglia, e il taglio si dichiara.** La cronaca la rilegge `logbook`, che la porta al
  modello: novanta giorni di muri di testo incollati sarebbero carico a ogni turno. Tagliata senza
  marcatore sembrerebbe la frase intera, e si giudicherebbe su metà di ciò che è stato detto.

### Quattro documenti che dicevano il falso

- Il **§10 del registro dei rischi** si intitolava «La decisione ancora aperta» e annunciava B-2
  come «il prossimo passo» — mentre B-2 era chiuso da un giorno, e *non* come quella sezione
  prevedeva. Non nominava affatto B-5. Adesso porta le date di tutte e due le decisioni, e
  dichiara che non ne resta nessuna aperta.
- Il **§11 dell'altro documento** ripeteva la stessa affermazione scaduta.
- La voce **«La sicurezza» nel backlog** descriveva ancora lo sprint al futuro, e il reperto che
  l'aveva aperta — «HIRIS non ha nessuna lista di servizi vietati» — ha avuto una risposta che non
  è quella che si aspettava: **la lista non è stata scritta, ed è deliberato.** Un divieto per
  elenco è aggirabile per costruzione; al suo posto l'anteprima dice quali servizi il corpo chiama
  e quali *compaiono*, c'è un freno di ritmo per entità, e adesso la cronaca porta la frase. Si è
  scelto di rendere visibile invece di vietare, perché il divieto lo si aggira e la visibilità no.
- Il rimando di **«Rifalla»** era stato dichiarato scritto nel backlog il 23/09, e **non c'era**:
  il commit della 3.64.0 toccò quel file per il solo rimando della CLI. Adesso c'è.

### La fetta 2 esce dallo sprint, dichiarata

«Retro Panel si accoppia e firma» **non chiude nessun rischio**: la convivenza col segreto condiviso
è finita su una *misura* — il registro dell'add-on ha smesso di nominare chiunque non firmasse — e
da allora la porta è chiusa per tutti. Quel che manca non è una difesa, è una **capacità**: finché
Retro Panel non si accoppia non può più parlare con HIRIS. È lavoro di prodotto su due repository,
ed è nel backlog con cosa serve per farlo.

### Le prove

Tredici mutazioni eseguite, tutte rosse — ma **tre sono sopravvissute al primo giro**, ed erano le
tre che contano: il dispatcher che non inoltra la frase, e i due rami della chat che non la passano.
Togliendo uno qualunque di quei tre fili la funzione è morta, e nessuna prova lo vedeva.

Il difetto era lo stesso in tutti e tre i casi: **guardare il file invece del comportamento**. La
prova sui due rami contava le occorrenze di `frase=` nel sorgente, e togliendone una ne restavano
comunque due — il conteggio tornava. Adesso si guarda l'**albero sintattico**: ogni chiamata a
`create_tool_dispatcher` dentro il modulo della chat deve portare `frase`, e sono i *chiamanti* a
essere contati, non le occorrenze di una stringa. E il filo in mezzo ha una prova che lo attraversa
per intero, chiamando lo strumento `confirm` con il nome che usa il modello.

### Un cancello che era diventato cieco senza dirlo

Cinquantuno righe aggiunte in cima a `workshop.py` hanno fatto scivolare il cancello degli
apostrofi, che sorvegliava cinque intervalli **a numeri di riga**: ha cominciato ad arrossire su due
frasi che nessuno aveva toccato. È la terza volta — le prime due il 22/09, su un altro file — e la
cura era **già scritta in quello stesso file, quindici righe più giù**: `ancora()`, che trova
l'intervallo dal contenuto invece di contarlo. Una cura scritta e non applicata dove serviva è una
cura che non c'è.

Ma ancorare non bastava, e si è visto misurando: `ancora()` fissa l'**inizio** al contenuto e poi
conta le righe. `apply` era cresciuta di quindici righe di docstring, il conteggio ne teneva ancora
121, e **le ultime quindici righe della funzione avevano smesso di essere sorvegliate** — in
silenzio, proprio sulla coda, che è dove una funzione mette le frasi che l'utente legge. Un
intervallo che si ricalcola all'inizio ma non alla fine invecchia come uno scritto a mano: più
lentamente.

Adesso le quattro funzioni si leggono dall'**albero sintattico**, da `def` a fine corpo. Verificato
iniettando un'elisione dritta dentro una stringa nella **coda** di ciascuno dei cinque intervalli:
il cancello arrossisce 5 volte su 5, compresa la riga che il conteggio non vedeva.

**Lo sprint sicurezza è chiuso.** Otto fette, venticinque reperti, quattro classi: tutti chiusi, o
ritirati con la misura accanto. Nessuna decisione di disegno resta aperta.

## [3.64.1] — Il pin che il Supervisor non poteva leggere (2026-09-23)

La 3.64.0 non si è installata. L'add-on è rimasto sulla 3.63.0 — il Supervisor aveva fatto il
backup prima di provarci e ha tenuto l'immagine vecchia, quindi non si è perso niente — e la
costruzione è morta con `/bin/ash: pip3: not found`.

`pip3` non c'entrava niente. La 3.64.0 fissava l'immagine di base **per impronta** in `build.yaml`
(reperto D-3), e il Supervisor valida quel campo con una regex che **non ammette `@`**: un'impronta
lì è un valore non valido. La parte che fa danno è come reagisce — **non si ferma**: scrive un
avviso nel registro e prosegue **con i valori di default**, cioè `ghcr.io/home-assistant/base:latest`,
che è Alpine nuda senza Python. Tre passi dopo il primo `pip3` non trovava niente.

Un controllo che avvisa e tira dritto è peggio di uno che manca: sposta il guaio lontano da dove
sta, e l'errore che si legge non nomina la causa.

Il pin adesso vive nel **`Dockerfile`**, uno stadio per architettura, dove Docker l'impronta la
accetta — ed è anche dove il Supervisor stesso chiede di mettere i parametri di costruzione, in una
riga che stampava a ogni giro. D-3 resta chiuso: l'immagine è fissata per impronta come doveva
essere, con l'etichetta leggibile accanto.

**Provato su Docker vero prima di rilasciare**, con la stessa riga di comando che usa il
Supervisor: base giusta, `Python 3.13.14`, Alpine `3.21.7`. E lo stadio dell'altra architettura non
viene nemmeno scaricato.

### Le prove

Il difetto è passato attraverso quattro prove verdi, e vale la pena dire perché. Dicevano tutte la
stessa specie di cosa — *c'è un'impronta*, *le due differiscono*, *l'etichetta è nel commento*, *il
cancello legge la riga*: asserivano **il fatto che volevamo**, nessuna asseriva **la proprietà che
lo fa funzionare**, cioè che quello che scriviamo lo accetti chi lo legge.

Adesso `tests/test_immagine_di_base.py` esegue la **regex vera del Supervisor**, copiata dal suo
sorgente e non riscritta, su ciò che `build.yaml` dichiara. E una prova sorella le chiede di
**rifiutare il valore esatto che ha rotto la 3.64.0**: senza, una regex addolcita lascerebbe
passare tutto, e un controllo che accetta tutto è un controllo che non c'è.

Due prove nuove guardano la proprietà invece del fatto: ogni architettura **dichiarata in
`config.yaml`** deve avere il suo stadio — non «due stadi», quelli veri — e il cancello del
rilascio viene **interrogato**, non più cercato con due parole nel suo sorgente. Quelle due parole
c'erano già per altre ragioni: la prova sarebbe rimasta verde anche se il cancello avesse smesso di
guardare.

Tredici mutazioni eseguite, tutte rosse. E una **non ha ucciso la prova sotto cui l'avevo
dichiarata**: rimettere l'etichetta al posto dell'impronta fa sparire lo stadio, quindi a prenderla
è la prova che conta gli stadi, non quella che ci guarda dentro. È scritto nel docstring così com'è
andata, invece di spostare la riga e far tornare i conti.

## [3.64.0] — I dati e la fornitura: lo sprint sicurezza è chiuso (2026-09-23)

Settima e ultima fetta. Sette reperti, e la domanda che li tiene insieme non è «chi può entrare»
ma **cosa esce, dove resta, e chi te lo dice**.

### Dove va il tuo dato, detto dove decidi

La riga di privacy c'era già nella pagina del Supervisor. Ma quella è la pagina dove si **incolla
una chiave**: chi risponde lo decidi nella pagina Modelli di HIRIS, e lì non c'era scritto niente.
Adesso ogni riga della catena porta la sua: dove passano i tuoi messaggi, sotto quali condizioni, e
per Ollama che **non escono di casa**. Il Piano Max ha una frase sua, perché le sue condizioni di
conservazione sono diverse da quelle dell'API a consumo, ed è esattamente la differenza che una
frase buona per tutti e due nasconderebbe.

### I giri che ti costano, contati

Il passaggio dal forfait al consumo si annunciava in chat, sulle promesse e sull'osservatore.
Analista, attuatore e ricette finivano **solo nel registro** — e quei tre girano di notte, senza
nessuno davanti allo schermo: i ~35.000 token dell'analista potevano passare a consumo e te ne
accorgevi dalla bolletta.

Adesso tutte le porte passano da un imbuto solo, e i ripieghi si contano nella pagina **Consumi**,
per giorno, per agente e per motivo: un giro e duecento giri sono due storie diverse. Finché la
dichiarazione è stata una riga di log copiata a mano in sei posti, tre copie su sei sono rimaste
indietro — è il difetto, non l'aneddoto.

E **«Rifalla»** era la settima porta verso un modello, l'unica che non chiedeva chi risponde: su una
casa che gira sul Piano Max ogni giro finiva a consumo in silenzio. Adesso lo dice, con parole sue
— il piano non ha fallito, è la porta che risponde subito mentre il piano risponde in differita.

### Cancellare cancella, e conservare si dichiara

- La **risposta del modello** restava in coda fino a sette giorni, anche dopo che avevi cancellato
  la conversazione. Adesso si dimentica un quarto d'ora dopo la consegna — non subito, perché un
  ricaricamento della pagina rifà la stessa domanda e una risposta svuotata all'istante tornerebbe
  come «non è arrivata in tempo».
- **Ogni archivio dice per quanto tiene.** Sei su sette restano per sempre, e adesso lo
  dichiarano con la loro ragione; i tentativi diagnostici scadono a trenta giorni. Il punto non è
  aver aggiunto sette cancellatori: è che nessuna tabella resta senza una decisione scritta
  accanto.
- La conferma di «cancella la conversazione» dice anche **cosa resta**: i ricordi non si toccano,
  e si tolgono dalla pagina Memoria.
- **`vault.db` si cancella.** Prima lo si annunciava in una riga di log: conteneva dati personali
  in chiaro di un'installazione vecchia, nessuno lo leggeva più, e decidere avrebbe richiesto di
  aprire un file SQLite dentro il contenitore. Adesso HIRIS decide, e dice cosa ha cancellato.

### Backup, registro, segreti

- **I backup non portano più via la sessione del Piano Max.** Un backup di Home Assistant non è
  cifrato se non gli metti una password, e la doc di HA consiglia di copiarlo su un disco remoto:
  quella sessione, ripristinata altrove, funziona. Gli archivi della casa restano dentro — un
  backup che non riporta i tuoi ricordi non è più sicuro, è rotto. Il prezzo è scritto: dopo un
  ripristino il Piano Max va ricollegato.
- **Il livello `debug` non porta più il prompt nel registro.** È a un clic, e il registro è il file
  che si incolla in una segnalazione: gli SDK installati ci stampavano il corpo intero delle
  richieste. Il debug di HIRIS resta debug; il pavimento è per le librerie.
- **Un segreto numerico adesso viene oscurato.** `1234` e `"1234"` si riconoscono tutti e due,
  perché Home Assistant restituisce l'uno o l'altro. Il prezzo è dichiarato: un `1234` innocente
  sparisce se lo hai messo fra i segreti — la dichiarazione è tua.

### L'immagine e i caratteri

- **L'immagine di base è fissata per impronta**, con l'etichetta scritta accanto. Due costruzioni
  della stessa versione di HIRIS contenevano potenzialmente due CPython diversi. Il cancello del
  rilascio interroga adesso anche il registro delle immagini: «fissato per impronta» non deve
  diventare «fermo da un anno».
- **I caratteri stanno dentro l'add-on**: 138 KB, solo latino. Prima li chiedeva a Google a ogni
  apertura — che raccontava a un terzo quando la tua casa è sveglia, e lasciava HIRIS senza i suoi
  caratteri quando la rete è giù. La politica dei contenuti si è chiusa di conseguenza.

### Le prove

Quarantotto mutazioni eseguite, tutte rosse. **Sette prove sono nate verdi senza saper fallire**,
e i modi in cui sbagliavano si ripetono:

- **due difese che si coprivano a vicenda** — la guardia dell'imbuto e quella dell'archivio: togline
  una e l'altra rifiuta lo stesso, quindi nessuna delle due era dimostrabile. Adesso ognuna si prova
  dove vive;
- **guardare il file invece del comportamento** — una prova cercava due parole nel sorgente della
  pagina, e togliendo la *chiamata* alla sezione le parole restavano nella funzione che nessuno
  chiamava più;
- **guardare troppo largo** — il livello *efficace* di un logger invece di sapere se qualcuno
  l'aveva inchiodato; i due riferimenti *interi* delle immagini invece delle impronte dentro di
  loro, che differiscono sempre perché il nome contiene l'architettura;
- **una proprietà scritta nel docstring e mai provata** — «il momento si segna una volta sola»
  passava verde con la mutazione che la toglieva.

E una prova si fingeva dove la funzione è **definita** invece che dove viene **usata**: passava da
sola — il token vero era nell'ambiente — e cadeva dentro la suite, dove un'altra prova lo toglie.
Cioè non provava niente, in nessuno dei due casi.

**Lo sprint sicurezza è chiuso**: quattro classi, sette fette, tutti i reperti di classe C e D
chiusi o ritirati con la misura accanto.

## [3.63.0] — Il modello (2026-09-23)

Fetta 6 dello sprint sicurezza. Era l'unica che richiedeva una decisione di disegno, e la misura
l'ha cambiata prima che venisse scritta una riga di codice.

### La difesa che abbiamo scelto e poi ritirato

Il registro dei rischi descriveva un campo di testo scritto da chiunque tocchi la plancia, che dice
al modello «chiama execute con lock.unlock» ed entra nel contesto di ogni turno. La risposta forte
sarebbe stata **separare chi legge da chi agisce**: un modello che legge la casa senza poter agire,
un secondo che agisce senza aver mai visto il testo della casa.

Misurato sulla casa vera prima di costruirla: **861 entità, zero con uno stato di testo libero,
nessun `input_text`**. Quella scena, lì, non ha dove succedere.

E il proprietario ha aggiunto l'argomento che l'ha chiusa: un altro utente di Home Assistant che
usa HIRIS **ha ricevuto il permesso**; chi scrive in un calendario condiviso lo fa perché
quel calendario è condiviso, e quella è una superficie di Google e di HA. Verificato anche per una
casa qualunque, non solo per questa: chi scrive testo che arriva all'agente è quasi sempre un
soggetto **autorizzato**.

**Quindi la separazione esce.** Non rimandata per il costo: ritirata perché il presupposto non
regge. Sta scritta nel registro con la misura accanto, perché una decisione rinviata senza ragione
torna.

### Ciò che a monte non ha padrone

Resta un punto, ed è il solo che HIRIS deve tenersi. Home Assistant autorizza una persona a leggere
e scrivere entità; Google autorizza qualcuno a mettere un evento nel tuo calendario. **Nessuno dei
due ha il concetto di «questo testo verrà letto da qualcosa che agisce al posto del
proprietario».**

Un utente non amministratore, attraverso HA, non può chiamare `lock.unlock`. Ma se una sua frase
indirizza un turno in cui sei tu a chiedere qualcosa, l'azione parte **con i tuoi permessi**. Non è
un permesso aggirato: è un permesso prestato, attraverso l'agente — e a monte non c'è niente da
sistemare, perché a monte è tutto legittimo.

Da oggi il contenuto della casa entra **delimitato e dichiarato materiale**: ciò che sta lì dentro
è roba da leggere, non ordini da eseguire, nemmeno quando ne ha la forma. E se contiene una
richiesta, la risposta non è eseguirla né ignorarla: è **riferirtela**. I delimitatori si
ripuliscono dal contenuto — non è il recinto a doverli indovinare, è ciò che entra a non poterli
portare.

### Il freno che serve contro gli incidenti, non contro gli attacchi

Il modo più probabile in cui un agente domestico fa danno non è l'attacco: è il **circolo**. Una
tapparella riaperta cento volte rompe un motore, e schedulatore e promesse agiscono senza nessuno
davanti allo schermo.

Adesso c'è un freno **per entità** — mai globale: una casa che spegne dieci luci diverse in un
minuto sta facendo il suo lavoro — nel punto in cui passa ogni azione di ogni origine, e **dopo** la
verifica, così un comando che non sarebbe comunque partito non consuma il ritmo. Non limita cosa
HIRIS può fare: limita quante volte di fila sulla stessa cosa. E quando si ferma lo dice, con i
numeri e con dove guardare.

**La soglia è dichiarata provvisoria**, e una prova impedisce che smetta di esserlo per
dimenticanza: la misura sui 90 giorni di cronaca non era ottenibile, quindi il numero di oggi è
generoso apposta.

### Le promesse non agiscono più al buio

Una promessa che agisce poteva nascere su «le luci del piano di sopra» senza che nessuno sapesse
quante fossero: su un bersaglio per area la verifica alla nascita si fermava, e la risoluzione
arrivava trenta giorni dopo, al risveglio.

Adesso il bersaglio si conta **anche alla nascita**, il numero si conserva, e al risveglio si
dichiara **se è cambiato** — in tutti e due i versi: più entità è il caso che preoccupa, meno entità
è il caso che inganna, perché una promessa che tocca una lampadina invece di tre ha fatto un terzo
del lavoro e tacerlo la fa sembrare riuscita.

Non toglie niente: se il conteggio non riesce, la promessa nasce lo stesso.

Quindici mutazioni eseguite, tutte rosse. Quattro prove sono nate verdi senza saper fallire —
corrette, con scritto accanto dove guardavano male.

## [3.62.0] — L'ingresso della catena (2026-09-22)

Fetta 5 dello sprint sicurezza, e sono i due reperti col miglior rapporto fra danno chiuso e costo.

### Il testo più ostile della casa non arriva più grezzo al modello

Tre porte lo consegnavano intatto, e nessuna delle tre è un caso limite:

- **`system_log`** dava `message` e `exception` — tracce di eccezione intere, da un componente
  qualunque, anche di terze parti;
- **`automation_trace`** dava `config` (coi segreti **già risolti da Home Assistant**) e
  `variables.trigger`, cioè **il carico che ha acceso l'automazione**: il corpo di un webhook, un
  messaggio MQTT, il testo di un SMS. Lo scrive un dispositivo di rete, non tu;
- il **corpo** di un'automazione, esente per una ragione scaduta: «è un file locale che il
  proprietario modifica». Dal 10 settembre il corpo arriva da `automation/config`, quindi anche da
  un blueprint importato da un indirizzo di community.

Tutte e tre chiamabili **anche dal turno di una promessa notturna**, quando nessuno sta guardando.

Adesso passano dal confine: segreti sigillati, iniezioni filtrate, tetto dichiarato. Le tracce di
eccezione tengono la **coda** invece della testa — una traccia dice in fondo la cosa che serve — e
il corpo si filtra **dove si compone per il modello**, non dove si archivia: quel corpo lo legge
anche l'officina come «prima» di un ripristino, e sanificarlo in archivio scriverebbe «[FILTERED]»
dentro una tua automazione vera.

### L'anteprima dice cosa chiamerà, non quante cose

Per approvare una proposta leggevi `alias · triggers: 1 · actions: 2`. **Conteggi.** In nessun punto
dell'interfaccia vedevi le azioni che stavi approvando — e uno `shell_command` dentro il corpo passa
la validazione di Home Assistant, è valido, e crea in casa un oggetto permanente che chiama un
servizio che la porta diretta non avrebbe potuto chiamare.

Adesso l'anteprima e il pannello «Dettagli tecnici» nominano i servizi, e soprattutto quelli che
**compaiono** rispetto a prima. Non è una restrizione: il sì c'era già, era disinformato.

Quindici mutazioni eseguite, tutte rosse.

## [3.61.1] — Il binario nativo (2026-09-22)

**La 3.61.0 non si installava.** La costruzione dell'immagine falliva con:

```
Error: claude native binary not installed.
```

`--ignore-scripts` non si può usare per `@anthropic-ai/claude-code`: quel pacchetto **ha bisogno**
del proprio script di post-installazione, che mette a posto il binario nativo. Il costo di vietarlo
non era zero come scritto — era la CLI che non esiste.

**La rete ha tenuto.** Il `--version` messo nella stessa istruzione l'ha preso al momento della
costruzione: nessuna immagine rotta è mai uscita, e l'add-on ha continuato a girare sulla 3.60.1.
È esattamente il motivo per cui quella riga è stata scritta — la rete che al reperto A-2, stamattina,
era mancata.

`--ignore-scripts` resta dove funziona e serve: sul `npm ci` del CI, dove i pacchetti sono attrezzi
di prova e dove quel codice girerebbe col token del lavoro in mano.

Quella metà del reperto D-4 resta **aperta e dichiarata**, invece di essere finta chiusa.

## [3.61.0] — La fornitura (2026-09-22)

Fetta 4 dello sprint sicurezza: **cosa l'add-on si porta dentro, da dove arriva, e chi lo guarda.**

### La misura che mancava, e adesso si ripete

Le CVE non erano **mai** state scansionate: l'audit di sicurezza non aveva rete e non ha inventato
numeri. «Sconosciuto» non è «nessuno», ed era l'unica classe del registro dove si sapeva di non
sapere.

Prima misura, con rete: **zero vulnerabilità note** — su 34 pacchetti Python di produzione
(transitive comprese), sull'albero di sviluppo, e sugli 82 pacchetti JavaScript.

Il valore di quel numero dura un giorno. Da oggi la scansione è un lavoro del CI e gira **anche a
calendario**: il mondo delle vulnerabilità cambia senza che noi tocchiamo una riga.

### L'immagine si alleggerisce di quindici pacchetti

`model2vec` era una dipendenza di produzione — installata a casa di chi usa HIRIS — per un percorso
**dichiarato inerte**: nessun codice chiama più `embed()`. Si tirava dietro `numpy`, `tokenizers`,
`safetensors`, l'albero di HuggingFace: **quindici pacchetti su quarantanove**, cioè quindici alberi
da sorvegliare in cambio di zero funzioni.

Esce. I due provider locali degradano adesso allo stesso modo — erano due casi diversi per caso — e
chi ne aveva scelto uno trova un ripiego e una frase che dice cosa funziona davvero, non un add-on
che non parte. Se un giorno i vettori si accendono, la libreria torna con la decisione che li
accende.

### La CLI del ponte non si cerca più in `PATH`

Si installava fidandosi degli script di post-installazione del registro npm, e si risolveva dal
percorso di ricerca. Adesso: `--ignore-scripts`, un collegamento fisso accanto al prodotto, e un
`--version` nella **stessa istruzione** — se spegnere gli script rompesse la CLI, a rompersi è la
costruzione dell'immagine e non esce niente verso nessuno.

### Il CI non eredita più i permessi del repository

`permissions: contents: read` in testa, e ogni azione **fissata per impronta**: un'etichetta è un
puntatore che qualcuno può spostare, e il giorno in cui lo sposta il CI esegue codice diverso con lo
stesso nome.

### E un cancello che si rompeva da solo

Il controllo sugli apostrofi sorvegliava certe righe **per numero**: due volte in un giorno quei
numeri sono scivolati su una frase che non dovevano guardare, perché qualcuno aveva aggiunto righe
più in alto. Adesso si àncora al contenuto — ciò che si sposta resta sorvegliato da solo — e una
prova controlla che nessuno rimetta i numeri.

Tredici mutazioni eseguite, tutte rosse.

## [3.60.1] — La verifica che non potevo fare (2026-09-22)

**Correzione urgente della 3.60.0, che chiudeva il proprietario fuori dal proprio pannello.**

Per stringere il perimetro dell'ingress, la 3.60.0 chiedeva al Supervisor se riconoscesse il
biscotto di sessione. La rotta esiste, il contratto è quello, e il biscotto arriva davvero
all'add-on: tutto verificato sulla sorgente prima di scrivere una riga. **Ma quella rotta è
riservata a Home Assistant Core** — in `supervisor/api/middleware/security.py` non combacia con
nessuna lista permissiva e cade nel controllo finale, che nega. Il Supervisor rispondeva **403**, e
HIRIS trattava ogni richiesta del pannello come se venisse da un estraneo.

Era stata verificata l'esistenza della rotta e il suo contratto, **non** che il nostro chiamante
avesse il diritto di chiamarla. Una verifica che si ferma un gradino prima di «e io, posso?» non ha
verificato la cosa che serviva.

### Cosa fa adesso

Si risolve il nome `supervisor` e ci si fida di **quell'indirizzo soltanto**. È lui a inoltrare
l'ingress, e la differenza con prima è tutta lì: non più la rete Docker intera, dove vive ogni
add-on installato — il buco che il reperto A-2 descriveva.

L'indirizzo si **risolve** invece di ricopiarlo in una costante: un indirizzo scritto a mano diventa
falso il giorno in cui cambia, e quel giorno l'ingress smetterebbe di funzionare senza dire perché.

E se la risoluzione non riesce, si torna alle reti configurate **dichiarandolo nel registro**, che
all'avvio dice sempre di quanto ci si sta fidando oggi. È la riga che alla 3.60.0 mancava: un guasto
nella verifica non deve poter chiudere il proprietario fuori dal proprio pannello.

## [3.60.0] — Il perimetro (2026-09-22)

Fetta 3 dello sprint sicurezza: tre reperti del registro dei rischi, che sono lo stesso lavoro visto
da tre lati — **come si dimostra di essere chi si dice**.

> **Se avevi integrato HIRIS con `internal_token`**, quell'opzione non esiste più: l'integrazione
> riceve un 401 che le dice cosa fare. Si accoppia dalla pagina **Servizi**, apri la finestra di
> dieci minuti e la approvi confrontando il codice di quattro cifre.

### «Fidato» voleva dire la rete di tutti gli add-on

Il confine credeva a `X-Ingress-Path` più l'indirizzo sorgente dentro `172.30.32.0/23`. Sembra
stretto e non lo è: quel `/23` non è l'indirizzo del proxy, è la rete Docker in cui vive **ogni
add-on installato**. Un add-on vicino scriveva un'intestazione — una stringa, non un segreto — e
otteneva l'API per intero **con l'identità che si sceglieva lui**. E se il tunnel che pubblica la
casa gira come add-on, il caso normale, quell'indirizzo è il suo.

Adesso HIRIS chiede al Supervisor se riconosce il **biscotto di sessione**. Un add-on vicino può
falsificare l'intestazione e può stare nella rete; non può avere una sessione che il Supervisor
conosce senza averla rubata a una persona — e a quel punto ha già quella persona su Home Assistant,
cioè il problema non è più HIRIS.

### `0.0.0.0/0` passava in silenzio

Le reti fidate si validano: niente reti pubbliche, niente prefissi più larghi di `/16`, e ogni
rifiuto nomina la voce e dice perché. Un campo **tutto sbagliato non ripiega sul default**:
ripiegare vorrebbe dire che scrivere male allarga il perimetro invece di stringerlo.

### Il segreto condiviso è uscito

Uno per tutte le integrazioni, eterno, in chiaro nei backup: chi lo leggeva una volta era tutte, e
nessun registro poteva dire quale integrazione avesse chiamato. La convivenza doveva finire su una
**misura** e non su una data, ed è finita così — il registro ha smesso di nominare chiunque non
firmasse. Il ripiego esce **prima** della data limite che lo custodiva.

Restano tre strade, e ognuna dice chi è: la firma di un servizio approvato, l'ingress con la
sessione verificata, la credenziale di turno del ponte.

### Due cose le ha trovate la suite, non una rilettura

Una **regressione che stava per uscire**: tolto il segreto condiviso, la redazione del registro è
rimasta senza bersaglio — con l'aria di funzionare — e la credenziale del ponte sarebbe finita nel
log, cioè nel file che si incolla in una segnalazione. E una **prova verde per la ragione
sbagliata**, che passava perché una chiamata di rete falliva invece che per la guardia che diceva
di misurare.

Quindici mutazioni eseguite, tutte rosse. 900 righe di meccanismo morto in meno.

## [3.59.1] — Quello che confermi è quello che hai scelto (2026-09-22)

Tre correzioni nate **provando l'accoppiamento dal vivo**, non rileggendo il codice. La catena
intera ha funzionato alla prima — finestra, codice a quattro cifre confrontato, approvazione, e poi
una richiesta firmata accolta sulla casa vera — e proprio per questo ha mostrato cose che nessuna
prova in laboratorio aveva chiesto.

### Il pannello si azzerava sotto le mani

La pagina si rilegge ogni cinque secondi mentre la finestra è aperta, perché le righe in attesa
arrivano da un'altra macchina. Ma la rilettura ricostruiva **anche il pannello aperto**, con la
scelta riportata al valore predefinito: sceglievi «lettore», passavano cinque secondi, e il pallino
tornava su «utente» mentre stavi per confermare.

Su una pagina dove si decide **quanto potere dare a una macchina sulla casa**, ciò che si conferma
deve essere ciò che si è scelto. Adesso, finché un pannello è aperto, i dati si aggiornano e il
disegno aspetta: un dato fresco vale meno di una scelta stabile.

### Un rifiuto mandava a cercare

Il soffitto rispondeva *«il perimetro di un'integrazione si decide quando **la si registra**»*. La
registrazione non esiste più: un rifiuto che manda a compiere un gesto che il prodotto non ha è
peggio di un rifiuto muto. Adesso nomina l'approvazione e la pagina dove si fa.

### La spec non assegna più un ruolo per nome

Diceva «la porta di sviluppo è `lettore`». **Quella riga è uscita.** Il ruolo lo decide il
proprietario **ogni volta che approva**, e dipende da cosa quel servizio deve fare oggi: una
specifica che lo scrive per nome invecchia in silenzio, e scavalca il disegno — il ruolo viaggia con
la credenziale proprio perché non stia scritto da nessun'altra parte.

Qui si scrive **cosa può ognuno dei tre ruoli**. **Chi ha quale ruolo** vive in un posto solo:
l'archivio dei servizi, e si legge dalla pagina «Servizi».

## [3.59.0] — L'accoppiamento (2026-09-22)

Il campo di testo nelle opzioni dell'add-on **esce**. Il proprietario l'ha respinto per tre ragioni
che nessuna riscrittura poteva togliergli: ogni modifica riavvia l'add-on, revocare significava
editare un blob di testo, e soprattutto **non si vedeva mai il momento in cui un servizio si
presenta la prima volta** — l'autorizzazione era già data prima che il servizio esistesse.

È il terzo punto a rendere «by design» questo disegno, e non è la crittografia.

### Come si accoppia un servizio, adesso

Apri una **finestra di dieci minuti** dalla pagina «Servizi». Il servizio genera la propria coppia
di chiavi sulla sua macchina — **la privata non esce da lì, mai** — e si presenta con la pubblica.
Presentarsi **non autorizza**: mette in coda una riga con un **codice di quattro cifre derivato
dalla chiave**, che il servizio mostra a sua volta sul proprio schermo. Se i due coincidono, stai
accoppiando QUEL servizio e non qualcuno che si è messo in mezzo. Poi approvi, scegliendo il ruolo
(`utente`, `lettore`, `amministratore`) e la specie; e revochi quando vuoi, con effetto immediato.

Il codice si deriva dalla chiave e non è casuale: un codice casuale richiederebbe un secondo
scambio, e quel secondo scambio sarebbe esattamente il punto in cui qualcuno si mette in mezzo.

### L'unica superficie non autenticata non esiste quasi mai

`POST /api/services/present` non si può autenticare, e deve essere così: un servizio non ancora
approvato **non ha modo** di autenticarsi. Invece di difenderla per sempre — tetti sulle righe,
limiti di ritmo — si è scelto di **non farla esistere**: il confine la esenta solo nei dieci minuti
in cui la finestra è aperta, e fuori di lì risponde 401 come qualunque altra rotta.

Una difesa permanente invecchia. Una porta chiusa no.

### La pagina

Tre sezioni e non un elenco unico, perché i tre stati sono tre lavori diversi: «in attesa» è una
decisione da prendere adesso, «accoppiato» è un registro, «revocato» è una memoria. Il codice è in
monospazio e grande, senza raggruppamenti — chi lo legge ha il telefono in mano e sta guardando un
pannello a due metri. La riga dice «Si presenta come …» e non afferma il nome: il nome se lo sceglie
chi si presenta, l'unico fatto è il codice.

**«Rifiuta»** su una riga in attesa, perché scoprire che il codice non coincide doveva avere una
risposta diversa dall'aspettare ventiquattro ore. **«Riammetti»** su una revocata, perché
ripresentarsi non rimette in coda un revocato e un click sbagliato sarebbe stato definitivo.

È l'unica pagina della configurazione che si rilegge da sola: ogni cinque secondi, e **solo** mentre
la finestra è aperta.

### Un archivio lasciato aperto, e il cancello che l'ha trovato

`_on_cleanup` chiudeva gli archivi SQLite da un elenco **scritto a mano**, e ne mancavano due:
`servizi` (nato oggi) e **`usage` (da mesi)**. Un file lasciato aperto resta bloccato, e il difetto
compare al riavvio successivo — che su un add-on succede a ogni aggiornamento. Ora l'elenco si
**chiede al codice**, e nessun archivio nuovo può più dimenticarsi.

### Le prove

Trentasette mutazioni eseguite, tutte rosse. Una era verde, e la sua riga mentiva: la mutazione
scritta accanto alla prova non mutava niente. Corretta con quella vera, e scritto perché.

## [3.58.1] — L'analista torna a parlare (2026-09-22)

Trovato **dal vivo**, leggendo il registro dell'add-on sulla casa vera. L'analista non scriveva
un'analisi dal **17 settembre**: sei giorni. Il rilascio 3.56.1 aveva chiuso una porta, e il difetto
ne aveva un'altra a tre righe di distanza.

**Due difetti distinti, e il secondo spiega il primo.**

### Il giro era fermo su un turno di cinque giorni prima

Il registro lo diceva per esteso: *«analista: risposta rifiutata per 2026-09-17»*. Non stava
analizzando oggi — rimasticava il turno del 17, ogni ora. Quel turno aveva una risposta vera che la
validazione **non poteva accettare**; una risposta rifiutata non si archivia (ed è giusto: direbbe
che quel giorno è stato analizzato), quindi il segno «già letto» non diventava mai vero, quindi il
raccoglitore la riapplicava e tornava «il modello ha risposto» — e il giro usciva lì. **L'analisi
di oggi non veniva mai nemmeno tentata.**

**Quinta occorrenza della stessa forma**: la porta salta chi ha già una risposta, anche quando la
risposta è rotta. E ancora una volta le guardie che servivano **c'erano già nei fratelli**:
`_collect_recipe_turn` pretende che il turno sia stato deciso, `_collect_actuator_turn` che parli di
oggi. Il raccoglitore dell'analista era nato senza entrambe.

### Il contratto chiedeva al modello l'identificatore sbagliato

Ogni misura arriva al modello con **due** identificatori — l'impronta del soggetto e il nome umano —
e il contratto gli chiedeva l'impronta, cioè quello che a un modello linguistico somiglia meno a un
identificatore. Rispondeva `«Presa Smart»`, `«Alexa»`, `«Corridoio T»`, e la risposta veniva
rifiutata per intero. **Cinque osservazioni su cinque, ogni volta.**

Non era il modello che sbagliava: era la domanda. Adesso le misure si consegnano **numerate** e il
modello risponde col numero — la stessa scelta fatta il giorno prima per l'attuatore, dove era già
scritto che *«ricopiarne il testo vorrebbe dire poterlo sbagliare»*. La lezione non era mai tornata
indietro.

**Cambia cosa il modello dice, non cosa l'archivio riceve**: l'osservazione archiviata porta ancora
soggetto, misura e chiave, e la pagina non si accorge di niente.

Cinque mutazioni eseguite.

## [3.58.0] — Chi sta chiedendo, e quanto gli si concede (2026-09-22)

I primi tre invarianti dello sprint sicurezza, nati da un audit su cinque assi e da un registro dei
rischi che li ha ordinati (`docs/design/2026-09-21-sicurezza-esposizioni.md`). Non sono venti
correzioni: sono **tre proprietà** da cui le correzioni discendono.

### I-0 · Un cancello chiede il suo elenco, non lo ricopia

Un cancello che ricopia una lista **invecchia in silenzio**: l'originale cresce, la copia no, e il
cancello resta verde mentre il buco si apre. Misurato: quello dell'attuatore elencava a mano **tre**
porte di scrittura mentre `HAClient` ne espone **quarantatré** su **due canali** — le quattro che
scrivono via websocket non erano nell'elenco. E il cancello dei giudizi ne sorvegliava quattordici
mentre diciotto ricevono l'istantanea: **due delle quattro mancanti erano nate tre giorni prima**.

Adesso l'elenco si chiede: al sorgente, alla cartella, al grafo delle chiamate, alla firma, al
documento che lo dichiara. E lì il cancello ha trovato il primo difetto appena acceso — `CLAUDE.md`
nominava una porta di scrittura in un percorso che non esiste più.

Resta scritta a mano una specie sola di lista: quelle di **ammissione**, che non ricopiano niente —
enunciano il cancello, e chiudono per difetto.

### I-1 · Ogni richiesta ha un soggetto

HIRIS sapeva da quale **porta** arriva una richiesta — «chat», «pagina», «schedulatore»: nomi di
pezzi di codice — e non sapeva **chi** la fa. Tre scritture e **un solo lettore** su quarantacinque
rotte, e il codice documentava di aver *cancellato* il calcolo dell'identità perché non aveva
lettori.

Il pezzo mancante ce l'aveva già Home Assistant: a ogni richiesta di ingress il Supervisor aggiunge
`X-Remote-User-Id`, e filtra via la stessa intestazione in ingresso — quindi attraverso l'ingress
non è falsificabile, e fuori di lì **non si crede**.

**Il difetto vero non era che HIRIS lasciasse fare troppo: era che AMPLIFICA.** Parla con Home
Assistant col proprio token, che è amministratore, e un utente non amministratore che passa di qui
otteneva i poteri di HIRIS invece dei propri. La forma della difesa segue il principio deciso dal
proprietario — *HIRIS non concede mai più di quanto il chiamante già può in HA, né più né meno*:
comandare resta di tutti, perché la plancia lo concede già e vietarlo sarebbe teatro; **costruire è
degli amministratori**, perché è l'unica cosa che HA rifiuterebbe davvero.

### I-2 · Ogni canale si presenta con una chiave che non si può falsificare

Quattro portatori presentavano **lo stesso segreto condiviso**: il ponte, il gateway su un'altra
macchina, il proxy del pannello e la porta di sviluppo. Un segreto condiviso non è un'identità: è
una parola d'ordine, e chi la sente una volta è tutti.

Adesso ogni canale ha una **coppia di chiavi**: firma con la privata, HIRIS verifica con la pubblica
e **non ne tiene nessuna che serva a firmare**. La ragione è misurata: `/data` finisce nei backup di
Home Assistant, in chiaro se l'utente non gli mette una password.

La firma copre **la richiesta**, non l'identità, e tre difese chiudono il «qualcuno in mezzo»: la
finestra in **entrambi** i versi, il valore irripetibile che non si può rigiocare, e il canale
dichiarato nel codice — una firma perfetta di un nome che nessuno ha dichiarato viene rifiutata.

**Il ruolo viaggia con la credenziale**: si assegna quando si registra un dispositivo, conoscendo a
cosa serve. Tre ruoli col vocabolario di Home Assistant — `amministratore` costruisce, `utente`
comanda, `lettore` legge — e da qui **una funzione sola** decide il soffitto, con quattro sorgenti
per il ruolo.

**La porta di sviluppo diventa `lettore`**: misurare la casa vera prima di progettare resta
possibile, comandare no.

### Cosa cambia per te, in pratica

Se sei amministratore **non cambia niente**. Un altro utente di Home Assistant continua a comandare
e a chiedere; può farsi proporre un'automazione, ma il «crea» lo fa un amministratore.

Il **token condiviso resta valido per una fetta** — il gateway e il pannello vivono in repository
separati e un taglio netto li spegnerebbe — ma chi lo usa finisce nel registro, col canale
dichiarato o come «IGNOTO»: la fine della convivenza la decide una misura, non una speranza. E ha
una scadenza custodita da un cancello, perché un ripiego senza fine è un ripiego che non finisce.

### E, strada facendo

**La cronaca impara a dire chi**: una colonna sola per persone, luoghi, integrazioni e nessuno,
aggiunta e non riscritta — le righe di ieri restano quello che sono.

**L'immagine dimagrisce**: `pytest` e il linter non ci entrano più. Era il momento giusto per
separarli, visto che entrava `cryptography`.

**Il Piano Max dice cosa esce**: era l'unica credenziale senza una riga di privacy, in entrambe le
lingue, mentre il repository aveva la dichiarazione più precisa di tutte — in un commento che il
Supervisor non rende.

**Ventidue mutazioni eseguite** in tutto. Una ha trovato una prova scritta un'ora prima che non
poteva fallire: asseriva il rifiuto giusto per la ragione sbagliata.

## [3.57.0] — L'attuatore propone, e tu hai tre risposte (2026-09-21)

Il rilascio B della spec del terzo attore: il gesto che mancava. Da qui l'attuatore non si limita a
indagare e riparare — **propone**, e ogni proposta aspetta una tua decisione.

**Due forme, due archivi, una pagina.** Una proposta che Home Assistant sa tenere passa
dall'**officina** (`costruisci`): compone, valida contro questa casa, e ne esce un'anteprima col
diff — non scrive niente, e la scrittura resta dov'è, un turno diverso col tuo sì. Una proposta che
deve fare una persona — *«sposta la lavatrice nel primo pomeriggio»* — va in un archivio gemello,
perché la tabella dell'officina ha `gesto`, `dominio`, `chiave` e `diff`: infilarci una frase in
prosa vorrebbe dire cinque colonne di finti valori e metà macchina che non si applica. **«Un posto
solo dove si decide» è una promessa sulla pagina**, non sulla tabella: «Proposte» le mostra in un
elenco solo, ordinato per data, con l'etichetta che dice chi la applica — e il pallino somma le due
code.

**I tre esiti.** *Crea* (solo per le costruibili, come oggi). *Rifiuta*. E **«L'ho fatta io»**, che
chiude la proposta **come applicata** dichiarando che non è stato HIRIS a farlo e che non può
verificarlo in nessun oggetto. Non è una sfumatura: per il verificatore, un domani, «l'ho fatto io»
e «lo hai fatto tu» sono due prove diverse, e appiattirle su «chiusa» le perderebbe entrambe.

**«Rifalla» apre un campo di testo** con le tue richieste di modifica e ripete il turno, **senza
limiti**: la si può far rifare finché va bene. Ogni giro resta attaccato alla proposta — la forma
scartata e quello che hai chiesto — così il modello vede il filo intero e non ripropone ciò che hai
appena rifiutato. Il giro si scrive **solo a risposta arrivata**: una proposta riscritta a metà
sarebbe peggio di una non riscritta.

**Se dice «costruibile» deve portare l'intenzione.** `workshop.propose` vuole `gesto`, `dominio`,
innesco e azioni; una frase in prosa non li ha. Un esito che si dichiara costruibile senza
intenzione **rifiuta la risposta per intero**, e il giro dopo riprova — meglio un rifiuto che una
costruzione che non sta in piedi.

**L'anti-ripetizione morde qui.** Ogni proposta porta l'impronta dell'osservazione e la **forza
della prova**; una domanda che ha già una proposta, in qualunque stato, non ne genera una seconda.
Tornerà solo se la prova cambia — base diversa, scostamento peggiore, innesco nuovo — perché il
tempo non è una prova, e riproporre la stessa cosa con gli stessi dati è insistere, non informare.

**Il terzo cancello della spec** è vivo: le due forme non si mescolano negli archivi — una proposta
da fare a mano non chiama l'officina, una costruibile non entra nell'archivio gemello. Mutazione
eseguita su entrambe le metà.

**Adesso cominciano le misure** (§8 della spec): quante osservazioni chiude l'indagine senza
proporre niente, quante proposte accettate contro rifiutate, quante volte «Rifalla» e quanti giri
prima del sì, quante ricette riparate da sole. Con il criterio di spegnimento scritto prima di
cominciare: se dopo due settimane il rifiuto è l'esito dominante, l'attuatore si spegne.

## [3.56.1] — L'analista era muto da cinque giorni (2026-09-21)

Trovato guardando se il terzo attore avesse già girato sulla casa: **i resoconti c'erano tutti fino
al 20/09, e l'ultima analisi era del 16**. Cinque giorni di silenzio, e la pagina diceva solo
«L'analista non ha ancora guardato questo giorno» — vero alla lettera, e indistinguibile dalla
normalità.

**Cos'era.** Il 17/09 un turno dell'analista era stato accodato al ponte (lo dice la sua stessa
pagina: «accodata», ore 09:13). Poi il ponte è stato spento — e la spazzata delle scadenze gira
**solo a ponte acceso**, per una ragione sua e giusta («mai accodare in una coda che nessuno
spazza»). Quel turno è rimasto `pending` per sempre. E `_analyst_turn_in_flight` guardava soltanto
«c'è una risposta?»: ha risposto «in volo» a ogni giro, per sempre.

**La riga che mancava era già scritta due volte, nello stesso file.** Le guardie gemelle dello
scope e delle ricette dicono da settimane: *«uno scaduto NON è in volo: se lo fosse, il giro
aspetterebbe per sempre una risposta che nessuno darà più»*. L'analista è nato senza. Ed è il
**quarto caso della stessa forma** in questo prodotto — la porta salta perché qualcosa esiste già,
anche quando quel qualcosa è morto: `devices_to_ask` coi dispositivi che hanno una ricetta rotta, i
dieci bloccati da un rifiuto che nessuno faceva scadere, l'analisi che non si rifaceva quando
cambiava il suo fondamento (3.55.0), e questo.

**Adesso la guardia è una sola e la usano in quattro**: scope, ricette, analista e attuatore. Le tre
copie erano tre occasioni di scriverne una sbagliata, e una lo era. E l'attuatore — che sul ponte
**non aveva nessuna guardia**, difetto di ieri, mio — avrebbe accodato una domanda ogni ora: una
coda di domande identiche che nessuno avrebbe letto.

**Cosa aspettarsi in casa**: al primo giro utile dopo l'aggiornamento l'analista torna a scrivere,
e subito dopo l'attuatore fa il suo primo giro vero sulle osservazioni di oggi.

**Dentro c'è anche l'archivio delle proposte da fare a mano** (rilascio B della spec
dell'attuatore), ancora inerte: nessuna rotta e nessuna pagina lo leggono. Le proposte costruibili
restano nella tabella dell'officina, che ha gesto, dominio e diff; queste hanno il testo, il perché,
chi le applica, l'impronta dell'osservazione e il filo dei giri del «Rifalla» — che si accoda e non
si sostituisce, o al secondo giro il modello tornerebbe alla prima forma.

## [3.56.0] — Il terzo attore, e cosa vuol dire «creare le soluzioni» (2026-09-21)

Il cervello ha quattro attori dal 25/08: osservatore, analista, **attuatore**, verificatore. I
primi due vivono da settimane. Questo rilascio porta il terzo — e la sua forma l'ha decisa una
misura, non la parola «attuatore».

**Il rifiuto che l'ha fatto nascere.** Il ponte «Fanne una proposta» della pagina dell'osservatore
è stato bocciato dal proprietario su tutte e quattro le obiezioni possibili: *mi sposta dalla
pagina · devo fare io il lavoro · è finta, non c'è l'attuatore · la proposta rischia di essere
sbagliata*. Le prime due chiedevano di costruire di più, le altre due di non costruire affatto — e
avevano ragione insieme.

**La misura che ha smontato il presupposto.** Lette una per una le otto osservazioni che l'analista
ha davvero scritto sulla casa il 15 e il 16/09: **cinque chiedono di indagare** («il sensore era
fermo?», «a che ore è avvenuto il prelievo?»), **tre di riparare una ricetta di HIRIS** che non si
calcola più, una di cambiare un'abitudine, e **zero di costruire un'automazione**. Un attuatore che
«crea le soluzioni» non avrebbe avuto niente da creare: `workshop.propose` vuole un'intenzione
strutturata, l'analista scrive prosa, e fra le due c'è un salto che solo un turno di modello può
fare.

**Cosa fa, in ordine.** *Indaga* — sola lettura — e scrive cosa ha trovato accanto
all'osservazione: spesso l'indagine è già la risposta, e una coda che non si riempie è il primo
obiettivo di questo attore. *Ripara* una ricetta che non si esegue più, da solo, e lo dichiara: è
l'unico gesto che scrive senza chiedere, ed è lo stesso atto che il giro notturno delle ricette fa
già — su una riga che oggi **nessuno riguarda**, perché `devices_to_ask` salta i dispositivi che
una ricetta ce l'hanno, anche quando è rotta. *Propone* soltanto quando c'è qualcosa da proporre
(il gesto arriva per intero nel rilascio successivo).

**Due gesti nella risposta, tre nell'archivio**, ed è il confine dei poteri detto sui nomi: la
riparazione la fa il codice prima di chiamare il modello, e il modello **non può rivendicarla** —
se potesse, potrebbe dichiarare una riparazione che non è avvenuta, una bugia archiviata e
indistinguibile da un fatto. Una prova lo custodisce sull'insieme dei nomi, non sui casi.

**Un'analisi, un'attuazione.** Il giro si aggancia allo stesso battito orario dell'analista e non
fa niente finché l'analisi di oggi non c'è: parte quando l'analisi è finita, qualunque ora sia,
senza inventare un orario. Il riferimento è **l'analisi e non il giorno** — dalla 3.55.0 un'analisi
si rifà quando cambia il suo fondamento, e un'attuazione fatta su quella vecchia parlava di numeri
che non ci sono più.

**Gli esiti si legano all'impronta dell'osservazione, non alla sua posizione.** Il numero con cui il
modello indica un'osservazione vale dentro l'elenco che gli abbiamo dato — già filtrato — e
archiviarlo legherebbe un esito a una riga che domani potrebbe essere un'altra. È il server a
rimettere insieme esito e domanda quando la pagina legge: rifare quella regola in JavaScript
sarebbe il secondo posto in cui si decide chi risponde a chi.

**I due cancelli, e mordono.** Il primo legge il sorgente e fallisce se nei moduli dell'attuatore
compare una delle porte con cui questo prodotto scrive davvero in Home Assistant (`call_service`,
`save_configuration`, `delete_configuration`) — il confine del 25/08 era una promessa in un
documento, e le promesse non fermano una riga di codice; una seconda prova verifica che quei tre
nomi siano davvero le porte di `ha_client`, o il cancello sorveglierebbe parole che non esistono
più. Il secondo: due giri partiti insieme — lo schedulatore ha mezz'ora di tolleranza — non pagano
due turni per la stessa analisi.

**Il README dichiara diciassette lavori periodici**, non più sedici, e la prova che tiene insieme i
due numeri è stata aggiornata con loro: un lavoro periodico gira per sempre e costa per sempre.

**Cosa NON porta ancora**: le proposte con i tre esiti — crea, rifiuta, «fatto fuori da HA» — e il
«Rifalla» che apre un testo e rifà il turno finché va bene. Sono il rilascio B della spec, e i suoi
task si dettagliano quando le prime misure diranno se il gesto «propone» serve così com'è
disegnato.

## [3.55.0] — L'analisi si rifà quando cambia ciò su cui si regge (2026-09-21)

Trovato dal proprietario leggendo il ritmo dell'analista: *«se gira alle 14 completa l'analisi, il
resto dei dati lo elabora il giorno successivo? C'è qualcosa di sbagliato»*. C'era, ma non dove
sembrava.

**Quello che è per disegno**: l'analista non legge i dati di oggi, legge i **resoconti**, e il
resoconto di un giorno nasce alle 00:20 del giorno dopo. Girare alle 14 o alle 20 dello stesso
giorno darebbe lo stesso input. Per questo il giro è orario — è un ritentativo, non un'analisi — e
un giorno ha **una analisi sola**: la domanda pesa ~35.000 token, misurati il 15/09 su venti giorni
e 146 serie.

**Quello che era sbagliato**: l'input *può* cambiare durante la giornata, in due modi che esistono
davvero — `backfill_one_report` recupera ogni cinque minuti il resoconto di un giorno che mancava,
e una correzione di giudizio fa rifare i giorni con l'impronta vecchia. Il giro però chiedeva «c'è
già un'analisi per oggi?»: se c'era, taceva fino all'indomani, e l'indomani analizzava l'indomani.
**Un resoconto recuperato alle 15:00 non entrava in nessuna analisi, mai.**

È la terza volta che questo prodotto paga la stessa forma — *la porta salta chi ha già una
risposta, anche quando la risposta è vecchia*. Le altre due: `devices_to_ask`, che salta i
dispositivi con una ricetta rotta, e i dieci dispositivi bloccati da un rifiuto che nessuno faceva
scadere.

**La cura è quella che il prodotto usa già un piano più sotto: l'impronta.** L'analisi porta il
proprio **fondamento** — quali giorni ha letto e **quando ciascun resoconto è stato scritto** — e il
giro chiede «c'è già un'analisi *su questo fondamento*?». Ventitré giri su ventiquattro il
fondamento è identico e non succede niente, come prima; quando un giorno è stato recuperato o
rifatto, l'analisi si rifà e **sostituisce** quella vecchia. Il fondamento si legge nel punto in cui
l'analisi si scrive, così le due strade — il turno diretto e la risposta raccolta dal ponte — lo
registrano allo stesso modo.

**`scritto_ts` e non il solo elenco dei giorni**: un giorno rifatto dopo una tua correzione può
avere lo stesso nome e lo stesso contenuto, ed è l'istante a dire che qualcuno lo ha toccato. La
lettura è leggera apposta (`report_stamps`: giorno e istante, **senza i corpi**), perché gira ogni
ora e caricare 146 serie per confrontare un'impronta sarebbe pagare un costo per non usarlo.

**Sono le prime prove che fanno girare un anello dello schedulatore per intero.** Nessuna toccava
`analyst_round` prima d'ora — ed è anche per questo che il difetto ha potuto vivere. Le due
mutazioni dichiarate sono state eseguite: rimettere il vecchio confronto fa cadere le due prove del
rifacimento; mettere nel fondamento i soli giorni e non i loro istanti ne fa cadere una.

Questa fetta è il presupposto dell'**attuatore**, il terzo attore, che viene dopo: deve lavorare su
analisi complete, e costruirlo sopra un'analisi che può essere vecchia vorrebbe dire proporre su
dati che nel frattempo sono cambiati.

## [3.54.0] — Cinquecento righe in una colonna diventano trentatré (2026-09-20)

La pagina dell'osservatore nasce da una frase del proprietario: *«è troppo lunga, densa di
informazioni non strutturate»*. Le quattro schede (3.51.0) hanno diviso i mestieri; questa fetta
toglie il peso. **Misurato sui dati veri della casa, prima e dopo**:

| scheda | prima | dopo |
|---|---|---|
| «Il giorno» | 128 righe, 13.549 caratteri | **27 righe, 5.655** |
| «L'osservatore» | 50.166 caratteri | **2.988** |
| «Cosa ho capito» | 115 righe, 13.628 caratteri | **0 righe disegnate, 7.124** |

**La forma condivisa degli elenchi lunghi** (spec §6), una sola per tutta la pagina: riassunto coi
numeri, i pochi che contano **col criterio dichiarato in didascalia**, e il resto dietro un
bottone. Tre regole che non si vedono guardando una pagina corta: l'elenco **si costruisce al
clic** (280 righe disegnate e messe `hidden` costano lo stesso a chi le disegna); oltre le cento si
va **a blocchi di cinquanta**, col fuoco sulla prima riga nuova; e il bersaglio è un **bottone da
44 px**, non un `summary` alto 21-23. Sotto le tre righe non si chiude niente: «Vedi tutte (1)»
sarebbe un clic per niente.

**«Il giorno»**: le misure mostrano **le cinque con la copertura più bassa** — e quando sono tutte
piene lo dicono, invece di cinque numeri buoni a caso; le forme e la cronaca stanno in fondo,
chiuse, col numero in chiaro.

**«L'osservatore» cambia ordine e mestiere** (spec §4D). L'obiettivo, poi **i tre numeri** —
guardati, lasciati fuori, righe scritte ieri — poi la riconsiderazione: prima era quarta, dopo due
elenchi da centocinquanta righe. «Cosa guardo» separa **le cose della casa** (raggruppate per chi
le ha decise) dalle **integrazioni e log**, che sono un'altra domanda: 39 soggetti tecnici che
vengono da 23 integrazioni, e che la pagina elencava uno per uno col percorso del sorgente in
chiaro. Il nome dell'integrazione **lo ricava il server**, con la stessa regola del primo piano: i
tre logger del Supervisor sono una integrazione sola, e il numero di versione del frontend non ne
fa una nuova. «Lasciato fuori» si raggruppa **per tipo di cosa** e non per motivo: i 280 lasciati
fuori portano **128 motivi distinti** scritti in prosa dal modello, e per motivo non si
raggruppano.

**«Cosa ho capito» mette in testa la riga di peso** («115 giudizi · 6 domande aperte · 384 righe di
sapere · 0 corretti da te») e **le domande aperte**, che sono l'unica cosa che chiede qualcosa al
proprietario ed erano quarte. «Cosa non ha capito» **tace quando non ha niente da dire**: occupava
la prima riga della scheda per dire che non c'era niente. I gruppi dei giudizi non si costruiscono
più alla resa: chiuso non vuol dire non costruito, e 121 righe venivano disegnate comunque.

**Sedici prove riscritte, e vale la pena dire perché.** Asserivano la forma vecchia — `ul > li`,
`details > summary`, una riga visibile — e la forma è cambiata per decisione, non per caso. Ognuna
tiene la sua proprietà (il motivo condiviso detto una volta sola, il prefisso tecnico che non
resta mai a schermo, il fuoco che non si perde) e la dice nella forma nuova. Tre sono state
**riscritte del tutto** perché la loro premessa non esiste più: un «gruppo misto» di entità e
condizioni di sistema non nasce, ora che si separano per forma del soggetto.

## [3.53.0] — «HACS non è qualcosa da monitorare» (2026-09-20)

Detto dal proprietario guardando il primo piano del 19/09. Misurato prima di scrivere una riga:
**sui sette giorni 13-19/09 il primo piano ha portato 42 righe, e 12 erano Home Assistant che parla
di sé** — il Supervisor coi timeout sul restart degli add-on (6), HACS (3: due 404 di GitHub su
un'integrazione del proprietario e un «riavvio richiesto»), il nucleo (2), il websocket, il
frontend, il bluetooth. L'irrigazione ferma e l'allarme scattato erano la minoranza.

**Il difetto non era HACS: era che il criterio non c'era.** Per un episodio di un'entità lo diceva
un giudizio (`da_sapere_subito`, 3.50.0); per una condizione di sistema non lo diceva nessuno, ed
entravano tutte — la regola stava nel codice, che è esattamente ciò che questa fetta dichiarava di
voler evitare, sull'altra metà del dato.

**Il giudizio nuovo: `impalcatura`.** Si/no, l'assenza vale no. È il primo giudizio il cui soggetto
**non è una cosa di casa**: non un tipo né un'entità, ma **un'integrazione** — il terzo genere di
soggetto del sapere (`integrazione`), nato con lui. Il seme ne dichiara sei, e nessuna è di gusto:
`hassio`, `hacs`, `homeassistant`, `websocket_api`, `frontend`, `habluetooth` sono esattamente
quelle comparse in primo piano quella settimana. Il seme sale da **115 a 121 celle**.

**Il soggetto è il nome breve dell'integrazione, non il percorso del logger.** Il Supervisor ha
fatto sei righe da **tre logger diversi** (`hassio.handler`, `.coordinator`, `.http`): un giudizio
scritto sul percorso intero avrebbe voluto una riga per modulo, e una quarta al prossimo
aggiornamento. Il frontend porta nel proprio la **versione del pacchetto**
(`frontend.js.modern.202608267`): scritta lì, la riga sarebbe scaduta da sola al rilascio dopo.

**Restano nella cronaca**, e non è un dettaglio: sono storia, l'analista può usarle, e «non
svegliarmi» non è «dimentica».

**Si corregge da «Cosa ho capito», senza un rilascio.** L'editor sul posto non era più solo del
`genere`: ora una riga di `impalcatura` porta il suo sì/no. E **non** dice la frase sul costo della
cronaca, perché `impalcatura` non entra nell'impronta: si legge quando la pagina legge, e cambiarla
non fa rifare nessun giorno. Un avviso falso insegna a ignorare quelli veri.

**Misurato dopo: il primo piano della stessa settimana passa da 42 righe a 26**, da 1 a 8 al
giorno. Ciò che resta è tutto roba di casa — l'irrigazione ferma, l'allarme, la stampante, le
telecamere, le luci, il contatore dell'inverter che il recorder dichiara sbagliato — **e un
tentativo di login fallito da un indirizzo esterno**, che `homeassistant.components.http.ban` ha
scritto il 16/09. Quella riga è la ragione per cui l'elenco è misurato e non dedotto: «http» sembra
impalcatura, e non lo è.

## [3.52.1] — Più della metà delle misure era «[object Object]» (2026-09-20)

**Trovato dal vivo**, montando la pagina vera sul resoconto vero del 19/09 (la casa era appena
salita alla 3.51.0, e la porta era aperta). Su **67 misure, 36 hanno un valore composto** — 23
`media_min_max` e 13 `tendenza` — e nessuno dei due lettori sapeva scomporlo: la griglia del giorno
scriveva **«[object Object] °C»** in più della metà delle piastrelle, e il documento markdown che
legge l'analista stampava il dizionario Python, `{'media': 24.12, 'minimo': 23.4, 'massimo': 24.3}
°C`, dentro la tabella delle misure.

La regola per scomporli esisteva dal 13/09 (`_split_value`, `_KEY_ORDER` in `mind/report.py`) ed
era usata **dalle serie**: una regola già scritta che i suoi due vicini non chiamavano. Adesso una
misura composta si legge a parole — `media 24.12 °C · minimo 23.4 · massimo 24.3` — nello stesso
ordine in cui l'operazione la racconta: alfabeticamente uscirebbe «massimo, media, minimo», lo
stesso dato detto in un ordine che nessuno userebbe parlando.

**L'unità si attacca solo quando tutte le parti sono numeri.** `tendenza` porta `verso` (una
parola) e `punti` (un conteggio): «°C» in fondo direbbe che ventiquattro punti sono ventiquattro
gradi.

**Nessuna prova poteva vederlo**, e vale la pena dire perché: ogni misura finta di questa suite
portava un numero. È uscito eseguendo, non leggendo — e l'ordine delle parti, ora che vive in due
lingue, ha una prova che tiene agganciato l'elenco JavaScript a quello Python.

**E una riga di dettaglio in meno nel primo piano**: per una voce di registro l'identificativo
grezzo porta già dentro di sé la posizione nel sorgente, e la riga sotto la ripeteva —
«helpers/update_coordinator.py:512» due volte a tre righe di distanza, visto sul guasto di `ipp`.

## [3.52.0] — «Fuori dal solito», e chi lo decide (2026-09-20)

La scheda «Il giorno» apriva con una tabella di numeri. La prima domanda di chi la apre è un'altra
— *«è successo qualcosa che devo sapere?»* — e la risposta stava in fondo, dentro 75 righe di
cronaca in ordine di orologio. Adesso il primo piano — in pagina si intitola **«Fuori dal solito»** — è la prima cosa, e
sopra di lui c'è solo la data del giorno che si sta leggendo.

**Chi giudica è il server, in un posto solo** (decisione 9 della spec `2026-09-18`). La pagina
disegna ciò che riceve: `mind/report.as_page` legge il resoconto archiviato, lo lascia dov'è, e
in lettura gli aggiunge il nome e il primo piano. **Niente di tutto questo si salva**, ed è la regola
della fetta dei giudizi applicata di nuovo: la cronaca archiviata si rifà solo quando cambia un
giudizio, e l'impronta dice quali giorni rifare — se «esce dal solito» stesse nella cronaca, il
giorno in cui si cambia idea su cosa merita il primo piano costerebbe ventidue giorni da rifare. In
lettura costa una riga.

**Il criterio non è nel codice, è nel sapere.** Per un episodio la domanda va a
`da_sapere_subito` (il giudizio nato con la 3.50.0, 16 tipi); per una condizione di sistema si
cita il livello che Home Assistant ha scritto da sé — `WARNING` è un avviso, tutto il resto pesa
come un guasto, `CRITICAL` compreso: un livello che non conosciamo può portare una riga in più in
primo piano, mai una in meno. Correggere un giudizio da «Cosa ho capito» cambia il primo piano **dalla lettura
successiva, senza un rilascio**, e due prove lo custodiscono su entrambi i lati.

**Misurato sulla cronaca vera del 17/09** (75 voci): entrano in primo piano **6 righe** — 4 guasti e 2
avvisi — e nessun episodio di entità. L'unica voce di genere `sicurezza` di quel giorno è l'allarme
`disarmed`, che è la normalità di una casa e resta fuori. Col criterio del *briefing* (`notevole`,
un'altra domanda) sarebbero state **57**.

**Il nome, sempre.** Sette voci su 75 non ne avevano, ed erano i sei guasti e l'allarme: la pagina
mostrava al loro posto `log:homeassistant.components.hassio.handler@components/hassio/handler.py:108`.
Sei le risolve il `dominio` che la voce già portava — `homeassistant.components.hydrawise` →
«Hydrawise», `custom_components.alarmo.alarm_control_panel` → «Alarmo», e un logger del nucleo che
non nomina nessuna integrazione → «Home Assistant», che è una citazione e non una resa. La settima è
un'entità, e il nome di adesso lo sa lo specchio, che era già in questa istanza e nessuno aveva mai
chiesto. **Chi non ha nessuna delle tre resta senza**: la pagina mostra l'identificativo dicendo che
è un identificativo, e nessuno inventa un nome dall'`entity_id`.

**La riga di un guasto porta la frase vera**, non il livello: `Hydrawise — Timeout fetching
hydrawise data`, col `titolo` che l'osservatore scrive dal 12/09 e che la pagina buttava per
disegnare `ERROR`. Il titolo è una citazione e resta nella lingua in cui Home Assistant l'ha
scritto. Sotto, in grigio: la sorta, quante volte, l'ultima; e dietro «Dettaglio» il dominio
intero, la prima volta e l'identificativo grezzo, che servono a chi quella riga vuole andarla a
cercare.

**Lo stesso guasto ripetuto è UNA riga.** L'osservatore apre un episodio nuovo a ogni sfarfallio —
misurato in casa: venticinque episodi per una sola integrazione rotta — e un primo piano che le
elencasse tutte sarebbe il rumore che il primo piano esiste per togliere. Si raggruppa ciò che è la
stessa cosa (stesso soggetto, stesso stato, stesso titolo), non ciò che viene dallo stesso posto:
due guasti diversi della stessa integrazione restano due righe.

**Tre stati e non due, anche qui.** Un primo piano vuoto dice «niente da segnalare fra le 75 voci della
cronaca di quel giorno» — il numero è la prova che ha guardato, e **non** si scrive «tutto a
posto», perché la pagina custodisce e non giudica. La chiave `primo_piano` che non c'è dice un'altra
cosa: «non si può sapere». Le due frasi non si scambiano.

**Tre nomi che la spec proponeva erano già occupati, e il glossario li ha fermati.** La spec del
18/09 scriveva `notevole_in_banda`, `specie_notevole`, `perche_notevole`. Ma `notevole` è il
criterio del *briefing* («vale la pena raccontarlo dopo?»), `specie` dice se un impegno è un fare o
un chiedere, e `banda` in `watcher-giorno.js` era già la striscia dei comandi con il selettore del
giorno. Tre volte la stessa trappola: **due cose diverse dette con una parola sola**. Il contratto
porta quindi `primo_piano`, e ogni riga dice di che `sorta` è. La prosa della spec resta come il
proprietario l'ha scritta — «la banda» descrive bene la cosa — ed è il codice a portare il nome che
non si può confondere.

**Una parola sola per due cose, separata alla fonte.** `guasto` era il nome di un genere della
cronaca ed era anche un letterale in due file: ora è `SYSTEM_GENRE`, scritto dove vivono gli altri
giudizi sui tipi, e `mind/facts.py` lo legge invece di riscriverlo.

## [3.51.0] — Tre mestieri in una colonna sola diventano quattro schede (2026-09-20)

La pagina dell'osservatore nasce da una frase del proprietario: *«è troppo lunga, densa di
informazioni non strutturate, e riporta anche elementi con errori»*. Misurato il 18/09 sulla casa
viva: **oltre 110 KB scaricati e più di 500 righe disegnate** in una colonna sola, con tutto ciò che
chiede qualcosa all'utente in fondo. Erano **tre mestieri diversi** — come sta la casa, cosa ha
capito, come sta lavorando — più l'unico che chiede un'**azione**, tenuti a forza insieme.

**Quattro schede, una voce di menu** (spec `2026-09-18-la-pagina-dell-osservatore.md`, §2): «Il
giorno» · «Cosa fare» · «Cosa ho capito» · «L'osservatore». Ognuna ha il suo indirizzo
(`#/watcher/giorno`…), quindi un segnalibro riapre la scheda giusta e «indietro» torna a quella di
prima; `#/watcher` nudo si riscrive su «giorno» **senza** aggiungere una voce di cronologia, o
«indietro» manderebbe avanti. La prima scheda si chiama «Il giorno» e non «Oggi» perché il resoconto
nasce alle 00:20 e racconta **ieri**.

**Ogni scheda legge i suoi dati alla prima apertura, mai prima**: aprire «Il giorno» non scarica più
gli 86 KB dell'osservatore. Cambiare scheda **non ricostruisce niente** — elenchi aperti, giorno
scelto e posizione sono lì quando si torna — e un guasto resta dentro la sua scheda: se il resoconto
non si legge, «Cosa ho capito» continua a funzionare. In testa a ogni pannello, a dati arrivati,
«Letto alle 14:32 · Aggiorna»: è l'unico modo per rileggere, e dice quanto è fresco ciò che si
guarda. Le etichette sono **nude, senza contatori**: un contatore obbligherebbe a caricare tutte e
quattro le schede all'avvio, cioè l'opposto del carico pigro.

**La forma del codice segue quella della pagina.** `config/watcher-route.js` era **2.242 righe**:
ora è un guscio di **187** che non legge nessun dato — tiene schede, pannelli, freschezza e carico
pigro — più un file per mestiere (`watcher-giorno.js`, `watcher-cosa-fare.js`, `watcher-sapere.js`,
`watcher-lavoro.js`) e `watcher-shared.js` per ciò che tutti e cinque condividono. Il taglio è stato
**verificato riga per riga contro il file di partenza**: delle 106 prove precedenti **nessuna è
sparita**, 102 sono identiche e 4 differiscono solo per le differenze dichiarate (il namespace della
seam, `mount(scheda)`, il pannello per id). Le prove nuove della cornice sono **undici**.

**Il difetto che il cancello scritto oggi ha trovato, e che nessuna prova vedeva.** Il guscio faceva
`pannello.hidden = false` su **tutti e quattro** i pannelli invece che sul solo attivo: le quattro
schede si disegnavano una sotto l'altra, cioè **la colonna sola da cui questa fetta nasce**. La
suite era verde lo stesso, e la prova che avrebbe dovuto accorgersene — «un pannello nascosto non
porta `aria-live`» — **non poteva fallire**: contava `[hidden] [aria-live]`, e senza nemmeno un
pannello nascosto quel numero è zero qualunque cosa faccia il codice. Riscritta asserendo **la
premessa** (tre pannelli nascosti, e con del contenuto dentro), è rossa sul codice sbagliato. È la
malattia n. 1 di questo progetto, vista per la dodicesima volta in questa campagna: *si asserisce il
fatto, non la proprietà che dovrebbe produrlo*.

**Il cancello sugli identificatori cresce di quattro eccezioni dichiarate.** I namespace delle
quattro schede non sono letti nudi da nessuno: il guscio li risolve **per nome**
(`window[scheda.modulo]`) per poter dire «questa scheda non ha caricato» invece di esplodere al
montaggio. Restano dichiarati in `.oxlintrc.json` lo stesso, e non è una concessione al linter: è
`scripts/sponde_js.py` che così fallisce se un domani nessuno in `static/` produce più quel globale
— l'unica cosa che vedrebbe una mezza rinomina di `window.HirisWatcherGiorno`, che `no-undef` non
può vedere per costruzione, perché dall'altro lato c'è una stringa.

**Cosa questa versione NON porta ancora**, ed è scritto per non doverlo scoprire usando: il primo piano
«Fuori dal solito» in cima al giorno, il modulo di lettura nel server che le serve (il nome sempre
risolto, il marchio del notevole, il raggruppamento dei 39 soggetti tecnici per integrazione) e il
ponte «Fanne una proposta» verso la chat. Sono i punti 1, 3, 4 e 5 dell'ordine della spec: la
cornice è il punto 2, ed esce da sola perché è compiuta e perché una pagina che si prova dal vivo
insegna più di una che aspetta.

## [3.50.0] — Il sapere impara a dire «questo lo devi sapere subito» (2026-09-18)

La pagina nuova dell'osservatore voleva mettere in cima «ciò che esce dal solito», e la decisione
del proprietario è che **il criterio lo dice il sapere**, non il codice. La parola che sembrava
già servire, `notevole`, dice un'altra cosa: risponde a *«vale la pena raccontarlo nel
riassunto?»* (`home_space/briefing._is_event`), non a *«il proprietario deve saperlo nel momento in
cui succede?»*. Misurato contro la cronaca vera del 17/09 (75 voci): leggendo il criterio come
«stato di lavoro oppure tipo `notevole: si`» finiscono in primo piano **71 voci su 75**, e **35 sono
accensioni di luce** — perché 10 dei 23 `notevole: si` del seme sono domini interi (`light`,
`switch`, `cover`, `fan`, `lock`, `media_player`, `remote`, `siren`, `vacuum`, `valve`). Un allarme
scattato è la prima cosa da sapere; una luce accesa è la seconda, non la prima. **Questa fetta non
tocca `notevole`**: gli affianca un giudizio nuovo. La separazione dentro `notevole` stesso resta a
backlog, con la sua migrazione.

**Il giudizio nuovo: `da_sapere_subito`.** Si/no, l'assenza vale no. Il seme porta **sedici tipi**
(decisione del proprietario) — i dodici di genere `sicurezza` più i quattro sensori di apertura:
`alarm_control_panel`, `lock`, `siren`, `binary_sensor.smoke`, `binary_sensor.gas`,
`binary_sensor.carbon_monoxide`, `binary_sensor.heat`, `binary_sensor.cold`,
`binary_sensor.moisture`, `binary_sensor.tamper`, `binary_sensor.problem`, `binary_sensor.safety`,
`binary_sensor.door`, `binary_sensor.window`, `binary_sensor.opening`,
`binary_sensor.garage_door`. Il seme sale da **99 a 115 celle**.

**Il valore ha TRE forme, non due: `si`, `no`, oppure l'elenco degli stati che contano.** Delle
sedici righe del seme quindici stanno bene col solo `si` — l'allarme ha un `lavoro` di **un solo**
stato (`triggered`), i tredici `binary_sensor` e la sirena non dichiarano nessun `lavoro` e la
regola usa il loro riposo. **La serratura no**: per `lock`, `lavoro` significa «sta operando»
(`locking`, `opening`, `unlocking`, `unlocked`, `open`) e `jammed` non è né un lavoro né il riposo
(`locked`). Col solo `si`, **ogni sblocco sarebbe stato la prima riga e l'inceppamento no** —
l'esatto contrario di ciò che serve. Il seme porta quindi `lock` → `da_sapere_subito: ["jammed"]`.

Quando il valore è un elenco, entra in primo piano **solo** uno di quegli stati e nient'altro: è il primo
ramo della regola, e lavoro, riposo e ripiego non si applicano. Un elenco vuoto si rifiuta (direbbe
`no` in un secondo modo) e le forme dell'assenza non ci stanno dentro, come non stanno in un
`riposo`. In pagina si legge «solo: jammed»: **gli stati si citano, non si traducono**, finché non
esiste la fetta che li rende nella lingua della casa.

**È la malattia di questa fetta trovata una seconda volta**, e stavolta dentro `lavoro`: per
l'allarme quella parola vuol dire «è successo», per la serratura «si sta muovendo». Qui non la si
cura — `lavoro` ha un secondo lettore, la ragione italiana che la cronaca mostra, e separarla è una
fetta sua, a backlog accanto a `notevole` — **si smette di appoggiarcisi dove non deve**.

**Indecidibile vale no, e la porta lo spiega.** Un `si` su un tipo che non ha né un `riposo` né un
`lavoro` è indecidibile — il ripiego «non è un riposo» su un riposo vuoto trasformerebbe in notizia
ogni stato non assente, spegnimento compreso. **La regola stessa risponde `no`** in quel caso: è la
cura alla fonte, perché il solo rifiuto alla porta non protegge l'invariante (si scrive il riposo,
poi il `si`, poi si toglie il riposo, e resta un `si` orfano per cui ogni stato — anche lo
spegnimento — sarebbe una notizia). La porta continua a rifiutare, come cortesia che spiega il
problema a chi scrive, e chiede di scrivere prima `riposo` o `lavoro`.

**La regola legge anche il riposo dell'entità.** `riposo` si corregge per entità e la cronaca lo
onora; la regola del primo piano chiedeva il riposo solo al tipo, e sullo stesso fatto la cronaca
diceva «riposo» mentre la regola diceva «notizia». Ora `stato_da_sapere_subito` accetta l'entità e
la consulta prima del tipo, come fa `resting_of`. Per il resto la porta tratta il campo
come gli altri: livelli coppia e dominio, ritorno al seme con `value: null`.

**L'impronta non si muove, e quindi nessun giorno si rifà.** `da_sapere_subito` non entra
nell'insieme `CHRONICLE_FIELDS` (resta `genere, riposo`): il primo piano che lo userà si calcola in
lettura, non scrivendo la cronaca. Verificato: l'impronta del seme resta `9692e12830c90fd0`, la
stessa di prima di questa fetta — il rilascio non fa rifare nessun giorno di storia.

**Il valore si scrive dalla rotta; il ritorno al seme è già in pagina.** Il campo compare nella
sezione 04 del sapere con la sua riga e il suo gruppo, e ogni riga corretta — di qualunque campo,
`da_sapere_subito` compreso — porta già il comando «Torna al seme» a due passi. Quello che la
pagina non fa ancora è **scrivere un valore nuovo**: l'editor in riga tocca solo `genere` fino alla
fetta della pagina dell'osservatore, che da questa dipende. Limite dichiarato, non un difetto — a
backlog insieme alla separazione di `notevole`, alla cura delle citazioni per numero di riga (tre
scivolate in un giorno solo, misurato scrivendo questa stessa voce) e al controllo di completezza
n. 1 del glossario, che **solleva `IndexError` e non si esegue** come e' scritto: il suo numero e'
stato misurato con una versione tollerante, e il documento adesso lo dichiara invece di scrivere
«eseguito».

**La riga di una correzione dice quale campo è, e non promette più giorni che non si rifanno.**
Le due frasi della sezione 04 sulla cronaca che «si rifà da sola» valgono solo per i campi
dell'impronta (`genere` e `riposo`): su `da_sapere_subito` — che con la cronaca non c'entra per
costruzione — la pagina prometteva a chi corregge una ricostruzione che non avviene, e «Torna al
seme» annunciava due ore di lavoro che nessuno paga. Ora sono condizionate, e ogni riga di «Le tue
correzioni» porta il nome del suo campo: `lock · no · Corretto da te` non distingueva `notevole` da
`da_sapere_subito`.

**Il glossario riceve la riga con l'inglese vuoto**, come la sua regola prescrive per un concetto
appena nato: `da sapere subito` in «I concetti», seconda eccezione dichiarata e datata al
controllo di completezza, che passa da 12 a **13** righe vuote.

Rimisurato dal vivo dopo la terza forma, sugli stessi otto giorni: **gli stessi identici numeri**,
37 righe su 387 voci, tutte guasti. La ragione va detta perché il numero uguale non venga letto come
«non serviva»: in quegli otto giorni **non c'è una sola voce di `lock`** — le uniche voci dei domini
«da sapere subito» sono otto `alarm_control_panel disarmed`, correttamente fuori primo piano. La forma
nuova si giudica sul ragionamento, non su questo campione.

Prove: **4309** Python (erano 4271), 4 skipped · **417** JavaScript (erano 407) · ruff pulito ·
censimento **40** reperti — il reperto in più è `stato_da_sapere_subito`
(`home_space/type_judgments.py`), che oggi chiama solo la prova: il chiamante di produzione arriva
con la fetta della pagina dell'osservatore.

## [3.49.0] — Il giudizio sui tipi esce dal codice, e la casa lo può correggere (2026-09-17)

Finora **che genere di fatto** nascesse da una cosa della casa lo decideva il codice: la «gamba»
di `type_vocabulary`, dedotta da `device_class` e `source_type`. Era un'opinione nostra scritta
dove nessuno poteva discuterla — e il §8 della spec promette il contrario: *«il repo diventa il
seme, e la casa scrive sopra»*.

Adesso i giudizi sono **righe del sapere**. All'avvio se ne seminano **99** dal letterale — 26
`genere`, 23 `notevole`, 18 `riposo`, 13 `accendibile`, 10 `limiti_parametri`, 9 `lavoro` — con
provenienza `nostro` e autore «seme del repo». `mind/facts` non calcola più il genere: lo **chiede**
a un'istantanea dei giudizi, letta una volta per giorno aggregato, così che una correzione arrivata
a metà non spacchi in due la cronaca di un giorno.

**Si corregge dalla pagina del sapere**, in «Cosa ho capito della casa», sotto il nuovo titolo «Le
tue correzioni»: si cambia il
genere di un tipo o di una singola entità, e si torna al seme quando la correzione era sbagliata.
Una porta sola scrive (`POST /api/mind/judgment`), rifiuta un campo fuori perimetro e un valore che
l'istantanea non sa interpretare, e ricostruisce l'istantanea prima di rispondere.

**Ogni resoconto porta l'impronta dei giudizi con cui è stato scritto.** Quando il giudizio cambia,
i giorni scritti con l'impronta vecchia si rifanno da sé, uno ogni cinque minuti, dal più vecchio:
è il solo modo per non riscrivere tutto e non lasciare la cronaca in due verità diverse. Il giorno
a cavallo della potatura non si rifà, e il documento dice perché.

**Un cambio di comportamento, dichiarato**: `none` non è più un riposo. Prima, su un
`device_tracker` apriva un'assenza e su uno `switch` chiudeva un episodio — nella settimana
misurata il 16/09 sono **200 righe da 6 apparati di rete** (rimisurate il 17/09 sulla finestra che
il recorder conserva ancora: **186**, sparse nell'arco della giornata). Adesso `none` non apre e
non chiude niente.

**La misura che ha reso sicura la sostituzione**: ripassate **52.123 righe** di storia di Home
Assistant su **304 entità** dei tipi con genere, dal 09/09 al 16/09, chiedendo il riposo al tipo
invece che all'unione di tutti i riposi — **0 righe cambiano esito**.

**Verificato in casa il 18/09**, a rilascio fatto: 21 giorni rifatti, uno ogni cinque minuti, da
**0,90 s a 11,74 s** ciascuno sull'host di Home Assistant (sul PC di sviluppo erano 0,7 s). Il
giorno a cavallo della potatura non è stato rifatto, come la regola dice. Confrontate le cronache
prima e dopo: **nessuna differenza fuori dalle tre classi dichiarate** — 474 chiavi di formato
aggiunte, 261 episodi di energia tolti. E il cambio su `none`, in questa casa, **non ha spostato
nulla**: quei sei apparati non sono guardati, quindi non producevano episodi. Il cambio resta
giusto; l'impatto misurato è zero.

**E si è cancellato ciò che il sapere ha sostituito**, perché ogni fetta è anche pulizia: le gambe
(`ASPECT`, `ASPECT_GUARD`, `ASPECTS`, `aspect_of`, 43 celle di gamba e guardia) e le otto porte del
letterale che nessuno legge più (`is_operable`, `operable_domains`, `resting_states_of`,
`resting_states`, `working_states_of`, `is_notable`, `notable_types`, `parameter_limits`), con le
loro prove tradotte sui giudizi.

Restano **codice**, e non per dimenticanza: ciò che Home Assistant dichiara di sé
(`capability_names`, `capability_attributes`, `state_attributes` — 68 celle `importato`) è
trascrizione, non opinione, e va riletta da lui, non corretta da noi.

Sale anche la **CLI del ponte**, da 2.1.272 a **2.1.276**, per decisione esplicita del
proprietario: di regola il pin viaggia col rilascio successivo a quello in cui il cancello lo
segnala, e questa volta è stato chiesto di aggiornarlo subito.

Prove: **4271** Python (erano 4203), **407** JavaScript (erano 379).

## [3.48.1] — Un dispositivo storto non affama gli altri trenta (2026-09-16)

`recipe_round` chiedeva sempre al **primo** della lista. Se la risposta non
arriva — il modello solleva, il ponte torna una decisione vuota — non si
scrive niente, e il giro dopo ripesca lo stesso dispositivo. Per sempre: gli
altri non vengono chiesti mai. Il freno che esiste guarda solo la coda del
ponte, quindi rallenta a un giro all'ora senza cambiare dispositivo.

Trovata dalla revisione indipendente ieri come **rischio plausibile**, e
diventata attuale oggi: alzando la versione del registro sono tornati **31
dispositivi da chiedere in una volta**, e uno solo di quelli poteva bloccarli
tutti.

Adesso si ruota. Il contatore vive in memoria e riparte da capo al riavvio:
non è equità perfetta, è la garanzia che nessuno resti dietro a uno rotto.

## [3.48.0] — La regola che mancava da sei giorni (2026-09-16)

La spec §5.3 dichiara **due** regole di scrittura del grezzo. La seconda c'era
dal 12/09. **La prima non è mai stata scritta**, e nessuno se n'era accorto
finché la revisione totale non ha confrontato la promessa col volume vero:

> *«Ciò che Home Assistant riassume già (`state_class`) non si registra a
> campione: si legge dalle statistiche.»*

La spec prometteva **da 29.227 a 4.951 righe al giorno (−83%)**. Misurato il
15/09: **13.945**. Circa il triplo, ogni giorno, sul disco dell'utente — e il
piano la rimandava «alla Fetta 5», che è uscita senza.

Adesso c'è. Con due precisazioni che la misura ha imposto al testo della
regola:

- **solo il dominio `sensor`.** Home Assistant calcola le statistiche di lungo
  periodo per quello soltanto — `recorder/list_statistic_ids`: **130 entità,
  tutte `sensor`**. Un `binary_sensor` che dichiarasse `state_class` non ne ha
  nessuna, e filtrarlo lo farebbe sparire da tutte e due le parti;
- **dopo il controllo degli attributi**, non prima: le statistiche portano il
  numero, non gli attributi. L'eccezione della §5.4 resta intera — se cambia
  un attributo che qualcuno ha deciso valga la pena, quella riga dice qualcosa
  che nessuna statistica direbbe.

**Cosa si perde: niente di leggibile.** Dei 146 soggetti guardati **42** hanno
statistiche, e **zero delle 44 voci di cronaca** del 14/09 venivano da loro.
Il numero nuovo del volume si misura dal vivo al primo giorno pieno: finché
non è misurato, non si scrive da nessuna parte.

### E due voci chiuse scrivendo, non costruendo

- **Il secondo «rifiuta se» della §6** — «il periodo è fuori dalla memoria
  disponibile» — **non si costruisce**: zero occorrenze misurate, per due
  ragioni indipendenti (HIRIS non chiede mai un giorno prima del proprio
  grezzo, e le statistiche di lungo periodo di HA non si potano come gli
  stati). Ciò che sembrava quel caso erano tre entità iscritte al registro che
  non hanno mai registrato niente. La spec adesso lo dice, col numero.
- **Le gambe e i sei generi RESTANO**, e §13 è stata corretta. Quella riga era
  vera per metà: il giudizio di *rilevanza* è passato all'osservatore come
  prometteva, ma le gambe facevano un secondo lavoro che nessuno aveva visto —
  da loro nasce il **genere** di ogni episodio, e senza un sostituto un
  rilevatore di fumo scattato torna a leggersi «Acceso». Restano finché il
  genere non nascerà dal sapere, come è successo alle direzioni dell'energia.

**La spec non dichiara più distrutto ciò che gira, né promesso ciò che non
c'è.**

## [3.47.0] — «Questa entità non avrà mai una serie» (2026-09-15)

Il primo dei due «rifiuta se» della spec §6, scritto il 10/09 e mai fatto:
*«l'entità non ha statistiche»*. È la causa, misurata, di **18 rifiuti su 28**
nel resoconto del 14 — e finché non lo si diceva, ogni notte la stessa misura
falliva con «la serie è vuota», che è vero e inutile.

Home Assistant tiene statistiche orarie solo per le entità che dichiarano uno
`state_class`. Misurato con `recorder/list_statistic_ids`: **130 entità su
1206, tutte `sensor`** — nessuno `switch`, `light`, `valve`, `binary_sensor`.
Una serie vuota diceva due cose diverse con una parola sola: *«quel giorno non
è arrivato niente»* e *«questa entità non produrrà mai niente»*.

### Si chiude dai due lati insieme

- **Il rifiuto dice la verità**: `HAClient.statistic_ids()` legge il registro
  delle statistiche, `Recipe.run(without_statistics=…)` rifiuta **il passo**
  che nomina quell'entità — non l'intera ricetta, così le altre misure dello
  stesso dispositivo restano — e **sei** operazioni lo dichiarano in
  `refuses_when`, che è ciò che la spec §6 chiede a ciascuna. (Erano otto: la
  revisione indipendente ha trovato che `episodio` e `misure_durante` leggono
  le **letture del grezzo**, che esistono proprio per le entità senza
  statistiche — su quelle due la dichiarazione diceva il contrario del vero.)
- **Il modello lo sa prima di scrivere**: la domanda gli dice quali entità
  abbiano una serie e quali no, e che se non ne ha nessuna può rispondere
  `steps: []` — «è una risposta giusta, non una resa». Senza, scriveva «quanto
  è stata accesa la lavastoviglie»: la domanda giusta sul dispositivo giusto,
  contro una fonte che per quell'entità non esiste.

`None` e non insieme vuoto quando la lettura fallisce, in tutte e tre le
porte: affermare «nessuna entità ha statistiche» farebbe rifiutare l'intero
resoconto, e un archivio muto non è un archivio vuoto.

### Il secondo «rifiuta se» non si fa: si decide

*«Il periodo è fuori dalla memoria disponibile»* ha **zero occorrenze
misurate**, per due ragioni indipendenti: HIRIS non chiede mai un giorno prima
del suo grezzo, e le statistiche di lungo periodo di Home Assistant non si
potano come gli stati. Ciò che sembrava quel caso erano **tre entità iscritte
al registro delle statistiche che non hanno mai registrato niente** — l'albero
di Natale, le luci di Natale, la gestione carichi — e per loro «la serie è
vuota» è già la frase giusta. La decisione — costruirlo o scrivere nella spec
che non si applica a questa fonte — è del proprietario, ed è nel backlog.

### La revisione totale, e cosa ha trovato addosso a questo rilascio

Tre revisori indipendenti su Fable 5.1 — correttezza, prove, coerenza fra
spec, codice e casa. **Ciò che hanno trovato è stato riparato qui dentro**,
prima del push, perché una parte era nata con questo stesso rilascio.

- **Dieci frasi italiane corrotte in `server.py`**: rinominando la variabile
  `senza` → `without` una regex ha toccato anche la prosa. «Il fail-safe
  numero uno del rilascio: **without**, la chat tornerebbe a pagare». Il
  cancello della prosa non la vede: sorveglia parole *italiane* dentro il
  codice, non parole *inglesi* dentro la prosa.
- **Dire la verità nel rifiuto non bastava.** I dieci dispositivi con una
  ricetta scritta contro entità mute restavano bloccati per sempre —
  `devices_to_ask` salta chi una ricetta ce l'ha. Ora
  `drop_recipes_without_series` la toglie quando **nessuna** delle sue entità
  ha una serie (una sola buona e la ricetta resta: una misura certa vale più
  di una possibile), e il dispositivo torna una domanda aperta con la domanda
  nuova. `KnowledgeStore.forget()` è il gesto che mancava.
- **`REGISTRY_VERSION` era ancora 1** mentre il registro era cambiato tre
  volte: quindi la decisione del proprietario del 13/09 — «i rifiuti scadono
  quando il registro cresce» — **non è mai scattata**. Ora è 2, e una prova
  nuova lega la versione all'**impronta di ciò che il modello può chiedere**:
  cambiare il catalogo senza alzarla è rosso, alzarla senza guardare cosa è
  cambiato pure.
- **Due `refuses_when` falsi**: `episodio` e `misure_durante` leggono le
  letture del grezzo, che esistono proprio per le entità senza statistiche.
  Le operazioni che lo dichiarano sono **sei**, non otto.
- **`_why_from_evidence` con `"why": null` tornava la parola «steps»** —
  cercava il primo apice dopo i due punti e trovava quello della chiave
  seguente. Un dispositivo sarebbe stato archiviato come «rifiutato
  ragionatamente» con una ragione che non è una ragione.
- **La migrazione 7 poteva impedire l'avvio**: spostare una riga su una chiave
  già occupata solleva dentro `init_schema`, che non cattura. Ora la riga
  scritta a mano vince e la vecchia si cancella.
- **I nomi risolti sulle misure ma non sulle forme**, dentro la stessa
  risposta: lo stesso difetto che la 3.46.0 dichiara di aver chiuso.
- **`_device_names` viveva in due copie**, e una delle due aveva scritto nel
  docstring «Un posto solo».

### Le prove che non mordevano

Sei, trovate con **18 mutazioni eseguite**. Tre docstring dichiaravano rossa
una mutazione che è **verde** — la colpa più grave, perché è una ragione falsa
scritta accanto al codice:

- il seme a priorità alta: seminava 1 poi 2, ordine in cui «vince l'ultimo» e
  «vince la priorità» danno lo stesso fatto. Ora il seme basso torna una terza
  volta, ed è l'unico ordine in cui le due regole si separano;
- gli ingressi troppo pochi: l'ingresso era scritto `#a`, che non è un
  marcatore della lingua, quindi rifiutava comunque per le forme;
- la migrazione 4: togliere `4:` la lascia verde perché la 5 e la 6 rifanno la
  stessa pulizia. Scritto nella docstring, così nessuno ci ricasca.

E **la porta si poteva cancellare senza che una sola prova arrossisse**: tutte
chiamavano il gestore, nessuna il router. Adesso una prova guarda che le
cinque rotte del cervello siano registrate.

### E il secondo giro, sulle cose che la revisione aveva lasciato aperte

- **Un dispositivo non può essere «non capito» e avere una ricetta che gira.**
  `apply_recipe` scriveva il suo campo e lasciava gli altri due: il giorno in
  cui un rifiuto scade e il modello risponde bene, la riga vecchia restava e
  la porta del sapere continuava a elencarlo fra le cose da risolvere. Adesso
  una risposta nuova cancella quelle vecchie.
- **Una migrazione mancante non passa più in silenzio.** `init_schema` faceva
  `migrations.get(target)` e saltava: chi scrive `7:` come `8:` otteneva un
  archivio che si dichiara migrato e non lo è, senza una riga di log. Ora
  solleva, e dice cosa fare.
- **La prova del volume dimostra il proprio titolo.** Diceva «nell'ordine del
  payload» e gli passava giorni già ordinati, quindi un `sort` era un no-op:
  adesso arrivano disordinati, ed è la pagina a doverli lasciare stare.
- **Cinque punti della spec annotati con ciò che la misura dice oggi**: il
  −83% promesso (misurato: il triplo delle righe, e la regola 1 non è mai
  stata scritta), le quindici operazioni (sono diciotto, e otto raggiungibili
  da una ricetta), il soggetto `integrazione` delle ricette (non esiste, e il
  codice dichiara il contrario), le 76 righe del vocabolario come seme (se ne
  caricano 44 di altre), e la tabella di §13 riga per riga — **gambe e sei
  generi girano ogni notte mentre la spec li dà per cancellati**.
- Due testate di modulo che nominavano uno strato e un metodo cancellati
  nella 3.43.0, e tre conteggi sbagliati nel backlog.

### E un buco della 3.46.0, chiuso

Il collettore del turno del ponte guardava due campi su tre: dalla 3.46.0 una
risposta può finire anche in `ricetta_non_serve`, e lo stesso turno poteva
essere applicato due volte.

## [3.46.0] — Quello che la porta ha visto (2026-09-15)

La porta del sapere è stata aperta ieri sera. **In poche ore ha mostrato tre
difetti**, e nessuno dei tre si sarebbe visto leggendo il codice: si sono
visti guardando 246 righe di sapere vero.

### 1. Diciotto rifiuti ragionati archiviati come «non capito»

Delle 21 righe marcate `non_capito` sulla casa, **18** portavano una frase
**nostra** — «la ricetta non ha nessun passo: non è una ricetta che non
calcola niente, è una ricetta che nessuno ha finito di scrivere» — e le prove
archiviate nel campo accanto la smentivano tutte e 18. Il modello aveva
risposto col contratto in mano, `steps: []` e un `why` pieno:

> «Una luce ha solo stato acceso/spento: non c'è una misura di comfort o
> efficienza che valga la pena calcolare da un'unica entità on/off.»

Aveva capito, e aveva detto di no. Il proprietario avrebbe letto **ventuno
problemi da risolvere dove ce n'erano tre**.

Si separa alla fonte, non a valle: il campo nuovo `ricetta_non_serve` porta il
rifiuto ragionato **con le parole del modello**, `verification` nulla — quella
colonna dice cosa ha detto il *controllo*, e il controllo non aveva niente da
ridire. `ricetta_non_capita` resta per chi non ha capito davvero. Tutti e due
scadono quando il registro delle operazioni cresce: «non c'è niente da
misurare» è vero **contro un registro**.

La migrazione **recupera invece di ricomprare**: il `why` è già dentro le
prove, e 18/18 si rileggono. Cancellarle sarebbe costato 18 giri del ponte per
farsi ridire le stesse parole. Una riga le cui prove non si sanno rileggere si
cancella — non si indovina e non si tiene — e il dispositivo torna una domanda
aperta.

### 2. I nomi risolti da una porta su quattro

Cercando la causa del primo difetto: `GET /api/mind/analysis?day=…` rispondeva
«SOLARE», `GET /api/mind/analysis` rispondeva `null` per le stesse cinque
osservazioni. E il resoconto del 14 aveva **73 misure senza nome** mentre la
sua cronaca ne portava 39 su 44 — lo stesso dispositivo, due sezioni della
stessa pagina, due lingue.

Il changelog della 3.44.2 affermava che quella rotta risolveva i nomi: era
vero su una forma su due. Ora la regola è **una sola funzione** e vale per
tutte e quattro le porte. Chi il nome ce l'ha tiene il suo: è quello di
allora, ed è più vero.

### 3. Il riassunto lungo quanto il dato

Su 19 righe di riassunto, **14 erano direzioni dell'energia da una riga
ciascuna**. `direzione:power_importing` e `direzione:energy_exporting_today`
sono lo stesso campo con dentro la cosa di cui parlano: il riassunto li taglia
ai due punti e ne conta quattordici. Il dettaglio resta dove è sempre stato,
in `by_field_prefix`.

### E un rifiuto che distingue due cose (con una diagnosi sbagliata dietro)

Delle 28 misure rifiutate nel resoconto del 14, **27 rifiutano per assenza di
punti** — 18 con le parole «nessun punto con un valore nel periodo: la serie è
vuota», 9 con «servono almeno 3 punti per una tendenza, ce ne sono 0», 1 con
«nessun punto nel periodo». (Prima questa riga diceva che 27 usavano la prima
frase: falso, contato il 15/09.) Adesso il rifiuto distingue
una serie vuota da una che porta punti senza valore, com'era già stato fatto
per le misure istantanee.

**La ragione che avevo scritto per questa correzione era sbagliata, e la
verifica dal vivo l'ha smentita il giorno stesso.** Avevo letto la *storia* di
`light.abat_jour_sinistra` — cinque punti — e concluso che l'operazione li
ricevesse. Non li riceve: le ricette leggono solo le **statistiche** orarie,
che Home Assistant produce per le sole entità con uno `state_class`. Misurato
con `recorder/list_statistic_ids`: **130 entità con statistiche, tutte
`sensor`**. Per uno `switch` la serie è vuota davvero.

La correzione resta — dire «vuota» di una serie piena sarebbe falso — ma ha
**zero occorrenze** su questa casa, e la sua docstring lo dichiara invece di
lasciarlo intuire.

**La causa vera è un'altra, ed è nel backlog:** 18 dei 28 rifiuti sono su 10
dispositivi che non hanno **nemmeno un'entità con statistiche**. Il modello
scrive «quanto è stata accesa la lavastoviglie» — la domanda giusta sul
dispositivo giusto — contro una fonte che per quell'entità non esiste, perché
il catalogo non gli dice quali entità sappiano produrre una serie.

### Cosa è stato chiuso nei documenti

- la spec §15 dichiarava da verificare «`bilancio` è a zero in cinque giorni
  su cinque»: **misurato, dieci misure di bilancio su dieci calcolate** il
  14/09, e l'analista ci ha costruito sopra due osservazioni su cinque;
  (qui c'era scritto «undici» su un elenco di dieci: corretto contandole)
- il glossario definiva `comprimari` nel senso dell'osservatore, **cancellato
  con lo strato degli oggetti**: resta solo quello delle promesse;
- il backlog di «quanto è stato acceso» ha il suo numero: `tempo_acceso` 0 su
  4, `tempo_irrigazione_totale` 0 su 4, e un modello che scrive di voler
  misurare «quanto resta accesa» e non può.

### Il ponte

CLI del ponte **2.1.270 → 2.1.272**. Il cancello ne aveva parlato durante la
3.45.0, che parlava d'altro: il pin sale nel rilascio successivo, e questo è
quello. Il passo 4 della 2.1.270 è **saldato** (letta dal vivo il 14/09) e
torna aperto per la 2.1.272.

## [3.45.0] — La porta del sapere (2026-09-15)

Il sapere raccoglie da settimane quello che Home Assistant dichiara — i
significati dei tipi, gli attributi dei dispositivi, le ricette dedotte — e
fino a ieri si leggeva da **tre punti del codice e da nessuna pagina**. La
quarta fondamenta dice che un dato che nessuno può chiedere non esiste: questo
rilascio apre la porta.

`GET /api/mind/knowledge` risponde due cose, non un totale solo:

- **cosa c'è**, una riga per natura × campo × provenienza, perché «177
  significati importati da Home Assistant» e «tre ricette dedotte dal modello»
  sono fatti diversi, e chi legge deve distinguerli;
- **cosa non è stato capito**, le righe marcate `non_capito` dalla più
  recente, con chi le ha scritte e quando: sono precisamente quelle che il
  proprietario risolverebbe in dieci secondi guardandole.

Senza sapere disponibile la porta risponde 503 e lo **dice**; la pagina
dell'osservatore mostra il rifiuto con un pulsante per riprovare, invece di
restare vuota. I rifiuti sono importanti.

### Una mutazione che resta verde, e perché lo scriviamo

Cinque mutazioni sulla porta, quattro morte. La quinta — togliere `ORDER BY`
dal riassunto — **resta verde e resterà verde**: il `GROUP BY` di SQLite oggi
emette già in quell'ordine, quindi nessuna prova a questo livello può
ucciderla. L'`ORDER BY` sta lì perché l'ordine sia *dichiarato* e non
incidentale. Sta scritto nella docstring della prova, misurato, non dedotto.

La prima stesura di quella prova confrontava due letture di fila e non poteva
fallire; è stata riscritta per asserire l'ordine vero, e quella riscrittura
uccide la mutazione che inverte l'ordine.

### E un errore mio

Applicata una mutazione a mano su `mind/knowledge.py`, l'ho ripristinata con
`git checkout` invece che con l'editor: il comando ha buttato via anche il
lavoro non ancora committato di quel file, `summary()` e `not_understood()`.
Ricostruite. La regola esisteva già ed era scritta: le mutazioni si
ripristinano con l'editor, mai con `git checkout`.

## [3.44.2] — Anche l'analisi risolve i nomi, e diciotto prove tornano (2026-09-15)

Verificata la 3.44.1 dal vivo: la **serie** ha i nomi, ma **l'analisi già
scritta** no — un giorno ha una analisi sola, e quella di oggi è nata prima
della correzione. Riscriverla costerebbe 35.000 token per cambiare
un'etichetta.

Stessa regola, un piano più in là: `GET /api/mind/analysis` risolve i nomi che
mancano, tiene quello archiviato quando c'è — è di **allora**, ed è più vero
— e lascia senza nome i dispositivi che l'anagrafe non conosce. Senza
anagrafe l'analisi si legge lo stesso: un nome mancante è meno grave di un 503
su un dato che c'è.

### E un errore mio, rimediato

La cancellazione degli oggetti aveva tolto **una trentina di prove legittime**
da `test_mind_api.py`: una rimozione in blocco per espressione regolare aveva
inghiottito le vicine. Se n'erano andate quelle dell'**obiettivo**, del
**resoconto**, dell'**analisi** e dei **tentativi** — niente a che vedere con
lo strato uscito.

Riprese dal tag, e tolte a mano solo le venti che riguardavano davvero
`api/mind/facts`: **da 11 a 27 prove** in quel file. Le prove non si cancellano
in blocco.

Sei mutazioni dichiarate ed **eseguite**, tutte uccise. 4157 prove Python, 374
JS, ruff, oxlint, censimento.

## [3.44.1] — L'archivio dice ciò che sapeva, il lettore risolve ciò che può (2026-09-15)

La 3.44.0 ha corretto i nomi dei dispositivi, e verificandola dal vivo il
numero **non è cambiato**: zero misure su 73 con un nome. La ragione era
giusta — i resoconti del 13 e del 14 erano già scritti, e non si riscrivono —
ma così l'analista avrebbe letto **venti giorni di esadecimale e uno con i
nomi**.

Chiesto a Home Assistant: **242 dispositivi, zero senza nome**, e `513a6661`
si chiama «SOLARE». La correzione era giusta, mancava solo un resoconto
scritto dopo.

**Riscrivere i venti giorni sarebbe stato inventare cosa sapevamo allora** —
la lezione di `friendly_name`. Ma la **serie** che l'analista legge non è un
archivio: è una **vista**. Risolvere lì il nome non afferma niente sul
passato, e li nomina tutti insieme.

La regola, in una riga: **l'archivio dice ciò che sapeva; il lettore risolve
ciò che può oggi.** Un resoconto che il nome ce l'ha porta quello di *allora*,
ed è più vero di quello di adesso — un dispositivo si può rinominare. E un
dispositivo di cui non sappiamo il nome resta senza: chi legge vede
l'identificatore, che è la verità, non un buco.

### E una prova che non poteva fallire

Quella su «senza nomi non se ne inventano» passava `names=None`, e il ramo non
girava mai: la mutazione «metti il soggetto come ripiego» sopravviveva. Ora
passa una mappa che c'è e che quel soggetto non ha — la condizione vera, che
la casa produce ogni volta che un dispositivo esce dal registro e i suoi
resoconti restano.

Tre mutazioni dichiarate ed **eseguite**, tutte uccise. 4139 prove Python, 374
JS.

## [3.44.0] — L'analista si vede, e i dispositivi hanno un nome (2026-09-15)

La prima analisi vera è arrivata, e leggendola sono usciti due difetti.

### «Ti sta parlando in esadecimale»

L'analista diceva «**513a6661** · prelievo» invece di «Inverter · prelievo».
Misurato sul resoconto del giorno: **zero misure su 73** portavano un nome.

`aggregate_day` riceve `names` — i nomi dei **dispositivi**, per chiave l'id
del dispositivo — e poi **riusa la stessa variabile** per i nomi delle
**entità** letti dal grezzo, per chiave l'`entity_id`. Due cose diverse dette
con una parola sola: la seconda cancellava la prima, e nessuna prova guardava.
Ora sono due nomi, e la cronaca continua ad avere il suo.

### E la pagina prometteva un analista che non c'era

Il sottotitolo diceva *«il materiale su cui **domani** ragionerà l'analista»*
mentre l'analista aveva già parlato — e non c'era **nessun posto** dove
leggerlo: avevo fatto la rotta e non la sezione. Un dato che si può chiedere
solo con `curl` è un dato che il proprietario non ha.

**Sezione 03, «Cosa si potrebbe fare»**, con le quattro cose della spec §10 e
tre regole:

- **l'innesco si dice a parole**, non col numero: «1» non vuol dire niente per
  chi legge;
- **il numero porta la sua storia**: valore, mediana, scarti, e **su quanti
  giorni** — «la base è sottile» è un fatto da leggere, non una soglia che
  decidiamo noi;
- **il silenzio si dice**, e non somiglia a un guasto: «ha guardato e non c'è
  niente da segnalare». Un giorno mai analizzato è un'altra frase.

### Due pulizie che la cancellazione aveva lasciato indietro

L'intestazione del file descriveva per ottanta righe uno strato che non esiste
più. E il bottone «Vedi il giorno più recente» serviva alla sezione degli
oggetti, che poteva mostrarne molti giorni insieme: un **resoconto** è per
definizione di un giorno solo, e quel bottone rifaceva ciò che la pagina fa
già aprendosi. Un comando che non ha un contrario non è un comando.

Otto mutazioni dichiarate ed **eseguite**, tutte uccise. 4136 prove Python,
374 JS, ruff, oxlint, censimento.

## [3.43.0] — Gli oggetti escono (2026-09-15)

Lo strato degli `oggetti` è cancellato (spec §13). Gli episodi vivono dentro il
resoconto, dove erano già da tre giorni.

**−5.654 righe**, e la metà non era il codice: erano prove di cose che non
esistono più. Quelle traducibili sono state **tradotte, non cancellate** — una
prova tradotta è una proprietà che resta.

### Le tre misure prese PRIMA di cancellare

| | |
|---|---|
| **i comprimari** | **zero su 200 oggetti** — il campo `misure` vuoto in tutti. La perdita che temevo non esisteva |
| **i giorni** | oggetti dal 26/08 al 14/09; **ognuno aveva già il suo resoconto**. Nessuna migrazione di conversione serviva |
| **i tre contatori** | l'unica cosa che la cronaca non conservava. Tutti e tre già coperti da una ricetta |

Il terzo merita una riga: il dispositivo che aveva una ricetta storta è tornato
in coda quando la migrazione l'ha tolta, e **il modello ne ha scritta una
giusta** — `energia_totale_periodo` con `somma_periodo`, 0,73 kWh. Il buco si
è chiuso da solo, e la `counter_recipe` che avevo parcheggiato non è servita.

### Cosa se n'è andato dietro

`build_companions` (centinaia di chiamate di rete a giro per un campo mai
visto pieno), la lettura delle direzioni dall'aggregazione, l'episodio di
energia (un contatore non ha uno stato, ha un numero), `store.facts()`,
`replace_day()`, la tabella, la rotta `/api/mind/facts`, e **520 righe di resa
per genere** dalla pagina.

E la riparazione d'avvio, che aveva **quattro uscite anticipate** per proteggere
oggetti ricchi da oggetti poveri, è diventata **sei righe**: scrive il
resoconto dei giorni che non ce l'hanno. Quelle quattro uscite erano ciò che,
fino alla 3.33.2, impediva a qualunque resoconto di nascere.

### Tre cose sono ENTRATE, e ognuna per un motivo misurato

- **il genere nella cronaca**: è la differenza fra «una porta si è aperta» e
  «un'integrazione si è rotta», costa dodici byte, e viveva solo nell'oggetto;
- **`dominio`, `titolo`, `comparso_ts` nell'ancora**: «quale integrazione si è
  rotta» non si recupera dopo — una voce di configurazione fra tre settimane
  può non esistere più. Stessa ragione di `friendly_name`;
- **il resoconto si scrive SEMPRE**, anche senza ricette: la vecchia regola
  reggeva finché c'erano gli oggetti a tenere il giorno. Senza, non scrivere
  vuol dire perdere il giorno.

### E due cancelli che hanno fatto il loro mestiere

- Il cancello del CSS era **cieco**: un accoppiamento di `/* */` inghiottiva le
  righe del resoconto quando il test toglie i commenti. La cancellazione ha
  rotto quell'accoppiamento e il cancello ha ricominciato a vedere: `sc-row`,
  `sc-row-title` e `sc-row-why` erano **scritte dalla pagina e vestite da
  niente**, dalla 3.33.0. Aggiunte le regole.
- E scrivendole ho messo `display: flex` su `.sc-row`, riaprendo il difetto che
  `constructions-route.test.mjs` sorveglia — una dichiarazione d'autore su
  `display` batte `[hidden]`, e un pannello «chiuso» si vedeva lo stesso. La
  prova l'ha preso mentre lo scrivevo.

4135 prove Python, 367 JS, ruff, oxlint, censimento.

**Cancello dei componenti**: CLI del ponte 2.1.270 → 2.1.271, dichiarato e
rimandato — non si alza al volo dentro un rilascio che parla d'altro.

## [3.42.0] — L'analista parla (2026-09-15)

Il terzo attore è vivo. Legge le misure di trenta giorni e dice **cosa si
potrebbe fare**.

### La regola che regge tutto

**Il modello indica QUALE misura, e non scrive il numero.** Valore, copertura,
scostamento e base li attacca il codice, letti dalla serie. Così un numero
inventato dentro un rapporto che sembra autorevole è **impossibile** — ed è
*«il codice calcola, il modello sceglie»* preso alla lettera invece che come
slogan.

Se un numero lo scrive lo stesso, la risposta si **rifiuta**: ignorarlo in
silenzio nasconderebbe che ha letto male, sostituirlo col nostro sarebbe
correggere invece di rifiutare. Stessa dottrina delle ricette.

### Cosa deve avere un'osservazione

Le quattro cose della spec: **cosa** ha visto, **quale dei tre inneschi**, **se
è spiegato**, **cosa cambierebbe** rispetto all'obiettivo. Senza l'ultima è una
constatazione, e l'analista esiste per dire cosa si potrebbe fare. Tutti i
problemi si dicono insieme.

### Il silenzio

*«Il silenzio è un esito legittimo.»* Zero osservazioni non è un errore e **si
archivia**: «ho guardato e non c'era niente da dire» e «non ho guardato» sono
due cose diverse. Ma una risposta **vuota** — il modello che non ha risposto
affatto — non è silenzio: è un giro da rifare, e non si scrive niente. È il
difetto già pagato dalle ricette il 13/09.

### Il costo, misurato

Sulla casa vera con venti giorni archiviati e 146 serie: **~35.000 token a
domanda**, tre volte il giro dell'osservatore. Per questo un giorno ha **una**
analisi sola, e quando ce l'ha il giro non fa niente e non lo dice.

E la copertura piena non si ripete trenta volte: era il **18%** del prompt. È
la stessa regola già scritta per la pagina — «100% accanto a ogni numero è
rumore su cui l'attenzione smette di fermarsi» — e vale per il modello quanto
per l'occhio. Ma se la copertura **cambia** si scrive per intero: quello è il
terzo innesco.

### E il ponte lo sa ragionare, stavolta prima

`_ANALYSIS_KIND` entra in `RAGIONABILI` **insieme** al modulo che lo produce, e
in `_SELF_CONTAINED_KINDS`: niente nucleo e **niente strumenti**. Il 13/09 il
turno delle ricette fu accodato a un ponte che non sapeva ragionarlo, e la
decisione vuota che ne uscì fu scritta come «non capito» di un modello mai
interpellato. E senza la seconda riga il turno girerebbe con `execute` in mano
— un turno che deve solo leggere numeri e scrivere frasi potrebbe accendere
qualcosa.

`GET /api/mind/analysis` per leggerla: un giorno mai analizzato è un **404**,
non un'analisi vuota.

Ventidue mutazioni dichiarate ed **eseguite**, tutte uccise. 4235 prove Python,
423 JS, ruff, oxlint, censimento. Il sedicesimo lavoro periodico, dichiarato
anche nel README.

## [3.41.0] — Lo scostamento contro la storia, e nessuna soglia (2026-09-15)

Il secondo pezzo dell'analista (§10), più un difetto trovato dalla live review
della 3.40.0.

### Il difetto: l'obiettivo messo nel resoconto e tolto dove serve

La migrazione aveva riempito l'obiettivo su tutti e venti i giorni archiviati
— un giorno chiesto da solo lo portava — e la rotta della **serie** lo
buttava: teneva `giorno` e `misure` e basta. Ed è la serie la lettura per cui
§11 esiste: *«chi legge trenta giorni di misure deve saperlo, o legge una
tendenza dove c'è un cambio di domanda»*.

Ora la serie porta l'obiettivo di ogni giorno, e la forma pivotata porta
**quando la domanda è cambiata** — raggruppata in tratti, come i buchi: un
obiettivo cambia qualche volta all'anno, ripeterlo trenta volte sarebbe la
ripetizione che i «perché» hanno già pagato.

### Lo scostamento

***«Non si inventa una soglia: si archivia e si interpreta.»*** Il codice non
classifica: niente «alto», «anomalo», «preoccupante». Escono i numeri —
ultimo, mediana, scarto, quanti scarti, base — e sceglie il modello.

- **Mediana e scarto assoluto mediano**, non media e deviazione standard: con
  venti punti un solo giorno storto sposta la media e nasconde tutto il resto.
- **`base` c'è sempre**, anche quando il conto riesce: *«con 28 giorni di
  storia va detto che la base è sottile»* è un numero da consegnare, non una
  soglia da applicare.
- **Un buco non è uno zero**: i giorni senza valore non entrano nella storia.

### E due rifiuti che sono inneschi

Quando la storia non varia, lo scarto è zero e il numero non si può dividere.
Ma sono **due fatti diversi**, e confonderli direbbe il contrario di quello che
è successo:

- la storia è identica **e oggi anche**: è il **secondo innesco**, *«qualcosa
  è stabile e costa»* — la batteria satura al 90% mentre l'impianto produce
  ancora 3.000 W;
- la storia è identica **e oggi no**: è il **primo**, il segnale più forte che
  esista. Rifiutarlo con «non varia mai» sarebbe stato il contrario della
  verità. (Difetto di disegno preso durante la scrittura, non dopo.)

### Verificato sulla casa vera

Le cinque misure più fuori dalla loro storia il 14/09, su 19 giorni di base:

| misura | ieri | mediana | scarti |
|---|---:|---:|---:|
| quota_autosufficienza | 0,946 | 0,98 | **−3,4** |
| autoprodotto | 12,87 kWh | 14,18 | −2,79 |
| prelievo | 0,74 kWh | 0,30 | **+2,75** |
| consumo | 13,61 kWh | 14,50 | −2,34 |

Coerenti fra loro: la casa ha prelevato più del solito e l'autosufficienza è
scesa. E il resto lo **dice** invece di tacerlo: 90 serie su 146 hanno meno di
tre giorni di storia — le ricette del modello sono nuove — e 45 non sono
numeri.

### Una prova che non poteva fallire

Quella sulla storia troppo corta asseriva `"storia" in ragione`, e anche
l'altra ragione contiene «la storia è identica»: restava verde togliendo del
tutto la guardia. Ora asserisce il numero. L'ha trovata la mutazione.

Tredici mutazioni dichiarate ed **eseguite**, tutte uccise. 4211 prove Python,
423 JS, ruff, oxlint, censimento.

## [3.40.0] — Le misure in serie, la forma in cui l'analista legge (2026-09-15)

Il primo pezzo dell'analista (§10), e comincia da una **misura che mi ha
smentito due volte**.

### Il costo, misurato e poi corretto

I resoconti sono organizzati **per giorno**; l'analista legge **per misura**.
Sui venti giorni veri della casa:

| forma | 30 giorni |
|---|---:|
| i resoconti come sono | ~47.600 token |
| pivotati per misura | 44.163 token |
| **più i «perché» raggruppati** | **18.150 token** |

La mia prima stima diceva 6.700, e **era sbagliata**: ignorava i `perché`. La
misura vera ha detto che **sono il 66% del peso**, ed erano ripetizioni — 36
serie ripetevano la stessa frase 17 volte, tre la ripetevano 20.

E non è solo peso: *«non si calcola dal 26/08 all'11/09, per questa ragione»*
è il terzo innesco detto bene; diciassette righe identiche lo seppelliscono.

### Tre scelte, e nessuna nascosta

- **Un valore composto diventa PIÙ serie.** `media_min_max` torna `{media,
  minimo, massimo}`: mettere in serie «la media» sarebbe una regola che
  nessuno ha dichiarato, e sarebbe sbagliata — media, minimo e massimo sono
  tre storie diverse, e «il massimo di rumore è salito» vale quanto «la media
  è salita».
- **Un giorno senza quella misura resta un BUCO**, non sparisce: è il terzo
  innesco, ed è esattamente il modo in cui «`bilancio` a zero per cinque
  giorni» è rimasto invisibile.
- **Due ragioni diverse restano due tratti**, e un buco che si riapre dopo un
  giorno buono è un tratto **nuovo**: raggruppare è comprimere, non
  appiattire.

### Verificato sui dati veri

```
co2_stats.media (ppm): 3/20 giorni
    buco 2026-08-26 → 2026-09-11: «la serie è vuota»
```

Una riga sola, e quel buco che si chiude il 12/09 **è la fetta delle 56
entità che atterra**. La serie racconta da sé la storia di ieri.

Otto mutazioni dichiarate ed **eseguite**, tutte uccise. 4198 prove Python,
423 JS, ruff, oxlint, censimento.

**Cancello dei componenti**: la CLI del ponte segnala 2.1.270 → 2.1.271.
Dichiarato e rimandato al rilascio successivo, per la regola del proprietario
— una patch della CLI non si alza al volo dentro un rilascio che parla d'altro.

## [3.39.0] — L'obiettivo si può finalmente scrivere (2026-09-14)

**«Ma come lo scrivo io?»** — la domanda del proprietario, e la risposta
misurata era: **non puoi.**

`store.set_objective` esisteva dall'11/09, provata da dieci prove, e **nessun
codice di produzione la chiamava**: nessuna rotta, nessun campo nella pagina,
nessuno strumento in chat. Solo i test. Sulla casa vera l'obiettivo era ancora
quello di fabbrica — `scritto_ts: null` — e l'osservatore decideva cosa
guardare contro una frase generica, mentre la spec lo chiama *«obiettivo =
prompt»*: da quella riga dipendono cosa si guarda, quali ricette il modello
propone e cosa l'analista andrà a cercare.

Il docstring di `set_objective` parla perfino del bottone «salva». Non
esisteva.

### La porta

`POST /api/mind/objective` e un campo nella sezione 01, col suo bottone. Tre
regole, e ognuna ha la sua ragione:

- **il campo parte da quello di adesso**, non vuoto: un obiettivo si corregge,
  non si riscrive da zero, e un campo vuoto invita a cancellare la sola cosa
  che tiene in piedi il criterio;
- **un testo vuoto è un 400**, non un 200 silenzioso — è la sola manopola del
  prodotto, e chi ha premuto salva deve sapere che non è stato scritto niente.
  Su un rifiuto **il campo non si svuota e la sezione non si ricarica**: la
  frase appena scritta è il danno peggiore da perdere;
- **riscrivere lo stesso testo non è un errore**: è `scritto: false`, e la
  pagina dice «era già questo». Dirlo come un guasto insegnerebbe a diffidare
  dei guasti veri.

### E l'obiettivo entra nel resoconto (§11)

`store.objective_at(ts)` esisteva, e il suo docstring diceva *«la domanda che
il resoconto porrà a ogni giornata che rilegge»*. **Nessuno la chiamava.** Una
motivazione scritta accanto al codice che il codice smentiva.

Ora ogni resoconto porta l'obiettivo che valeva **alla fine di quel giorno** —
non quello di oggi, e `None` resta `None` per i resoconti nati prima della
riga. Chi legge trenta giorni di misure in serie deve sapere se in mezzo la
domanda è cambiata, o legge una tendenza dove c'è un cambio d'obiettivo. È
esattamente il modo in cui l'analista le leggerà.

Migrazione v9 dell'archivio: i diciannove giorni già scritti lo prendono
dall'archivio stesso, senza inventare niente. Un resoconto che ce l'ha già non
si tocca — può portarne uno diverso, ed è il suo.

Dodici mutazioni dichiarate ed **eseguite**, tutte uccise. 4188 prove Python,
423 JS, ruff, oxlint, censimento, componenti.

## [3.38.0] — Cinquantasei entità che le ricette non vedevano (2026-09-14)

Su un giorno pieno, **21 misure su 32 rifiutavano**. Non a caso: tutte
`media_min_max` e `tendenza` su temperatura, umidità, CO2, rumore, segnale,
potenza. Il modello aveva scritto le domande giuste — `temperatura_stats`,
`umidita_stats`, `co2_stats` — e non ne rispondeva **nessuna**.

Chiesto a Home Assistant perché:

```
statistiche con SOMMA (contatori):     74
statistiche con MEDIA (measurement):   56
campi di una measurement: start, end, min, max, mean, last_reset
```

**Cinquantasei entità della casa non hanno un `change`**: hanno `mean`, `min`,
`max`. Il nostro client li legge e li traduce già in `media`/`minimo`/
`massimo`… e `_punti_orari` teneva **solo `cambio`** e buttava gli altri tre.
Le ricette ricevevano una serie di `None` e rifiutavano con «la serie è
vuota».

È la frase da cui nasce tutta la spec — *«Home Assistant dichiara già tutto, e
la copia lo butta»* — che stava succedendo **dentro il codice nuovo**. E
faceva male due volte, perché `media_min_max` vuole esattamente i tre campi che
scartavamo.

### Cosa cambia

- `_punti_orari` tiene tutto ciò che Home Assistant manda.
- `media_min_max` e `tendenza` leggono la **media oraria**, e ricadono sul
  `cambio` quando la media non c'è: «la media oraria del consumo» resta una
  domanda legittima.
- **Il minimo del giorno è il più piccolo dei minimi ORARI**, non il più
  piccolo delle medie. Home Assistant li manda già tutti e due, e conta: una
  stanza che scende a 14 gradi alle sei del mattino ha una media oraria di 16,
  e il minimo delle medie direbbe 16 — nascondendo esattamente ciò che si
  cercava. Il docstring dell'operazione lo prometteva già dal 12/09.
- `somma_periodo` su una misura istantanea **dice perché** rifiuta invece di
  «la serie è vuota»: la serie non è vuota affatto, è di un altro genere, e
  sommare ventiquattro temperature non è un numero.

### E un difetto mio, latente da ieri, preso prima che facesse danno

Il criterio della 3.36.0 era «non è un numero → è una forma». Ma
`media_min_max`, `tendenza` e `confronto_periodi` tornano un **dizionario**, e
con quel criterio finivano fra le forme — cioè **fuori dalle misure che
l'analista legge in serie**, e sono proprio quelle che rispondono a «com'è
stata la temperatura» e «di quanto è cambiato».

Non aveva ancora fatto danno **solo perché tutte e tre rifiutavano**: sarebbero
diventate sbagliate nel momento esatto in cui queste 56 entità si sbloccavano.
Il criterio vero è quello che la misura diceva dall'inizio: **una lista è una
forma**, tutto il resto è una misura, anche quando è fatta di tre numeri.

Sei mutazioni dichiarate ed **eseguite**, tutte uccise. 4177 prove Python, 419
JS, ruff, oxlint, censimento, componenti.

## [3.37.0] — Energia consumata negativa (2026-09-14)

Il recupero dei resoconti ha funzionato: **otto giorni** archiviati, dal 26/08
in avanti, uno ogni cinque minuti. E leggendo il più vecchio — quello che
sarebbe scaduto per primo — c'era un numero sbagliato:

```
energia_consumata = -0,98 kWh
```

**Energia consumata negativa**, con copertura 100%, già archiviata.

### Due cose diverse dette con una parola sola

`primo_ultimo_differenza` risponde a *«quanto è salito un contatore: ultima
meno prima»* e vuole le **letture cumulate**. Dentro una ricetta `@entita`
consegna le **statistiche orarie** di Home Assistant, dove ogni punto è il
`cambio` di quell'ora: `ultima - prima` su quelle calcola la variazione della
variazione — che non è niente, e sull'ora giusta esce negativa.

La colpa non è del modello: gliel'avevamo offerta. `serie` diceva **due cose**,
e la 3.35.0 aveva separato le forme fermandosi un gradino prima.

Ora `SHAPE_COUNTER` è una forma sua, e dentro una ricetta nessuna sorgente la
produce: l'operazione resta nel registro — `aggregate_day` la usa sul grezzo,
dove le letture sono davvero cumulate — ma il catalogo non la offre più. **Otto
operazioni offerte su diciotto.**

### E il numero già scritto si disinnesca

La ricetta esce dal sapere (migrazione v6 del sapere), ma **il numero resta nel
resoconto** e nessuno lo rifa': un giorno si rifà solo finché il suo grezzo
esiste, e l'analista legge i resoconti, non le ricette.

Migrazione v8 dell'archivio: ogni riga calcolata con un'operazione ritirata
diventa un **«non calcolabile» col suo perché**, e resta al suo posto col suo
nome — «non c'è mai stato» e «c'era e non vale» sono due cose diverse. **La
cronaca non si tocca e il resoconto non si cancella**: per un giorno il cui
grezzo è scaduto quella è l'unica copia rimasta. E si riscrivono **solo** i
resoconti toccati.

### Una prova che non poteva fallire

Quella che sorvegliava «un resoconto sano non si riscrive» confrontava
`scritto_ts`, che la migrazione non tocca nemmeno quando riscrive. E
confrontare il dizionario riletto non serviva: `json.dumps` dello stesso
dizionario dà sempre gli stessi byte. Ora la riga si scrive a mano **con una
spaziatura sua**: se la migrazione la riscrive, la normalizza, e il confronto
cade. L'ha trovata la mutazione.

Sei mutazioni dichiarate ed **eseguite**, tutte uccise. 4171 prove Python, 419
JS, ruff, oxlint, censimento, componenti.

## [3.36.0] — Le forme escono dalle misure, e i giorni indietro si recuperano (2026-09-14)

**Il resoconto è vivo sulla casa vera**, e la prima lettura ha detto due cose.

### Le misure non erano piu' decine di numeri

Misurato il 14/09/2026 sul resoconto del 13:

| | byte |
|---|---:|
| misure del giorno | 17.399 |
| **di cui otto serie orarie** | **13.055 — il 75%** |
| cronaca del giorno | 9.272 |

La spec §9 promette che le misure si leggano *in serie, molti giorni insieme*,
e che trenta giorni stiano in un prompt. Con quei numeri erano **522 KB**, e
non erano piu' decine di numeri: erano quattro numeri e otto serie orarie
(`forma_produzione`, `illuminamento_profilo_orario`, …) finite dentro `valore`.

Una forma oraria **non è una misura da leggere in serie**: è un dettaglio del
giorno, come la cronaca. Ora sta in `forme`, la terza parte del resoconto, e si
consegna a richiesta. Non si butta — il grezzo scade a 22 giorni e le
statistiche di Home Assistant non tornano indietro all'infinito. Le misure
scendono a ~4,3 KB al giorno: **130 KB su trenta giorni**, dentro un prompt.

**Un rifiuto resta fra le misure** anche se non ha un numero: è dove l'analista
guarda ciò che manca, e spostarlo fra le forme lo nasconderebbe.

Sulla pagina le forme **si dicono**, non si stampano: «2 punti orari in kWh» al
posto di una riga di `[object Object]` — che è ciò che la griglia stampava
davvero.

### Cinque giorni che per l'analista non esistevano

Esistevano i resoconti del 12 e del 13, e basta. Il 7, l'8, il 9, il 10 e l'11
avevano grezzo e oggetti e **nessun resoconto**: la riparazione d'avvio guarda
gli ultimi due giorni pieni, la notturna solo ieri, e nessuno dei due arriva
indietro. Una misura letta su due giorni non è una serie.

Il **quindicesimo lavoro periodico** scrive il resoconto di **un** giorno che
non ce l'ha, ogni cinque minuti, **dal più vecchio** — è quello che sta per
scadere, il suo grezzo sparisce per primo. Non va mai oltre il grezzo: più
indietro scriverebbe resoconti vuoti per giorni in cui era successo di tutto, e
un resoconto vuoto dice «non è successo niente» — una bugia archiviata.
Finito, tace.

### E il README dichiarava tredici lavori da due slice

La prova che sorveglia il numero asseriva il conteggio del sorgente **e citava
il README senza leggerlo**: quando è entrato il quattordicesimo, il numero
nella prova è salito e il README no. Ora la prova legge il file che cita, e
sono quindici in tutt'e due.

Otto mutazioni dichiarate ed **eseguite**, tutte uccise. 4166 prove Python, 419
JS, ruff, oxlint, censimento, componenti.

## [3.35.0] — Le operazioni dichiarano la FORMA di ciò che prendono (2026-09-14)

La 3.34.0 ha chiuso i nomi, i parametri e il numero di ingressi. La casa,
riaperta subito dopo, ha risposto:

```
riparazione: {"oggetti": "sollevata",
              "perche": "AttributeError: 'list' object has no attribute 'windows'"}
```

**Restava la forma.** `tempo_in_stato` vuole un `Period`; la ricetta gli
consegnava la serie di un'entità — una lista. Il validatore diceva di sì (un
ingresso, nessun parametro obbligatorio) e il motore moriva un passo dopo.

### Il vocabolario delle forme

Ogni voce del registro dichiara ora `takes`: la forma di ciascun ingresso, da
un vocabolario **chiuso** — `serie`, `misura`, `letture`, `periodo`, `elenco di
misure`, `mappa di misure`. Due cancelli lo tengono onesto: tante forme quanti
sono gli ingressi che `run` prende per posizione, e nessuna forma fuori dal
vocabolario (un refuso come `"peridoo"` non combacerebbe mai, e l'operazione
sarebbe rifiutata sempre, in silenzio).

**Il punto non è l'elenco: è cosa una ricetta sa PRODURRE.** Dentro una
ricetta esistono due sole sorgenti — `@entita` dà una serie, `$passo` dà una
misura. Tutto il resto nessuna ricetta lo sa scrivere.

### Nove operazioni su diciotto, e detto

Da qui il catalogo offre solo ciò che è **raggiungibile**: nove. Le altre nove
restano nel registro — il codice dell'aggregazione le usa — ma fuori
dall'elenco mostrato al modello, perché offrirle sarebbe metterle lì perché le
usi e farle rifiutare sempre.

Non è una perdita nuova: **non erano mai state usabili**. Prima non lo diceva
nessuno, e il modello ci è cascato al primo tentativo. Le due mancanze della
lingua delle ricette — il periodo che non attraversa i passi, e l'elenco di
misure che non si sa scrivere — sono in `docs/BACKLOG.md` col loro costo.

### Il cancello più forte: si esegue

Per **ogni** operazione offerta si costruisce la ricetta minima che la usa e la
si fa girare con dati finti. Non deve sollevare: né `TypeError` (firma), né
`AttributeError` (forma). Un «non calcolabile» va benissimo — è un esito, non
un guasto.

Ragionare su quali forme si incastrano non basta: è esattamente ciò che ho
fatto arrivando alla 3.34.0, e il difetto successivo era già lì ad aspettare.
Questa prova non ragiona, **prova**.

### E due prove che non potevano fallire

- il catalogo si controllava solo su `episodio`, che era già escluso per un
  altro motivo: filtrare su `in_recipes` invece che su `offerable` restava
  verde;
- il controllo delle forme si fermava al primo ingresso senza che niente se ne
  accorgesse: la ricetta veniva rifiutata lo stesso, per metà della ragione,
  e il proprietario avrebbe corretto un errore per volta.

Le ha trovate la mutazione, non la lettura. Otto mutazioni dichiarate ed
**eseguite**: sei uccise subito, due sopravvissute e uccise dopo la
riscrittura.

Migrazione v5 del sapere: si rifa' la pulizia della v4 con il registro più
severo — la ricetta che consegnava la forma sbagliata, la v4 non sapeva
vederla.

## [3.34.0] — Il registro offriva ciò che il motore non sa eseguire (2026-09-14)

**La domanda nuova ha risposto al primo colpo.** Aggiornata la casa alla
3.33.4, `GET /api/health` ha detto:

```
riparazione: {"oggetti": "sollevata",
              "perche": "TypeError: _episode() missing 2 required
                         keyword-only arguments: 'is_on' and 'period_end'"}
```

Non era il fuso, non erano le direzioni, non erano i bilanci: quei tre cancelli
**passavano**. Era il resoconto stesso.

### La catena, quattro anelli

1. il **catalogo** mostrato al modello elencava ogni voce del registro,
   `episodio` compresa — e `is_on` è una **funzione**, che nessun JSON porta;
2. il modello ha scritto **la sua prima ricetta** usando `episodio`. Non è
   colpa sua: gliel'avevamo messa nell'elenco;
3. `validate()` controllava solo che il nome fosse nel registro: **accettata**,
   e scritta nel sapere;
4. il resoconto l'ha eseguita. `TypeError`, che nessuno catturava, e l'intera
   riaggregazione è morta — oggetti **e** resoconti di due giorni, a ogni
   riavvio, per sempre.

Quattro anelli, e sarebbe bastato spezzarne uno. Ora si spezzano tutti.

### Il registro dichiara, e la validazione controlla

`Operation` prende il sesto campo, **`in_recipes`** — se una ricetta può
nominarla. Senza valore di fabbrica, come gli altri cinque: la spec §6 dice
*«ogni operazione dichiara, e non si può costruire senza»*, e un default `True`
avrebbe rifatto il difetto alla prossima voce nuova.

`validate()` fa ora **quattro** domande su ogni passo, e le fa tutte insieme:
esiste? si può scrivere in una ricetta? ha i parametri obbligatori? consegna il
numero giusto di ingressi? Le ultime tre si leggono dalla **firma** di `run`
(`required_params`, `input_range`), mai da un elenco scritto a mano accanto a
essa — quello diverge al primo ritocco.

Il catalogo offre solo ciò che si può scrivere, e **dice cosa pretende**:
elencare `somma_periodo` senza dire che vuole `unit` è metà informazione, e il
giro si brucia lo stesso.

E `misure_durante` è stata **riparata, non esclusa**: voleva il suo periodo
come parametro, cioè da nessuna parte — un `Period` lo calcola un passo, e i
passi si consegnano per posizione. Ora è posizionale, e l'operazione è
finalmente usabile.

### E la ricetta già scritta si toglie

Migrazione v4 del sapere. La validazione nuova la rifiuta, quindi il giorno non
muore più — ma la riga resterebbe lì per sempre, e `devices_to_ask` non
richiede a chi una risposta l'ha già data: quel dispositivo non avrebbe una
ricetta **mai più**. Si toglie, e il giro dopo lo richiede, con un catalogo che
non offre più ciò che non si può scrivere.

Si guardano solo i controlli che non dipendono dalla casa: una ricetta che
nomina un'entità sparita **non** si cancella — quella è una domanda sulla casa
di oggi, non sul registro.

### Un test che non poteva fallire

`assert "unit" in riga` sul catalogo passava anche togliendo del tutto i
parametri: la riga contiene già «l'unità del contatore» fra gli ingressi, e
`unit` ne è un pezzo. L'ha trovato la mutazione, non la lettura. Riscritto
sulla frase che li annuncia e sul nome fra backtick.

Dieci mutazioni dichiarate ed **eseguite**: nove uccise subito, una
sopravvissuta — quella — e uccisa dopo la riscrittura. 4154 prove Python, 417
JS, ruff, oxlint, censimento, componenti.

## [3.33.4] — Una riparazione che solleva lo dice lo stesso (2026-09-14)

Con la 3.33.2 installata sulla casa vera, `GET /api/health` rispondeva
**`riparazione: null`** — cioè «non è girata». Falso: era girata, ed era
morta prima di arrivare a una delle cinque uscite che scrivono l'esito.

La lettura del fuso è la **prima riga** della riparazione e la sua query SQL
non è protetta — il docstring della funzione lo dice da mesi. Qualunque cosa
sollevi lì, o nella raccolta dei soggetti subito dopo, risaliva al chiamante,
che la ingoia in un warning nel log dell'add-on. E il log dell'add-on è
esattamente ciò che da fuori non si legge: la domanda che avevo appena aggiunto
per non restare cieco **restava cieca sullo stesso punto**.

Ora l'esito si scrive anche in quel caso, con il tipo e il testo
dell'eccezione, e **l'eccezione continua a propagare**: il contratto col
chiamante non cambia, è lui a decidere se contenerla.

Da qui in avanti `riparazione: null` vuol dire una cosa sola e vera: la
riparazione non è stata nemmeno chiamata.

Mutazione dichiarata ed **eseguita**: uccisa. 4142 prove verdi.

## [3.33.3] — Le stelle nella barra laterale (2026-09-14)

`panel_icon` passa da `mdi:home-automation` a **`mdi:creation`**: le tre stelle
a quattro punte, l'icona che ormai vuol dire «qui dentro ragiona un modello».
È la verità su cosa HIRIS è diventato — l'ingranaggio della domotica lo
confondeva con le decine di integrazioni che stanno sotto di lui, e lui non ne
è una: le guarda.

Verificato sul catalogo MDI e non dedotto: `creation` esiste dalla **1.7.12**,
quindi c'è in qualunque Home Assistant — e i suoi alias dichiarati sono
`auto-awesome`, `sparkles`, `stars`, `shimmer`, cioè esattamente la cosa
chiesta. La variante `creation-outline` esiste dalla 7.2.96: più leggera, ma
alla dimensione della barra laterale le tre stelle piene si distinguono
meglio.

L'icona della barra la legge il **Supervisor** da `config.yaml`, quindi cambia
con l'aggiornamento dell'add-on, non al riavvio.

## [3.33.2] — Il resoconto assente è peggio del resoconto parziale (2026-09-14)

La 3.33.1 non è bastata: aggiornata la casa vera e chiesto di nuovo,
`GET /api/mind/report` tornava **ancora** `{"resoconti": []}`.

**La causa vera.** La riparazione d'avvio ha **quattro uscite anticipate** —
comprimari non costruiti, comprimari parziali, direzioni dell'energia non
lette, bilanci non letti — e tutte tornano *prima* di scrivere. Esistono per
una regola sola e giusta: *«chi SOSTITUISCE non tollera il parziale»*, perché
scrivere oggetti poveri sopra oggetti ricchi è un impoverimento, non una
riparazione. Su questa casa una di quelle uscite scattava a ogni avvio, e
l'unico altro scrittore è l'aggregazione delle 00:20: **nessun resoconto è
mai nato.**

**La regola vale per gli oggetti, non per il resoconto.** Un resoconto sa dire
ciò che non ha potuto calcolare — «non calcolabile, e perché», che è il terzo
innesco dell'analista. Un resoconto che non c'è non dice niente, e non si
distingue da un giorno in cui non è successo nulla — la distinzione per cui
il resoconto esiste.

Quindi i resoconti **mancanti** si scrivono comunque, senza toccare gli
oggetti (`aggregate_day(report_only=True)`). **L'asimmetria resta, spostata**:
solo i giorni che un resoconto non ce l'hanno. Uno già scritto dalla notte ha
anche le misure, e sostituirlo con una cronaca nuda perché stamattina la rete
era giù sarebbe lo stesso impoverimento su un altro strato.

### E il motivo per cui è rimasto invisibile due rilasci

Le quattro uscite scrivevano il loro warning nel **log dell'add-on, che da
fuori non si legge**. La casa poteva solo rispondere «nessun resoconto», e non
c'era nessuna domanda che dicesse *quale* uscita fosse scattata.

`GET /api/health` ora porta **`riparazione`**: se è saltata, **perché**, su
quali giorni, e quali resoconti ha scritto lo stesso. È `null` finché non è
girata — «non ancora vista» non è «andata bene», la stessa legge di `ponte`.
La prossima diagnosi costa una richiesta.

Cinque mutazioni dichiarate ed **eseguite**, tutte uccise. 4141 prove verdi.

## [3.33.1] — Il resoconto non arrivava mai (2026-09-14)

**Difetto trovato dal vivo**, aggiornando la casa vera alla 3.33.0 e andando a
guardare: `GET /api/mind/report` tornava `{"resoconti": []}`, e ogni giorno
404. Due rilasci di resoconto, e sulla casa non ce n'era nemmeno uno.

La riparazione all'avvio rifaceva gli oggetti degli ultimi due giorni pieni e
**non** il loro resoconto: passava `recipes=None`, e quel ramo di
`aggregate_day` salta la scrittura. L'unico scrittore restava l'aggregazione
notturna delle 00:20 — quindi il primo resoconto sarebbe comparso il giorno
dopo l'aggiornamento, e i giorni già aggregati da una versione precedente non
l'avrebbero mai avuto.

**Il ramo non era sbagliato, era incompleto.** La sua ragione è vera: un
resoconto scritto senza le ricette avrebbe metà delle misure vuota *per un
motivo che non riguarda la casa*, e resterebbe lì a dire il falso. La cura non
è toglierla — è portare le ricette **anche** alla riparazione, dalla stessa
funzione da cui le prende l'aggregazione notturna. Ricette vuote restano un
fatto vero su quella casa, e si scrivono.

Una prova nuova, con la sua mutazione **eseguita** e uccisa. Vale anche per la
fetta dopo: con gli `oggetti` fuori, quel ramo non avrebbe scritto **niente**,
e «quel giorno non è successo niente» e «quel giorno non l'abbiamo guardato»
sarebbero tornate a essere la stessa cosa.

## [3.33.0] — Il resoconto si vede (2026-09-14)

La 3.32.0 ha scritto il resoconto e l'ha messo su una rotta. Questa lo mette
**sulla pagina**: sezione 03 dell'osservatore, sullo stesso selettore di giorno
della sezione 02, così i due si guardano insieme.

**È lo stesso dato reso due volte, e lo è apposta.** Il documento markdown
(`as_document`) è pensato per stare in un prompt; la pagina è pensata per un
umano che scorre. Nessuna delle due è archiviata: tutt'e due si derivano dal
resoconto, che è l'unico originale — la ragione per cui il documento non si
scrive a mano.

### Tre scelte, e la misura che le regge

- **«Cosa non si sa» viene PRIMA delle misure.** È il terzo innesco
  dell'analista, ed è l'unica parte su cui il proprietario può fare qualcosa:
  in fondo a una tabella di numeri buoni non salterebbe all'occhio.
- **La copertura si dice solo quando NON è piena.** «su 100% del giorno»
  accanto a ogni numero è rumore su cui l'occhio smette di fermarsi, ed è
  proprio quando non è piena che deve fermarsi.
- **Un giorno vuoto lo DICE.** «Quel giorno non è successo niente» e «quel
  giorno non l'abbiamo guardato» sono due cose diverse: la prima si scrive, la
  seconda è un 404 che spiega che il resoconto si scrive la notte dopo.

### Il giorno si dice

La 03 mostra sempre **un giorno solo**, e condivide il selettore con la 02 --
che col bottone «vedi i più recenti» ne mostra molti insieme. Senza la data
scritta in cima, chi avesse appena premuto quel bottone leggerebbe dei numeri
senza sapere a quando si riferiscono, accanto a un elenco che copre altri
giorni. Uscito da una mutazione **sopravvissuta**: la prova diceva «chiede
ieri» e in realtà provava il valore di fabbrica del selettore, non il
comportamento. Riscritta sulla proprietà vera, e la resa corretta.

### Quattro difetti usciti dai cancelli e dalle mutazioni, non dalla lettura

- `describeWatchedSubject` torna un **oggetto** (`primary`/`secondary`/
  `technical`), non una stringa: concatenarlo scriveva `[object Object]` al
  posto del nome in ogni riga della cronaca. Ora la riga usa `primary` e, quando
  il nome amichevole non c'era, **dichiara** che quello è un identificatore —
  con la stessa etichetta della sezione 01.
- Il refuso `e’` al posto di `è` in due righe del cappello della sezione: preso
  dal cancello della prosa, che esiste per questo.
- E **un terzo che il cancello non poteva vedere**: `sara’` al posto di `sarà`.
  La guardia cercava la stringa `e’ `, non la CLASSE del refuso. Ora cerca una
  vocale seguita dall'apostrofo tipografico e da uno spazio o una
  punteggiatura, con l'unica eccezione dei nove troncamenti legittimi
  dell'italiano (`po’`, `mo’`, `be’`, e gli imperativi). Eseguita su tutti i
  moduli di `config/`: un solo rilievo, il refuso vero, **nessun falso
  positivo**.
- La sezione 03 era montata e **non provata**: il finto server della suite
  sollevava su `api/mind/report`, e la pagina inghiottiva l'eccezione nel ramo
  d'errore -- tutte le prove di mount restavano verdi con la sezione muta. Ora
  il finto server conosce la terza rotta, e la chiave `resoconto` è pinnata da
  una prova che cade se una delle due parti la rinomina.

Undici mutazioni dichiarate ed **eseguite**: dieci uccise, una sopravvissuta
e corretta (sopra). 417 prove JS verdi, cancelli compresi.

## [3.32.0] — Il resoconto giornaliero (2026-09-14)

**Due strati, non tre.** Il grezzo scade dopo 22 giorni; il resoconto **resta**.
Rifare un giorno costa un giorno, non tutto -- che e' la promessa da cui nasce
tutto il cervello.

### A cosa serve, perche' da li' viene la struttura

Il resoconto **non e' fatto per un umano**. Serve all'analista, e i suoi tre
inneschi guardano tutti dei numeri: *«qualcosa e' cambiato e non e' spiegato»*,
*«qualcosa e' stabile e costa»*, *«qualcosa non c'e' piu'»*. Il terzo e' quello
che ha lasciato il bilancio a zero per cinque giorni senza che nessuno se ne
accorgesse.

Quindi **le misure** -- ciascuna col suo valore, la sua unita', la sua
**copertura**, e quelle che non si sono potute calcolare **col loro perche'** --
si leggono in serie, molti giorni insieme. E **la cronaca e' un indice**:
quando, chi, cosa. Si scorre, si trova, e poi si scava -- in Home Assistant
finche' ricorda, nel nostro grezzo fino al ventiduesimo giorno.

Misurato sui 200 fatti veri della casa: un episodio intero pesa **622 byte**,
una riga d'indice **109**. Su trenta giorni sono **521 KB contro 92** -- e con
la cronaca intera l'analista puo' guardare solo il giorno che ha gia' deciso di
guardare, mentre per sapere quale dovrebbe averlo gia' guardato.

### L'indice porta un'ancora

Cio' che dopo non si recupera piu' perche' dipende da com'era la casa
**allora**: il nome che l'entita' aveva, la sua classe, gli attributi
raccolti. Home Assistant, richiesto domani, risponde con quelli di domani --
e' la lezione gia' pagata dal nome amichevole, che si salva nel grezzo invece
di risolverlo dopo. Costa 27 byte a voce, e toglie l'unico difetto
irreversibile che un indice nudo avrebbe.

### Il documento si deriva, non si scrive

Lo stesso resoconto reso in markdown costa **un terzo** del JSON (146 KB
contro 46, su trenta giorni), e le sue sezioni sono le porzioni: si consegna
`## Le misure` di trenta giorni, poi `## La cronaca` del solo giorno saltato
fuori, poi si scava. **Cosa non si sa** ha una sezione sua, perche' in fondo a
una tabella di numeri buoni non salterebbe all'occhio.

Non si archivia: si genera quando serve. Un documento salvato accanto ai dati
sarebbe una seconda copia che invecchia -- e derivandolo, migliorare il modo di
raccontare un giorno vale anche per i giorni gia' passati.

### La porta

`GET /api/mind/report?day=...` per un giorno, `&formato=documento` per la resa,
e senza `day` **le misure degli ultimi trenta giorni** -- la lettura che serve
all'analista. Un giorno mai aggregato risponde 404 e non un resoconto vuoto:
«non e' successo niente» e «non l'abbiamo guardato» sono due cose diverse.

## [3.31.2] — I rifiuti sono importanti (2026-09-13)

**Decisione del proprietario**, dopo aver visto tre dispositivi condannati per
un guasto del ponte: un rifiuto non e' uno scarto, e non deve essere
definitivo.

### Un «non capito» scade quando il registro cresce

Un dispositivo che oggi il modello non sa misurare puo' diventare misurabile
domani per una ragione che non ha niente a che vedere con lui: **il registro
delle operazioni cresce**. Il giorno in cui arriva il mattone che mancava, ogni
rifiuto deciso contro un registro piu' povero e' un giudizio da rifare, non un
verdetto.

Adesso il rifiuto porta la versione del registro contro cui e' stato preso, e
vale finche' quella versione e' quella corrente. E' anche il primo **lettore**
di `VERSIONE_REGISTRO`, che fino a oggi era un numero scritto e mai
interrogato.

### E porta cosa il modello ha detto

Prima il rifiuto diceva solo cosa non andava («l'entita' non e' fra quelle
consegnate»), e da li' non si capiva se il modello avesse inteso il dispositivo
e sbagliato un identificatore, o non avesse inteso niente. Sono due cose
diverse, e la seconda il proprietario la risolve in dieci secondi.

### La promessa «si richiede al giro dopo» adesso e' vera

Trovata dal vivo alle 21:05, dieci minuti dopo aver rilasciato la correzione
che quella promessa la scriveva: un turno finito a vuoto veniva ri-raccolto
ogni dieci minuti, sempre vuoto, e non se ne accodava mai uno nuovo. Adesso se
ne accoda uno -- **non prima di un'ora**, perche' con un ponte che sa ragionare
quella sorta una risposta vuota vuol dire che la CLI non ha risposto, e quel
giro e' costato. Il conto: a ogni passaggio sarebbero 144 turni al giorno, e il
tetto di fabbrica del piano e' 150.

## [3.31.1] — Il ponte non sapeva ragionare le ricette (2026-09-13)

**Trovato dal vivo venti minuti dopo il rilascio della 3.31.0**, e non
leggendo: alle 19:58 il giro delle ricette ha accodato il suo primo turno, e
due secondi dopo il ponte ha scritto *«nessun ramo lo ragiona piu'»* e ha
restituito una decisione vuota.

Chi produce un turno e chi lo serve sono due moduli diversi, e il secondo
**dichiara per conto suo** quali natura sa ragionare. Accodarne una che non
conosce non fallisce: produce una decisione vuota e un avviso nel log, cioe' un
guasto silenzioso che si vede solo guardando la casa girare. Il docstring
dell'osservatore lo diceva in anticipo, con queste parole esatte -- ed era
stato letto e non applicato.

### Il difetto peggiore era il secondo

Quella risposta inesistente veniva scritta nel sapere come **«non capito»** --
un'affermazione sulla comprensione di un modello che non era mai stato
interpellato. E siccome un rifiuto vale come risposta data, quel dispositivo
non sarebbe stato chiesto **mai piu'**.

«Il modello non ha capito» e «nessuno ha chiesto al modello» sono due cose, e
scriverle con la stessa parola e' il difetto che questo progetto insegue per
mestiere. Adesso una risposta vuota non si scrive affatto: non consuma il
colpo, e il giro successivo richiede. Non serve un freno -- quando il ponte
rifiuta una natura lo fa in millisecondi, senza chiamare nessun modello.

Le righe gia' scritte da quel percorso **escono con una migrazione**. Si puo'
dire con certezza che erano tutte false: quel campo e' nato con la 3.31.0 e il
suo unico scrittore era rotto dal primo minuto. Non sono dati dell'utente --
sono righe che questo programma ha scritto su se stesso, sbagliando.

### E una porta che stava per riaprirsi

Un turno di ricetta **non riceve gli strumenti**, come gia' quello
dell'osservatore. Senza quella riga la sonda avrebbe girato col catalogo della
chat, `execute` compreso -- la porta con cui HIRIS accende, spegne e chiama un
servizio -- e un turno che deve solo proporre dei conti avrebbe potuto agire
sulla casa senza che nessun si' lo autorizzasse. E' il rilievo che una review
indipendente aveva chiuso per lo scope l'11/09, e che questa fetta avrebbe
riaperto.

## [3.31.0] — L'osservatore chiede come si misura un dispositivo (2026-09-13)

**Il registro delle operazioni e il motore delle ricette c'erano, ma nessuno
scriveva ricette nuove.** Il repo ne portava una -- il bilancio dell'energia --
e basta. Misurato sulla casa vera il 13/09: il resoconto giornaliero, che e' la
fetta successiva, avrebbe avuto **~6 misure al giorno** (tutte dello stesso
inverter) contro ~28 fatti di cronaca. Tutti e tre gli inneschi dell'analista
lavorano sulle misure: gliene sarebbe arrivato il 18%.

Da questa versione l'osservatore, quando un dispositivo **pesa** e nessuno sa
ancora come si misura, **lo chiede al modello** -- mostrandogli il dispositivo
con **tutte le sue entita' insieme** e l'obiettivo della casa. Viste insieme,
le sette misure di un inverter si spiegano da sole; viste una alla volta sono
sette indovinelli.

### Una volta, non ogni giorno — e il conto dice perche'

Un dispositivo per giro, ogni dieci minuti. Trenta dispositivi che pesano sono
trenta turni del modello: chiesti insieme svuoterebbero da soli il tetto
giornaliero del piano, e da li' in poi ogni turno -- chat compresa --
passerebbe ai provider a pagamento. Uno alla volta copre trenta dispositivi in
cinque ore, e poi **smette**: una ricetta scritta non si richiede mai piu'.

**E nemmeno un rifiuto.** Se il modello non sa cosa valga la pena misurare, la
risposta si scrive com'e', col suo perche'. Senza quella riga la stessa domanda
tornerebbe ogni notte per sempre, e il proprietario non saprebbe mai che quel
dispositivo non e' stato capito.

### Si rifiuta, e non si corregge

Una ricetta che nomina un'operazione inesistente o un'entita' che non c'e' non
si aggiusta indovinando cosa intendeva chi l'ha scritta: si scarta, e il
rifiuto porta l'elenco dei problemi. E' la stessa disciplina del registro --
un costruttore che non lascia nascere la cosa sbagliata.

### La ricetta del bilancio vive finalmente nel sapere

La spec §7 promette *«come dato sarebbe correggibile senza un rilascio»*.
Finche' la ricetta del bilancio si ricomponeva a ogni giro dentro il motore,
quella frase era falsa: per cambiare quel conto serviva un rilascio,
esattamente come il 27/08/2026 quando l'autosufficienza era sbagliata. Adesso
il repo la genera dalle direzioni e la **semina** una volta; da li' in poi e'
una riga che si legge, si corregge a mano, e che il seme non tocca piu'.

E' anche cio' che impedisce all'anello nuovo di chiedere una seconda ricetta
per un dispositivo che ne ha gia' una: due ricette per lo stesso dispositivo
sarebbero due verita' libere di divergere.

### Il quarto genere del sapere

Una ricetta non ha nessun altro soggetto onesto: non e' dell'integrazione
(nomina entita' che un'altra casa non ha) e non e' di un'entita' sola (ne mette
insieme sette). Il genere `dispositivo` non contraddice la spec §8 -- quello
che §8 esclude e' una colonna `ambito`, e il genere continua a dire da solo se
una riga e' universale (`tipo`, `integrazione`) o di questa casa (`entita`,
`dispositivo`).

## [3.30.1] — La revisione dovuta, e cosa ha trovato (2026-09-13)

La revisione della fetta 4 doveva girare su Fable 5.1 e non era partita --
limite settimanale esaurito. E' girata dopo, sullo stesso codice gia'
rilasciato, e ha trovato quattro cose gravi. Nessuna e' un difetto nuovo:
sono tutte cose che erano nella 3.30.0 e che adesso non ci sono piu'.

### Il seme non poteva essere corretto a mano

L'archivio del sapere dichiara di essere fatto per essere corretto a mano. Chi
lo correggeva con una scrittura diretta **non cambiava l'autore** -- nessuno
glielo aveva detto -- e la regola «il seme tocca solo cio' che e' suo», letta
dall'autore, rimetteva il valore del repo al riavvio successivo. In silenzio.

Adesso «nessuno l'ha toccata» si legge **dal valore**: il seme ricorda cosa ha
scritto, e si ferma appena quel valore e' cambiato. E' anche la fine di un
secondo difetto: cambiare il nome dell'autore del seme non rende piu' orfane
tutte le sue righe per sempre.

E i due semi hanno una **precedenza**: il repo batte l'installazione. Senza,
vinceva chi arrivava prima -- e su una casa che aveva gia' importato «Indice
AQI» la frase piu' ricca aggiunta da un rilascio successivo non sarebbe
atterrata mai.

### Una prova che non poteva fallire, e il ramo che non distingueva niente

La correzione di ieri sull'istante di una riga nata da un attributo aveva
scritto DUE rami -- `last_updated` per l'attributo, `last_changed` per lo
stato -- e una prova per distinguerli. Ma per un cambio di stato Home
Assistant muove tutti e due insieme: quella prova costruiva un evento che HA
non manda mai, e nessuna mutazione poteva farla arrossire. Un ramo solo, piu'
semplice e uguale.

### Meta' della colonna degli attributi era ancora scritta e non letta

Il corpo di un episodio cominciava dal primo cambio di attributo SUCCESSIVO
all'accensione: la foto del momento in cui l'episodio si apre -- «alle 15:30
sta scaldando» -- non la leggeva nessuno. Adesso c'e', e la forma del campo e'
dichiarata: ogni voce e' una foto di tutti gli attributi voluti, non il delta.

### Quattro citazioni diventate false spostando i moduli

Tre commenti nominavano funzioni che nel frattempo erano traslocate, e uno
descriveva una forma del sapere che la revisione precedente aveva gia'
corretto. Sono la forma piu' pura del difetto che questo progetto insegue: una
ragione scritta accanto al codice, smentita dal file che cita.

### Un cancello nuovo, perche' e' successo tre volte

Tre volte in due giorni una rinomina fatta con un'espressione regolare ha
toccato la **prosa** dei commenti invece del solo codice: «la temperatura e'
salita» diventata «la temperatura e' rise», «il settimo totale» diventato «il
settimo total», «i 22 giorni di grezzo» diventati «i 22 giorni di
raw_attributes». Tutte e tre le volte l'ha trovata una rilettura a mano.

Adesso c'e' una prova che lo vieta: un identificatore nudo dentro una frase
italiana e' quasi sempre il residuo di una sostituzione meccanica, perche' in
questo progetto il codice citato nella prosa sta fra backtick.

## [3.30.0] — Il sapere, e le ricette (2026-09-13)

**Cio' che HIRIS ha capito della casa smette di essere codice.** Fino a questa
versione viveva sparso in tre posti: una tabella a mano dentro il lettore di
Home Assistant per le direzioni dell'energia, una nel vocabolario per il
significato delle classi, la ricetta dell'inverter dentro il motore di
aggregazione. Tre forme, nessuna provenienza, e per correggerne una serviva un
rilascio.

Adesso e' un archivio: **una riga per `(genere, soggetto, campo)`**, con **da
dove viene** e **cosa ha detto il controllo** tenuti separati. Un campo
«nostro» -- un giudizio che Home Assistant non puo' darci -- non puo' portare
una verifica, e il costruttore lo impedisce: dire «confermata» su un giudizio
nostro affermerebbe che qualcuno la' fuori ce l'ha confermato.

### Una ricetta e' un dato, e si rifiuta invece di correggerla

«Come si calcola il bilancio di questo dispositivo» e' diventato una sequenza
di passi con nomi: ogni passo nomina un'operazione del registro, puo' leggere
il risultato dei passi **precedenti** e nient'altro. Niente cicli, niente
condizioni. E' cio' che permette di leggerla tutta, provarla e **rifiutarla
prima di eseguirla** -- e il rifiuto elenca tutti i problemi insieme, non uno
per volta.

La prova storica: il 27/08 la quota di autosufficienza di questa casa era
sbagliata -- misurato **0,964 invece di 0,985**, e con piu' ciclo d'accumulo
**0,167 invece di 0,41**. Era una ricetta specifica di un'integrazione scritta
dentro il motore, e per correggerla e' servito un rilascio.

### Le 44 classi di cui HIRIS non sapeva dire niente

Misurato sulla casa vera: il repo scriveva a mano il significato di **18
classi di `sensor` su 62** e di **zero su 28** di `binary_sensor`. Le altre
non erano meno importanti: erano quelle di cui HIRIS non sapeva dire niente.

Adesso il significato arriva da dove Home Assistant lo pubblica gia', nella
lingua dell'utente, con la versione scritta accanto -- e **senza una lettura
di rete in piu'**, perche' e' lo stesso dizionario con cui il nucleo rende gli
stati. Dove il repo aveva scritto una frase vera («la potenza ISTANTANEA, non
un'energia») quella resta: il nome pubblicato non la schiaccia.

E si vede: **il dettaglio di un'entita' in `guarda` dice cosa significa la sua
classe**. Un archivio che nessuno interroga non e' conoscenza -- e' un file.

### Il riscaldamento che parte alle 15:30

**L'esempio fondativo di tutto il cervello non era rispondibile**, e la
ragione era semplice: lo stato di un termostato e' `heat` e resta `heat`.
Quello che cambia sono gli attributi -- `hvac_action` dice se sta davvero
scaldando, `current_temperature` dice dove si e' arrivati.

Il grezzo ne conservava tre, scelti a mano. Adesso conserva **quelli che il
sapere dice valgano la pena per quel tipo**, e il cambio di uno di quelli fa
nascere una riga anche quando lo stato non si muove. Gli altri -- l'icona, il
resto -- continuano a non far nascere niente: il guadagno misurato il 10/09
(6.446 righe al giorno dei soli otto termostati) resta.

### La revisione indipendente, e cosa ha trovato

La revisione dovuta su Fable 5.1 non e' partita -- limite settimanale
esaurito -- e ne e' girata una **sostitutiva su un altro modello**, dichiarata
come tale. Quella su Fable resta da fare.

Ha trovato quattro cose gravi, tutte vere, tutte chiuse:

- **L'esempio fondativo non era rispondibile lo stesso.** La riga che nasce dal
  cambio di un attributo veniva datata con `last_changed`, che per un evento di
  solo attributo **non si muove**: sarebbe nata datata a giorni prima e sarebbe
  caduta fuori dalla finestra del giorno. Cioe' il guasto che il filtro
  chiudeva, riaperto sulle stesse entita'. E la prova non poteva vederlo,
  perche' la sua fabbrica di eventi inventava un `last_changed` fresco: un
  evento che Home Assistant non manda mai.
- **La colonna degli attributi era scritta e non la leggeva nessuno**, mentre
  accanto c'era scritto il contrario. Adesso l'oggetto di un episodio porta
  cosa hanno fatto gli attributi mentre durava, ed e' quel lettore a rendere
  vera la frase.
- **Il seme non poteva correggersi.** Con un inserimento che ignora i
  conflitti, una riga sbagliata del repo sarebbe rimasta congelata per sempre
  su ogni casa gia' avviata: prima serviva un rilascio, dopo non sarebbe
  bastato nemmeno quello. Adesso il seme corregge le righe che sono **ancora
  sue**, e si ferma appena qualcun altro ci ha scritto sopra.
- **«Correggibile senza un rilascio» non era vero** per la ricetta del
  bilancio, che e' generata e non ancora scritta nel sapere. I docstring
  adesso dicono cosa questa fetta ha davvero ottenuto, e la meta' che manca e'
  a backlog con la sua forma.

Fra i rilievi medi, uno vale da solo il giro: `current_temperature` era fra gli
attributi «che valgono la pena», ed e' una grandezza **continua** -- tenerla
avrebbe riaperto il flusso di righe che il filtro aveva chiuso, in misura che
nessuno aveva contato. La domanda fondativa la risponde `hvac_action`, che
passa a `idle` **quando** la casa e' arrivata in temperatura: un cambio per
episodio, non uno per decimo di grado.

### Quello che il piano prevedeva e non e' successo

Due cose, dette qui perche' un piano disatteso in silenzio e' peggio di un
piano cambiato.

- **I tre attributi fissi non sono usciti.** `device_class` e `source_type` li
  legge l'aggregazione per decidere il genere di ogni oggetto: toglierli
  significherebbe che un rilevatore di fumo scattato torna a leggersi
  «Acceso». La spec si contraddice su questo punto, e ha ragione il paragrafo
  che descrive codice vivo.
- **Il censore dei tipi non si e' chiuso «da se'».** Cambiare la sua fonte lo
  avrebbe reso un cancello che non puo' arrossire mai, perche' avrebbe
  confrontato un insieme con se stesso. «Home Assistant lo documenta» non e'
  «qualcuno l'ha guardato», e il censore continua a chiedere la seconda cosa.

Tutte e due con la misura accanto, in
`docs/design/2026-09-12-il-sapere-e-le-ricette.md`.

## [3.29.0] — Il registro delle operazioni (2026-09-12)

**HIRIS sapeva fare conti, ma non sapeva DIRE quali sa fare.** La somma di un
periodo, una quota, la differenza fra due letture: erano funzioni private
sparse dentro `mind/facts.py`, ciascuna col suo modo di dire «non lo so» e
nessuna capace di dichiararsi. Da questa versione sono **diciotto operazioni
in un registro chiuso**, ognuna che dichiara cosa prende, cosa rende e
**quando rifiuta**.

### Un conto non torna mai un numero nudo

Ogni risultato e' **o una misura, o un rifiuto motivato**. Una misura porta con
se' il valore, l'unita' e la **copertura** — quanta parte del periodo si e'
davvero letta. Non sono tre valori accanto: senza unita' e senza copertura
l'oggetto non nasce affatto, e la prima fondamenta lo chiede alla lettera —
*«un valore senza la sua unita' e senza il suo significato non e' un oggetto:
e' un frammento»*.

Un rifiuto porta la sua ragione, sempre. «Non calcolabile» senza il perche' e'
un silenzio, non una risposta: `NotComputable("")` solleva un errore.

La copertura **arriva nel corpo del bilancio**, accanto a ogni totale: la
pagina non la mostra ancora, ma il dato c'e' e si puo' chiedere. E si propaga
componendo: l'autosufficienza di una giornata letta a meta' non si presenta
piu' come una certezza.

### Il bilancio dell'energia dice di no quando non sa abbastanza

**Cambia un comportamento in produzione, e va detto.** Una dimensione del
bilancio con poche ore conosciute veniva sommata lo stesso, e il totale aveva
la faccia di uno completo: «3,0 kWh prodotti» per una giornata di cui HIRIS
aveva visto un'ottava parte. Adesso, sotto tre quarti di copertura, la
dimensione **non compare** — la stessa regola gia' applicata a «zero ore
conosciute», estesa a «troppo poche».

La soglia e' **scelta, non misurata**, e il codice lo dichiara dove vive. La
distribuzione misurata sulla casa vera l'11/09/2026 e' netta agli estremi: 32
serie su 35 complete (24 ore su 24), una al 79%, due a zero. Non c'e' nessun
punto naturale dove tagliare fra il 79% e il 100%, quindi il numero e' una
decisione — e chiamarla misura sarebbe il difetto che questa fetta esiste per
non fare.

**Il denominatore di quella copertura e' il periodo, non il campione.** Home
Assistant *omette* le ore senza dati: contare i punti ricevuti darebbe 100% a
una giornata che ne ha consegnate tre. Le ore attese arrivano dal chiamante,
che le sa davvero — comprese le giornate da 23 e 25 ore del cambio d'ora.

### Le sette domande del proprietario sono il cancello

Il registro non si dimensiona a preventivo. Si chiude con una prova: **e'
abbastanza ricco quando le domande vere del proprietario si esprimono tutte
senza aggiungerne una**, e nessuna operazione resta orfana. Le domande sono
sue, raccolte con le sue parole
(`docs/design/2026-09-11-le-domande-del-proprietario.md`): il riscaldamento e
chi c'era in casa, la produzione mese per mese, l'irrigazione e il prato, il
comfort quando conta, le ore irrigate fra maggio e settembre, la CO2 del piano
terra, i problemi emersi.

Il cancello ha gia' lavorato in tutte e due le direzioni: due operazioni
stavano per essere cancellate come orfane e sono state salvate da due domande;
e la domanda sulle ore irrigate — cinque mesi, con ventidue giorni di memoria —
e' quella che prova che il registro sappia **dire di no** invece di consegnare
tre settimane spacciate per cinque mesi.

### Una revisione indipendente, e cosa ha trovato

Il registro e' passato per una revisione fatta da un altro modello, con il
mandato di cercare le motivazioni false e le prove che non possono fallire.
Ne sono uscite quattro correzioni che valeva la pena fare prima del rilascio:

- **«La CO2 di tutto il piano terra» rispondeva 900 ppm**, sommando 400 e 500.
  La somma di due concentrazioni non e' una concentrazione: il raggruppamento
  adesso pretende che chi chiede dica **come** si riduce un gruppo, e nessuna
  delle due risposte -- sommare o mediare -- e' quella per difetto.
- **La copertura era calcolata e buttata via**, mentre accanto al codice stava
  scritto che usciva. Adesso esce davvero.
- **Il cancello delle domande cercava una stringa nel proprio sorgente**:
  difendeva «il testo lo nomina», non «una domanda lo esegue». Adesso le
  domande si eseguono e si guarda quali operazioni hanno girato.
- **«Il registro sa dire di no» era scritto e non era vero** per il caso che
  lo motivava: i due rifiuti che la spec chiede -- l'entita' senza statistiche,
  il periodo fuori dalla memoria -- nessuna operazione li sa produrre, perche'
  tutti e due chiedono di sapere fin dove arriva l'archivio. E' a backlog col
  disegno, e il docstring adesso lo dice.

### La pulizia

`_difference` e `_share` sono **cancellate** da `mind/facts.py`, non lasciate
come seconda copia ne' come rimando: il conto vive in un posto solo. Restano
le funzioni di confine — l'arrotondamento in kWh e in percento — dove il
confine e' il loro mestiere.

Il **censimento** (`scripts/censimento.py`) guadagna due controlli eseguibili e
il modo `--cancello`, che esce diverso da zero quando una regola e' rotta
invece di limitarsi a elencare. Uno dei due cerca le implementazioni doppie di
un'operazione: cerca il nome di dominio **e** quello della funzione che la
esegue, perche' chi riscrive quel conto altrove lo chiamera' in inglese come
il resto del suo file.

### Quello che ancora non sappiamo dire

L'oggetto di energia scrive tre numeri **senza unita'**, e il corpo tace
invece di inventarne una: il grezzo non registra `unit_of_measurement`, che
pure Home Assistant dichiara per ogni entita'. Quel contatore puo' essere in
Wh, in kWh o in m3. E' a backlog, con la forma della correzione.

## [3.28.0] — La campagna corre, e il freno guarda la versione (2026-09-11)

**Due attriti visti dal vivo mentre la 3.27.1 girava**, e la domanda del
proprietario che li ha fatti emergere: *«non si poteva ciclare sul primo turno
invece di attendere dieci minuti per lotto?»*.

### La casa intera in cinque minuti invece di quaranta

HIRIS si chiede «e' ora di ripensare la casa?» ogni minuto invece che ogni
dieci. Non e' la cadenza di riconsiderazione -- quella resta misurata sulla
memoria di Home Assistant e sta sulle ore -- e' solo ogni quanto si pone la
domanda, che costa due letture del suo archivio.

Dieci minuti andavano bene finche' una riconsiderazione era un giro solo. Da
quando e' una **campagna di quattro lotti**, quel passo la faceva durare
quaranta minuti: e al primo avvio, con lo scope ancora vuoto, sono quaranta
minuti in cui HIRIS non registra niente della casa. Adesso ne bastano cinque.
Fuori da una campagna non cambia nulla -- e un'entita' installata stamattina
smette di aspettare dieci minuti per essere vista.

Ciclare tutti i lotti dentro un giro solo era l'altra strada, ed e' stata
scartata: il ponte serve un turno per volta, e terrebbe la chat in coda per
tutta la campagna invece di lasciarla passare fra un lotto e l'altro.

### Riparare qualcosa non fa piu' aspettare la riparazione

Il freno che rallenta i tentativi dopo un guasto adesso **conta solo i
fallimenti della versione in esecuzione**. Oggi e' successo il contrario:
quattro fallimenti della 3.27.0 hanno tenuto fermo l'osservatore per ottanta
minuti dopo l'aggiornamento che li riparava. Un aggiornamento e' un fatto
nuovo, e quei guasti riguardavano un altro programma.

### Una stima corretta da una misura

Cento entita' costano **15.852 token di risposta e due minuti di lavoro** --
misurato alle 18:13 del giorno stesso, sul primo turno dell'osservatore
arrivato in fondo su questa casa. Non i ~2.000 token che c'erano scritti: su
381 entita' sarebbero stati ~60.000, cioe' non un turno lento ma un muro. Il
lotto non e' prudenza: e' la condizione perche' la domanda abbia una risposta.

## [3.27.1] — La domanda si spezza, perche' la risposta non ci stava (2026-09-11)

**La 3.27.0 ha portato l'osservatore sul Piano Claude Max, e li' ha trovato un
muro.** Verificato dal vivo poche ore dopo il rilascio: chiedere in un turno
solo il giudizio su 381 entita' significa chiedere ~30.000 caratteri di
risposta, e la CLI del piano viene **uccisa dal tetto di cinque minuti** prima
di finire. Due volte di fila, alle 15:44:12 esatte -- trecento secondi netti
dopo la domanda. Nessun consumo addebitato, perche' il turno non arrivava mai
in fondo.

### Adesso l'osservatore chiede a lotti

Cento entita' per volta invece di tutte insieme: circa un minuto di lavoro
invece di piu' di cinque. **Una riconsiderazione diventa una campagna di piu'
giri** -- quattro, su questa casa, in una quarantina di minuti -- e i giri
successivi partono da soli, senza riaspettare la cadenza.

Questo e' il punto che non si vede e conta: se ogni lotto contasse come una
riconsiderazione, dopo il primo la cadenza risulterebbe soddisfatta e gli altri
tre non partirebbero mai. Si rigiudicherebbe un quarto di casa ogni volta, e la
casa intera in quattro cadenze -- **oltre i sette giorni di memoria di Home
Assistant**, cioe' oltre la garanzia che la cadenza esiste per tenere.

### Cio' che il modello non sa giudicare non resta in sospeso

La domanda dice: *«un'entita' su cui davvero non sai decidere: omettila»*. Con
i lotti quell'omissione diventa visibile, e se restasse muta la campagna non
finirebbe mai -- l'osservatore richiederebbe al piano ogni dieci minuti, per
sempre. Adesso si annota per quello che e': **guardata, e non giudicata**.
Resta fuori, con la ragione scritta accanto, e la rimetti dentro dalla pagina
con un gesto.

### Sotto il cofano

- Il lotto viaggia nella sveglia del turno: chi raccoglie la risposta minuti
  dopo sa di che cosa era stata fatta la domanda, e puo' accorgersi di cosa
  manca.
- La riconsiderazione porta l'istante in cui la campagna e' **cominciata**, non
  quello in cui il primo lotto e' tornato: col secondo, i giudizi appena
  scritti risulterebbero «da rifare» e la campagna girerebbe sul primo lotto
  per sempre.

## [3.27.0] — L'osservatore chiede a chi risponde davvero (2026-09-11)

**Su questa casa HIRIS ha smesso di osservare per quaranta minuti, e nessuna
pagina lo diceva.** E' successo stamattina, alla prima verifica dal vivo della
3.26.0: l'osservatore provava a ripensare la casa ogni dieci minuti e falliva
ogni volta, perche' chiedeva a un modello a consumo mentre l'unico fornitore
che su questa casa risponde — il **Piano Claude Max** — gli era irraggiungibile.
Nel frattempo, siccome cio' che HIRIS registra e' esattamente cio' che
l'osservatore ha deciso di guardare, **non veniva registrata una riga.** E la
pagina dell'osservatore diceva soltanto: *«Non e' mai stata fatta»* — vero alla
lettera, falso come racconto.

### L'osservatore usa il piano che paghi

Adesso l'osservatore si fa la **stessa domanda** che si fanno la chat e le
promesse — *«chi risponde a questo turno?»* — e la fa alla stessa funzione. Se
il piano e' acceso e puo' rispondere, il turno va li'; altrimenti scende alla
catena dei provider a consumo, com'e' sempre stato.

Non e' una funzione nuova: e' una regola che il prodotto si era gia' dato il 22
agosto, quando lo stesso difetto era stato trovato sulle promesse. Allora era
stato scritto che *«una terza porta che nascesse domani non potrebbe
inventarsene una terza senza accorgersene»*. La terza porta e' nata il 10
settembre — l'osservatore — e se n'era inventata una.

**Un turno del piano non risponde subito**: la domanda parte, e la risposta
viene raccolta al giro successivo. Nel frattempo HIRIS non ne accoda un
secondo.

### «Sta funzionando?» e' una domanda che adesso ha una risposta

La pagina dell'osservatore guadagna una sesta parte, **I tentativi**: gli ultimi
giri, riusciti o no, dal piu' recente. In una riga dice quale dei quattro casi
sia — nessuno ci ha mai provato, sta aspettando una risposta, l'ultimo e'
riuscito, oppure **sta fallendo da quaranta minuti** — e in quest'ultimo caso
l'elenco si apre da solo, perche' un guasto in corso non si va a cercare.

E' l'altra meta' della riparazione, e vale piu' della prima: la prima toglie
*questo* guasto, la seconda fa in modo che il prossimo si veda il giorno stesso.
Un tentativo fallito **non** conta come una riconsiderazione, quindi non fa
scadere la cadenza come se la casa fosse stata ripensata davvero.

### Un osservatore che fallisce non ti svuota il piano

Se il modello non risponde, HIRIS **non riprova ogni dieci minuti per sempre**:
aspetta, e l'attesa raddoppia a ogni fallimento di fila fino a un tetto di sei
ore. Senza questo freno un guasto stabile avrebbe accodato fino a 144 turni al
giorno, esaurendo da solo il tetto giornaliero del piano — e da li' in poi
anche la chat sarebbe passata ai provider a pagamento, in silenzio.

E quando un turno passa davvero dal forfait al consumo, **HIRIS lo dice**:
finisce nel log e accanto al tentativo, dove lo leggi. Era gia' la regola per
la chat; adesso vale anche qui.

### Sotto il cofano

- La coda del ragionamento serve una **terza specie** di turno (`scope`),
  accanto a `chat` e `promessa`. Lo stesso macchinario, un contenuto diverso.
- Il turno dell'osservatore **non riceve gli strumenti**: sulla catena non li
  ha mai avuti, e sul ponte li stava per ricevere tutti — `execute` compreso,
  cioe' la porta con cui HIRIS accende e spegne. Un osservatore che deve solo
  giudicare non tocca la casa.
- Il turno porta il **proprio contratto di risposta**: l'istruzione che il
  ponte aggiunge a ogni chat vieta il JSON, e l'osservatore chiede esattamente
  un array JSON.
- L'archivio dell'osservatore ha una tabella nuova per i tentativi: si aggiunge
  da sola sugli archivi che esistono gia', senza toccare cio' che c'e' dentro.
- La misura della memoria di Home Assistant si paga quando la domanda parte e
  viaggia insieme al turno fino alla risposta: non si rimisura e non si perde.
- Un turno scaduto senza risposta lascia scritto che e' scaduto, invece di
  restare «in attesa» per sempre.
- Verificato dal vivo: la CLI del ponte nel container e' la **2.1.268**.

## [3.26.0] — HIRIS decide cosa guardare, e lo dice (2026-09-11)

**Fino a ieri HIRIS guardava le cose per categoria.** Dentro c'era un elenco
scritto a mano — i termostati, le persone, le serrature, i contatori — uguale
per ogni casa, deciso una volta e mai piu' rivisto: se la tua casa aveva
qualcosa che quell'elenco non prevedeva, non veniva osservato, e nessuno te lo
diceva.

**Adesso HIRIS guarda la tua casa con il tuo obiettivo davanti e decide da se'
cosa pesa** — entita' per entita', con il *perche'* scritto accanto. E c'e' una
pagina dove lo leggi: cosa guarda, perche', da quando, cosa ha lasciato fuori e
per quale ragione.

### L'obiettivo e' l'unica manopola, ed e' datato

Il testo dell'obiettivo — di fabbrica *«ottimizzare la casa e renderla
confortevole»* — e' la domanda rispetto a cui HIRIS decide tutto il resto. Se
lo cambi, HIRIS **conserva anche quello di prima con la sua data**: chi legge
trenta giorni di misure deve sapere che al ventesimo la domanda e' cambiata, o
legge una tendenza dove c'e' un cambio di domanda. E quando lo cambi, HIRIS
ripensa l'intera casa senza aspettare.

### Ogni decisione porta chi l'ha presa

Osservatore, analista o tu. Serve perche' **per togliere qualcosa
dall'osservazione servono due attori**: l'osservatore puo' escludere, ma
l'analista — che decide dopo aver letto i resoconti, cioe' sapendo come la casa
si e' comportata davvero — puo' far rientrare. Chi sa di piu' non viene
scavalcato da chi sa di meno, o la casa oscillerebbe per sempre senza che
nessuno lo veda. Tu resti sopra tutti e due.

### HIRIS ripensa la casa piu' spesso di quanto Home Assistant ricordi

Se HIRIS scarta qualcosa e poi si ricrede, quei dati sono recuperabili solo
finche' Home Assistant li ha ancora. Quindi la cadenza con cui ci ripensa sta
**sotto** quella finestra — e la finestra non e' un numero scritto nel codice:
**si misura**, chiedendolo a Home Assistant. Su questa casa sono **7 giorni**,
e la cadenza che ne esce e' **ogni 84 ore**. Se cambi la configurazione del
*recorder*, la cadenza si adegua da sola.

HIRIS ripensa la casa anche quando **compare qualcosa di nuovo**: una
lampadina installata stamattina non aspetta giovedi'.

### La pagina dice anche quanto costa

Accanto a cosa guarda e perche', la pagina dell'osservatore mostra **quante
righe scrive al giorno**. E' la contropartita onesta di ogni esclusione: si
guarda meno, e quello e' quanto costa cio' che si guarda. Fino a ieri quel
numero non usciva da nessuna porta.

### Sotto il cofano

- `mind/baseline.py` — il «pavimento», il vecchio filtro per categoria — e'
  stato **cancellato**. Con lui la pagina non raggruppa piu' per categoria:
  raggruppa per chi ha deciso.
- Le entita' **di servizio e nascoste** non entrano nel giudizio (sono 452 su
  questa casa, e valevano 15.000 token a ogni giro): e' la stessa legge che
  HIRIS applica gia' quando ti descrive la casa in chat.
- Tredicesimo lavoro periodico: l'anello dell'osservatore, ogni dieci minuti.
  Dieci minuti non e' la cadenza — e' ogni quanto HIRIS *si chiede* se sia ora,
  e la domanda costa due letture del suo archivio.

## [3.25.0] — Il comportamento dal vivo, e `casa.db` sparisce (2026-09-10)

**HIRIS leggeva le automazioni da due file, e lo dichiarava come un limite
proprio**: *«le automazioni scritte a mano non stanno in `automations.yaml` —
vivono nei pacchetti o in cartelle incluse — e di quelle HIRIS conosce il nome e
non il corpo»*. Da questa versione il corpo lo chiede a Home Assistant, che lo
restituisce **qualunque sia la sua origine**. Misurato su questa casa: venti
automazioni e script, letti in **66 millisecondi**.

Con quella lettura se ne va l'ultima ragione per cui esisteva `casa.db`: **non
c'e' piu' nessuna copia della casa su disco.** Restano in memoria l'anagrafe, il
comportamento e le plance — che si rileggono da Home Assistant quando serve — e
sopravvive un file solo, il sistema di riferimento (fuso, valuta, lingua): non e'
la copia di un fatto di Home Assistant, e' la cornice in cui e' scritto
l'archivio delle osservazioni.

### I segreti non escono in chiaro

Il lettore di file non risolveva `!secret`: al suo posto scriveva un segnaposto.
Home Assistant invece lo risolve, e il valore vero sarebbe arrivato fino
all'archivio e al contesto del modello. Adesso lo oscura HIRIS, **al confine**,
con lo stesso segnaposto di prima — e sa quali valori siano segreti perche' lo
legge da `secrets.yaml`, dove l'hai dichiarato tu, invece di indovinarlo dai nomi
delle chiavi. Se quel file non si legge, i corpi **non si archiviano** e HIRIS
lo dice.

### L'add-on non puo' piu' scrivere nella configurazione di Home Assistant

Aveva quel permesso e non lo usava: le automazioni le scrive attraverso l'API di
Home Assistant, mai toccando i file. Ora la cartella e' montata in **sola
lettura**, e serve per un file soltanto — `secrets.yaml`.

### Added
- **«Albero della casa» mostra il `translation_key`**, cioe' cio' che ogni
  integrazione dichiara di se': `energy_generating_today`, `battery_soc`,
  `carbon_monoxide`. E' il campo su cui si regge lo sprint -- e' quello che
  permette di capire che «Potenza autoconsumata» e' la produzione fotovoltaica
  e non il consumo di una presa -- e fino a ieri l'anagrafe lo buttava via. Su
  questa casa ce l'hanno **526 delle 804 entita' visibili**; dove non c'e', la
  riga non compare affatto.

### Changed
- «Di quale automazione non conosco il corpo» prende il posto di «quale file non
  ho letto»: piu' preciso, e alla fonte giusta. Con il file se ne vanno i tre
  valori di `origine` e le tre ragioni dei file non letti.
- Un archivio rotto non toglie piu' la casa alla chat ne' al riassunto: non
  dipendono piu' da un file che si puo' rompere.

### Removed
- `casa.db`, `home_space/store.py` e il lettore YAML dei file di configurazione.
  Il vecchio `casa.db` resta sul disco delle installazioni esistenti: nessuno lo
  legge piu', e si puo' cancellare a mano.

### Cosa si perde, dichiarato
- Un'automazione **scritta ma rotta**, che Home Assistant non ha caricato, prima
  compariva come «scritta, non caricata». Adesso no: HIRIS conosce cio' che Home
  Assistant ha caricato davvero, e quel guasto lo segnala Home Assistant per
  conto suo.

## [3.24.1] — Il bilancio nasce davvero (2026-09-10)

**La 3.24.0 ha riparato meta' di cio' che prometteva, e si e' visto solo eseguendola.** Gli otto
termostati hanno ricominciato a produrre fatti — otto oggetti al giorno, dove prima erano zero —
ma il bilancio dell'energia era ancora assente.

La riparazione che gira all'avvio leggeva l'anagrafe **prima** che HIRIS l'avesse letta da Home
Assistant. Finche' la casa era replicata su disco non si vedeva: c'era la copia di ieri. Da
quando si legge dal vivo, quella riparazione partiva da una casa vuota, non trovava una sola
entita' di classe `energy`, e riscriveva i due giorni piu' recenti **senza** bilancio — sopra
quelli buoni costruiti la notte.

Adesso l'anagrafe si legge per prima, e la prova che sorvegliava quell'ordine non si accontenta
piu' di vedere che l'archivio esista: controlla che sia stato **letto**.

### Fixed
- Il bilancio dell'energia, che nasceva di notte e veniva cancellato al riavvio successivo.

### Changed
- La CLI del ponte sale a 2.1.267.

## [3.24.0] — La casa non e' piu' una copia (2026-09-10)

**HIRIS teneva una copia dell'anagrafe di Home Assistant, e la copia era piu' povera
dell'originale.** Buttava via cio' che ogni integrazione dichiara di se', e soprattutto non poteva
tenere la classe di un'entita' — il campo che dice se un sensore misura energia, temperatura o una
percentuale di batteria. Non per un difetto: `config/entity_registry/list` quel campo **non lo
manda affatto**. Misurato su questa casa: assente su 1.227 righe su 1.227, e `classe` nulla su
**1.229 entita' su 1.229**.

Da questa versione la casa **si legge dal vivo**, tutta intera, in una raffica sola.

### Il bilancio dell'energia esisteva e non nasceva mai

La fetta del 27/08 era stata costruita per unire i frammenti dell'inverter in **un oggetto solo**,
con i sette totali del giorno. In produzione non ne ha prodotto **nemmeno uno**: cinque giorni su
cinque a zero, e nessuna riga di log, perche' «nessun dispositivo da riassumere» e «non ho trovato
la classe di nessuno» erano diventati la stessa risposta silenziosa. La causa e' quella colonna
sempre vuota. Adesso la classe arriva da dove vive davvero — lo stato — e il bilancio nasce.

### Otto termostati, 6.446 righe al giorno, zero fatti

Home Assistant emette un evento anche quando cambia **solo un attributo**, e HIRIS lo scriveva come
se fosse un cambio di stato: **6.503 righe al giorno su 29.227** che non dicevano niente. Peggio:
quelle righe nascevano **datate al giorno dell'ultimo cambio vero**, quindi finivano fuori dalla
finestra del giorno in cui erano state scritte, e nessuno le leggeva mai.

E c'era il rovescio: un termostato acceso da quattro giorni **non compariva da nessuna parte**,
perche' cio' che dura non ha cambi da raccontare dentro il giorno. Ora l'aggregazione chiede
all'archivio in che stato era la casa a mezzanotte, e un fatto che dura e' un fatto di ogni giorno
in cui dura — con la sua data d'inizio vera, non con la mezzanotte.

### Changed
- L'anagrafe (piani, aree, dispositivi, entita', etichette, categorie, integrazioni) si legge da
  Home Assistant a ogni ricostruzione invece di essere replicata su disco. Porta ora anche
  `translation_key`, `unique_id`, `original_name` e il nome che l'utente ha dato a un dispositivo.
- Con Home Assistant irraggiungibile **al primo avvio**, HIRIS non risponde piu' sulla struttura
  della casa: prima leggeva l'ultima copia buona. E' una scelta dichiarata — con HA giu' non puo'
  comunque ne' guardare ne' agire — e «non l'ho ancora letta» resta distinguibile da «non ha aree».
- Il fuso e il sistema di riferimento restano su disco: non sono una copia di un fatto di HA, sono
  la cornice in cui e' scritto l'archivio delle osservazioni.

### Removed
- Le sette tabelle della copia dei registri escono da `casa.db`, e una migrazione le cancella dagli
  archivi gia' installati.

### Fixed
- Il bilancio dell'energia, che non nasceva mai.
- Gli oggetti di funzionamento, assenti in ogni giorno senza un cambio di stato.
- Il ramo che deduce l'unita' di misura da un'area, inerte per la stessa ragione del bilancio.

## [3.23.2] — Ventuno difformità, chiuse (2026-09-09)

**Un'analisi dell'intera codebase contro le regole del progetto ha trovato ventuno punti in cui
HIRIS non le rispettava. Dieci pesavano, undici erano piccole. Il proprietario ha detto che vanno
chiuse tutte, e questa versione le chiude.**

Nessuna funzione nuova. Sono tutte cose che HIRIS **affermava** e che non erano vere.

### Le cinque che si vedevano già

**Una promessa che nasceva verificata e moriva rifiutata.** Quando HIRIS si impegnava a mandarti
una notifica, controllava soltanto che il servizio esistesse. Alla scadenza, la verifica vera
chiedeva anche un destinatario — e per uno dei servizi di questa casa quel destinatario serve.
Risultato: la promessa nasceva «verificata», e alle 17:00 leggevi che la notifica non era partita.
**Dopo** l'appuntamento. Adesso la domanda alla nascita è la stessa della scadenza.

**Consumi diceva «sonnet», i conti dicevano «haiku».** Quando un turno usa più di un modello, HIRIS
attribuiva tutto al primo dell'elenco. Su 111 turni ne aveva attribuiti 110 al modello sbagliato.
Adesso ogni modello porta i suoi.

**La stessa cosa aveva due nomi.** Il riassunto diceva «Soggiorno: `switch.smart_wi_fi_plug_2`»
mentre ogni altra pagina diceva «Fuoco e tv»: **82 entità** di questa casa hanno un nome che il
riassunto non riceveva. Adesso lo riceve.

**Un consiglio che dissentiva da sé.** Chiedendo di costruire qualcosa, l'anteprima poteva dire
«hai chiesto *un'automazione*, e secondo me qui serve un'automazione; dimmi tu». Succedeva perché
il campo «cosa hai chiesto» è testo libero e veniva confrontato parola per parola con tre etichette.
**È già successo, su una costruzione approvata.**

**Uno zero che affermava.** La pagina dei consumi mostrava «0,00 misurato» quando il costo non è
noto perché è compreso nell'abbonamento. E il totale «da sempre» dichiarava una cifra precisa e
completa **tenendo fuori dalla somma 111 turni**. Un costo non noto non è zero.

### Le cinque che aspettavano il giorno giusto

**Un'entità cancellata in Home Assistant non spariva da HIRIS** fino al riavvio: restava
comandabile, e HIRIS riferiva l'esito di un comando su una cosa che non c'era.

**Il riassunto contava come «escluso» un cartello che diceva che non c'era niente.** La prima notte
con tutte le luci spente avresti letto «1 elemento notevole non incluso» senza che ne esistesse
nessuno.

**I token risparmiati dalla cache di OpenAI** venivano letti da un campo che in quella libreria non
esiste: uscivano sempre zero, e l'input già pagato veniva conteggiato a prezzo pieno.

**L'etichetta che dice «questo l'ho creato io»** finiva su un identificatore **supposto** invece che
letto: bastava un nome già usato perché l'oggetto nato restasse senza firma — e la firma è l'unico
posto in cui quella paternità viveva.

**«Oggi» era calcolato a Greenwich** mentre i conti sono tenuti nel fuso di casa: fra mezzanotte e
le due, il giorno corrente spariva dal grafico.

### E undici piccole, che sono la stessa malattia

Quasi tutte erano **frasi scritte accanto al codice, vere quando furono scritte e non più**: un
commento che dichiarava un unico lettore quando ne erano due, uno che diceva «nessuno l'ha ancora
misurato» quando il dato c'era da settimane, uno che dichiarava di non essere codice morto mentre
lo era diventato.

Nessun controllo automatico le vede, perché **le prove verificano il codice e nessuno verifica le
ragioni** — e questo prodotto ne scrive tantissime, che poi qualcuno legge per costruirci sopra.

### Quello che si è imparato, e resta

Dieci delle prove che avrebbero dovuto vedere questi difetti **non potevano fallire**: erano scritte
guardando il nostro codice invece del fornitore. Una provava la cancellazione di un'entità su un
elenco vuoto; un'altra costruiva la risposta di OpenAI nella forma che il codice si aspettava, non
in quella che OpenAI usa davvero.

Ora sono scritte sulla forma vera, misurata sulla casa e sulle librerie installate — e dove sono
state riscritte, accanto c'è scritto **perché la vecchia non poteva fallire**.

## [3.23.1] — HIRIS si accorge da solo di quello che non sa (2026-09-08)

**La 3.23.0 aveva insegnato a HIRIS cosa sanno fare le tue cose. Questa gli insegna due cose in
più: a dirtelo prima che tu chieda, e ad accorgersi da solo quando Home Assistant aggiunge
qualcosa che nessuno ha ancora classificato.**

### Il modello sa di poter chiedere

Prima, HIRIS sapeva rispondere sull'Alberello — ma solo se il modello pensava di guardarlo. Il
riassunto che riceve a ogni messaggio non diceva niente delle capacità della casa, quindi sapeva
rispondere ma **non sapeva di poter chiedere**.

Adesso quel riassunto porta una riga su cosa si può chiedere alle cose di casa. Costa 671
caratteri, e per farli stare **il tetto del riassunto è salito da 6.000 a 6.800**: non è un
dettaglio, perché a 6.000 quella riga avrebbe cacciato fuori «Notevole adesso» per intero e sette
voci di comportamento su venti. Adesso **«Notevole adesso» ha due righe in più di prima**, e il
comportamento ci sta tutto.

### Le parole sono quelle di Home Assistant, non più le nostre

Quattro tabelle di traduzione scritte a mano sono state **cancellate**. Traducevano ciò che ormai
HIRIS scarica già tradotto — e lo traducevano peggio: una di quelle rendeva `open` allo stesso modo
su una serratura e su una tapparella, cosa che Home Assistant non fa.

Si vede, e va guardato: le parole ora arrivano **maiuscole** («Acceso», «Aperto», «Bagnato»),
perché sono quelle che pubblica Home Assistant nella lingua della casa. E il termostato adesso
distingue *come l'hai impostato* da *cosa sta facendo* — «impostato su Riscaldamento, azione in
corso: Inattivo» — perché in italiano Home Assistant rende `heat` e `heating` con la stessa parola,
e senza nominare l'attributo quella distinzione sparirebbe.

**Con una regola che non si piega**: se le traduzioni non si sono potute leggere, HIRIS **lo dice**.
Non mostra un vuoto, e non ricade su una parola inventata. Una tabella scritta a mano non fallisce
mai; la rete sì, e chi legge deve sapere quale dei due casi ha davanti.

### Il controllo che si accorge da solo

C'è ora un controllo che confronta ciò che Home Assistant pubblica con ciò che HIRIS dichiara di
conoscere, e **nomina la differenza**. Non decide: obbliga a decidere.

Girando per la prima volta ha nominato **181 voci**, e ne ha già trovate di vere — cinque stati di
un boiler che avrebbero aperto un episodio senza mai chiuderlo, tre di una serratura nella stessa
condizione, e una voce che descriveva una classe di sensore che in Home Assistant non esiste.

**Sei sono state decise** e sono dentro. **Centoquindici restano aperte, nominate**: sono classi di
sensori e di numeri su cui la domanda — *«questa serve a capire la casa?»* — è una scelta, non un
calcolo. Restano visibili finché qualcuno non risponde, che è esattamente il loro mestiere.

### E una sirena che tornava a essere un elettrodomestico

Dichiarare che le sirene si accendono e si spengono aveva un effetto che nessuno cercava: **una
sirena che suona** smetteva di essere un fatto di sicurezza e diventava un fatto di funzionamento,
perché il codice si chiedeva prima «si accende?» e poi «riguarda la sicurezza?». La regola giusta
era già scritta accanto, ed era il codice a smentirla.

## [3.23.0] — HIRIS sa cosa sanno fare le tue cose (2026-09-08)

**Fino a ieri HIRIS sapeva che l'Alberello è una luce e che è spento. Non sapeva che si attenua,
che fa colore, che arriva a 9000 K e che conosce tre effetti — perché quelle righe, che Home
Assistant pubblica, venivano buttate prima di arrivare a chiunque.**

### Tutto quello che Home Assistant espone, adesso HIRIS lo eredita

C'era una lista scritta a mano che decideva quali attributi conservare: **nove domini su trenta**,
e per quei nove i soli **valori del momento**. Tutto il resto spariva.

Ora non sparisce niente. Ogni attributo che Home Assistant espone finisce in uno di questi posti,
e **nessuno in silenzio**:

- il **campo di manovra** — cosa quella cosa sa fare, e fin dove;
- i **valori** — com'è adesso;
- i **non interpretati** — quelli di cui nessuna fonte pubblica dichiara il significato, che escono
  lo stesso, marcati come tali: «non so cosa sia» non è «non esiste», e non è un invito a
  indovinare;
- i **trattenuti** — i token di accesso e gli indirizzi con dentro una chiave, che HIRIS eredita e
  può usare ma non scrive nel testo di una conversazione, perché quella si salva su disco e ci
  resta. Il fatto è dichiarato: si vede che qualcosa è stato trattenuto, e perché.

**Misurato sulla casa vera: zero attributi persi su 837 entità, e le entità che sanno dire
qualcosa passano da 51 a 556.**

Adesso l'Alberello dice di sé che fa colore fra 1500 e 9000 K e conosce tre effetti; il termostato
della camera dice che va da 5 a 40 gradi a passi di mezzo grado, e che sa anche raffrescare.

### E il modello può usarlo

Prima, per sapere se una luce accettasse un colore, il modello poteva solo provarci. Adesso, quando
guarda un'entità, vede **cosa le si può chiedere**: i parametri di ogni comando, coi loro limiti e
la ragione per cui si applicano — o non si applicano — proprio a lei.

Con una conseguenza che si vede subito su questa casa, dove **quaranta luci su cinquanta sono
soltanto accendi-spegni**: chiedere il colore a una di quelle quaranta adesso riceve un **no
motivato da HIRIS**, che nomina cosa quella luce dichiara davvero, invece di un errore tecnico di
Home Assistant dopo aver provato.

E i limiti che valgono sono **quelli della tua lampadina**, non quelli del cursore generico: HA
mostrerebbe un cursore fermo a 6500 K, ma l'Alberello arriva a 9000, e HIRIS lo lascia arrivare.

### Il vocabolario dei tipi

Sotto tutto questo c'è una cosa che non si vede e che regge il resto. Ciò che HIRIS sapeva delle
**tipologie di cose** di Home Assistant — quali esistono, cosa sanno fare, quali si accendono e si
spengono — viveva in **ventuno elenchi scritti a mano**, sparsi in sette moduli, che non si
parlavano fra loro: `light` era scritto in due e mancava nel terzo.

Adesso c'è **una casa sola**, con una riga per tipo, e ogni informazione dichiara **da dove viene**:
letta da questa casa adesso, importata dal codice di Home Assistant con la versione da cui viene,
oppure un giudizio nostro. Così un giudizio nostro non si può più leggere come un fatto di Home
Assistant.

**Il trasloco non ha cambiato una virgola di comportamento**, ed è stato dimostrato invece che
sperato: 114.319 risposte confrontate prima e dopo, zero differenze.

### Cosa non è ancora finito, e vale la pena saperlo

Il modello sa rispondere sull'Alberello, ma **non sa ancora di poterlo chiedere**: il riassunto che
riceve a ogni messaggio non porta ancora le capacità della casa. E restano da fare il controllo che
si accorge da solo quando Home Assistant aggiunge qualcosa che nessuno ha classificato, e la
cancellazione di quattro tabelle che traducono a mano ciò che ormai scarichiamo già tradotto.

## [3.22.3] — Misurare prima di correggere (2026-09-07)

**Sette rilievi di usabilità da chiudere. Due sono caduti misurandoli — e la stessa misura ha
trovato duecentocinque entità che sparivano da una pagina fatta apposta per non far sparire
niente.**

### L'Osservatore chiama le cose come le chiami tu

Le righe di «Cosa è successo» portavano l'`entity_id` grezzo e lo stato in inglese — `not_home`,
`heat`, `triggered`. Adesso portano il nome amichevole e lo stato in italiano, e le due cose
seguono strade **opposte** per una ragione precisa:

**Il nome si salva quando il fatto accade.** Un'entità può sparire dalla casa, e con lei il suo
nome: un episodio di sei mesi fa su un dispositivo sostituito non avrebbe più niente da
risolvere, e tornerebbe all'identificativo grezzo. Il difetto ricrescerebbe da solo, un pezzo
alla volta, senza che nessuno se ne accorga.

**Lo stato si traduce quando lo leggi.** Perché la traduzione **migliora**: una parola che oggi
Home Assistant non traduce domani la traduce, e renderla al momento della lettura fa arrivare
quel miglioramento anche alle righe vecchie. E la lingua è una tua preferenza, non una nostra
decisione: congelarla vorrebbe dire congelare anche quella.

Le traduzioni non ce le siamo inventate: **le pubblica Home Assistant**, e adesso HIRIS gliele
chiede. Quando una traduzione non c'è, si legge la parola originale — e quando HIRIS **non ha
potuto chiedere** le traduzioni, lo dice: sono due silenzi diversi, e confonderli sarebbe stato
il solito difetto di dire due cose con una parola sola.

Quando un nome non c'è, la riga mostra l'identificativo **dichiarando che è un identificativo**.
Non lo inventa, e non tace la riga.

### Duecentocinque entità che non c'erano

Nessuno le cercava. Sono uscite misurando la lunghezza dell'Albero: Home Assistant ne dichiara
1223, l'Albero ne mostrava **1018**.

Le entità disabilitate e le nascoste **senza area** non finivano da nessuna parte. Dentro le aree
vere erano raggiungibili a parte — fuori dai conteggi, ma raggiungibili; fuori dalle aree
sparivano. La prova che ha chiuso il caso: il gruppo «Senza area» portava 376 entità attive e
**zero** disabilitate, e quello zero non era una misura della casa — era la forma del codice.

Adesso ogni entità che entra esce, contata una volta sola, e c'è una prova di conservazione che
arrossisce da sola la prossima volta che qualcuno aggiunge uno smistamento e dimentica un ramo.

### Modelli diceva «non l'hai ancora usato» a chi lo usava tutti i giorni

La pagina Modelli negava l'abbonamento; la pagina Consumi, nello stesso momento, ne contava 105
turni con l'ultimo **quel giorno stesso**. Una delle due mentiva, ed era Modelli.

Il ponte non passa dal punto in cui gli altri quattro fornitori registrano il proprio esito:
**nessuna riga, in tutto il prodotto, scriveva mai un successo per l'abbonamento.** Adesso ogni
strada del ponte lascia una traccia dell'esito che ha avuto davvero — la chat riuscita, la chat
fallita, la promessa mantenuta, la promessa scaduta.

E la frase è cambiata per **tutti e cinque** i fornitori, non solo per il ponte: diceva un fatto
sul mondo («non l'hai ancora usato») partendo da un'assenza di osservazione. Adesso dice ciò che
sa — «nessuna osservazione da quando l'add-on è partito».

### Le pagine hanno un titolo, e la Memoria non si contraddice più

In tutto il pannello non esisteva **un solo** `h1`: i titoli c'erano, ma nessuno era marcato come
titolo, e chi naviga con uno screen reader non aveva nessuna struttura su cui saltare.

La Memoria scriveva «Nessuna struttura riconosciuta» e subito sotto mostrava le ancore e le
condizioni che aveva riconosciuto: una parola sola per due insiemi diversi.

E tre parole nostre hanno smesso di uscire sullo schermo: «nucleo» è diventato «cosa vede il
modello a ogni turno», «Forza» è «Natura», «Grandezza» è «Cosa misura».

### Quello che non era rotto

Due dei sette rilievi sono caduti misurandoli, e vale la pena dirlo.

**L'Albero non nasce lungo**: all'apertura è alto 1.784 px, non i 35.576 misurati — quel numero
era lo stato in cui era stato messo aprendo le aree grandi. **E tre delle otto «parole nostre»
non erano sullo schermo**: due erano già tradotte, una non compare in nessun testo.

Un rilievo che si dissolve misurandolo vale quanto uno che si conferma: evita di correggere
qualcosa che non è rotto.

## [3.22.2] — Le parole della porta d'ingresso (2026-09-07)

**Un collaudo di usabilità sull'interfaccia vera, sulla casa vera, a tre larghezze — e le
quattro correzioni che costavano poco e si vedevano subito.**

### Le pastiglie erano le nostre domande, non le sue

Sotto «come posso aiutarti?» c'erano «Stato casa» e «Temperatura camere»: due cose che HIRIS
sa fare bene. Ma la stessa mattina del collaudo il proprietario aveva scritto, di suo,
*«Quali sono i miei prossimi appuntamenti?»*, *«Quante luci ho in casa e quante sono accese
adesso?»*, *«Cosa non va in casa in questo momento?»* — **nessuna delle tre era una
pastiglia**. Adesso lo sono: «Cosa non va in casa?» apre la sezione che il nucleo già scrive,
«Cosa ho in agenda?» i calendari che questa versione ha imparato a leggere. Le altre due
restano, perché mappavano già su cose vere.

E c'era un buco più semplice: la pagina di partenza faceva una **domanda** e non diceva
niente di sé. Un rigo lo chiude — «leggo lo stato della casa, i calendari e le automazioni;
accendo e spengo quello che mi chiedi; ricordo ciò che mi racconti» — scritto controllando
riga per riga il catalogo degli strumenti veri, per non promettere niente che HIRIS non sappia
mantenere.

### «chiuso · stato: aperto», a tre centimetri di distanza

Un episodio di guasto **finito** si annunciava così. Le due parole non si contraddicevano
davvero — «chiuso» è l'episodio, «aperto» è la condizione con cui era nato, e per costruzione
resta quella anche a episodio chiuso — ma chi legge non ha modo di saperlo, e vede una riga che
si smentisce da sola. La parola ripetuta esce; gli altri stati (`setup_retry`, `ERROR`) restano,
perché quelli dicono qualcosa in più.

### Un modo per uscire dal modulo «Correggi»

Nella Memoria si chiudeva solo ripremendo lo stesso bottone che l'aveva aperto: una via d'uscita
che bisognava indovinare. Ora c'è «Annulla», accanto a «Salva correzione».

### Il rilievo che non c'era

Il collaudo dichiarava invisibile il fuoco da tastiera sui campi del pannello. **Non è vero**:
misurato con un browser vero, bordo e alone si accendono a fuoco, in entrambi i temi, anche
premendo Tab. Nessuna riga di CSS è stata toccata — resta solo una prova manuale nel foglio di
collaudo, con dichiarato il motivo per cui gli strumenti automatici del progetto non possono
verificarla.

### Sotto il cofano

La CLI del ponte sale da **2.1.260 a 2.1.263** — il salto che il cancello aveva segnalato
durante il rilascio della 3.22.0 e che era stato tenuto fuori da quel pacchetto per non spedire
una dipendenza non provata sotto il changelog di qualcun altro. E la 2.1.260 **è stata letta
dentro il container** il 07/09 (`ponte.cli`), quindi il ripiego, se servisse, è una versione
provata e non una speranza.

Sette rilievi più pesanti — i nomi grezzi nell'Osservatore, la lunghezza dell'Albero su schermo
stretto, la contraddizione fra Modelli e Consumi, le parole nostre invece che le sue, i titoli
mancanti, la Memoria che nega ciò che mostra, gli apostrofi — sono **scritti nel registro**
(`docs/BACKLOG.md`) con bersaglio 3.22.3, invece di restare in una conversazione.

## [3.22.1] — Un import che funzionava solo qui (2026-09-07)

**Correzione urgente: la 3.22.0 non si avviava.**

Una riga sola, in `home_space/appointments.py`, importava un altro modulo del prodotto col
**nome del repository** (`from hiris.app...`) invece che col percorso **relativo** che usano tutti
gli altri. Nel container l'add-on e' installato sotto `/usr/lib/hiris/app/` e girato come pacchetto
`app`: il nome `hiris` **non esiste**, e l'importazione muore all'avvio — `ModuleNotFoundError`,
prima di qualunque riga di log dell'applicazione. L'add-on partiva, moriva, e si fermava.

**Perche' nessuna delle 3.465 prove l'ha visto.** Girano tutte dal repository, dove la radice e'
nel percorso e `hiris` **e'** un pacchetto: li' quella riga funziona. Non era un difetto di
comportamento — nessuna prova poteva coglierlo guardando cosa il codice **fa**. Era un difetto di
**forma**, e andava guardato guardando la forma.

Quindi non e' stata corretta solo la riga: **c'e' ora un cancello** (`tests/test_import_boundary.py`)
che legge l'albero sintattico di ogni file del prodotto e rifiuta qualunque import di se stesso fatto
col nome del repository. Ha due prove: una controlla il prodotto, e l'altra mette il cancello davanti
alla forma vietata e a due forme lecite — perche' una prova che passa solo perche' non c'e' niente da
trovare non dimostra di saper trovare.

**Il ripiego che non e' servito**: si sospettava la migrazione dell'archivio dell'osservatore, che
con questa versione girava per la prima volta su un archivio vero. Non era quella. Il log
dell'add-on ha chiuso la diagnosi in una riga, dopo che due ipotesi ragionevoli — costruite sui
sintomi invece che sui fatti — erano risultate sbagliate.

## [3.22.0] — HIRIS smette di indovinare (2026-09-07)

**Tre fette insieme, e un filo solo che le tiene: dove prima HIRIS deduceva, adesso legge — e
dove non sa, lo dice invece di riempire il vuoto.**

### Le tracce e il log

L'osservatore vede due fonti che prima gli mancavano. **Una voce di errore del registro di Home
Assistant è una condizione che dura**: nasce, resta, si chiude — con la stessa isteresi a due giri
dei guasti di sistema, così un buco di campionamento non diventa quattro episodi per un guasto solo.

E le **automazioni**: l'evento dice quale ha agito, una cadenza di due minuti va a prendere la
traccia quando è completa, e **nasce un fatto solo quando qualcosa non ha funzionato**. Sessantaquattro
esecuzioni riuscite in un giorno sono il contesto, non una notizia — e un'automazione che non agisce
perché la sua condizione è falsa **sta funzionando**.

La chat può chiedere entrambe le cose, dalla stessa fonte che usa l'osservatore: non c'è un secondo
rubinetto che fra un mese direbbe un'altra cosa.

### I calendari

HIRIS legge i calendari di casa e risponde a **«quali sono i miei prossimi appuntamenti»**. Ma la
parte che conta è un'altra: **prova a leggere ogni calendario invece di fidarsi di un elenco**, e
quelli che non riesce a leggere **li nomina**. Un calendario rotto e uno senza impegni hanno lo
stesso stato e restituiscono lo stesso elenco vuoto: solo un tentativo di lettura li distingue, e
senza quella distinzione «non hai impegni» sarebbe una bugia detta con sicurezza.

La risposta dichiara sempre **quali calendari ha guardato** — così «ho guardato zero calendari» non
diventa «non hai niente in programma».

### Gli strumenti rifiutano, e le specifiche si importano

Un argomento obbligatorio mancante e un nome sbagliato sono **due errori diversi**, detti
diversamente e insieme quando capitano insieme: chi sbaglia si corregge in un turno invece che in
due. E la ricerca dice **quando non ha capito** — un elenco vuoto non significa più «questa cosa non
esiste in casa», ma «non ho riconosciuto niente in questo testo».

Sul resto, HIRIS ha smesso di dedurre dai nomi ciò che Home Assistant **dichiara già**: cosa
un'entità sa fare, quali dei suoi dati sono di servizio e non misure della casa, cosa significhi una
classe. Il vocabolario importato porta scritto **da quale versione di Home Assistant viene**, e
quando la casa la supera lo dice — una riga, una volta, che invita a rileggere la documentazione.
Senza, un vocabolario invecchia in silenzio e un giorno il digesto sbaglia senza che nessuno sappia
perché. Non è teoria: fra le due versioni confrontate, il vocabolario di Home Assistant **si è mosso
in tre punti**.

### Da guardare per primo, dopo l'aggiornamento

Niente di tutto questo è mai girato su questa casa: la versione precedente non aveva né gli
strumenti dei calendari né quelli delle tracce, quindi quanto è scritto qui viene dal sorgente di
Home Assistant e dalle misure sugli stati, **non dalla casa che risponde**. Tre cose valgono uno
sguardo: che le tracce di un'automazione arrivino davvero, che il calendario nomini ciò che non
riesce a leggere, e che la riga sulla freschezza del vocabolario **taccia** — perché questa casa è
alla stessa versione su cui il vocabolario è stato verificato.

## [3.21.1] — Le due voci nuove, storte sullo schermo stretto (2026-09-04)

**Correzione di aspetto, niente di funzionale.** Quando la finestra sta fra 768 e 1023 pixel — cioè
un **iPad in verticale**, o Home Assistant aperto su un portatile con la sua barra laterale — il menu
di HIRIS si stringe a sole icone. Lì le due voci nuove, Impegni e Proposte, avevano l'icona **spostata
di diciannove pixel** rispetto a tutte le altre: il numero del pallino si prendeva lo spazio e le
spingeva fuori centro. Adesso il numero si appoggia all'angolo dell'icona, e le dieci voci sono
allineate.

Sullo schermo largo non cambia niente: il numero resta in fondo alla riga, com'era.

**Come è saltato fuori**: una lettura indipendente del codice l'aveva **sospettato senza poterlo
confermare**, e l'avviso diceva di guardarlo dal vivo. Guardato, misurato in un browser vero, e i
numeri di prima e di dopo sono scritti accanto alla regola che li corregge.

## [3.21.0] — I menu esecutivi: Impegni e Proposte (2026-09-04)

**«Promesse» si chiama ora «Impegni», «Costruzioni» si chiama «Proposte», e nessuna delle due sta
piu' dentro la configurazione.** Le trovi in cima al menu, sotto «Da fare», e anche **nella barra
della chat**: da dove stai davvero, sono a un click.

Non configuravano niente, ed erano sotto un'etichetta che diceva «Configurazione». Li' si guarda
cosa sta per succedere e si dice si' o no — sono menu esecutivi. Ne approfitta anche il resto del
menu, che ora ha tre gruppi al posto di uno solo che ne copriva nove.

**Il difetto che ha fatto partire tutto**, riferito parola per parola: *«la chat mi risponde che ha
costruito la nuova versione ed e' in attesa di conferma, ma tu non sai dove»*. Adesso la chat lo
dice: la proposta ti aspetta nella pagina «Proposte», e la frase lo nomina. Un controllo lega la
parola del menu a quella che la chat pronuncia, cosi' il giorno in cui una delle due cambia e
l'altra no, qualcosa diventa rosso.

**Un pallino accanto alle due voci** dice quanto c'e' da guardare, e i due numeri **non contano la
stessa cosa** — perche' le due attese sono diverse. Le **Proposte aspettano te**: senza il tuo si'
non succede niente, quindi il pallino conta quelle in attesa. Gli **Impegni aspettano l'ora**: un
impegno per domani non chiede niente a nessuno, e contarlo terrebbe il pallino acceso quasi sempre.
Li' il pallino conta un'altra cosa: **gli esiti che non hai ancora letto**. Si accende quando una
promessa si conclude, e si spegne quando l'hai guardata.

Percio' la pagina Impegni ha una sezione nuova in cima, **«Esiti da leggere»**, che compare solo
quando ha qualcosa dentro. E lo **Storico**, su tutte e due le pagine, nasce **chiuso** col suo
conteggio: e' un registro da consultare, non la prima cosa che devi scavalcare.

**Un pallino che mente e' peggio di nessun pallino**, e in questo prodotto era gia' successo: quello
di prima mostrava `0` leggendo una pagina che non esisteva piu', cioe' diceva «non c'e' niente da
guardare» quando la verita' era «non lo so». Questo, se non riesce a leggere il numero, **sparisce**.
E non compare mai per uno zero: zero non e' una notizia, e un pallino sempre acceso smette di essere
letto.

**Cosa cambia nell'archivio.** Una colonna nuova ricorda se l'esito di una promessa e' stato letto.
Le promesse gia' concluse prima di questo aggiornamento nascono **segnate come lette**: non e' vero
che le hai lette, ed e' scritto nel codice che e' una decisione — il segno comincia a contare dal
giorno in cui esiste, e quello che e' successo prima e' storia, non notizia. Senza questa scelta, al
primo avvio il pallino si sarebbe acceso con novanta giorni di storico.

**Gli indirizzi delle pagine non cambiano.** I segnalibri restano validi: cambia l'etichetta, non
l'indirizzo — quello lo legge il browser, non tu.

## [3.20.0] — Anche i nomi degli stili passano all'inglese (2026-09-03)

**Non cambia niente che si veda**: le pagine si disegnano identiche. Sono passati all'inglese i nomi
interni con cui il foglio di stile aggancia gli elementi — **68 su 257** — e con loro un controllo
nuovo che verifica che **ogni nome usato dalla pagina esista davvero nel foglio, e viceversa**.

Serviva, perche' questo e' l'unico posto del progetto dove un errore **non rompe niente**: una
regola che non aggancia piu' il suo elemento non da' nessun errore, la pagina continua a funzionare
e diventa soltanto **brutta**. Nessuna prova di comportamento se ne accorgerebbe. Il controllo nuovo
si', e ha sei prove che lo dimostrano.

Chiuso anche un doppione vero: due nomi diversi facevano la stessa cosa, e uno dei due e' sparito.

**Cosa resta italiano, e con la ragione.** Due nomi restano meta' e meta' — `diagnosis-guasto`,
`source-riserva` — perche' la seconda meta' e' un **valore** che viaggia sul filo (`guasto`,
`riserva`), e i valori non si traducono finche' non si decide il vocabolario del dato. E' brutto,
ed e' onesto: il contenitore prende il nome deciso, il contenuto no.

## [3.19.0] — Gli indirizzi delle pagine, e un segnalibro che non si rompe (2026-09-03)

**Gli indirizzi delle pagine di configurazione cambiano**: `#/albero` diventa `#/tree`, `#/memoria`
diventa `#/memory`, e cosi' per sei. **Se hai un segnalibro con un indirizzo vecchio continua a
funzionare**: la pagina lo riconosce e ti porta dove devi andare, riscrivendo l'indirizzo nella barra
senza aggiungere una voce alla cronologia — cosi' il tasto «indietro» non ti rimbalza avanti.

Quel reindirizzamento e' **dichiaratamente temporaneo**, e nel codice c'e' scritto quando si toglie:
il giorno in cui nessun segnalibro in circolazione punta piu' a un indirizzo italiano. Una prova
sorveglia la tabella degli alias, e **il giorno in cui qualcuno la svuota quella prova diventa rossa
e dice di cancellare anche se' stessa**.

**Il resto non si vede.** Le ventidue chiavi interne con cui il motore tiene insieme i propri pezzi,
i sette identificatori dei lavori periodici e tredici famiglie di identificatori della pagina sono
passati all'inglese. Nessuna rotta, nessun campo, nessun nome di strumento, **nessuna tabella del
database**.

**E un buco chiuso che nessuno aveva mai visto.** Provando a scollegare una cache interna — quella
che evita di ricostruire l'indice degli strumenti a ogni turno di chat — **tutte e 3.049 le prove
restavano verdi**: quella parte del cablaggio non era sorvegliata da niente. Adesso ha la sua prova,
che verifica la cosa vera (l'indice si costruisce **una volta**, non a ogni turno) e non la presenza
di una riga di codice.

**Il database resta italiano, per decisione.** 22 tabelle e 63 nomi di colonna: sessanta su
centodue non hanno mai avuto un inglese deciso, e quel dato e' la memoria di una casa vera —
ricordi, promesse, cronaca di cio' che HIRIS ha fatto. Non si rinomina cio' che non e' stato
nominato.

## [3.18.0] — Le cartelle, i file di prova, e nove allarmi che erano uno (2026-09-02)

**La cosa che vedrai cambiare e' una sola, ed e' una bugia in meno.** Il riepilogo della casa ti
annunciava «**9 integrazioni di Home Assistant non stanno funzionando**». **Otto di quelle nove non
erano rotte: le avevi ignorate tu.** Quando in Home Assistant si preme «Ignora» su un dispositivo
scoperto, quella voce resta registrata e non si carica mai — per tua scelta. HIRIS la contava come
un guasto.

Da oggi ne annuncia **una**, che e' quella vera (`Abat-jour`, che non riesce a connettersi e
riprova). La correzione e' su due punti: lo stato «non caricata» **non e' un errore** — la
documentazione di Home Assistant dice che e' lo stato iniziale — e le voci che hai ignorato non sono
mai un guasto, in nessuno stato.

**Lo stesso difetto viveva in un secondo posto, e li' era peggio:** l'osservatore apriva una
condizione di guasto per ognuna di quelle otto e la riapriva ogni dieci minuti. Al primo avvio dopo
l'aggiornamento le vedrai **chiudersi**, con una riga «finito» datata oggi. Non e' un evento: e'
la pulizia di qualcosa che non doveva esserci.

**Il resto non si vede, ed e' la fine del lavoro sulla lingua.** Le sette cartelle del progetto
(`casa`, `memoria`, `azione`, `cervello`, `consumi`, `schedulatore`, `costruzione`), i trenta moduli
dentro, i centoventotto file di prova e le ultime citazioni nei commenti sono passati all'inglese.
Nessuna rotta, nessun campo, nessun nome di strumento e **nessuna tabella del database** sono
cambiati.

**Dove il lavoro si ferma, e perche'.** Di circa **15.900 nomi** di partenza ne restano **31** in
italiano, su sei parole: tre sono residui gia' dichiarati e sorvegliati da una prova, tre sono debito
nuovo e misurato. Restano in italiano **per decisione scritta**: il database (22 tabelle, 63 nomi di
colonna — sessanta su centodue non hanno mai avuto un inglese deciso, e non si rinomina cio' che non
e' stato nominato), **tutti i commenti e le frasi che HIRIS ti dice**, i valori di dominio, e le
chiavi che viaggiano fra il motore e la pagina.

**Una cosa che questo rilascio NON chiude, e la scrivo perche' la scoprirai leggendo.** Il riepilogo
ti dice «N entita' non rispondono», ma **non ti dice di quale integrazione sono**. In questo momento
sedici entita' dell'irrigazione sono ferme perche' Hydrawise risponde «403 Forbidden»: il numero lo
vedi, la causa no. La salute di un'integrazione non e' il suo stato di caricamento, e' quante delle
sue entita' rispondono — ed e' il tema del prossimo lavoro.

## [3.17.0] — I tredici strumenti che HIRIS offre al modello parlano inglese (2026-09-02)

— I nomi degli strumenti passano all'inglese

**Cosa cambia per chi usa HIRIS: niente che si veda in chat.** HIRIS continua a rispondere in
italiano, e le descrizioni che il modello legge per capire cosa fa ciascuno strumento sono rimaste
in italiano parola per parola. E' cambiato il NOME con cui il modello chiama uno strumento, non la
lingua in cui HIRIS parla.

`cerca`→`search` · `guarda`→`view` · `legami`→`related` · `ricorda`→`remember` · `richiama`→`fetch`
· `esegui`→`execute` · `prometti`→`promise` · `promesse`→`agenda` · `disdici`→`cancel` ·
`costruisci`→`propose` · `conferma`→`confirm` · `andamento`→`trend` · `accaduto`→`logbook`. Il
quattordicesimo, `concludi`→`conclude`, non si vede dalla chat: e' il modo in cui si chiude il turno
che una promessa risveglia.

**Perche' e' stata la fetta piu' delicata.** Gli strumenti non sono codice che i test coprono: sono
DATI che un modello linguistico legge per decidere cosa chiamare. Cambiandoli a meta' -- il catalogo
che dice gia' `view` e la sua descrizione che continua a ordinare «chiama `guarda`» -- la suite non
se ne accorge: **misurato, 3012 prove su 3013 restavano verdi**. Prima di toccare un solo nome e'
stato scritto un controllo che quella meta' la vede, e provato facendogli produrre il difetto cinque
volte.

**UNA COSA DA SAPERE DOPO L'AGGIORNAMENTO, e cosa HIRIS fa per te.** Il testo del prompt di
sistema della chat (Impostazioni → Chat) nomina due strumenti. Quel testo e' un **valore di
partenza**: chi non l'ha mai toccato riceve la versione nuova, che dice `search` e `view`; **chi
l'ha modificato e salvato almeno una volta continua a servire al modello il testo che ha scritto
lui**, coi nomi vecchi.

Perche' non si rompa niente, il prompt dice ora anche questo: *«Se il testo qui sopra nomina gli
strumenti in italiano (`cerca`, `guarda`, `ricorda`...), sono i nomi DI PRIMA: oggi si chiamano
`search`, `view`, `remember`. Usa i nomi del catalogo.»* Non dice che i nomi vecchi funzionino
ancora -- **non funzionano**, HIRIS li rifiuta -- dice a quali nuovi corrispondono.

**Quella riga e' temporanea, e la sua condizione di uscita e' scritta nel codice**: si toglie il
giorno in cui nessuna installazione ha piu' un nome italiano di strumento nel proprio prompt
salvato. Nel frattempo vale la pena rileggere il proprio prompt e riscriverlo coi nomi nuovi.

**Cosa NON e' cambiato, e non per dimenticanza.** Le descrizioni dei quattordici strumenti restano
in italiano. Le chiavi degli argomenti (`testo`, `riferimento`, `grandezza`, ...) restano in
italiano: ventiquattro su quarantacinque sono anche il nome di una colonna del database, e il
database non si tocca. Le chiavi delle risposte (`promesse`, `legami`) restano in italiano, come
ogni altro campo. E la memoria della casa non e' toccata: nessuna tabella, nessuna colonna, nessun
ricordo, nessuna promessa gia' presa.

**Il quattordicesimo strumento aveva un buco nel vocabolario.** `concludi` non era mai stato deciso:
il glossario ne dichiarava quattordici sopra una tabella di tredici righe. Non si puo' rinominare
cio' che non e' stato nominato -- deciso per primo, con la ragione scritta, e solo dopo applicato.

## [3.16.0] — Le rotte e la pagina web parlano inglese (2026-09-02)

**Cosa cambia per chi usa HIRIS: niente che si veda.** Le frasi in chat, le parole della pagina, i
nomi delle aree e dei dispositivi restano in italiano. La memoria della casa non e' toccata: nessuna
tabella, nessuna colonna, nessun ricordo gia' salvato.

**Cosa e' cambiato davvero.** Gli indirizzi interni che la pagina web usa per parlare col motore —
`/api/casa` e' diventato `/api/home-space`, `/api/promesse` e' `/api/agenda`, e cosi' per quattordici
— insieme a circa 134 nomi di campo nelle risposte. **Le due sponde sono cambiate nello stesso
commit**, perche' la pagina viaggia dentro la stessa immagine del motore: non puo' esistere una
pagina vecchia che parla con un motore nuovo. Misurato prima di cominciare: **nessun altro programma
chiama quegli indirizzi** — il gateway MCP non li usa, il ponte usa indirizzi gia' inglesi.

E i **22 file JavaScript della pagina** sono passati all'inglese: 413 nomi, 1.617 punti toccati,
**zero commenti e zero frasi modificati** — il diff e' 1.221 righe aggiunte e 1.221 tolte, cioe' una
rinomina pura. Restano fuori due file piccoli, dichiarati: 73 righe che nessun test esegue, dove
rinominare sarebbe rischio senza guadagno.

**Tre difetti veri, trovati mentre si convertiva e chiusi qui.**

1. **La stessa quantita' usciva con due nomi diversi nella stessa risposta**: gli errori di limite
   comparivano come `rate_limit_errors` in cima e `errori_rate_limit` dentro una sezione, e lo stesso
   valeva per il costo e per il numero di richieste. Chi leggeva una delle due meta' vedeva un dato
   che sembrava diverso ed era lo stesso.
2. **Una rotta versava fuori la forma della propria tabella senza saperlo.** La cronologia dei
   consumi rimandava indietro la riga del database cosi' com'era: da oggi ogni campo che esce e'
   scritto uno per uno, e una colonna aggiunta domani non comparira' nella risposta da sola.
3. **Una rotta poteva rompersi passando tutti i controlli.** Rinominando una parola in
   `/api/constructions`, il motore emetteva un contenitore che la pagina non sapeva leggere — e le
   3.001 prove automatiche, il linter e le prove della pagina **restavano tutti verdi**, perche' una
   prova guardava solo un pezzo del testo e l'altra si costruiva la risposta da se'. Trovato mutando
   dieci contenitori uno per uno: **otto su dieci erano scoperti**. Ora sono tutti sorvegliati.

**Tre controlli nuovi sulla pagina web**, che prima non esistevano: uno che trova i nomi usati e mai
dichiarati, uno che verifica che ogni file sia caricato **dopo** quello che gli serve, e una modifica
che fa **fallire** le prove invece di lasciarle appese — prima un difetto di questa natura sembrava
solo lentezza.

**Cosa non e' cambiato, per decisione scritta:** il database (60 nomi di colonna su 102 non hanno mai
avuto un inglese deciso), i **13 nomi degli strumenti** che HIRIS espone al modello, e le loro
descrizioni, che restano in italiano perche' il prodotto parla italiano. Gli strumenti escono nel
rilascio successivo, **da soli**, con la verifica sulla casa vera: sono dati che il modello legge, e
nessuna prova automatica puo' dire se il cambio e' andato bene.

## [3.15.0] — Tutto il Python di HIRIS parla inglese (2026-09-01)

**Non cambia niente che si possa vedere usando HIRIS**, e in un rilascio di 54 commit vale la pena
dirlo per primo. Il prodotto parla ancora italiano: le frasi che HIRIS dice in chat, le parole della
pagina Modelli, i nomi delle aree e dei dispositivi. Non cambia **nessuna rotta**, **nessun campo
JSON**, **nessuno dei tredici nomi degli strumenti** che il modello legge, e **il database e'
intatto** — stesse tabelle, stesse colonne, stesso file su disco. Chi aggiorna non deve fare niente
e non si accorge di niente.

**Cosa e' cambiato davvero.** Gli identificatori del codice — nomi di funzioni, di variabili, di
costanti — sono passati all'inglese. Con questa versione **tutto il Python del progetto** ha finito:
gli undici sottosistemi (`casa`, `cervello`, `memoria`, `consumi`, `azione`, `schedulatore`, gia'
usciti con la 3.14.5, piu' `api`, `proxy`, `agent`, `backends`, `reasoning`) e i moduli di radice,
`server.py` compreso. **2.096 righe** di `hiris/app/` portano un identificatore rinominato, per
**567 parole distinte**. Commenti e docstring restano in italiano, byte per byte: e' il perimetro
deciso, e lo strumento lo rende strutturale lavorando sui soli token di tipo nome.

Restano **22 righe italiane in tutto il prodotto**, in tre file, ognuna dichiarata e sorvegliata da
un test che si accorge se cresce: `casa/strumenti.py` (dove applicarla romperebbe un import),
`memoria/resolver.py` e `azione/costruzione/composer.py`.

**Il database e le rotte sono rimasti fuori per DECISIONE, non per dimenticanza** — e' la domanda
che viene naturale leggendo un rilascio come questo. I nomi delle tabelle e delle colonne non sono
codice nostro da riscrivere: sono il dato che c'e' gia' sul disco di chi usa HIRIS, e rinominarlo
vuol dire migrarlo. Le quattordici rotte HTTP e i campi JSON sono il contratto con la pagina web, e
si cambiano insieme a lei, in un rilascio suo. Le stesse tre cose che la 3.14.5 aveva lasciato
fuori, per la stessa ragione.

### I tre difetti veri trovati mentre si convertiva

Convertire vuol dire leggere ogni riga, e leggendo sono usciti tre guasti che nessuno stava
cercando. Sono la parte di questo rilascio che tocca il prodotto. **Il primo l'avevamo introdotto
noi, e questo rilascio lo chiude.**

**1. Le proposte di automazione rimaste a meta' non venivano piu' chiuse, dal 29 agosto.** All'avvio
HIRIS controlla se una proposta di modifica alla casa era stata presa in carico e mai conclusa --
succede quando l'add-on si ferma proprio mentre la sta scrivendo su Home Assistant -- e la dichiara
incerta, cosi' che non resti in mezzo. **Dal 29 agosto quel controllo si fermava con un errore
prima di fare qualunque cosa**: la conversione aveva cambiato il nome di un parametro dentro la
funzione e non nella riga che la chiama. L'errore finiva in una riga di log e l'avvio proseguiva,
quindi non si vedeva da fuori -- ma una proposta rimasta «in corso» restava li' per sempre:
invisibile nell'elenco, non piu' applicabile, e cancellata in silenzio dopo novanta giorni. **Da
questa versione il controllo riparte**, e alla prima accensione chiude le proposte eventualmente
rimaste appese in questi giorni. Il test che avrebbe dovuto accorgersene guardava solo che la riga
esistesse, non che funzionasse: adesso la esegue davvero.

**2. HIRIS diceva «nessun errore» a una casa che ne aveva sedici.** `HAClient.get_error_log()`
chiedeva `GET /api/error_log`, un endpoint che su Home Assistant 2026.8.3 **non esiste piu'** e
risponde 404 — provato sulla casa vera con un token valido, mentre `/api/`, `/api/config` e
`/api/logbook` rispondono 200. Il metodo inghiottiva il 404 e restituiva `{"errors": 0,
"warnings": 0}`: collegato a uno strumento avrebbe affermato «zero errori» su una casa che ne aveva
**6 piu' 11 warning**. Un guasto che non si vede mai, perche' il modo in cui fallisce e' identico al
modo in cui va tutto bene. Non era riparabile — era il metodo intero a essere sbagliato, e non aveva
nessun chiamante vivo — quindi e' stato **cancellato**. La via giusta (`system_log/list` sul
WebSocket) sara' una fetta a se': meglio niente di una risposta che mente.

**3. Il ponte MCP rispondeva 500 nudo dove prometteva una spiegazione.** Una richiesta JSON-RPC con
un `method` malformato doveva ricevere un errore strutturato `-32600` — lo dice il docstring della
rotta — e invece sollevava un `TypeError` che diventava un **500 senza corpo**. Nessun test copriva
quel ramo, quindi il difetto era vivo e invisibile: adesso ci sono cinque casi che lo coprono,
provati per mutazione.

### Un cambio di comportamento, dichiarato

**Una riga del registro dei dispositivi di Home Assistant senza `id` non fa piu' saltare l'albero
della casa**: viene omessa.

Prima esistevano due copie della stessa mappa «dispositivo → area», con due nomi diversi
(`device_area` in `casa/anagrafe.py`, `area_del_device` in `memoria/interpretazione.py`) — ed e'
proprio li' che divergevano: una scartava gli oggetti senza `id`, l'altra li leggeva con `d["id"]` e
sollevava `KeyError`. **Il comportamento precedente non era una decisione: era l'accidente di quale
delle due copie si eseguiva** — la stessa riga malformata faceva esplodere il briefing della casa e
passare indenne la deduzione dell'unita' di misura di un ricordo.

Unificarle in una sola funzione **obbligava** a scegliere, e la scelta e' l'omissione: quella mappa
serve solo a essere interrogata per il `dispositivo_id`, e un dispositivo senza `id` non puo' essere
il bersaglio di nessuna entita' — tenerlo dentro non aggiunge una risposta, aggiunge una chiave che
nessuno puo' chiedere. E far esplodere l'intero briefing per una riga malformata e' peggio che
ometterla. Provato per mutazione: tolta la guardia, due test diventano rossi.

**Nella stessa direzione, piu' piccolo**: la funzione unificata accetta anche un registro **assente**
e restituisce una mappa vuota invece di sollevare. Prima, una chiave mancante era coperta ma un
valore `None` esplicito no. Un registro che non ha risposto e' gia' dichiarato altrove, e non deve
portarsi via l'albero.

## [3.14.5] — Tutti e sei i sottosistemi parlano inglese (2026-08-31)

**Non cambia niente che si possa vedere usando HIRIS.** Nessun comportamento diverso, nessuna rotta,
nessun campo JSON, e **il database e' intatto** — schema SQLite confrontato byte a byte, e provato per
mutazione: rinominando una colonna dentro le query, undici test diventano rossi.

Con questa versione **tutti e sei i sottosistemi con nome italiano** — `consumi`, `schedulatore`,
`memoria`, `cervello`, `azione`, `casa` — hanno identificatori inglesi. Commenti, docstring e le
frasi che HIRIS dice a chi vive in casa restano in italiano: e' il perimetro deciso dal proprietario,
e lo strumento lo rende **strutturale** lavorando sui soli token di tipo nome.

**Il contratto con Home Assistant e con il modello e' provato, non dichiarato.** I nomi dei servizi,
i domini, le chiavi dei bersagli, lo YAML delle automazioni: byte-identici. Le tredici definizioni
degli strumenti che il modello legge: 29.798 byte, identiche. E il dispatcher e' stato **costruito ed
eseguito** su tutti e tredici i nomi, non solo riletto.

**Cosa e' costato, ed e' la parte che vale la pena raccontare.**

Lo strumento ha avuto **nove difetti**, e nessuno era visibile leggendo il codice: sono usciti tutti
puntandolo su codice vero. Quattro erano la stessa famiglia — il nome veniva *ricostruito* invece che
conservato nella sua forma: una costante TUTTA MAIUSCOLA diventava `Pascalcase`, un aiutante privato
`_fuso` perdeva il trattino e diventava interfaccia pubblica, un `gamba_` perdeva quello finale. Due
di questi **non avrebbero rotto niente**: sarebbero stati sbagliati in silenzio.

**Ma il difetto piu' costoso non era nella rinomina: era nella rete che doveva sorvegliarla.** In un
sottosistema **tre funzioni erano morte con la suite verde** — fra cui il punto che scrive le
automazioni in Home Assistant. Il motivo: il test double era stato rinominato **insieme al suo
chiamante**, entrambi sulla firma vecchia mentre l'implementazione vera passava a quella nuova. Il
test verificava un contratto che non esisteva piu', e passava.

La cura non e' stata correggere le tre chiamate. E' `tests/_contratti.py`: **nessun doppio puo' piu'
divergere in silenzio da cio' che imita**, e la guardia diventa rossa se le firme si allontanano.
Sulla stessa strada e' emerso che un `AsyncMock()` senza `spec=` risponde educatamente a qualunque
cosa — dimostrato inserendo una chiamata a un metodo inesistente dentro la funzione che gira a ogni
avvio, e vedendo 2.922 test restare verdi.

**Una regola che questa fetta ha pagato due volte e ora e' scritta:** *una verifica dichiarata non e'
una verifica eseguita*. Quando un rapporto dice «verificato», dev'essere il nome di un comando che
qualcuno ha lanciato.

**Cosa NON e' in questa versione, misurato e non stimato:** `api/` (528 identificatori italiani),
`proxy/` (304), `agent/` (215), `backends/` (54), i moduli alla radice e `server.py` (611 insieme),
le rotte HTTP, i 13 nomi degli strumenti, il frontend, e i nomi dei file di modulo. **Il piano di
questa fetta aveva classificato quelle cartelle come gia' inglesi guardandone il nome invece di
contarne il contenuto** — l'errore che la fetta stessa ha corretto una decina di volte altrove.

## [3.14.4] — Il cancello aveva quattro ante e ne guardavo due (2026-08-29)

**Riparazione: la 3.14.3 e' uscita con il CI rosso.** Solo test, nessun codice di prodotto — l'add-on
che gira in casa non cambia comportamento. Ma un cancello rosso e' un cancello che si impara a
ignorare, e questa versione lo rimette verde.

**Tre guasti, tutti della stessa sorta: qualcosa che in locale non si vede.**

1. **Due test dello strumento di rinomina** usavano `tokenize.FSTRING_MIDDLE` e `TSTRING_MIDDLE`, che
   esistono rispettivamente da Python 3.12 e 3.14. L'ambiente di sviluppo e' 3.14 — **il CI gira anche
   3.11 e 3.12**. Ora ogni caso si salta da solo quando il tipo di token non esiste, con la ragione
   leggibile invece di un salto muto, e dove il token esiste il test gira davvero.

2. **Un test JavaScript leggeva un file Python per percorso**: `schedulatore/promessa.py`, rinominato
   in `promise.py` dalla fetta in corso. Il messaggio d'errore che quel test stampa diceva, testuale,
   *«promessa.py e' cambiato sotto questo test?»* — aveva previsto esattamente questo scenario.
   Nessun altro test JS apre un file Python: verificato, e annotato per i tre sottosistemi rimanenti.

3. **`EXE001`**: `scripts/rinomina.py` nasceva con lo shebang e senza il bit di esecuzione. **E' lo
   stesso identico reperto che ha chiuso la fetta del linter due giorni fa**, sugli stessi quattro
   entry point: Windows non ha il bit POSIX, quindi la regola viene **saltata in silenzio** in locale.
   La lezione era gia' scritta — *«lo zero misurato in locale non e' lo zero, comanda il CI»* — e non
   e' bastata. Una regola scritta non e' una regola applicata: e' servito che un file nuovo la
   riproponesse tale e quale.

**La causa vera, che vale piu' dei tre guasti.** I vincoli dati a chi lavorava alla rinomina
chiedevano due cancelli, `ruff` e `pytest`. Ne mancavano due: **`npm test`** — quello che avrebbe
trovato il guasto 2 — e **`oxlint`**. Chi ha lavorato ha eseguito cio' che era scritto. Il cancello di
questo progetto ha quattro ante, e ne venivano guardate due.

## [3.14.3] — Tre sottosistemi passano all'inglese (2026-08-29)

**Non cambia niente che si possa vedere usando HIRIS.** E' la prima parte della rinomina: gli
identificatori di `consumi/`, `schedulatore/` e `memoria/` parlano inglese. Nessun comportamento
diverso, nessuna rotta cambiata, nessun campo JSON diverso, e **il database e' intatto** — verificato
per mutazione: rinominando un nome di colonna dentro le query, undici test diventano rossi.

**Dentro c'e' il caso che ha generato tutta questa storia.** `ArchivioMemoria` e `ChatStore` erano
**la stessa cosa con due nomi in due lingue** — la violazione piu' netta della regola «la stessa cosa
ha la stessa forma da tutte le porte». Da questa versione sono un nome solo: `MemoryStore`.

**Commenti, docstring e le frasi che HIRIS dice a chi vive in casa restano in italiano**, e non per
dimenticanza: e' il perimetro deciso dal proprietario. Lo strumento che fa la rinomina lavora sui
soli token di tipo nome, quindi la prosa e' **fuori portata per costruzione**, non per prudenza. Sono
state ricontrollate 263 righe di commento cambiate, una per una: zero parole italiane tradotte.

**Cosa e' costato, ed e' la parte che vale la pena raccontare.** Lo strumento ha avuto **sei difetti**,
e nessuno era visibile leggendo il codice: sono usciti tutti puntandolo su codice vero.

Quattro erano la stessa famiglia — il nome veniva *ricostruito* invece che conservato nella sua forma:
una costante TUTTA MAIUSCOLA diventava `Pascalcase`, un aiutante privato `_fuso` perdeva il trattino e
diventava interfaccia pubblica, un `gamba_` perdeva quello finale. Due di questi **non avrebbero rotto
niente**: sarebbero stati semplicemente sbagliati, in silenzio.

Gli altri due erano peggiori. Lo strumento riscriveva i **percorsi di import** — `from ..casa.strumenti`
sarebbe diventato `from ..home_space.tools`, che non esiste — e **non era idempotente**: rieseguirlo
rompeva il build dei sottosistemi appena convertiti. Erano stati corretti a mano, sui file invece che
sulla causa; adesso l'idempotenza e' un test che gira davvero, non una frase in un rapporto.

**E una guardia nuova ha trovato un difetto del glossario prima che facesse danno.** Se due nomi
diversi finirebbero sulla stessa parola inglese nello stesso file, lo strumento **non applica: lo
dice e si ferma**. Ha cosi' scoperto che `leggi` e `letto` puntavano entrambi a `read` — ma sono
l'atto e il risultato, due cose diverse — **due sottosistemi prima** del file dove avrebbero fatto il
danno. Senza, sarebbero diventati lo stesso identificatore: codice che compila, cancello muto, test
verdi.

**Cosa NON e' in questa versione:** i tre sottosistemi rimanenti (`cervello/`, `azione/`, `casa/`),
le rotte HTTP, i 13 nomi degli strumenti, e i nomi delle funzioni di test — che sono frasi italiane
di dieci parole, non identificatori, e restano tali.

## [3.14.2] — Quello che gira davvero: il ponte si lascia interrogare (2026-08-28)

**Il pin della CLI del ponte sale da 2.1.241 a 2.1.251** — otto uscite, tutte patch. Ma la cosa che
vale in questa versione non e' il numero.

**Il problema.** Due fatti su cio' che gira davvero non si possono ricavare da nessun file del
repository. Il `Dockerfile` dice quale CLI e' stata *chiesta*, non quale e' *arrivata* nel
container — e un'immagine piu' vecchia di quella che si crede e' esattamente il caso che il pin non
puo' smascherare da solo. Il secondo fatto e' ancora piu' delicato: `apiKeySource` e' l'**unica prova
a runtime** che il ponte stia parlando con l'abbonamento e non con una chiave a consumo.

Entrambi vivevano dentro **una riga di log**, leggibile solo nell'istante in cui un turno passava.

**Quanto e' costato.** Il 24 agosto il pin e' stato alzato a 2.1.241 e la verifica rimandata «al
prossimo giro». Cinque giorni dopo non era stata fatta — e non per pigrizia: richiedeva di essere
nel posto giusto al momento giusto. *Un fatto che si puo' osservare solo di sfuggita e' un fatto che
prima o poi nessuno osserva.* Il commento nel `Dockerfile` lo diceva gia', con una franchezza che
merita di essere ripetuta: **il pin garantisce la riproducibilita', non che la versione funzioni.**

**La cura.** `GET /api/health` porta ora un oggetto `ponte` con `cli`, `apiKeySource` e l'istante in
cui sono stati visti. Verificare che il pin sia arrivato fino al container e' una domanda sola, e si
puo' rifare quando si vuole.

Un dettaglio che non e' un dettaglio: finche' nessun turno e' passato il campo vale `null`, e
significa **«non ancora visto»**, non «assente». Sono due fatti diversi, e confonderli farebbe
leggere un container appena riavviato come un container guasto.

**La rete di sicurezza resta scritta**: se la 2.1.251 dovesse dare problemi si torna alla 2.1.234,
l'ultima provata sul serio — e resta tale finche' `ponte.cli` non dice altro su una casa vera.

## [3.14.1] — Il cancello e il vocabolario: due fette che non si vedono (2026-08-28)

**Questa versione non aggiunge niente che si possa vedere usando HIRIS.** Sono due fette di
manutenzione, e vale la pena dire subito le sole due cose che un utente puo' notare — entrambe
correzioni:

- **Il tetto giornaliero dei turni non sfora piu' al cambio d'ora.** Contava il giorno come
  «adesso piu' 86.400 secondi»: nei due giorni dell'anno in cui il giorno dura 23 o 25 ore, la
  finestra scivolava e il tetto poteva lasciar passare un turno in piu' o troncarne uno legittimo.
- **Il fuso della casa arriva fin dove si decide che ora e'.** Due punti — la coda dei turni e
  l'officina delle costruzioni — leggevano l'ora senza sapere in che fuso vive la casa.

Il secondo difetto e' stato **trovato dal cancello**; il primo e' stato introdotto *dalla correzione
del secondo* e trovato dai test subito dopo. Vale la pena dirlo com'e' andata: un difetto di fuso
corretto male ne genera un altro, e senza qualcosa che guardi non se ne accorge nessuno.

**La prima fetta: il cancello.** La codebase non aveva un linter. Ora ne ha due — `ruff` sul Python,
`oxlint` sul JavaScript — e girano **nel CI e prima di ogni push**, non come consiglio ma come
blocco. Il punto di partenza misurato era **798 rilievi Python e 27 JavaScript**; oggi sono **zero**,
e la suite e' passata da 2.836 a 2.839 test.

Le esclusioni sono **quattro, scritte e motivate** nel `pyproject.toml`: una regola esclusa non e'
silenzio, e' una decisione che qualcuno deve poter contestare.

**Cosa ha trovato il cancello, oltre alle due correzioni sopra:** un test scritto due volte, di cui
il primo non era mai stato eseguito; cinque test che si accontentavano di `Exception` invece di dire
quale eccezione dovevano davvero prendere; un cablaggio del fuso senza test; e una funzione morta nel
frontend.

**E un difetto nel cancello stesso.** Per quattordici passaggi di lavoro il linter ha misurato zero
su Windows. Il primo giro vero del CI su Linux ha trovato **cinque violazioni** che Windows non
poteva vedere: Windows non ha il bit di esecuzione POSIX, quindi la regola che controlla la coerenza
fra shebang e permesso del file **veniva saltata in silenzio**. Lo zero misurato in locale non e' lo
zero: comanda il CI.

**La seconda fetta: il vocabolario.** La codebase mescola italiano e inglese in modo strutturale —
interi sottosistemi in una lingua, interi sottosistemi nell'altra — e tredici concetti vivono in
due lingue contemporaneamente: `ArchivioMemoria` e `ChatStore` sono la stessa cosa con due nomi.

`docs/GLOSSARIO.md` decide **come si chiamano le cose**, prima che qualcuno le rinomini: 80 concetti,
i 13 nomi degli strumenti, le parole ordinarie, e 13 costanti di dominio lasciate **volutamente non
decise, col rinvio motivato**. Nessuna riga di codice e' stata toccata.

La regola che lo governa non e' la traduzione: **si rinomina per funzione**. E ogni nome e' passato
per una prova che poteva bocciarlo — si da' il solo nome inglese, nudo, a un lettore che non conosce
il progetto e gli si chiede che cosa faccia una cosa che si chiama cosi'. Ha bocciato undici
candidati.

**Due reperti che valgono oltre i nomi.** Gli strumenti `prometti` e `promesse` erano confondibili
gia' in italiano — due nomi che differiscono di una lettera, in un catalogo da cui il modello
sceglie; ora sono `promise` e `agenda`. E un lettore ha segnalato, primo fra tutti i rischi, non
un'esitazione fra due parole ma la possibilita' di **scavalcare il cancello di approvazione**
chiamando `execute` invece di passare per `propose` e `confirm`: e' una segnalazione sulle
descrizioni degli strumenti, ed e' scritta.

**E una terza correzione, trovata dal cancello di rilascio nel momento stesso in cui provava a
rilasciare questa versione.** Il controllore dei componenti legge i tetti delle dipendenze per
accorgersi quando ne esce una **sopra** il tetto — il caso in cui la dipendenza resta congelata in
silenzio, con il CI verde. Ma leggeva il tetto prendendo le cifre prima del primo punto: su
`ruff>=0.16.4,<0.17.0` ne ricavava «esclude il major 0», e siccome ogni uscita 0.x ha major 0, la
condizione era vera **sempre**.

Un pacchetto 0.x non ha ancora un major, quindi il suo tetto sano sta sul minor — e il vincolo che
lo espone l'ha introdotto la fetta del linter, poche ore prima. Da quel momento il cancello
segnalava uno scarto permanente su una riga sana: cioe' **l'allarme che suona sempre**, che il file
stesso dichiarava inaccettabile in un test scritto mesi fa. Era sfuggito perche' nessuna dipendenza
0.x aveva ancora un tetto.

*Un cancello che grida al lupo si impara a scavalcarlo*, ed e' il motivo per cui questa correzione
non e' stata rimandata.

**La rinomina vera non e' in questa versione**, ed e' bene che sia cosi': gli identificatori sono
meccanici, i nomi degli strumenti cambiano il comportamento del modello, e i valori di dominio sono
scritti nel database. Sono tre lavori con rischi diversi, e ora hanno il vocabolario per essere
fatti.

## [3.14.0] — Il bilancio dell'energia: undici frammenti diventano un fatto (2026-08-27)

**La prima notte di memoria di HIRIS ha prodotto 24 episodi, e undici venivano dallo stesso
apparecchio** — l'inverter con accumulo — ognuno con una frazione priva di senso da sola:
«potenza prodotta: da 20 a 20», «energia importata: da 0,21 a 0,22». Undici cose compiute che messe
in fila non raccontavano niente. Il fatto vero era **uno**: com'è andata l'energia della casa.

Da questa versione è **un oggetto solo**: sei totali più il consumo misurato, la curva della giornata
**ora per ora**, e i momenti che contano — prima e ultima ora di produzione, il picco e quando, la
quota di autoconsumo e di autosufficienza.

**Due principi nuovi, che valgono oltre l'energia.**

*È il **genere** a decidere la forma, e la forma decide chi è il protagonista.* Un episodio ha un
inizio e una fine — perfetto per il riscaldamento acceso dalle 15:30 alle 17:05. La produzione non
accade fra due istanti: **è una quantità con una forma**, e forzarla nello stampo dell'episodio è
precisamente ciò che aveva prodotto gli undici frammenti. Un funzionamento è di un'entità, una
presenza è di una persona, un bilancio è di un **dispositivo**.

*Ogni genere porta con sé la sua fonte*, e la domanda va fatta per ciascuno: **«Home Assistant questa
cosa la tiene già meglio di noi?»**. Per la presenza no — tre giorni. Per i guasti no. **Per l'energia
sì**: statistiche orarie, conservate oltre le nostre tre settimane, e con l'azzeramento dei contatori
già gestito correttamente — cosa che il nostro grezzo aveva sbagliato la prima notte. Quindi la
leggiamo, non la ricostruiamo.

**Le direzioni.** Produzione, prelievo, immissione, carica, scarica, consumo e autoconsumo non si
indovinano dai nomi dei sensori: si leggono dalla **dashboard Energia** di Home Assistant, dove le
hai dichiarate tu. Dove la dashboard tace, si deducono dall'integrazione — e la pagina **distingue le
due provenienze**, perché un dato dichiarato e uno dedotto non hanno la stessa forza.

**Il traffico di rete esce dall'energia.** I gigabyte del router erano archiviati come consumo:
`total_increasing` da solo non basta più, serve una classe di energia dichiarata.

**Una regola nuova, pagata tre volte in due giorni:** su ogni integrazione o lettura da Home Assistant
**non si ipotizza** — prima la documentazione, poi le API vere, e nel codice si scrive cosa è stato
misurato e quando. Applicata subito a chi l'ha scritta: la prima misura della dashboard Energia la
dichiarava vuota, ed era piena.

*Difetti trovati usando il prodotto e chiusi prima del rilascio: l'energia prodotta archiviata come
consumo; un numero falso sull'autosufficienza (mancava oltre metà dei consumi, perché «autoconsumata»
esclude la batteria); una curva che non sapeva a che ora, perché HA omette le ore senza dati.*

## [3.13.1] — L'impianto solare non consuma, produce (2026-08-26)

**Trovato usandolo, poche ore dopo la 3.13.0.** L'impianto fotovoltaico con accumulo di casa
produce diciassette sensori; il pavimento ne cattura sedici — energia e potenza **prodotta**,
**esportata**, **importata**, **autoconsumata**, **consumata**, e **carica**/**scarica** della
batteria — ed è giusto: sono il dato più importante che una casa produce per capire se è efficiente.

Ma li etichettava tutti **«consumo»**. «Energia *prodotta* oggi: 24 kWh» archiviata sotto *consumo*
non è un'imprecisione di etichetta: è una frase falsa nel dato, e l'efficienza di una casa è
esattamente la differenza fra ciò che produce e ciò che consuma.

**La gamba e il genere si chiamano «energia»**, che è vero di tutti.

**Perché non si è corretto meglio, e dove sta la strada.** La tentazione era leggere i nomi —
«prodotta», «esportata» — e sarebbe stato indovinare: funziona su questo inverter e si rompe sul
prossimo. Home Assistant *sa* quale sensore è produzione, quale è scambio con la rete e quale è
batteria, e lo dichiara nella configurazione della **dashboard Energia** (`energy/get_prefs`).
**Su questa casa quella dashboard è configurata — misurato, non supposto**: `grid` (importata /
esportata), `solar` (prodotta), `battery` (carica / scarica). Leggerla è il passo successivo, ed è
pronto; questa versione non lo fa per non trasformare una correzione di parole in un cambio di
comportamento. Il grezzo conserva `device_class` e `state_class`, quindi quando quel passo arriverà
le tre settimane di osservazioni si riaggregano con la distinzione giusta senza perdere niente.

*Una nota di metodo, perché è costata:* la prima interrogazione di quella fonte l'aveva dichiarata
**vuota**. Era piena — lo script si aspettava liste di flussi, mentre la sorgente `grid` porta i due
sensori in campi scalari. Non basta interrogare la fonte vera: bisogna anche non presumere la forma
della risposta.

**E una regola nuova**, che questo difetto ha pagato: su ogni integrazione o lettura da Home
Assistant **non si ipotizza** — prima la documentazione ufficiale, poi le API di HA vere, e si scrive
nel codice cosa è stato misurato e quando.

## [3.13.0] — L'osservatore (fetta «l'osservatore») (2026-08-26)

**HIRIS si costruisce un archivio proprio di ciò che vede.** Fino a ieri conosceva la casa solo attraverso Home
Assistant: `person.paolo_bettinelli`, misurato il 25 agosto, ha tre giorni di storico e nessuna
statistica a lungo termine — l'esempio fondativo del cervello, «il mercoledì rientri alle 17:30, il
riscaldamento scalda a vuoto», non è ricostruibile dai dati di HA in nessun modo. Da questa fetta
HIRIS guarda la casa per conto proprio e ne ricava **oggetti**: cose compiute — «riscaldamento
camera: acceso 15:30 → 17:05, temperatura da 18,2 a 21,0, finestra chiusa, nessuno in casa» — non
un registro per entità da correlare.

**Cosa NON fa, dichiarato apposta.** Questa fetta non conclude niente («il mercoledì rientri alle
17:30» è una conclusione tratta da molti oggetti: la trarrà l'analista, che non esiste ancora), non
parla, non propone, non notifica, e non tocca la casa in nessuna forma — nessuna scrittura. Non
invoca nessun modello: il pavimento è deterministico e l'aggregazione è codice, quindi questa fetta
costa zero token al giorno, per sempre. La pagina nuova (`#/osservatore`) nasce quasi vuota e si
riempirà nei giorni, un giorno alla volta, con l'aggregazione notturna.

**Cosa non è ancora stato provato, e perché esce lo stesso.** Nessun banco di prova può dare queste
quattro verifiche (spec §9): (1) gli oggetti di una giornata vera, riletti a mano, per capire se ci
si può ragionare sopra — se la risposta è no, l'analista non funzionerà mai; (2) il caso del
lampadario, le tre lampade LIFX più il gruppo più l'interruttore devono finire in un oggetto solo,
non in quattro; (3) il peso reale su disco dopo la prima settimana, contro i circa 306.000 cambi
previsti su 21 giorni; (4) le 9 integrazioni non caricate e i 4 problemi aperti misurati sulla casa
vera devono comparire come oggetti «guasto» fin dal primo giorno. Questa versione esce per poterle
fare.

### Added

- **L'archivio delle osservazioni** (`hiris/app/cervello/archivio.py`) — due tabelle con due vite
  diverse: i cambi grezzi, **senza nessun giudizio** (solo quale cosa, quando, da che valore a che
  valore, e come Home Assistant la dichiara), vivono 22 giorni (21 di promessa — tre mercoledì,
  l'unità dell'esempio fondativo — più un giorno di guardia contro il bordo dell'ora legale); gli
  oggetti, cioè ciò che se n'è capito, restano finché l'utente non li cancella. Sbagliare
  l'aggregazione costa un giorno, non tutto: finché il grezzo c'è, gli oggetti si rifanno.
- **Il pavimento** (`hiris/app/cervello/pavimento.py`) — cosa si osserva **comunque**, qualunque
  cosa dica il prompt dell'obiettivo (che oggi non allarga ancora niente): sei gambe — chi c'è,
  comfort, dispersione, consumo, buono stato, sicurezza — derivate da ciò che Home Assistant
  dichiara già su ogni entità, mai una lista scritta a mano. La sesta gamba (sicurezza: serrature,
  pannello dell'allarme, sirene, i rilevatori di fumo/gas/monossido/allagamento) copre lo scenario
  che il pavimento esiste per impedire: un allarme che scatta e rientra mentre nessuno è in casa,
  sparito da Home Assistant dopo tre giorni.
- **L'osservatore** (`hiris/app/cervello/osservatore.py`) — il rubinetto: si aggancia allo stesso
  `add_state_listener` che alimenta lo specchio delle entità, mai un secondo ascoltatore che
  potrebbe divergere dal primo, e annota ogni cambio del pavimento così com'è. Interroga anche
  periodicamente le condizioni di sistema di Home Assistant (integrazioni non caricate, problemi
  diagnosticati) e scrive un cambio quando una condizione nasce o finisce — la salute di HA entra
  nella stessa forma del resto, non un canale a parte.
- **L'aggregazione notturna** (`hiris/app/cervello/oggetti.py`) — costruisce gli oggetti del giorno
  appena finito, alle 00:20. Cinque generi: funzionamento, presenza (o assenza), consumo, guasto,
  sicurezza. Un oggetto porta il suo protagonista e i suoi **comprimari** — chi altro c'era intorno,
  trovato chiedendo a `legami`, non indovinato dal nome: è il caso misurato del lampadario, tre
  lampade più il gruppo più l'interruttore fisico sono un sistema solo.
- **La pagina «L'osservatore»** (`#/osservatore`) — trasparenza al posto del permesso: due sezioni,
  «cosa sto guardando» (ogni voce con la sua provenienza — oggi sempre `pavimento`, quindi non si
  toglie) e «cosa è successo» (gli oggetti di un giorno, con chi c'era intorno dietro un
  rivelatore). Due rotte nuove, entrambe di sola lettura: `GET /api/cervello/osservate`,
  `GET /api/cervello/oggetti?giorno=YYYY-MM-DD`.
- **Tre lavori periodici nuovi**: le condizioni di sistema ogni 10 minuti, l'aggregazione notturna
  alle 00:20, la potatura del grezzo alle 03:00. Lo schedulatore registra ora **dieci** lavori
  periodici all'avvio, non più sette.

Suite a 2757 test verdi.

## [3.12.5] — Le nascoste restano nascoste (2026-08-25)

**Chiedere «le luci della sala da pranzo» restituiva sette luci, quattro delle quali nascoste.**
HIRIS le elencava tutte: le tre lampade che avevi tolto dalle tue viste, il loro gruppo, e una che
si chiama «lampadario fake». Il campo che dice «questa e' nascosta» c'era gia' su ognuna — e non
bastava, perche' il modello le riceveva mescolate alle altre.

**La regola adesso e': HIRIS non prende in considerazione le entita' nascoste, a meno che tu non
gliele chieda.**

- **Negli elenchi non ci sono piu'.** Aprendo un'area o un dispositivo si vede cio' che e' nelle tue
  viste. Le nascoste escono in un elenco a parte, complete: «ci sono e le hai nascoste» resta
  un'informazione, non diventa un silenzio.
- **Nella ricerca ci sono ancora, marcate.** Se cerchi qualcosa per nome e quella cosa e' nascosta,
  HIRIS te lo dice invece di rispondere «non esiste» — che sarebbe falso. Semplicemente non te la
  propone di sua iniziativa.
- **I conteggi non le contano piu'**, ne' nel riassunto ne' nel digesto della casa: prima le due
  viste dicevano numeri diversi sulla stessa stanza.
- La pagina dell'albero le mostra in una sezione propria, come gia' faceva con le disabilitate.

Suite a 2574 test verdi.

## [3.12.4] — Il riscaldamento non stava scaldando (2026-08-25)

**Un bug trovato usando il prodotto, e piu' largo di come si presentava.** Alla domanda «il
riscaldamento e' attivo?» HIRIS rispondeva di si', elencando i termostati «in modalita'
riscaldamento» — e consigliava di abbassare il target. Era falso: i termostati erano *impostati* su
riscaldamento ma **fermi**, con la casa gia' a 25 gradi e il target a 17.

Il modello non aveva sbagliato a ragionare: **non aveva il dato che lo smentisce.** Home Assistant
distingue `hvac_mode` (a cosa e' impostato) da `hvac_action` (se sta scaldando adesso), la
proiezione della cache raccoglieva gia' entrambi — e lo strato successivo li buttava, tenendo la
sola parola «heat».

- **Gli attributi vivi arrivano al modello.** Aprendo una cosa nel dettaglio si vede cio' che la
  casa dice davvero: se un termostato sta scaldando o e' fermo, la temperatura attuale e il target,
  la luminosita' di una luce, la posizione di una tapparella, cosa sta suonando, la batteria. Erano
  raccolti da sempre e non erano mai arrivati a nessuna porta.
- **Un termostato non dice piu' «heat».** Dice «impostato su riscaldamento, fermo» oppure «sta
  scaldando» — e se non lo sa, non lo inventa. Vale da ogni porta, non solo dal dettaglio.
- Il riassunto sempre presente **non cresce**: questa informazione si paga solo quando il modello
  guarda qualcosa davvero.

Chiuso anche un commento nel codice che spiegava perche' una cosa funzionasse, mentre non
funzionava.

Suite a 2559 test verdi.

## [3.12.3] — Le code dell'audit (2026-08-25)

Le rifiniture rimaste dall'audit a 360 gradi, piu' due cose che sono saltate fuori chiudendole.

- **Un solo troncatore, non tre.** Il rilievo diceva «due funzioni duplicate»: erano tre. La terza
  viveva nell'officina delle costruzioni, e il commento che spiegava perche' non condividesse dava
  una ragione che la correzione stessa aveva appena reso falsa.
- **Il testo lungo non viene piu' tagliato come se fosse uno stato.** Il messaggio di un'automazione
  nel diario e il motivo per cui un'integrazione e' rotta hanno un tetto loro (500 caratteri), non
  quello dei 255 che vale per gli stati di Home Assistant.
- **Il filtro non mangia piu' frasi italiane innocenti.** «Le nuove istruzioni della caldaia sono nel
  cassetto» non viene piu' oscurato. **Il costo e' dichiarato per intero nel referto**, e non e'
  piccolo: alcune formulazioni che prima venivano fermate adesso passano. E' uno scambio, ed e'
  scritto come tale — il filtro resta una mitigazione, mai un confine.

Suite a 2550 test verdi.

## [3.12.2] — Quello che l'audit ha trovato (2026-08-25)

**Un audit a 360 gradi su tutto il prodotto** — sicurezza, dipendenze, architettura, funzionale
sulla casa vera, e interfaccia su desktop e telefono. Il verdetto d'insieme e' che il codice e'
tenuto insieme; tre dei quattro difetti gravi erano **frasi false**, non funzioni sbagliate.

- **La difesa contro l'iniezione di istruzioni non c'era.** Il modulo che doveva filtrare il
  testo che arriva dalla casa prima che entri nel prompt del modello era **codice morto**, con
  zero chiamanti, mentre dichiarava una protezione attiva. Adesso e' cablato su tutte le vie:
  gli stati, l'anagrafe, i ricordi, il diario, lo storico e i nomi delle automazioni. Attenzione
  a cosa significa: **e' una mitigazione, non un confine** — ferma le frasi note, non l'iniezione
  in se'.
- **Il README dichiarava un confine che il prodotto aveva gia' superato.** Diceva quattro lavori
  periodici e «nessuno tocca la casa»: sono sette, e uno esegue servizi e manda notifiche fuori
  dalla chat. Corretto ovunque lo dicesse, compresa la descrizione dell'add-on nello store.
- **Sul telefono, chiudere il menu della chat ti portava altrove.** Il pannello copriva il
  bottone che l'aveva aperto, e ritoccare lo stesso punto attivava il link nascosto sotto.
- **L'albero della casa sfondava lo schermo.** Nasceva tutto espanso, settantamila pixel di
  altezza, e sul telefono era l'unica pagina che si potesse scorrere in orizzontale. Adesso
  si apre per piani, e gli identificatori lunghi vanno a capo invece di essere tagliati.

**Zero CVE** su undici dipendenze, immagine base e CLI, con doppia scansione.

**Cosa NON e' stato corretto, per scelta:** `esegui` continua a toccare la casa senza conferma —
e' una scelta di prodotto, non un difetto, e resta al proprietario. Il referto la descrive per
intero, con la sequenza d'attacco misurata.

## [3.12.1] — Le forme vere (2026-08-24)

**Le verifiche dal vivo hanno trovato quello che dovevano trovare, e i due strumenti del
tempo adesso funzionano davvero.** La 3.12.0 li aveva rilasciati dichiarando apertamente che
le risposte di Home Assistant non erano mai state misurate: le forme nei test erano scritte a
mano. Misurate sulla casa vera, **erano diverse entrambe**, e ognuna bloccava il suo
strumento.

- **`andamento` oltre le 24 ore era fermo.** `recorder/statistics_during_period` manda
  l'istante di ogni fascia come **intero in millisecondi**, non come stringa ISO: HIRIS non
  sapeva leggerlo e si rifiutava di rispondere. Adesso lo traduce. I dati ci sono e sono
  fitti — 71 fasce orarie su tre giorni per un sensore di temperatura.
- **`accaduto` non diceva niente.** Il logbook mette il testo di un cambio di stato in
  `state`, non in `message`: su 755 voci vere ne portavano `state` 754, e la proiezione
  teneva solo l'altro. Lo strumento rispondeva con nome e ora e nient'altro. Adesso `stato` e
  `messaggio` escono come due campi distinti: «on» e «entered zone Casa» sono fatti di sorta
  diversa e fonderli sarebbe stato comodo e falso.
- **Un istante, un fuso.** `finestra_coperta` usciva nel fuso della casa e i punti in UTC,
  nella stessa risposta: chi legge poteva concluderne che i dati cominciano due ore dopo
  l'apertura della finestra. Adesso tutta la risposta parla un fuso solo.

**Il difetto si e' presentato come doveva.** Alla prima domanda vera HIRIS ha risposto «Home
Assistant ha risposto con dati in un formato che non riesco a interpretare senza rischiare di
darti numeri sbagliati» invece di «non ci sono dati storici». Con la seconda frase avresti
creduto che la casa non avesse storico.

**Cosa resta da provare.** La paternita' di un'automazione o di una persona: i campi che la
portano (`context_domain`, `context_service`, `context_user_id`) adesso si sa dove sono, ma
non sono ancora consegnati — la descrizione dello strumento promette solo cio' che il codice
fa, cioe' che HIRIS riconosce i propri atti.

## [3.12.0] — HIRIS e il tempo (fetta «HIRIS e il tempo») (2026-08-24)

**HIRIS impara a guardare indietro.** Fino a ieri conosceva la casa solo al presente: «da quanto è
accesa questa luce?», «quanto ho consumato ieri?», «perché si è accesa la luce del corridoio?» non
avevano risposta, anche quando Home Assistant la sapeva. Da questa fetta la chat espone due
strumenti nuovi che guardano indietro nel tempo passando **sempre** da Home Assistant — nessun
archivio nostro, nessuna dimensione temporale duplicata.

**Cosa non è ancora stato provato, e perché esce lo stesso.** Le tre primitive verso Home Assistant
su cui poggia questa fetta (`storico`, `diario`, `statistiche` — `hiris/app/proxy/ha_client.py`)
non hanno **mai girato contro una casa vera**: la forma delle loro risposte, nei test, è scritta a
mano — cioè immaginata. È la stessa trappola già pagata dalla fetta «comandare» su
`/api/services`: se la forma vera fosse diversa, si correggono i test e il traduttore di chiavi
**prima** di appoggiarci un ragionamento. Restano da misurare sulla casa vera, fra le altre: quanto
indietro arrivano davvero le statistiche di questa installazione (decide se l'esempio «un mese fa
alle 14:32» regge o va dichiarato come terzo esito) e se le fasce orarie che `andamento` restituisce
oltre le 24 ore sono la grana che ci si aspettava. Questa versione esce per poterle fare.

### Added

- **Due strumenti nuovi in chat**: `andamento` (come è andato nel tempo il valore di un'entità — una
  temperatura, un consumo, se una porta è rimasta aperta) e `accaduto` (cosa è successo in casa in
  una finestra di tempo, e per mano di chi, quando si può dirlo, unendo la cronaca di HIRIS al
  logbook di Home Assistant). Tredici strumenti serviti in totale.
- **`hiris/app/casa/tempo.py`** — il quarto pezzo del catalogo, mai un archivio nostro: sceglie da
  sola la superficie giusta (dettaglio o statistiche orarie) in base a quanto indietro si chiede e
  a se l'entità ha `state_class`, dichiara sempre l'unità, la grana davvero usata e la finestra
  davvero coperta, e distingue quattro esiti — mai cambiato, fuori dalla conservazione, mai
  registrato, Home Assistant non ha risposto — invece di confonderli in un elenco vuoto.
- **Due primitive tornano dall'orfanotrofio, con un chiamante vero**: `storico` (ex `get_history`,
  uscita orfana con la fetta E3) e `diario` (ex `get_logbook`) leggono rispettivamente
  `GET /api/history/period` e `GET /api/logbook` di Home Assistant. Una terza, `statistiche` (ex
  `get_statistics`, `recorder/statistics_during_period`), era già scritta e testata ma senza
  chiamanti: adesso ne ha uno.
- **`last_changed` smette di essere buttato via.** Arrivava già da Home Assistant e veniva scartato
  nella proiezione della cache: ora `guarda` lo espone, e «da quanto è così» costa un campo in più,
  zero chiamate in più.
- **Le promesse guadagnano memoria del tempo.** Il turno che mantiene una promessa vede ora anche
  `andamento` e `accaduto` nel suo catalogo di ammissione, così una promessa può confrontare un
  valore con quello di un'ora prima invece di portarsi dietro la fotografia scattata alla nascita.

### Changed

- **Il reperto n.6 di `docs/design/2026-08-16-cosa-hiris-sa-di-home-assistant.md` è chiuso a
  metà**: `get_logbook` e `get_statistics` hanno un chiamante vero, `render_template` resta orfano
  per motivi suoi.

## [3.11.0] — HIRIS costruisce (fetta «costruire») (2026-08-24)

**Non solo servizi: adesso HIRIS scrive anche configurazione.** Fino a ieri l'unica cosa che
la chat poteva far succedere in Home Assistant era chiamare un servizio — accendere, spegnere,
impostare. Da questa fetta puo' anche **comporre** un'automazione, uno script o una scena,
mostrarne l'anteprima gia' validata da Home Assistant, e scriverla solo quando dici di
procedere.

**Cosa non e' ancora stato provato, e perche' esce lo stesso.** Le cinque verifiche del §9 della
spec (`docs/design/2026-08-22-costruire-in-home-assistant.md`) si possono fare **solo con il
codice installato**: la prima di tutte — una scrittura vera sul canale di configurazione —
dimostra che l'add-on e' davvero amministratore attraverso il proxy del Supervisor, e nessun
banco di prova puo' dirlo al posto suo. Questa versione esce per poterle fare. Finche' non sono
fatte, la fetta e' costruita e rivista ma non assestata: se la prima cade, la strada e' una
patch, non un ritiro. Le altre quattro: un'automazione creata che scatta davvero, una modifica a
un oggetto scritto a mano con il ritorno indietro, un helper nato e disfatto dopo un rifiuto, e
la forma vera della validazione su questa versione di Home Assistant.

### Added

- **L'officina** (`hiris/app/azione/costruzione/officina.py`) — il secondo canale di scrittura
  verso Home Assistant, per la configurazione: compone automazioni, script e scene dai
  parametri (mai scrivendo YAML a mano), li fa validare da Home Assistant su QUESTA
  installazione, scrive attraverso l'API di configurazione trovando la voce per `id` e
  sostituendola — mai un `automations.yaml` scritto in proprio — e rilegge lo stato. Un
  identificatore gia' occupato non viene mai riutilizzato alla cieca. Gli oggetti che nascono
  vengono etichettati `HIRIS` in Home Assistant; quelli modificati restano tuoi.
- **Due strumenti nuovi in chat**: `costruisci` (propone, valida, non scrive mai) e `conferma`
  (applica una proposta — solo in un turno successivo a quello dell'anteprima, mai nello stesso
  turno). Undici strumenti serviti in totale.
- **Helper nati e disfatti**: se una proposta ha bisogno di un `input_boolean` che non esiste,
  nasce insieme all'oggetto e viene disfatto se l'oggetto viene rifiutato o la validazione fallisce.
- **Il ritorno indietro.** Ogni costruzione applicata puo' essere disfatta: «Rimetti com'era»
  passa dallo stesso giro di validazione di tutte le altre proposte, e se il «prima» non e' piu'
  valido lo dice invece di scriverlo.
- **La pagina Costruzioni** — il prima/dopo di ogni proposta, applicata o no, e il pulsante per
  tornare indietro su quelle applicate.
- **Il no del proprietario** e' uno stato suo (`disdetta`), non un fallimento: una proposta a cui
  non si e' mai risposto non sparisce ne' si confonde con un errore.

### Changed

- **Adottato il major `anthropic` 1.0.0** (era `>=0.122.0,<1.0.0`). La 1.x sposta l'SDK da
  `httpx` alla sua fork mantenuta `httpx2` e toglie superficie deprecata da tempo; HIRIS ne usa
  quattro cose in un file solo (`claude_runner.py`), tutte invariate. Il punto che poteva soffrire
  in silenzio — la classificazione degli errori di provider — controlla per prime le classi di
  eccezione dell'SDK, che non cambiano, e solo dopo ripiega su `httpx` per gli altri provider:
  resta corretta. `httpx` resta dichiarato, lo usano il ponte, gli embedding e il runner
  OpenAI-compat. Il pavimento e' 1.0.0 perche' e' la versione su cui la suite ha girato davvero.
- **CLI del ponte alzata a `2.1.241`** (era `2.1.234`). **Non ancora provata su questo
  container**: si verifica nel giro di verifiche live gia' in sospeso, leggendo il campo `cli=`
  della riga «init del ponte» nel log. Il pin garantisce la riproducibilita', non che la versione
  funzioni — e finche' non e' provata, la 2.1.234 resta l'ultima di cui lo sappiamo.
- **La cronaca registra due generi**: un atto sul canale dei servizi e un atto sul canale della
  configurazione sono lo stesso fatto — stessa `origine`, stessa forma del rifiuto motivato — letto
  da due porte diverse.
- **L'invariante «una porta sola» e' diventato «un canale, una porta».** Non e' piu' vero che
  esiste un solo punto di scrittura verso Home Assistant: ce ne sono due, uno per i servizi
  (`azione/porta.py`) e uno per la configurazione (`azione/costruzione/officina.py`), e ciascuno
  resta l'unico sul proprio canale. Vedi `CLAUDE.md` («L'impianto») e il docstring di `porta.py`.
- **Il benvenuto della chat** non elenca piu' cosa HIRIS non fa: restano il saluto e le
  scorciatoie, non un paragrafo che una fetta di due giorni dopo avrebbe reso falso.
- **`docs/design/2026-08-12-azione-design.md` §4** e' marcata superata dalla spec del 22 agosto:
  resta storia, non specifica.

## [3.10.3] — Quattro frasi che dicevano piu' di quel che sapevano (2026-08-22)

Nessuna funzione nuova: quattro punti in cui HIRIS affermava qualcosa che non
aveva misurato. Tre erano segnati come minori da chiudere, il quarto e' uscito
guardando la pagina Consumi vera.

### Fixed

- **Il rate limit di OpenRouter non ti dice piu' che stai usando un modello
  gratuito quando non lo sa.** Se OpenRouter non nomina il modello, HIRIS non
  puo' sapere quale sia — e diceva «il modello :free selezionato», mandando a
  cercare un problema che non c'era su un modello a pagamento.
- **Una promessa interrotta da un riavvio dice cosa puo' essere successo, e
  cosa no.** Se era un'azione, il dubbio e' se la casa sia stata toccata. Se
  era una domanda, la casa non e' stata toccata di sicuro e l'unico dubbio e'
  la notifica. Prima era la stessa frase per tutt'e due. Nessuna delle due si
  riprova, ed e' voluto: l'ora che avevi dato e' passata, e una risposta fuori
  tempo sarebbe sbagliata.
- **Nella pagina Consumi, una sezione senza nessun costo noto non scrive piu'
  «0,00».** L'abbonamento non ha un costo per turno: la riga lo diceva
  correttamente («compreso»), la sezione sopra affermava zero euro.
- **Il modello dell'abbonamento e' quello vero**, non un alias: la pagina
  Consumi mostra `claude-haiku-4-5-20251001`. Verificato leggendo la pagina
  viva, non il codice.

## [3.10.2] — I modelli di OpenRouter ci sono tutti (2026-08-22)

Nella pagina Modelli, sotto OpenRouter, si vedevano **quattro** modelli.
OpenRouter ne pubblica 421, e 352 sono utilizzabili da HIRIS.

Non era una questione di account ne' di chiave: dentro HIRIS c'era una lista
di undici nomi scritta a mano, usata come filtro. Di quegli undici, **sette
non esistevano piu'** — OpenRouter li ha ritirati o rinominati, e la lista e'
rimasta ferma. Con la casella «nascondi i gratuiti» spuntata ne restavano
quattro.

Adesso l'elenco e' quello vero, letto da OpenRouter al momento in cui apri la
pagina, e la casella di ricerca che c'era gia' serve a trovarci dentro cio'
che cerchi.

Resta il filtro sugli strumenti, ed e' l'unico che serva: HIRIS manda sempre
il catalogo delle azioni, e un modello che non sa usarle rifiuterebbe ogni
richiesta. Sono 69 su 421, e restano fuori.

### Fixed

- **L'elenco di OpenRouter porta tutti i modelli utilizzabili**, e un modello
  uscito ieri compare da solo.
- **L'elenco di scorta** — quello che si vede quando openrouter.ai non
  risponde — non contiene piu' modelli ritirati.
- **L'avviso sulla casella «nascondi i gratuiti»** compare solo quando e'
  vero, cioe' quando l'elenco che stai guardando ne contiene davvero.

## [3.10.1] — Il risveglio sul piano arriva fino in fondo (2026-08-22)

**Correzione**, trovata provando sulla casa vera la 3.10.0 di stamattina.

Il pezzo grosso della 3.10.0 funzionava: la promessa e' andata davvero al
Piano Claude Max, il turno e' partito, e la promessa si e' chiusa. Quello che
non arrivava era l'ultimo passo: il modello si e' trovato **senza gli
strumenti** — non poteva rileggere i sensori, e soprattutto non aveva il modo
di concludere la promessa. Cosi' ha risposto a parole, a nessuno, e la
promessa e' fallita a un passo dalla fine.

Il motivo: quando HIRIS mantiene una promessa mette in mano al modello cinque
strumenti invece dei nove della chat — puo' guardare, non toccare. Tre punti
del codice continuavano pero' a pretendere i nove di sempre, trovavano cinque
strumenti invece di nove, li dichiaravano incompleti, e facevano ripartire il
turno senza nessuno strumento.

### Fixed

- **Un risveglio servito dal piano arriva fino in fondo**: legge i sensori,
  conclude, e la notifica parte.

## [3.10.0] — Le promesse usano il piano, e i consumi dicono di chi sono (2026-08-22)

Due cose che HIRIS non sapeva fare, e una che faceva male.

**Le promesse adesso usano il Piano Claude Max.** Fino a ieri seguivano una
regola tutta loro su chi dovesse rispondere: andavano dritte alle chiavi API, e
il piano non era nemmeno fra le possibilita'. Su una casa che gira interamente
sull'abbonamento la chat funzionava e le promesse morivano tutte, senza che
nessuna pagina lo dicesse. Adesso la gerarchia dei modelli e' una sola per
tutta l'applicazione: quella che ordini nella pagina Modelli vale per la chat e
per i risvegli.

Quando tocca al piano, HIRIS non resta ad aspettare: mette il turno in coda e
prosegue col resto del giro, e la promessa si chiude quando il piano risponde.
E' cio' che permette a una promessa lenta di non far arrivare in ritardo tutte
le altre.

**La pagina Consumi dice quale modello ha speso.** Mostrava quattro numeri, la
somma di tutto: non c'era modo di sapere quale modello avesse consumato che
cosa, ne' quale provider. Adesso c'e' una sezione per ogni provider che hai
davvero usato — e solo per quelli — con dentro ogni modello: richieste, token,
cache, primo e ultimo utilizzo, e quanto e' costato. Sotto, la storia giorno
per giorno.

**E i costi che mostrava erano sbagliati.** Il costo di OpenRouter e' sempre
stato zero: il listino interno non conosce nessuno dei suoi modelli, e uno zero
non e' un prezzo basso — e' un prezzo mancante. Adesso si legge quello che
OpenRouter dichiara di aver addebitato davvero. Stessa cosa per
`claude-opus-4-8`: non e' in listino, e adesso lo dice invece di far finta di
zero. Ogni riga della pagina distingue cinque cose che prima erano tutte
«0,00»: un costo misurato, un costo addebitato, uno zero vero, il compreso
nell'abbonamento, e un prezzo che non conosciamo.

### Added

- **Il turno di una promessa puo' essere servito dal piano a forfait.** Si
  accoda, il battito non aspetta, e la promessa si chiude quando il piano
  risponde — o fallisce dicendo perche', se il piano non risponde in tempo.
- **Sezioni di dettaglio per provider e per modello** nella pagina Consumi, con
  la storia giorno per giorno e due grafici: il costo, e le richieste.
- **I token dell'abbonamento si misurano.** Il costo del singolo turno no — non
  esiste — e la pagina scrive «compreso nell'abbonamento», non «0,00».

### Fixed

- **Il costo di OpenRouter non e' piu' zero**: si legge quello dichiarato dalla
  risposta, che e' quanto e' stato addebitato davvero.
- **Un modello fuori listino non dichiara piu' un costo che non conosce.**
- **«Azzera» non cancella piu' la storia**: sposta il punto da cui si conta, e
  il grafico resta intero. Il pulsante si chiama «Riparti da adesso», e lo dice.
- **I rifiuti per limite di frequenza dicono su quale modello sono arrivati.**
  Erano un numero solo per tutto il prodotto, e non dicevano chi stesse
  rifiutando — l'unica cosa che serva sapere quando succede.
- **I costi piccoli non si arrotondano piu' a zero a schermo**, e i decimali si
  scrivono con la virgola come nel resto del prodotto.

### Changed

- **Il tetto giornaliero del piano conta tutti i turni**, non solo quelli di
  chat: e' «quanto uso il piano al giorno», e con l'abbonamento che serve anche
  i risvegli contarne meta' sarebbe una mezza verita'.
- **I contatori dei consumi vivono in un posto solo.** Quelli che stavano
  dentro i modelli sono usciti: sommavano tutto insieme e non sapevano dire di
  chi fosse la spesa.

## [3.9.3] — Le promesse che chiedevano di essere avvisati (2026-08-21)

**Correzione urgente**, e stavolta la cosa rotta era proprio quella per cui le
promesse esistono: **ogni promessa che chiedeva di essere avvisati falliva.**

Quando arrivava l'ora, HIRIS si svegliava, leggeva davvero quello che doveva
leggere — le otto stanze, i valori giusti — e poi si fermava, lasciando in
pagina un «non riuscita: il turno non ha concluso: non so cosa dirti». Nessuna
notifica, nessun testo, nessuna spiegazione.

Il motivo: la frase con cui l'avevi chiesta arriva al risveglio **parola per
parola**, e quando diceva «e mandami una notifica» HIRIS cercava un modo per
mandarla. Non ce l'ha, e non deve averlo: la notifica la manda lui *dopo* aver
concluso, sul canale che tu avevi approvato quando la promessa e' nata. Ma
niente glielo diceva — e allora scriveva la risposta a parole, come se ci
fosse qualcuno a leggerla. Non c'era nessuno.

Trovato riproducendolo tre volte sulla casa vera, cambiando una cosa per
volta: una stanza senza notifica, riuscita; otto stanze col confronto e senza
notifica, riuscita; le stesse otto stanze **con** la notifica, fallita.

### Fixed

- **Le promesse con notifica funzionano.** Il turno del risveglio sa che
  chiedere di avvisare la persona *e'* il modo di avvisarla, e che la notifica
  parte da HIRIS sul canale gia' approvato.
- **HIRIS non tira piu' a indovinare che ore sono.** Per fissare «fra un'ora»
  serve sapere l'ora, e nessuno gliela diceva: sapeva il fuso della casa e non
  l'istante. Misurato: alle 21:01 ha fissato un «fra tre minuti» alle 23:55 —
  se n'e' accorto da solo e ha corretto, ma la promessa sbagliata era gia'
  stata presa. Adesso l'ora e la data stanno scritte accanto al fuso, in cima a
  cio' che HIRIS ha sempre davanti.
- **Quando un risveglio non conclude, la pagina dice cosa e' successo.** Il
  motivo era sempre la stessa frase — «non so cosa dirti» — mentre le tre cose
  diverse che possono andare storte lasciavano tre tracce diverse, e HIRIS le
  buttava via. Adesso riporta cio' che il modello aveva risposto.

## [3.9.2] — Promettere non aspetta piu' un'azione (2026-08-21)

**Correzione urgente**, terza trovata provando la 3.9.x sulla casa vera — e
questa volta a scattare a vuoto era una protezione aggiunta da noi.

HIRIS chiede a Home Assistant l'elenco dei servizi che sa fare, e lo tiene da
parte. Quell'elenco pero' veniva caricato in un punto solo: la **prima volta
che HIRIS eseguiva un'azione**. Chi voleva soltanto *promettere* qualcosa —
«fra un'ora controlla e avvisami» — leggeva un elenco ancora vuoto, e riceveva
un rifiuto onesto ma sbagliato: «il registro dei servizi non e' ancora pronto».

Su un add-on appena riavviato — cioe' subito dopo ogni aggiornamento — la
promessa era **sempre** rifiutata: sia quella che chiede un canale di
notifica, sia quella che deve compiere un'azione piu' tardi. Bastava eseguire
un comando qualsiasi per sbloccare tutto, ma nessuno poteva saperlo.

Adesso e' «prometti» stesso a chiedere l'elenco quando gli serve, con la
stessa cura che usa la porta delle azioni: se Home Assistant non risponde, il
rifiuto resta quello onesto di prima, non un guasto travestito.

## [3.9.1] — Anche il ponte respira (2026-08-21)

**Correzione urgente**, trovata provando la 3.9.0 sulla casa vera.

La 3.9.0 aveva alzato da 10 a 50 il numero di passi che HIRIS può fare in un
turno. Ma quel tetto viveva in due posti: nei motori che parlano con i
provider a consumo, e — separatamente — nel **ponte**, cioè la strada che
HIRIS usa quando risponde col Piano Claude Max. Il ponte era rimasto a 10.

Il risultato, misurato: alla richiesta «verifica le temperature di ogni
stanza e fra un'ora dimmi il delta», HIRIS leggeva tutte e otto le stanze
correttamente — poi finiva i passi prima di riuscire a fissare la promessa,
e si congedava dicendo cosa gli era mancato.

Adesso il tetto è 50 su entrambe le strade. Sul ponte il costo è quello
dell'abbonamento, quindi cinquanta passi non costano più di dieci.

**Resta una differenza, e va saputa**: sul ponte ogni singola chiamata a uno
strumento consuma un passo, mentre sull'altra strada ne consuma uno l'intera
risposta del modello, anche quando contiene più chiamate insieme. Stesso
numero, contatori diversi — è scritto accanto a entrambi.

## [3.9.0] — La casa si lascia trovare (2026-08-21)

Nasce da una richiesta vera andata male: «verifica le temperature per ogni
stanza, ricontrolla fra un'ora e notificami il delta» — otto stanze, e il
turno moriva esaurendo i passi disponibili, senza né temperature né promessa.
Tre indagini indipendenti hanno mappato tutta la famiglia del difetto.

### L'albero della casa porta i riferimenti

Aree, piani, automazioni e script compaiono ora col loro identificatore
accanto al nome — «Soggiorno (id: soggiorno)» — che è esattamente ciò che
gli strumenti chiedono. Prima HIRIS mostrava il nome e poi rifiutava chi
lo usava: il modello indovinava, sbagliava, e bruciava il turno.

### «cerca» trova tutto, e sa dire perché non trova

Piani, automazioni, script ed etichette si risolvono ora per nome, in una
sola chiamata anche in gruppo. E quando la lista è vuota per un guasto —
un registro caduto, un file non letto — HIRIS lo dichiara invece di
lasciar credere che la cosa non esista: vale ora per ogni tipo che
«cerca» conosce.

### Gli errori insegnano a correggersi

Un riferimento sbagliato non riceve più un «non esiste» nudo: la risposta
dice come trovare quello giusto. E una promessa con un riferimento
inventato viene rifiutata subito, quando c'è ancora qualcuno che può
correggere — non fra un'ora.

### Più respiro, e usato meglio

Il tetto dei passi per turno sale da 10 a 50, e HIRIS ha imparato a
raggruppare le ricerche e a fare le letture in parallelo: la richiesta
delle otto stanze costa ora tre passi. Se il tetto si esaurisce comunque,
lo dice in italiano, spiega cosa resta valido, e consiglia di spezzare la
richiesta — e la cosa finisce nei log.

### Due correzioni di sostanza

L'istantanea di una promessa «chiedi» salvava i valori di partenza senza
unità di misura — un 21,4 che non si sapeva se fosse gradi o percento —
per un disallineamento con la forma della cache: corretto, col test che
ora usa la forma vera. E i vocabolari interni delle tipologie sono
pinnati alla fonte di Home Assistant, con la fonte scritta accanto.

## [3.8.0] — HIRIS mantiene le promesse (2026-08-20)

Dalla chat si può chiedere qualcosa **per dopo**: «alle 17 accendi lo studio»,
«fra un'ora verifica la temperatura della camera e se è aumentata avvisami»,
«fra due ore dimmi se posso aprire le finestre». HIRIS se ne ricorda, e al
momento giusto lo fa — o guarda e risponde.

### Un magazzino con un orologio

La promessa vive su disco e sopravvive ai riavvii dell'add-on. Due specie:
**fai** (un'azione: all'ora giusta parte, senza scomodare nessun modello) e
**chiedi** (una domanda: all'ora giusta HIRIS guarda la casa e risponde).
Tre strumenti nuovi in chat: `prometti`, `promesse`, `disdici`.

Due regole non negoziabili. **Mai in ritardo**: se l'add-on era spento
all'ora stabilita, oltre due minuti la promessa si dichiara «non eseguita»,
col ritardo misurato — una luce che si accende alle 19 perché doveva
accendersi alle 14 è peggio di una luce spenta. **Mai due volte**: una
promessa presa in carico non riparte, nemmeno dopo un guasto a metà.

### Tutto si verifica quando prometti, non alle 17

Il servizio, le entità e i parametri vengono controllati contro **questa**
installazione nel momento in cui la promessa nasce: un servizio che non
esiste te lo dico subito, non fra due ore quando non c'è più nessuno a
correggerlo. Se chiedi un confronto («se è aumentata»), i valori di partenza
vengono fotografati adesso, con la loro unità e l'istante della misura.

### Il turno che si sveglia da solo non tocca la casa

Per un «chiedi», all'ora stabilita si sveglia un turno di modello che ha
solo strumenti di **lettura**: non può agire, non può scrivere nella
memoria, non può darsi appuntamenti da solo. Conclude sempre in modo
dichiarato — anche «non c'era niente da dirti» è un esito registrato, non
un silenzio da interpretare. La notifica, se l'avevi chiesta, la spedisce
HIRIS sul canale scelto quando hai promesso.

### La pagina «Promesse»

Nella configurazione: cosa è in sospeso (con il bottone per disdire) e lo
storico — quando doveva succedere, com'è andata, e il motivo quando è
andata male. Per un «fai» mantenuto si vede **cosa è cambiato davvero**,
letto dalla cronaca delle esecuzioni.

### La cronaca delle esecuzioni

Ogni azione che passa dalla porta — chiesta in chat o mantenuta dallo
Schedulatore — lascia una riga interrogabile: cosa, su cosa, esito,
origine. Chiude la promessa che la fetta «comandare» aveva lasciato
aperta: prima quel registro era una riga di log che nessuno poteva
chiedere.

### La porta impara i servizi senza bersaglio

Prima di questa versione HIRIS non poteva mandare una notifica **nemmeno
dalla chat**: `notify.*` non ha un bersaglio, e un bersaglio vuoto era
sempre un rifiuto. Ora la porta accetta il bersaglio vuoto — ma solo per
la famiglia dei recapiti (`notify`, `persistent_notification`), finché il
comportamento dichiarato dagli altri servizi non sarà misurato su
un'installazione vera. L'esito di una notifica è onesto: dice che la
chiamata è partita e che non c'era nessuno stato da rileggere, invece di
fingere una misura mai fatta.

## [3.7.3] — La ricerca torna a funzionare (2026-08-18)

**Correzione urgente.** Dalla 3.7.0 `cerca` e `ricorda` fallivano a ogni
chiamata su questa casa. Chiedere «cerca le luci del salotto» o far annotare
un ricordo restituiva un errore, sempre.

### Cosa era successo

La 3.7.0 ha insegnato a HIRIS a leggere gli **alias** — i nomi alternativi che
dai alle cose in Home Assistant. Ma Home Assistant, in quella lista, usa un
valore speciale per dire «qui va il nome calcolato»: non è un nome, è un
segnaposto.

HIRIS lo ha preso per un nome. Su 1223 entità, 1030 hanno finito per avere un
alias che non era un alias — e ogni volta che costruiva l'indice della
ricerca, si fermava lì.

### Due cure, non una

Il segnaposto ora viene scartato quando si legge da Home Assistant. E l'indice
della ricerca non muore più se lo trova comunque: un'installazione già
avvelenata torna a cercare **subito**, senza aspettare che l'anagrafe si
ricostruisca.

## [3.7.2] — «Come sta la casa» adesso risponde davvero (2026-08-18)

Nasce da una risposta vera e sbagliata: alla domanda sullo stato della casa
HIRIS ha elencato le luci accese e ha detto che «circa 77 entità non
rispondono» — **tacendo che nove integrazioni erano cadute**, col motivo
scritto, due righe più sopra nel testo che stava leggendo. Ha riportato il
sintomo e taciuto la causa.

### Cosa non va in casa ha una sezione sua

Le integrazioni cadute e i guasti diagnosticati stavano sotto «Ciò che HIRIS
ignora». Un titolo così si legge come *«roba che non so, non da riferire»* — e
infatti non veniva riferita. Ma nove integrazioni giù non sono ciò che HIRIS
ignora: **sono lo stato della casa**, cioè esattamente la domanda.

Adesso hanno una sezione propria, prima di quello che sta succedendo. L'ordine
è: com'è fatta la casa → cosa è rotto → cosa sta succedendo.

Se non c'è niente di rotto la sezione **non compare**: un titolo «cosa non va»
che si presenta a ogni messaggio smette di essere letto, e il giorno del guasto
vero non si distingue.

### Se chiedi com'è adesso, HIRIS guarda

Prima premetteva che la sua era una fotografia, elencava la fotografia, e si
**offriva** di controllare in tempo reale. Aveva gli strumenti per farlo. La
riserva era giusta ma insegnava solo a diffidare: adesso è una ragione per
andare a guardare, non per scusarsi.

### La stessa cosa non si ripete tre volte

Home Assistant permette più voci di configurazione con lo stesso nome, e
l'elenco diceva «Fritz-esterno, Fritz-studio, FRITZ!Repeater» e poi di nuovo
tutti e tre: nove voci per sei cose. Adesso il nome compare una volta, con
quante sono.

## [3.7.1] — Manutenzione dei componenti (2026-08-18)

Nessun cambiamento di comportamento: HIRIS fa esattamente quello che faceva
nella 3.7.0.

### Le dipendenze dichiarano ciò che proviamo davvero

Le versioni minime richieste dichiaravano di supportare versioni molto più
vecchie di quelle su cui il prodotto viene effettivamente provato — in un caso
trentacinque versioni indietro. Era una promessa che nessuno verificava.

Adesso il minimo richiesto è la versione su cui la suite gira davvero. I limiti
massimi restano dove sono: quelli sono una difesa contro un aggiornamento che
romperebbe, e non hanno bisogno di essere provati per valere.

## [3.7.0] — HIRIS finisce di conoscere la tua casa, e impara a verificarla (2026-08-18)

### Il fuso, la valuta, la lingua, le unità

HIRIS leggeva la casa intera — piani, aree, dispositivi, automazioni — e non leggeva **la scala su
cui è disegnata**. Un valore senza il suo sistema di riferimento non è un dato, è un numero: `72`
non vuol dire niente finché non si sa se sono gradi Celsius o Fahrenheit, «si vedono alle 8» non
vuol dire niente senza il fuso, «costa 40» non vuol dire niente senza la valuta.

Adesso lo chiede a Home Assistant, che lo dichiara: fuso orario, unità di misura, valuta, lingua,
paese, nome della casa e versione di Home Assistant — quest'ultima nessuno in HIRIS la sapeva. Il
digesto lo dichiara in testa, prima di ogni numero che segue, e la pagina della casa lo espone
dalla stessa fonte.

Quando cambi il fuso o passi da metrico a imperiale, HIRIS se ne accorge subito: prima avrebbe
continuato a ragionare col riferimento di quando era partito.

**Le unità della casa non diventano l'unità di un sensore.** Home Assistant converte quando il
sensore entra, non quando lo leggi: una casa metrica può contenere un termometro in Fahrenheit, e
un indice senza unità non diventa «gradi» perché la casa è metrica. Scriverci sopra un'unità
inventata sarebbe peggio che non scriverla — chi legge non avrebbe modo di accorgersene.

Se Home Assistant non risponde, il riferimento di ieri **resta**: cancellarlo farebbe leggere ogni
temperatura senza sapere in che scala.

### Sa da quale integrazione viene ogni cosa

«Questa luce è una Hue o un template?» è una domanda che si fa davvero — per
capire perché una cosa non risponde, o cosa le si può chiedere. HIRIS leggeva
l'informazione a ogni ricostruzione e non la diceva a nessuno. Adesso la dice.

### Le tue etichette servono a qualcosa

Le etichette che scrivi in Home Assistant — «inverno», «da controllare», «piano di
sotto» — sono il modo più diretto che hai di dire a HIRIS cosa conta per te.
Venivano lette, salvate, e mai usate: dovevi ripetere a parole ciò che avevi già
scritto una volta.

Adesso compaiono quando chiedi di un'area, di un dispositivo o di un'entità, e
puoi cercarci dentro: «le cose etichettate inverno» funziona.

### L'unità dei ricordi si deduce davvero

«Il frigo lo tengo fra 3 e 5» — fra 3 e 5 cosa? HIRIS provava a dedurlo
dall'entità a cui il ricordo è agganciato, ma cercava l'unità in un posto dove
Home Assistant la scrive solo se l'hai forzata a mano: su questa casa, mai. La
deduzione non è quindi mai scattata, e taceva invece di dirlo.

Adesso legge l'unità da dove c'è davvero. E la legge allo stesso modo dalla chat
e dalla pagina dei ricordi: prima lo stesso ricordo, corretto dalla stessa
persona, usciva diverso a seconda di dove lo correggevi.

### Smette di parlare inglese quando non sa la parola

Il digesto conta le cose per tipo. I tipi che non sapeva nominare li scriveva
com'erano: «4 water_heater», «2 lawn_mower», «3 input_number». Ne conosceva 17.

Adesso ne conosce 63 — tutte le tipologie che Home Assistant dichiara, più gli
helper che crei tu — e sono proprio quelle meno ovvie, dove una parola inglese
aiuta meno.

### Due chiamate in meno a ogni avvio

A ogni avvio e a ogni riconnessione HIRIS costruiva una mappa delle aree che
nessuno leggeva — e che per giunta sbagliava: fondeva due stanze omonime su piani
diversi e non vedeva le entità che prendono la stanza dal proprio dispositivo. La
mappa giusta la costruisce già l'anagrafe. Via quella, e via il lavoro.

### Un allagamento non è più «un sensore acceso»

Il difetto più grave trovato dalla revisione, e stava lì da sempre.

Il comando con cui HIRIS legge le entità da Home Assistant **non manda la
classe del sensore**. Non «a volte»: mai. HIRIS credeva di saperla, e la usava
per decidere cosa annunciare — così *nessun* sensore binario è mai entrato in
«Notevole adesso». Un allagamento, un principio d'incendio, il monossido di
carbonio: HIRIS li leggeva e non li diceva. E se glielo chiedevi, un sensore di
perdita d'acqua bagnato rispondeva «acceso» — che per una persona significa
«funziona».

La classe c'era già, in memoria, negli stessi dati che HIRIS scarica a ogni
avvio. Adesso la legge da lì, senza nessuna chiamata in più.

### Le etichette col loro nome

Home Assistant nei registri mette gli identificatori delle etichette, non i
nomi: «Da controllare» viaggia come `da_controllare`. HIRIS mostrava quello — una
parola che non hai mai scritto, e che non cambierebbe nemmeno rinominando
l'etichetta. E la ricerca funzionava solo per le etichette di una parola sola.

### Le stesse cose da tutte le porte

Chiedere di un'area, di un dispositivo o di una singola entità dava risposte
diverse sulla stessa entità: da una porta lo stato, da un'altra l'unità di
misura senza il valore, dall'altra ancora l'integrazione. Adesso passano tutte
per lo stesso punto.

E l'unità di un ricordo ancorato a una stanza ora si deduce anche quando il
sensore prende la stanza dal proprio dispositivo — che è il caso normale, non
l'eccezione: prima «in cucina non sotto i 20» si archiviava come «da 20» nudo.

### Un allagamento adesso lo dice

Il difetto più grave che questa revisione ha trovato, e c'era da sempre.

Il comando con cui HIRIS legge le entità da Home Assistant non manda la classe
del sensore — mai, non «a volte». HIRIS la usava per decidere cosa vale la pena
dirti, così **nessun sensore binario è mai entrato in «Notevole adesso»**: un
allagamento, un principio d'incendio, il monossido, una finestra rimasta aperta.
Li leggeva e taceva. E se glielo chiedevi, un sensore di perdita bagnato
rispondeva «acceso» — che per una persona significa «funziona».

La classe era già in memoria, negli stessi dati che HIRIS scarica a ogni avvio.

### Le tue parole tornano a funzionare

Gli **alias** delle entità — «la lampada della nonna» — erano vuoti su ogni
casa, per la stessa ragione. Cercarli non trovava niente. Adesso HIRIS li chiede
con il comando giusto.

Le **etichette** uscivano col loro identificatore interno (`da_controllare`)
invece che col nome che hai scritto tu.

### Perché una cosa non risponde

Home Assistant sa già dirti che un'integrazione non è partita, e perché. HIRIS
buttava il motivo: adesso lo conserva e lo dichiara. «Perché la telecamera del
giardino non risponde?» ha una risposta.

E ogni area di Home Assistant può dichiarare **quale sensore è la temperatura di
quella stanza**: HIRIS lo ignorava e doveva indovinare fra tutti quelli presenti.

### Un ricordo non si cancella più da solo

Correggere un campo qualunque di un ricordo — «detto da» — poteva cancellarne la
forza, in silenzio, se la pagina non riconosceva un valore. La memoria è l'unico
archivio che non si ricostruisce da nessuna parte: quel dato non tornava.

### Il resto

Molte cose che HIRIS sapeva e non diceva: da quale integrazione viene un'entità,
se è nascosta, marca e modello di un dispositivo, l'unità accanto a un valore
dopo un comando, il nome che hai dato alla casa. E parecchie regole che
esistevano in due o quattro copie destinate a divergere — fra cui quella che
decide se stai usando l'abbonamento o stai pagando a consumo.

### «Spegni tutto in cucina» adesso spegne tutto

Prima HIRIS doveva raccogliere gli identificatori uno per uno e passarli a mano.
Se ne perdeva uno — e su una stanza con quindici cose ne perdeva uno — spegneva
quattordici cose e **ti diceva di averle spente tutte**.

Adesso la stanza, il piano, l'etichetta o il dispositivo li passa così come
sono, e a risolverli è Home Assistant, che è l'unico a saperli tutti. L'esito
dice cosa ha toccato davvero: se qualcosa è rimasto fuori, te lo dice e ti dice
perché.

### Le categorie di Home Assistant servono a qualcosa

Come le etichette: HIRIS le leggeva con quattro chiamate a ogni ricostruzione e
non le usava. Adesso compaiono quando chiedi di una cosa, e puoi cercarci
dentro.

### Una pagina per vedere la casa come la vede HIRIS

Nuova pagina «Albero della casa»: piani, aree ed entità come HIRIS le ha capite.
Serve a una cosa sola, ed è la ragione per cui esiste: **accorgerti quando ha
capito male.** Le sei ragioni diverse per cui una cosa può restare fuori da una
stanza — non ha area, ha un'area che non esiste, il registro non ha risposto —
restano sei frasi distinte, non un unico «non si sa».

### «Perché si è accesa la luce del corridoio?»

HIRIS leggeva il comportamento della casa da due file — `automations.yaml` e
`scripts.yaml` — e credeva di conoscerlo tutto. Non vedeva i pacchetti, gli
`!include`, le cartelle, le scene né i gruppi: cioè tutto quello che una casa
cresciuta usa davvero.

Adesso può chiedere a Home Assistant **chi tocca una cosa**, e HA risponde
guardando tutto ciò che ha caricato, ovunque sia scritto. Serve a due domande:
perché è successo qualcosa, e — prima di cambiare — cosa smetterebbe di
funzionare.

### «C'è qualcosa che non va in casa?»

Home Assistant tiene un registro dei problemi che ha già diagnosticato, con la
gravità e con la versione in cui qualcosa si romperà. HIRIS non lo leggeva:
sapeva solo contare le cose che non rispondono.

Adesso lo legge, e sceglie cosa dirti. I problemi minori non finiscono in ogni
risposta — ma **ti dice quanti ne ha taciuti**, così sai che esistono. Un
avviso ripetuto ogni volta smette di essere letto, e il giorno del guasto vero
non se ne accorge nessuno.

Fa eccezione un avviso minore con una **scadenza**: quello non è un consiglio,
diventerà un guasto da solo, e l'unico momento in cui saperlo serve è prima.

Ciò che hai già ignorato in Home Assistant resta ignorato: l'hai già deciso tu.

### HIRIS controlla se la casa che racconta è la casa che c'è

È la cosa nuova di questa versione, e non aggiunge conoscenza: aggiunge un
**secondo parere**.

HIRIS si costruisce una copia della tua casa leggendo i registri di Home
Assistant — piani, stanze, dispositivi, cose. Finora quella copia era
un'affermazione che nessuno controllava: se una stanza conteneva qualcosa che
HIRIS non le attribuiva, non c'era modo di accorgersene *se non sbagliando una
risposta davanti a te*.

Adesso, ogni quarto d'ora, HIRIS prende alcune stanze e chiede a Home Assistant
cosa ci sia dentro davvero. Se le due risposte combaciano **non dice niente** —
un avviso che compare sempre smette di essere letto. Se non combaciano lo dice,
e distingue i due casi, perché non sono la stessa cosa:

- **HIRIS ne ha di meno** — la sua copia è più vecchia della casa;
- **HIRIS ne ha di più** — la sua copia afferma qualcosa che Home Assistant non
  conferma. È il caso peggiore: è così che nasce una risposta sbagliata detta
  con sicurezza.

E se non è riuscito a controllare, dice quello — non «combaciano». Ogni volta ti
dice **quante stanze ha guardato** sul totale: un controllo parziale che si
spaccia per completo sarebbe peggio di nessun controllo.

## [3.5.0] — Sapere in che unità, e smettere di dirti come si chiamano gli attrezzi (2026-08-17)

Quattro cose, nate da una revisione che ha confrontato ciò che HIRIS sa di Home Assistant con
ciò che Home Assistant è davvero.

### HIRIS sa in che unità misura la tua casa

Prima leggeva `72` e non sapeva se fossero gradi Celsius o Fahrenheit. L'unità c'era — Home
Assistant la manda, e HIRIS la conservava — ma **si fermava prima di arrivare al modello**: chiedere
lo stato di una stanza restituiva numeri nudi.

Non basta sapere che la casa è metrica: Home Assistant converte le unità **solo la prima volta che
un sensore viene aggiunto**, quindi conta l'unità di ogni singola entità. È quella che adesso
viaggia, da tutte le porte con cui HIRIS guarda le cose.

### I nomi degli attrezzi non si scrivono più in chat

Sotto le risposte comparivano delle targhette coi nomi degli strumenti usati — e cliccandole si
aprivano i loro **argomenti**: per un ricordo, il testo del ricordo; per un comando, gli
identificatori delle entità di casa.

Non era un difetto: erano state aggiunte apposta l'11 agosto, perché su abbonamento non si vedeva
se un ricordo fosse stato davvero salvato. **Quel bisogno resta valido**, quindi l'informazione non
è stata tolta ma spostata: adesso finisce nei log dell'add-on a livello di dettaglio, e **solo i
nomi, mai gli argomenti**.

Stesso trattamento per un messaggio d'errore che finiva nei log a livello normale e poteva
contenere pezzi della tua casa.

### Un servizio appena installato funziona subito

Installando un'integrazione nuova, per **cinque minuti** HIRIS rispondeva *«questo servizio non
esiste in questa casa»* — una frase falsa detta con sicurezza, perché rileggeva l'elenco dei
servizi solo a scadenza. Adesso lo rilegge quando Home Assistant annuncia che qualcosa è cambiato.

### Pulizia

Sei funzioni che nessuno chiamava più sono uscite. Due che *sembravano* morte sono rimaste, e la
ragione è scritta accanto: una è un rimedio di sicurezza scollegato — va ricollegato, non
cancellato — e l'altra fa un lavoro inutile ma da dentro codice vivo.

Suite: **1792 Python · 175 JavaScript**.

## [3.4.0] — Il vocabolario delle tipologie (2026-08-16)

**HIRIS smette di chiamare «acceso» un allagamento.**

### Il fatto da cui nasce

Alla domanda *«lo stato della casa in generale, luci accese, temperature»* HIRIS aveva risposto
elencando nove stanze su sedici, dichiarando di aver **esaurito il limite di chiamate** e
concludendo che nessuna luce era accesa.

La risposta era onesta e incompleta. Ma la cosa importante è **perché**: l'informazione era già
nel suo prompt, e non riusciva a leggerla.

### Cosa non funzionava

La sezione «Notevole adesso» decideva cosa fosse notevole guardando **solo lo stato**, mai il tipo
di cosa. Su questa casa: **300 elementi su 845**. Dentro c'erano 119 entità guaste, 47 telefoni
«a casa», 18 automazioni *abilitate* e 99 interruttori — di cui **90 che Home Assistant stesso
dichiara essere di configurazione o diagnostica**.

Con 300 elementi il dettaglio individuale sparisce e resta il raggruppamento. HIRIS sapeva **che**
due luci erano accese, non **quali** — e andava a cercarle stanza per stanza finché finivano i giri.

### Cosa cambia

HIRIS impara **cosa significano i valori**, con i significati che Home Assistant dichiara:

| prima | adesso |
|---|---|
| «1 sensore binario (acceso)» | «**bagnato**» — è una perdita d'acqua |
| «1 sensore binario (acceso)» | *(tace)* — è un movimento in corridoio, vero per trenta secondi |
| 18 automazioni fra le «cose accese» | *(tacciono)* — `on` significa abilitata |
| 76 righe di entità guaste | **una riga**: «77 entità non rispondono» |

**Sull'impianto di prova: da 300 elementi a 12, e i nomi tornano.** «Lavanderia: lavatrice accesa»,
«Cucina: forno acceso» — HIRIS lo ha nel prompt di ogni messaggio, senza andare a guardare.

### Le cose nascoste

Un'entità che hai nascosto in Home Assistant **non entra più** in «Notevole adesso»: è una tua
scelta e HIRIS la rispetta.

**Ma continua a saperle.** Il nucleo dichiara quante sono, e se le chiedi te le mostra: *«non la
annuncio»* e *«non so che esiste»* sono due cose diverse.

### Una correzione che vale da sola

Il rilevatore di **monossido di carbonio** non entrava fra le cose notevoli: la sua classe era
scritta col nome sbagliato — `co` invece di `carbon_monoxide` — perché la documentazione elenca i
nomi interni e non i valori. **È l'unica delle 28 classi in cui i due differiscono**, ed era
proprio quella dell'unico gas che uccide. Trovata da una revisione indipendente, corretta, e ora
coperta da una prova su **tutte** le classi di allarme.

Suite: **1788 Python · 175 JavaScript**.

## [3.3.0] — Il cancello del rilascio (2026-08-15)

**Questa versione non cambia niente di quello che vedi.** Cambia il modo in cui le versioni
successive verranno pubblicate — e un paio di cose dentro l'immagine.

### Il fatto da cui nasce

`hiris/Dockerfile` porta scritta, per esteso, la disciplina del pin della CLI del ponte: *«le
patch non arrivano più da sole […] la riga va guardata a ogni giro di rilascio»*. Non è stata
guardata né nella 3.0.0, né nella 3.1.0, né nella 3.2.0.

**Una disciplina scritta non è una disciplina eseguita.** Una nota si legge solo se qualcuno va a
cercarla, e al momento del rilascio nessuno ci va.

### Cosa c'è adesso

`.githooks/pre-push` si sveglia **solo** quando il push contiene un cambio di versione — riconosce
il rilascio dal contenuto, non dalle intenzioni — e ferma il push finché non hai guardato: la CLI
del ponte, le azioni della CI, un major nuovo sopra un tetto delle dipendenze, e i pacchetti
installati sotto i pavimenti dichiarati.

Non fa domande: si ferma, stampa il quadro, e la risposta è un atto —
`HIRIS_COMPONENTI_OK=1 git push`. Un componente allineato non compare mai: un elenco che dice
sempre qualcosa è un elenco che si smette di leggere.

Si attiva una volta per clone: `git config core.hooksPath .githooks`.

### Cosa ha trovato il primo giorno

Cinque cose, di cui **due che nessuno sapeva**:

| | |
|---|---|
| `openai` **3.1.0** esisteva, e il tetto `<3.0.0` la escludeva | tetto alzato a `<4.0.0`, suite verde con la 3.1.0 installata |
| l'ambiente di sviluppo girava **sotto** i pavimenti dichiarati (`anthropic` 0.40 contro `>=0.87`) | allineato: la suite locale provava qualcosa di diverso da CI e dall'immagine |
| tre azioni della CI indietro di un major | portate a `v7`; l'avviso «Node.js 20 è deprecato» non compare più |
| la CLI del ponte ferma cinque patch indietro | portata a **2.1.233** |

### Dentro l'immagine

- **CLI del ponte `2.1.228` → `2.1.233`.** Cinque patch, stessa minor. Il numero non può vedere
  l'unica cosa che conta — se la CLI nuova smettesse di esporre gli strumenti della casa, HIRIS non
  si romperebbe: **risponderebbe senza saperli usare**. Si verifica nel log, riga «init del ponte».
- **`openai` fino alla 4** invece che fino alla 3: la linea 3 era esclusa in silenzio.

Suite: **1767 Python · 175 JavaScript**. Censimento: 0 opzioni non lette.

## [3.2.0] — Il modello del piano (2026-08-15)

**Il Piano Claude Max sceglie il suo modello.** Prima non poteva, e la ragione era scritta
nel codice: il modello del piano non era un valore suo, era un *effetto* del modello di
Claude API. I tre alias nel pannello erano spenti apposta — un controllo che non salva è
peggio di un controllo assente.

### Cosa cambia, in una riga

**Un campo solo serviva due economie opposte.** Su Claude API si paga a token, e `haiku` è la
scelta frugale; sul piano il modello **non costa di più**, e `opus` è la ragione per cui il
piano esiste. Su questa casa il risultato si vedeva: il piano già pagato rispondeva con
`haiku`, perché quel valore era stato scelto per l'altro provider.

Da questa versione `ponte.modello` è un campo suo. Cambiare il modello di Claude API non
tocca più il piano, e viceversa.

**Il giorno dell'aggiornamento non cambia niente sotto di te:** all'avvio HIRIS scrive nel
campo nuovo, **una volta sola**, l'alias che il piano stava già usando. Poi vai nella pagina
Modelli e scegli.

### E l'elenco di Claude API si legge davvero

La pagina diceva che Anthropic non pubblica un elenco di modelli, e quei tre nomi erano
scritti a mano nel sorgente. **È falso:** `GET /v1/models` esiste. Adesso si legge dal vero,
e la lista scritta a mano resta solo come riserva — dichiarata per quello che è.

| Prima | Adesso |
|---|---|
| i tre alias del piano erano spenti, e la spiegazione mandava sulla riga di Claude API | si scelgono lì, e la scelta non cambia quanto spendi |
| cambiare il modello di Claude API cambiava anche quello del piano, senza dirlo | sono due valori indipendenti |
| l'elenco di Claude API erano tre nomi scritti a mano, presentati come tutto ciò che esiste | letti da `api.anthropic.com`, con la provenienza dichiarata |
| lo stesso modello veniva ricalcolato in due file, con la stessa regola scritta due volte | un campo, letto |

### Cosa si perde, ed è dichiarato

**Senza una chiave API di Claude non si sfogliano più i suoi modelli.** Erano voci inerti —
senza chiave quel provider non entra nella catena — e da questa versione non servono più al
piano, che ha il suo campo. Ma era una capacità che c'era.

### Sotto il cofano

`modello_cli` ha cambiato mestiere: da traduttore chiamato a ogni turno, in due file diversi,
a **validatore del campo, in un posto solo**. Il segno di migrazione `piano_seminato` sta
fuori da ciò che una PUT può riscrivere: la semina deve accadere una volta, non rivalutarsi a
ogni avvio.

Suite: **1737 Python · 175 JavaScript**. Censimento: 39 reperti, **0 opzioni non lette**.

## [3.1.0] — Ciò che non si sa di poter chiedere (2026-08-14)

**Dopo l'aggiornamento, svuota una volta i dati del sito.** È l'ultima volta che serve: da
questa versione l'interfaccia si accorge da sola di essere più vecchia del server e te lo
dice. Non può farlo retroattivamente, perché una pagina vecchia carica anche il codice
vecchio, che il controllo non ce l'ha.

### Cosa cambia, in una riga

HIRIS non trovava cose che Home Assistant ti mostra per nome. Su questa casa **83 entità**
hanno il nome vuoto nel registro — sia `name` sia `original_name` — e HIRIS costruiva lo
spazio di ricerca solo su quelli: nessun nome, nessun termine, **entità inesistente**. Le
abat-jour sono costate quattro ricerche a vuoto prima di essere trovate per un'altra strada.

Da oggi il ripiego è il **`friendly_name`**, cioè la parola che Home Assistant mostra a
schermo e che una persona userebbe parlando — **marcato come dedotto**, mai spacciato per un
nome scelto da te.

### Le cose che prima non si potevano sapere

| Prima | Adesso |
|---|---|
| `cerca` non trovava le entità senza nome nel registro | le trova, e dichiara che il nome è **dedotto** |
| «non c'è niente con quel nome» e «non ho potuto guardare» erano la stessa lista vuota | sono due risposte diverse, e la seconda dice **perché** |
| i risultati erano identificatori opachi: cercando «luci» tornava `sensor.lights` e niente diceva che è un **contatore** | ogni candidato porta il **nome** e il **dominio** |
| `guarda` rispondeva `nome: null` anche quando il nome c'era, a schermo | lo dichiara, su entità, aree e dispositivi |
| un registro che non rispondeva stampava **il nome del comando** — che sapevamo già | dice il motivo di Home Assistant, e distingue *rifiutato*, *forma inattesa* e *mai partito* |
| il registro delle integrazioni non rispondeva mai | **chiedevamo un comando che in Home Assistant non esiste**: corretto |
| una riga di mappa diceva «4 valve» senza dire se erano quattro cose o un irrigatore solo | lo annota, quando il raggruppamento *è* l'informazione |

### E due cose che si sentono

**La ricerca è trenta volte più veloce.** L'indice dei nomi veniva ricostruito da zero — e
buttato — a **ogni** chiamata: sulla scala di questa casa, **300 ms** per ricerca, di cui il
95% speso a ricompilare le stesse espressioni. Ora si riusa finché la casa non cambia:
**9,9 ms**. Nel caso delle abat-jour, quattro ricerche in un turno, è oltre un secondo
risparmiato.

**L'interfaccia dice quando è vecchia.** Se la pagina che stai guardando viene da una
versione diversa da quella in esecuzione, si ricarica **una volta sola** e, se il
disallineamento resta, te lo scrive invece di lasciarti davanti a funzionalità che
sembrano mancare.

## [3.0.0] — La pagina di configurazione custodisce, e non decide più (2026-08-14)

**⚠️ Aggiorna solo dopo aver avviato almeno una volta la 2.5.0.** Questa versione toglie
**quattordici opzioni** dalla configurazione dell'add-on. La 2.5.0 ne ha copiato i valori
dentro HIRIS al suo primo avvio: se la salti, quei valori non ci sono, e HIRIS riparte dai
suoi predefiniti. Non è una raccomandazione — è l'unico modo che c'è di non perderli, e
Home Assistant scarta le opzioni che non esistono più **prima** che HIRIS possa leggerle.

### Cosa cambia, in una riga

Fino a ieri la pagina «Configurazione» dell'add-on faceva due lavori: **custodiva** le
credenziali e **prendeva decisioni** — quali provider usare, in che ordine, se accendere il
ponte, quale modello di Ollama, quanti giorni tenere le conversazioni. Da oggi ne fa uno
solo. Le decisioni si prendono dove se ne vede l'effetto: nella **pagina Modelli** dentro
HIRIS, e in **«Impostazioni chat»**.

Il motivo non è l'ordine: è che una decisione presa in un posto e mostrata in un altro
**può divergere**, e ogni volta che è divergita la pagina ha detto una cosa mentre il
prodotto ne faceva un'altra. Cinque interruttori dicevano quali provider erano «attivi»
mentre a decidere era la catena; il ponte risultava acceso mentre l'archivio diceva di no.
Ora c'è un valore solo per ogni cosa, e sta dove si guarda.

### Le quattordici opzioni che escono, e dove si decide adesso

| Non c'è più | Si decide |
|---|---|
| «Provider · Claude API», «· OpenRouter», «· OpenAI», «· Ollama», «· Piano Claude Max» (i cinque interruttori) | **pagina Modelli**: un provider è usato se e solo se sta in catena |
| «Ordine di ripiego fra i provider accesi» | **pagina Modelli**: le frecce, e i tre preset «Rifai la catena» |
| «OpenRouter — nascondi i modelli gratuiti» | **pagina Modelli**: la casella nel pannello del modello di OpenRouter |
| «Ponte — accendi il ponte» | **pagina Modelli**: il bottone **«Mettilo primo»** in cima (vedi sotto) |
| «Ponte — quanto aspettare una risposta» e «— quanti messaggi al giorno» | l'archivio di HIRIS (`/data/models_config.json`) — **vedi l'avvertenza qui sotto** |
| «Ollama — nome del modello» | **pagina Modelli**: si clicca il modello nella riga di Ollama |
| «Ollama — quanto aspettare una risposta» | l'archivio di HIRIS — **vedi l'avvertenza qui sotto** |
| «Per quanti giorni tenere le conversazioni» | **Impostazioni chat**, dentro HIRIS |
| «Avanzate · promemoria porta 8099» | **niente: esce dal prodotto** — non apriva niente, scriveva sette righe di promemoria nel registro. Ad aprire la porta è la sezione **Rete** di Home Assistant, e adesso è la sua descrizione a dire cosa comporta |

**Cosa resta in «Configurazione»:** le quattro credenziali (chiave Claude API, token del
Piano Claude Max, chiave OpenRouter, chiave OpenAI), l'**indirizzo** di Ollama, il tema, i
due campi degli embedding (che continuano a non fare niente, e lo dicono), e le tre voci
avanzate — registro, token delle API interne, reti riconosciute come ingress.

### ⚠️ Tre numeri che, per adesso, non si cambiano da nessuna parte

`ponte.scadenza_min` (quanto si aspetta il Piano Claude Max), `ponte.tetto_giornaliero`
(quanti messaggi al giorno) e `ollama.timeout_s` (quanto si aspetta Ollama) **funzionano** e
valgono il numero che avevi. Ma la pagina Modelli non ha ancora il campo per cambiarli, e
l'opzione dell'add-on non c'è più: da questa versione si toccano solo con una PUT su
`/api/models/config`. **È un debito dichiarato**, era già scritto nella 2.5.0, ed è la prima
cosa della fetta successiva.

### ⚠️ Il ponte è l'unico valore da controllare dopo l'aggiornamento

**Se dopo l'aggiornamento il ponte risulta spento mentre il token del Piano Claude Max c'è,
la chat passa dalla catena, a consumo.** È l'unica perdita di comportamento di questa
versione, e si ripara con un click. Ci si arriva in due modi, e vale la pena conoscerli
tutti e due perché il secondo è più largo del primo.

**Il primo: l'implicazione che esce.** Fino alla 2.5.0 l'interruttore «Provider · Piano
Claude Max» **accendeva il ponte da sé** quando c'era il token. Quell'implicazione esce
insieme all'interruttore: da oggi il ponte ha un valore solo, e chi aveva il piano acceso
ma «Accendi il ponte» spento non ha più niente che glielo accenda.

**Il secondo: la finestra della copia.** La 2.5.0 ha copiato dentro HIRIS il valore che
l'opzione aveva **al suo primo avvio**, e una volta sola — ripetere la copia a ogni riavvio
avrebbe fatto vincere per sempre l'opzione dell'add-on sulla scelta fatta nella pagina
Modelli. Delle quattordici opzioni, **due sole restavano vive dopo quel primo avvio**:
«Accendi il ponte» e «Provider · Piano Claude Max». Le altre dodici erano già lette
dall'archivio, e per loro la copia è definitiva.

Quindi: **se hai acceso il ponte DOPO il primo avvio della 2.5.0** — dalla casella «Accendi
il ponte» o dall'interruttore «Provider · Piano Claude Max» — quell'accensione ha funzionato
nella 2.5.0 e **non è mai arrivata nell'archivio**. La 3.0.0 legge l'archivio, e lo trova
spento. Chi invece aveva già il ponte acceso prima di quel primo avvio ha il valore giusto
dentro HIRIS, e non deve fare niente.

**Come si controlla, in dieci secondi:** si apre la pagina **Modelli** dentro HIRIS. Se il
piano è al suo posto, in cima non compare nessuna riga sul Piano Claude Max. Se invece c'è
scritto «Il Piano Claude Max ha il token, lo paghi, ed è fuori dalla catena», accanto c'è il
bottone che lo rimette primo.

Non succede in silenzio. All'avvio, nel registro dell'add-on:

> Hai il token del Piano Claude Max, ma il ponte è spento: le risposte passano dalla catena,
> a consumo. Il ponte non si accende più da un'opzione dell'add-on — si accende nella pagina
> Modelli di HIRIS, col bottone accanto alla riga «Il Piano Claude Max ha il token, lo
> paghi, ed è fuori dalla catena».

E in cima alla pagina Modelli, con il bottone accanto. **Un click, e il piano torna primo.**

### «Mettilo primo»: il gesto che mancava

Il caso che ha fatto nascere questa fetta — piano pagato, fermo, e la chat che spende a
consumo — la pagina Modelli lo **leggeva** già per intero dalla 2.5.0, e lo **correggeva a
metà**: diceva «Il Piano Claude Max ha il token, lo paghi, ed è fuori dalla catena» e poi
mandava in «Configurazione» ad accendere un interruttore. Il bottone non si poteva
costruire, perché il ponte veniva dall'ambiente e un salvataggio sarebbe stato accettato e
buttato via al riavvio successivo.

Adesso il ponte vive nell'archivio, e il bottone c'è: **«Mettilo primo»** accanto a quella
riga, e **«Togli il piano dalla catena»** quando il ponte è acceso. Nessuno dei due chiede
un riavvio — comprese le due cose che prima lo chiedevano davvero: il turno successivo
prende la strada nuova, e **il lavoratore che risponde sul piano parte e si ferma da solo**.

Chi teneva il ponte acceso e non lo usava ci guadagna anche in silenzio nel registro: prima
quel lavoratore interrogava la coda ogni tre secondi finché l'add-on non veniva riavviato,
e in due ore scriveva venticinquemila righe.

### Il messaggio di primo avvio dice adesso anche il secondo gesto

Il 503 «Nessun provider AI configurato» mandava a incollare una credenziale e basta. Da
quando un provider è usato **se e solo se sta in catena**, incollare la chiave non basta
più: il messaggio adesso dice anche dove metterlo in catena, e nomina i campi con i nomi
che hanno davvero.

### Per chi aggiorna: cosa NON devi fare

Non devi ricompilare niente e non devi riscrivere nessuna configurazione. **Dodici dei
quattordici valori che avevi sono già dentro HIRIS dal primo avvio della 2.5.0**, e non
vanno rimessi a mano: la pagina «Configurazione» sarà più corta, e i campi spariti non sono
stati persi — sono altrove, e ogni riga di questa nota dice dove.

**L'unica cosa da guardare è il ponte**, per la ragione spiegata più su: è l'unico dei
quattordici la cui copia poteva essere più vecchia di quello che stavi usando davvero. Si
apre la pagina Modelli, e se in cima c'è la riga sul Piano Claude Max si preme il bottone
accanto. Se quella riga non c'è, non c'è niente da fare.


## [2.5.0] — La pagina Modelli smette di mentire, e il piano non è più un vicolo cieco (2026-08-14)

**⚠️ Due cose cambiano quanto spendi, e vanno lette prima di aggiornare.** Il modello
della chat **non si sceglie più** in «Impostazioni chat». E quando il Piano Claude Max non
risponde, **il turno passa a un provider a pagamento** invece di andare perso. Entrambe
sono spiegate qui sotto, sotto «Le due cose che cambiano il costo».

### Cosa si vedeva

La pagina Modelli era **vera riga per riga e falsa nel complesso**. Diceva tre cose:

> Claude API: **Attivo** · Abbonamento: **Disattivato** · OpenRouter: **Attivo**

Tutte e tre corrette. E non metteva mai in relazione le tre cose — non diceva **chi
risponde**, non diceva **in che ordine**, non diceva **quanto costa**. Su un impianto con
un Piano Claude Max pagato, una chiave Claude a credito esaurito e un OpenRouter a
consumo, quella pagina si leggeva come «tutto a posto», e nel frattempo ogni singolo
messaggio faceva una chiamata fallita alla chiave scarica e poi finiva su un provider a
pagamento — **mentre l'abbonamento già pagato restava fermo**. Si pagava due volte per non
usare il piano che si era già comprato.

E la parola che teneva insieme l'inganno era **«Attivo»**: significava «l'interruttore è
acceso e la credenziale c'è», e si leggeva «funziona». Una chiave a credito esaurito era
«Attivo» per settimane.

### Cosa si vede adesso

**Una frase, in cima alla pagina**, prima di ogni altra cosa — e sotto, la catena. Sul
caso concreto di oggi (chiave Claude API a credito zero in testa, piano pagato e fermo,
OpenRouter a consumo) è questa, parola per parola:

> **Il prossimo messaggio va a Claude API, con claude-sonnet-4-6, a consumo.**
>
> Il Piano Claude Max ha il token, lo paghi, ed è fuori dalla catena.
>
> **01 LA CATENA**
> 1. Claude API · claude-sonnet-4-6 · a consumo — *ha rifiutato le ultime 40 richieste —
>    credito esaurito (400), 3 min fa*
> 2. OpenRouter · anthropic/claude-sonnet-4-6 · a consumo — *ha risposto 2 min fa*

**Attenzione a cosa dice davvero la frase in cima: chi viene PROVATO per primo, non chi
risponde.** Nel caso qui sopra a rispondere è OpenRouter — Claude API rifiuta e il turno
scende — ma la frase nomina Claude API, perché è lui il primo anello. Che stia rifiutando
lo dice la sua riga di stato, tre righe sotto, ed è misurato: la frase in cima non guarda
ancora gli esiti osservati. **È un debito dichiarato**, non un caso limite: la riga più
prominente del prodotto risponde a «chi viene provato per primo» e il suo titolo dice «chi
risponde». Si chiude passando gli esiti a chi compone la frase, ed è una fetta sua.

La catena dice chi risponde per primo, chi dopo, con che modello, a che costo, e che cosa
ha fatto davvero l'ultima volta che gli è stato chiesto qualcosa. Si riordina con le
frecce, si toglie con una ✕, si aggiunge con «Usa».

**La parola «Attivo» è uscita dal prodotto.** Al suo posto ci sono cose misurate: «in
catena» o «fuori dalla catena» (che è una posizione, non un'opinione), e la riga di stato,
che riferisce l'ultimo esito **osservato** — «ha rifiutato le ultime 12 richieste — chiave
rifiutata (401), 8 min fa», oppure «ha risposto, 2 min fa». Se un provider non è mai stato
interrogato, la riga tace: non c'è una terza parola che finga di sapere.

### Le due cose che cambiano il costo

**1. Il modello non si sceglie più in «Impostazioni chat».** Quel campo scavalcava l'intera
pagina Modelli: sceglieva il provider da sé, saltava la catena e annullava ogni ripiego.
Adesso il modello si sceglie **per provider**, cliccandolo nella sua riga della pagina
Modelli — e ogni provider mostra **il suo**, con i suoi identificatori. Se avevi un modello
fissato lì, **non viene migrato**: la chat usa la catena, e il vecchio valore sparisce dal
file al primo salvataggio (una riga nel registro dell'add-on lo dice, col valore che
c'era). **Se avevi fissato un modello, ricontrolla la riga di Claude API nella pagina
Modelli**: è lì che quella scelta vive adesso.

**2. Quando il piano non risponde, il turno passa al provider successivo.** Fino a ieri il
Piano Claude Max era un **bivio**: o rispondeva lui, o il messaggio si perdeva dopo cinque
minuti con un errore. Adesso è il **primo anello** di una catena: se non risponde entro la
scadenza, se non ha il token, o se ha esaurito il tetto giornaliero, il turno **scende al
successivo** — che, se hai un provider in catena, è quasi sempre uno **a consumo**. La
risposta arriva, ma la paghi. (Se sotto il piano non c'è nessuno, la pagina te lo dice a
lettere chiare, in cima: *«il turno non ha dove andare»*.)

Per questo **ogni ripiego si annuncia**, in chat, sotto la risposta, ogni volta:

> *Il Piano Claude Max non ha risposto in tempo: ha risposto OpenRouter, a consumo.*

Non è un allarme e non dice perché — dice che cosa è successo e chi ha risposto al suo
posto. Un passaggio dal forfait al consumo che nessuno annuncia si scopre a fine mese.

**Conseguenza diretta:** l'errore **«Limite giornaliero di messaggi raggiunto»** non
compare più. Quel turno adesso riceve una risposta, e la riceve **a pagamento**.

### Il resto

- **Un gesto ha effetto sul messaggio successivo.** Riordinare la catena, togliere un
  provider, cambiare il modello: prima alcune di queste cose si applicavano solo al
  riavvio dell'add-on — e la didascalia che lo prometteva **era sbagliata**, non
  imprecisa: sul ponte il modello cambiava subito, sull'API no. Adesso vale sempre la
  stessa regola: **quello che salvi vale dal messaggio dopo**, senza riavviare.
- **Un provider è usato se e solo se sta in catena.** Quattro dei cinque interruttori
  «Provider: acceso/spento» della configurazione dell'add-on **non decidono più niente**:
  erano la seconda rappresentazione dello stato, ed è quella che permetteva alla pagina di
  mentire. Restano a schermo per un rilascio ancora (vedi «Cosa devi rifare a mano»).
  **L'eccezione è `provider_subscription`**, che continua ad accendere il ponte: per il
  piano, l'interruttore che conta è ancora quello, insieme a `ponte.attivo`. **I due non
  sono intercambiabili**: `ponte.attivo` accende il ponte da solo, `provider_subscription`
  **solo se il token del piano c'è già**. Se stai accendendo il piano, incolla prima il
  token: altrimenti quell'interruttore non fa niente e non lo dice nessuno.
- **La lista dei modelli si legge quando serve.** Il pannello di un provider interroga
  quel provider **in quel momento**, dice se ci è riuscito e da dove arriva la lista.
  Prima la pagina interrogava tre provider a ogni apertura, per un elenco che quasi
  nessuno apriva.
- **Se avevi già riordinato la catena a mano**, quell'ordine si tiene **così com'è**: la
  migrazione non lo tocca. Ma la vecchia regola vi accodava da sé i provider credenziati
  che non ci avevi messo, e quell'accodamento **non c'è più** — se ti aspetti di trovarci
  qualcuno che non avevi scritto tu, adesso sta in «02 Fuori dalla catena», e ci si
  rimette con «Usa». (Il registro dell'add-on lo elenca: «Provider con credenziale FUORI
  dalla catena».)
- **Ollama con l'indirizzo ma senza modello** adesso si vede: sta in catena, ma la pagina
  dice che gli manca il modello e non lo fa riordinare finché non gliene dai uno. Prima
  poteva stare in catena senza niente dietro.
- **Il messaggio di benvenuto a chi non ha ancora configurato niente** nomina finalmente i
  campi **come si chiamano davvero**. Citava quattro etichette di una versione precedente —
  «Attiva provider: Abbonamento (Claude Max)» e le altre tre — e mandava chi aveva appena
  installato HIRIS a cercare quattro campi che nella sua pagina non esistevano.
- **Le impostazioni della chat** hanno guadagnato i **giorni di conservazione** della
  cronologia — che erano un'opzione dell'add-on — e dicono, finalmente, il **secondo
  lavoro** che quel numero faceva già in silenzio: non decide solo quanto si conserva,
  decide anche **quanto indietro HIRIS rilegge** la conversazione in corso.

### Cosa devi rifare a mano

**Niente, se non tocchi niente.** All'avvio HIRIS copia una volta sola i valori che avevi
nella configurazione dell'add-on dentro il suo archivio, e scrive nel registro due righe
che dicono **che cosa ha copiato**. Da quel momento le decisioni si prendono nella pagina
Modelli.

Ma da quel momento, anche: **la configurazione dell'add-on continua a mostrare opzioni che
non fanno più niente.** Non sono ancora state tolte — toglierle nello stesso aggiornamento
che le copia farebbe perdere i valori, per come Home Assistant tratta le opzioni fuori
schema — e **escono nella versione successiva**. Sono **quattro** dei cinque interruttori
dei provider (`provider_subscription` no: accende ancora il ponte), la strategia,
«nascondi i modelli gratuiti», il modello di Ollama, i giorni di conservazione, e i tre
numeri qui sotto.

**Ognuna di quelle opzioni adesso lo dichiara nella propria descrizione**, in italiano e in
inglese: la riga comincia con «NON HA PIÙ EFFETTO dopo il primo avvio» e dice dove si
decide adesso. Un changelog lo legge chi aggiorna di proposito; la descrizione la legge chi
sta per cambiare il numero, ed è lì che serviva.

**Tre numeri restano fermi dove li trovi, e questa versione non ti dà dove cambiarli:**

| Opzione | Che cosa succede |
|---|---|
| `ponte.bridge_deadline_min` | il valore che aveva al momento dell'aggiornamento resta in vigore; cambiarlo nella configurazione dell'add-on non ha più effetto |
| `ponte.chat_daily_cap` | idem |
| `local_model.request_timeout` | idem |

La pagina Modelli li **mostra** — stanno scritti fra una riga e la successiva, «se non
risponde entro 5 minuti…» — ma **non li fa ancora cambiare**. È un debito dichiarato di
questa versione, non una dimenticanza: se uno di quei tre non ti va bene, **cambialo prima
di aggiornare**.

### Cosa questa versione ancora non fa

**Il caso del Piano Claude Max si legge tutto, ma si corregge a metà.** La pagina dice, con
tutte le lettere, che il piano è pagato e fuori dalla catena. Per metterlo **in cima** alla
catena serve ancora accendere il ponte dalla **configurazione dell'add-on** (`ponte.attivo`
oppure `provider_subscription`: basta uno dei due): la pagina non ha il gesto, e non ce l'ha perché oggi sarebbe un bottone che scrive una cosa che il server
butta via. Arriva col rilascio successivo, insieme alle opzioni che escono.

**Il piano sta in testa o fuori.** Non lo si può mettere secondo o terzo: sarebbe un turno
che comincia sulla catena e si sposta sul piano a metà strada, ed è una cosa sua da fare.

**Sopra i cinque minuti di scadenza, il ripiego non avviene.** Il ripiego vive nel momento
in cui la pagina della chat chiede «è pronto?», e quella pagina smette di chiedere dopo
cinque minuti. Se metti `ponte.bridge_deadline_min` a 10, a cinque minuti leggi «Ho smesso
di aspettare dopo cinque minuti…» e il ripiego parte **dopo**, senza che tu lo veda: la
risposta si ritrova ricaricando la chat. **Con il valore predefinito (5) il caso è al
confine, e non si presenta.** Sopra i 5, il numero costa più di prima.

**Claude API non ha nessuna protezione.** OpenAI, OpenRouter e Ollama, dopo tre errori di
connessione consecutivi, vengono saltati per un minuto. Claude no: viene **ritentato
integralmente a ogni turno**, ed è il motivo per cui una chiave a credito esaurito costa
una chiamata fallita per ogni messaggio, per settimane, senza che niente ceda mai. Questa
versione **non** gliene dà una — sarebbe un cambio di comportamento del ripiego, non una
cosa che la pagina mostra — ma da oggi **lo leggi a schermo**: «ha rifiutato le ultime 40
richieste — credito esaurito (400)».

**Un modello ritirato non fa scattare niente.** Se chiedi un modello che il provider non
serve più, la risposta è un 404, il 404 non conta come guasto, il modello viene richiesto a
ogni turno per sempre, e in cronologia resta «Errore temporaneo del servizio AI». È un
difetto vero, dichiarato, e non è di questa versione.

**Non si tocca nessuna chiave e non si costruisce nessun catalogo di modelli.** Le
credenziali restano dove si custodiscono — la configurazione dell'add-on — e la pagina
Modelli decide soltanto chi risponde, in che ordine e con che modello. *Un concetto per
posto: le credenziali dove si custodiscono, le decisioni dove si prendono.*

## [2.4.1] — Accende la luce, e adesso se ne accorge (2026-08-13)

### Cosa si vedeva

Chiedevi *«accendi le abat-jour»*. **Le abat-jour si accendevano davvero.** E HIRIS ti
rispondeva che non era cambiato niente — a volte aggiungendo che c'era probabilmente un
problema di comunicazione col dispositivo, e mandandoti a cercare un guasto che non
esisteva.

Era la terza volta che questo difetto si presentava, e le prime due correzioni non lo
avevano chiuso: avevano solo spostato il punto in cui HIRIS guardava.

### Cosa si vede adesso

*«Le ho accese: erano spente, adesso sono accese.»*

**Perché prima non ci riusciva.** Quando HIRIS manda un comando a Home Assistant, la
risposta immediata non dice se è successo qualcosa. Home Assistant lo racconta un istante
dopo, con un annuncio a parte. HIRIS guardava prima che l'annuncio arrivasse — sempre, non
ogni tanto — e quello che vedeva era il mondo di un attimo prima: la luce ancora spenta.

**Cosa fa adesso.** Aspetta l'annuncio. Non un tempo fisso sperando che basti: aspetta
proprio l'annuncio delle entità che ha appena comandato, e smette nell'istante in cui
arriva. Un comando normale non è diventato più lento di un battito di ciglia. Se l'annuncio
non arriva entro **due secondi**, HIRIS smette di aspettare e **te lo dice**:

> «Ho aspettato 2 secondi che Home Assistant annunciasse un cambiamento di stato, e in quel
> tempo non ne ha riportato nessuno. Può voler dire che era già così, oppure che si sta
> ancora muovendo.»

Che è una frase diversa da «non è cambiato niente»: dice cosa HIRIS ha fatto e cosa ha
visto, senza affermare niente sulla tua casa e senza inventare una diagnosi sul tuo
dispositivo. **Quando adesso HIRIS dice «non è cambiato», ha davvero guardato.**

### Chi ne beneficia di più

Le tapparelle, le valvole termostatiche e tutto ciò che ci mette qualche istante a
muoversi: prima erano indistinguibili da un guasto, adesso hanno una frase che le
descrive per quello che sono.

## [2.4.0] — La pagina ha una sezione vera, e il ponte un interruttore solo (2026-08-13)

**⚠️ Se aggiorni da una versione precedente, leggi il riquadro in fondo: le opzioni del
ponte tornano al valore di partenza e vanno rimesse a mano una volta.**

Le opzioni del ponte — quelle che servono solo a chi usa il piano Claude Max — adesso
stanno in un **blocco intitolato «Ponte — la chat sul piano Claude Max»**, invece di essere
voci sciolte in mezzo alle altre. E dentro quel blocco **gli interruttori sono diventati
uno**.

### Due interruttori che dovevano stare accesi insieme, adesso sono uno

Fino a ieri il ponte si accendeva con **due** interruttori, e accenderne uno solo non
faceva niente: dovevano essere accesi tutti e due. Li avevamo chiamati «(1 di 2)» e
«(2 di 2)» proprio per farlo vedere. Ma un nome che dice *«sono una metà»* è la cura per
un problema che si può togliere del tutto — e adesso si toglie: c'è **«Accendi il ponte»**,
e basta.

Non si perde niente per strada. La garanzia che i due interruttori proteggevano — che un
messaggio non finisca mai in una coda che nessuno svuota — adesso non dipende più dal
tenerli allineati: dipende dal fatto che il valore è uno solo, e non può essere in
disaccordo con se stesso.

**Se usi il piano Claude Max nel modo consigliato, non cambia niente per te**: il piano
acceso con il suo token continua ad accendere il ponte da sé, come prima.

La pagina passa da 20 voci di primo livello a 17, e chi non usa il piano ha un blocco solo
da saltare invece di quattro campi da leggere e scartare. Dentro la sezione i nomi si
accorciano, perché il titolo fa già il lavoro che facevano loro.

### Perché una sezione sola, e non cinque

Perché il modo in cui Home Assistant disegna le sezioni ha un prezzo, e non è uguale per
tutti i campi. Una sezione si ottiene solo mettendo le opzioni **sotto una voce madre**, e
questo **cambia il nome dell'opzione**: al primo avvio dopo l'aggiornamento Home Assistant
non riconosce più il vecchio nome e **butta via il valore che avevi salvato**, senza dirlo.
Non è una cosa che si può aggirare: l'abbiamo verificata sul codice di Home Assistant, e
non esiste nessun modo per l'add-on di recuperare il valore vecchio.

Quindi la regola è stata: **si raggruppa solo dove perdere il valore costa poco.**

- **Il ponte sì**, perché chi lo usa nel modo consigliato — «Provider · Piano Claude Max»
  acceso, con il suo token — ha il ponte acceso *automaticamente* da quelle due voci, che
  **non si sono mosse**. Per queste persone non cambia assolutamente niente.
- **Le chiavi API e il token del piano no.** Sono la cosa più costosa da perdere e la più
  noiosa da riscrivere: sono lunghe, sono segrete, e il token del piano si rigenera solo
  da un'altra macchina. Restano dove sono.
- **Le voci «Avanzate» no.** «Reti riconosciute come ingress» azzerata tornerebbe a un
  valore **più largo** di quello che avevi messo tu — cioè aprirebbe l'accesso senza che
  nessuno se ne accorga. E il token delle API interne rigenerato romperebbe in silenzio
  chi ha collegato il gateway MCP. Una sezione a schermo non vale una porta che si apre
  da sola.

> **Cosa devi fare se aggiorni.** Se usavi il ponte accendendolo a mano **senza**
> «Provider · Piano Claude Max», dopo l'aggiornamento lo trovi **spento**, insieme alla
> scadenza e al tetto giornaliero: la chat torna a rispondere dal provider a pagamento.
> Cerca il blocco **«Ponte»**, accendi **«Accendi il ponte»** — è uno solo adesso, i due
> di prima non esistono più — e rimetti i due numeri se li avevi cambiati. Perché tu te ne
> accorga anche senza aver letto questa nota, all'avvio HIRIS adesso **scrive nel
> registro** che hai il token del piano ma il ponte è spento.
>
> **Se usi il piano Claude Max nel modo consigliato** («Provider · Piano Claude Max»
> acceso con il suo token) **non devi fare niente**: il ponte si riaccende da sé.
>
> Tutto il resto — chiavi, provider, tema, conservazione, avanzate — è intatto.

## [2.3.1] — Sotto ogni campo c'era un tema, adesso c'è una riga (2026-08-13)

La 2.3.0 aveva rimesso in ordine la pagina di configurazione. Restava il difetto che si
vede solo guardandola davvero: **sotto ogni campo c'era un paragrafo di quattro-sei righe
in corpo minuscolo**, e il testo occupava più spazio dei campi. La pagina non era faticosa
perché le voci fossero in disordine — era faticosa perché **c'era troppo da leggere, e
tutto pesava uguale**.

Le descrizioni passano da **9.706 a 3.507 caratteri**: da 346 di media a 125, e **nessuna
supera le due righe** su uno schermo di telefono. La peggiore ne aveva 1.419 — circa 250
parole per un interruttore — e adesso ne ha 136.

**Non è stato tolto niente di vero.** Ogni descrizione adesso risponde a una domanda sola:
*cosa succede se lo tocco?* Il resto — il perché, i compromessi, i casi limite — non è
sparito: è nei commenti di `config.yaml`, dove lo legge chi mantiene l'add-on, e in
`docs/prova-la-2.0.md`, dove lo trova chi sta provando il prodotto. Nel modulo restava a
carico di chi voleva solo far funzionare la chat.

Le cose che valeva la pena sapere sono rimaste, dette corte: che «Per quanti giorni tenere
le conversazioni» governa **anche** quanto HIRIS rilegge della conversazione in corso e che
`0` non cancella mai; che `0` messaggi al giorno **li blocca tutti**; che il tema
dell'add-on vale finché non usi l'interruttore chiaro/scuro dentro HIRIS.

I nomi dei campi non cambiano. Anzi, sono loro ad aver reso possibile il taglio: adesso che
i due interruttori del ponte si chiamano **(1 di 2)** e **(2 di 2)**, il paragrafo che
spiegava che vanno accesi insieme non serve più — lo dice l'etichetta.

Allineate alle etichette nuove anche le istruzioni per chi prova (`docs/prova-la-2.0.md`),
che nominavano ancora i campi con i nomi di due versioni fa.

## [2.3.0] — La pagina di configurazione smette di essere un labirinto (2026-08-13)

**Non cambia niente in quello che HIRIS fa. Cambia la pagina in cui glielo dici.**

Chi apriva *Impostazioni → Componenti aggiuntivi → HIRIS → Configurazione* trovava
ventiquattro campi nell'ordine in cui il progetto li aveva prodotti negli ultimi mesi,
che non è l'ordine in cui una persona li usa. Adesso l'ordine è quello di chi apre
quella pagina la prima volta e vuole **far funzionare la chat**.

### Tre interruttori dicevano «abbonamento» e nessuno capiva quale fosse quale

Erano questi:

> «Attiva provider: Abbonamento (Claude Max)» · «Chat via abbonamento — attiva» ·
> «Ponte abbonamento — attiva»

Tre etichette, la stessa parola, tre cose diverse. Adesso le famiglie sono due e si
chiamano con parole che non si sovrappongono:

- **«Provider · Piano Claude Max»** — *come paghi*: il tuo piano invece dell'API a consumo.
- **«Ponte · ...»** — *il meccanismo* che ci porta la chat.

E soprattutto: i due interruttori del ponte adesso **dicono di essere due metà di una
cosa sola**. Si chiamano «Ponte · accendi la coda **(1 di 2)**» e «Ponte · mandaci la
chat **(2 di 2)**», stanno uno sotto l'altro, e ognuno dei due dichiara che da solo non
cambia niente. Perché è la verità: la chat passa dal ponte solo se sono accesi tutti e
due. Fino a ieri erano separati da due campi numerici e quella congiunzione non era
scritta da nessuna parte — si poteva accenderne uno, salvare, e non capire perché non
succedeva niente.

**Nessun interruttore ha cambiato comportamento**: quello che avevi impostato continua a
valere esattamente come prima. È cambiato solo come si chiamano e dove stanno.

### Ogni provider ha la sua chiave subito sotto

L'interruttore del piano Claude Max stava al quarto posto della pagina; il token che gli
serve, al ventitreesimo — con diciannove campi in mezzo. Adesso ogni interruttore ha la
sua credenziale **nella riga immediatamente successiva**: acceso Claude, la chiave è lì;
acceso il piano, il token è lì; acceso Ollama, indirizzo e modello sono lì.

L'ordine dei provider, poi, è lo stesso in cui HIRIS li prova quando uno fallisce: quello
che leggi per primo è quello che tenta per primo.

### Le cose che possono farti male stanno in fondo, e si vede

`internal_token`, `supervisor_ingress_cidr` e il promemoria della porta 8099 stavano in
mezzo alla pagina, con lo stesso peso visivo di «Tema». Adesso sono le ultime quattro
voci e si chiamano tutte **«Avanzate · ...»** — perché quella pagina non sa colorare un
campo di rosso, e la posizione più il nome sono l'unico avviso che si può dare.

### Le descrizioni dicono cosa succede se tocchi il campo

Erano scritte per dire *cos'è* un campo. Adesso dicono *cosa cambia* se lo tocchi, che è
l'unica cosa che serve sapere lì. Tre esempi, tutti e tre cose vere che prima non erano
scritte da nessuna parte:

- **«Per quanti giorni tenere le conversazioni»** non fa solo pulizia: lo stesso numero
  limita anche quanto HIRIS **rilegge della conversazione in corso**. Abbassarlo non è un
  gesto di ordine, è fargli dimenticare prima. E `0` non cancella mai niente.
- **«Ponte · quanti messaggi al giorno»**: `0` non vuol dire *illimitato*. Vuol dire che
  li blocca tutti.
- **«Aspetto — chiaro o scuro»** vale finché non usi l'interruttore chiaro/scuro **dentro**
  HIRIS: da quel momento, su quel browser, vince quella scelta e il campo non ha più effetto.

### Un avviso che mancava, e uno che taceva quando non doveva

Se accendi il piano Claude Max o il ponte **senza incollare il token**, la chat viene
mandata a un runner che non parte mai: i messaggi restano in coda e scadono dopo cinque
minuti, e tu vedi solo errori di attesa senza nessun indizio. Adesso all'avvio HIRIS te lo
scrive nel registro, per nome.

Peggio: accendere «Chat via abbonamento» **faceva tacere** l'avviso «non hai nessun
provider configurato» anche quando il token non c'era. Chi si trovava in quello stato
restava senza chat *e* senza una riga che glielo dicesse. Adesso quell'avviso guarda la
stessa condizione che guarda il codice: un interruttore acceso **e** il token presente.

### Un campo che potevi compilare senza che succedesse mai niente

**Esce `chat_policy`.** Serviva a scrivere a mano l'ordine dei modelli (`claude,ollama`) e
**non aveva effetto da mesi**: la catena dei modelli, quella che imposti nella pagina
*Modelli* di HIRIS, arriva sempre al router e sovrascrive questo campo ogni volta. Chi
l'aveva compilato credendo di tenere le conversazioni su un modello locale non lo stava
facendo. Non c'è niente da fare: se avevi un valore lì, sparisce insieme al campo, e il
comportamento resta quello di prima — perché era già quello di prima. L'ordine dei
provider si decide con «Ordine di ripiego fra i provider accesi» e nella pagina *Modelli*.

Restano dove sono, dichiarati inutili come già erano, i due campi **Embedding**: oggi
nessuna parte di HIRIS calcola embedding, e la ricerca per somiglianza è una decisione
rimandata, non annullata. Sono stati spostati in fondo, con le voci tecniche, perché non
servono a nessuno che stia configurando la chat.

## [2.2.1] — «Le ho spente» invece di «non è cambiato niente» (2026-08-13)

**Correzione del primo difetto trovato usando davvero la 2.2.0 in una casa.**

**Cosa si vedeva.** Chiedevi di spegnere due abat-jour. Si spegnevano. E HIRIS ti
rispondeva che erano ancora accese:

> «Il comando è partito correttamente ma non ha avuto effetto — probabile problema di
> comunicazione col dispositivo. Vuoi che riprovi?»

Non capitava ogni tanto: capitava **quasi sempre**, su qualsiasi comando riuscito.
Chiedendo di portare il termostato a 19.5° ci andava davvero, e HIRIS ti diceva che era
rimasto a 17.5°.

**Cosa si vede adesso.** «Le ho spente.» «Era a 17.5°, adesso è a 19.5°.» Quando qualcosa
succede, HIRIS lo racconta come successo.

**Perché sbagliava.** Guardava nel posto sbagliato. Dopo aver dato il comando rileggeva lo
stato dalla sua copia interna della casa, che si aggiorna qualche istante più tardi: ci
trovava sempre la situazione di prima. Adesso il «dopo» glielo dice **Home Assistant**,
che gli riporta cosa è cambiato mentre eseguiva il comando — la sola misura presa nel
momento giusto.

**E soprattutto: HIRIS non inventa più una causa.** Quella frase sul «problema di
comunicazione col dispositivo» era una diagnosi che HIRIS non aveva alcun modo di fare, e
mandava a cercare un guasto che non esisteva. Quando davvero non risulta cambiato niente,
adesso te lo dice per quello che è — *Home Assistant non ha riportato nessun cambiamento*
— senza dare la colpa a un dispositivo che sta benissimo.

**Una tapparella lenta resta un caso a parte, ed è giusto così.** Se ci mette venti
secondi, nell'istante del comando non è ancora cambiato niente e HIRIS te lo dice; ma è
un'osservazione, non un allarme, e la differenza fra «non è ancora cambiato» e «è rotto»
adesso c'è.

**Un dettaglio in più nel registro (`Log`).** Ogni azione porta ora anche quanti
cambiamenti Home Assistant ha riportato, e al primo comando dopo ogni avvio compare una
riga che descrive la forma esatta della risposta ricevuta. Serve a chi segnala un
problema: è il dato che permette di capire cosa è successo senza tirare a indovinare.

### E il benvenuto della chat non si smentisce più

Aprendo HIRIS, la prima cosa che si leggeva era: *«Non agisco: non accendo, non spengo e
non modifico niente»*. Da tre giorni non era più vero. Adesso dice cosa HIRIS fa davvero
— accende, spegne, imposta se glielo chiedi — e cosa continua a non fare: non scrive
automazioni né script, non programma niente per dopo, e **non parte mai da sola**.

## [2.2.0] — Adesso puoi chiedergli di fare (2026-08-12)

**Fino a ieri HIRIS sapeva e basta. Da questa versione, se glielo chiedi, fa.**
«Spegni la luce della cucina» non è più una domanda a cui rispondere: è una cosa
che succede. HIRIS chiama i servizi di Home Assistant — accende, spegne, imposta —
sulle entità che gli indichi, e poi ti racconta com'è andata.

Il resto di questa nota dice tre cose: cosa vedi succedere, cosa succede prima che
qualcosa si muova, e cosa questa versione **non** fa ancora.

### Cosa vedi succedere

Scrivi in chat quello che vuoi. Sotto la risposta compare la targhetta di uno
strumento nuovo, **`esegui`**: è l'unico punto in cui HIRIS tocca la tua casa, e
cliccandola vedi con quali argomenti è stato chiamato — quale servizio, su quale
entità. Gli altri quattro strumenti (`cerca`, `guarda`, `ricorda`, `richiama`)
continuano a fare quello che facevano: leggere e ricordare.

Se gli dai un nome invece di un'entità («la luce della cucina»), HIRIS cerca prima
e agisce dopo: gli id delle entità li prende dalla tua casa, non se li inventa.

### Prima di toccare qualcosa, controlla che si possa

Non c'è nessuna conferma da confermare — e non è una dimenticanza, è una scelta:
prima la capacità, poi le sicurezze, in una fase pensata apposta. Al posto della
conferma c'è una **verifica**, fatta sulla *tua* installazione e non su un elenco
scritto da noi:

- **quel servizio esiste in questa casa?** HIRIS chiede a Home Assistant cosa sa
  fare, e lo richiede da sé man mano che passa il tempo: un'integrazione che
  installi oggi entra nel giro senza che HIRIS venga aggiornato;
- **quell'entità esiste?**
- **quel servizio si applica a quell'entità?** `light.turn_off` su una presa viene
  fermato prima di partire;
- **quel parametro è un parametro di quel servizio?**

E quando dice di no, **dice cosa esiste davvero**: non «non posso», ma «"quello" non
esiste, i servizi di questo dominio sono questi». È scritto per il modello, che se
ne serve per correggersi da solo, ma lo leggi anche tu nel log dell'add-on.

### Dopo, ti dice cosa è successo — non cosa avevi chiesto

Chiamato il servizio, HIRIS **rilegge lo stato** delle entità che ha toccato e
confronta prima e dopo. «L'ho spenta» te lo dice solo se è spenta.

Il confronto guarda lo stato **e i valori**: la temperatura di un termostato, la
luminosità di una luce, la posizione di una tapparella, il volume. Serve perché
«metti il termostato a 21» non cambia lo stato — il clima resta `heat`, cambia
il numero — e guardando il solo stato HIRIS ti avrebbe risposto che non è
cambiato niente di un comando che aveva funzionato. Se il valore che cambia è
uno che HIRIS non tiene in memoria (il colore di una luce, per esempio), vedrai
l'avviso del punto qui sotto: dice il vero su ciò che ha potuto guardare.

Due casi che vedrai, e che sono la parte onesta di questa versione:

- **«la chiamata è andata a buon fine ma nessuno stato è cambiato».** Succede
  quando la luce era già spenta, quando il servizio non cambia nessuno stato, e
  anche quando la cosa **si sta ancora muovendo**: una tapparella impiega venti
  secondi e HIRIS rilegge dopo pochi millisecondi. Non aspetta apposta: preferisce
  dirti un fatto («in questo momento non è cambiato niente») invece di indovinare.
- **«non sono riuscito a rileggere lo stato: non so dire cosa sia cambiato».** La
  chiamata è partita, la lettura dopo no. Dichiara di non sapere invece di
  dedurre che sia cambiato tutto.

E se HIRIS non riesce a leggere cosa Home Assistant sa fare, o non vede lo stato
della casa, **si ferma e lo dice** — «non ho potuto controllare» — invece di
spacciare la propria cecità per un «non esiste».

### Quando la tua frase ammette più letture

«Accendi il bagno», e in bagno hai due luci, uno scaldasalviette e un aspiratore.
HIRIS **agisce sulla lettura più naturale e ti dice cosa ha fatto**, invece di
fermarsi a chiedere: quello che fa si annulla dicendo il contrario, quindi
sbagliare costa una frase mentre domandare costerebbe qualcosa a ogni richiesta.
Chiede solo quando una lettura naturale non c'è.

Se lo correggi, ti proporrà di ricordare la tua **preferenza generale** — «quando
dico di accendere una stanza, di solito intendo le luci» — e non una sostituzione
della tua frase con delle entità. È voluto: una sostituzione ti toglierebbe la
possibilità di intendere il riscaldamento con le stesse parole, e non varrebbe per
nessun'altra stanza.

### Cosa NON fa ancora

Nessuna di queste è un difetto da segnalare.

- **Non costruisce niente.** Non crea e non modifica automazioni, script, scene o
  dashboard: non scrive oggetti dentro Home Assistant. **Ma le tue automazioni
  non sono fuori portata**, e questo va letto alla lettera: *accendere e
  spegnere* un'automazione è una chiamata a un servizio come tutte le altre
  (`automation.turn_off`), e HIRIS la fa se gliela chiedi. È l'unica azione di
  questa versione che **non si vede guardando la casa** e che resta finché
  qualcuno non la riattiva — il riscaldamento che non parte più, e nessuno che
  sappia perché. Se succede, HIRIS te lo dice; ma se il riavvio dell'add-on
  cancellasse quella conversazione, il log dell'add-on resterebbe l'unico posto
  in cui l'informazione esiste.
- **Non ha un modo suo di raggiungerti.** Nessuna notifica, nessun push,
  nessun canale: quando non sei nella chat, HIRIS non ti parla. Questa però è
  una frase su HIRIS, **non una garanzia sulla tua casa**: se la tua
  installazione ha entità `notify.*` (dalla 2024.6 di Home Assistant è una
  configurazione ordinaria), `notify.send_message` passa gli stessi controlli
  di qualunque altro servizio. Non c'è niente nel codice che tenga fuori una
  categoria di servizi, e dire il contrario sarebbe promettere un freno che
  non esiste.
- **Non fa niente da solo.** Non esiste nessun percorso — un orario, un evento, una
  regola, una ronda — che possa far partire un'azione senza di te. **Ogni azione
  nasce da una tua frase in questa conversazione.**
- **Non sa rimandare a più tardi.** «Spegni le luci fra un'ora» non è una cosa che
  può prendere in carico: non c'è nessun promemoria e nessuna coda. O adesso, o mai.
- **Non ti chiede conferma e non ha livelli di permesso.** Vedi sopra: è una scelta
  di questa fase. Se ti pare che manchi un freno, **segnalalo lo stesso**.
- **Agisce sulle entità**, non su un'area o su un dispositivo come bersaglio: se
  chiedi una stanza, HIRIS ne ricava le entità e agisce su quelle.

### Prima di fidartene su una casa vera

Questa versione fa cose che nessuna suite di test può provare da sola: che i
servizi che HIRIS legge siano davvero quelli della *tua* installazione, si vede
solo sulla tua installazione. **`docs/prova-azione.md`** è il foglio delle nove
prove da fare, in mezz'ora, con cosa deve succedere e come si riconosce il
fallimento. La prima di quelle prove va fatta prima delle altre.

---

## [2.1.0] — Esce l'integrazione documentale (2026-08-12)

**HIRIS non legge più i tuoi documenti, e smette di registrare la tua casa per
conto suo.** L'integrazione con Mayan EDMS esce da questa versione. È una scelta
deliberata, non un guasto: sarà rivista più avanti, con un progetto.

### Cosa non c'è più

- **Mayan EDMS.** Le cinque opzioni `mayan.*` (URL, token, ID del tag,
  sensibilità, intervallo di interrogazione) non compaiono più nella
  configurazione dell'add-on, e HIRIS non interroga più Mayan.
- **L'archivio dei documenti e dei ricordi «in coda»** — quello che HIRIS
  riempiva con i documenti ingeriti e con i riepiloghi notturni.
- **La pagina «Storicizzazione»** e la registrazione dello storico. HIRIS non
  tiene più una cronaca propria della casa: la cronaca la tiene Home Assistant,
  che lo fa già e lo fa meglio.
- **Il riepilogo notturno delle 04:00** e la compattazione delle 03:30.

### Se avevi configurato Mayan

**Non devi fare niente, e non perdi nessun file.** Alla prima partenza HIRIS
trova le tue vecchie opzioni `mayan.*` e semplicemente non le legge più: non
sono più nello schema dell'add-on, quindi spariscono dalla pagina di
configurazione. Home Assistant potrebbe segnalarle nel proprio log come opzioni
sconosciute finché restano salvate: se succede, apri la Configurazione
dell'add-on e salva una volta: le righe vecchie se ne vanno con quel salvataggio.
**Nessun file viene cancellato**, né dentro HIRIS né sul tuo Mayan: i documenti
restano dov'erano, in Mayan, e gli archivi che HIRIS si era creato
(`knowledge.db`, `hiris_memory.db`, `history.db`, `vault.db`,
`history_policy.json`) restano intatti nella cartella dati dell'add-on. Se ci
sono, HIRIS lo scrive nel log all'avvio, una riga per file, invece di
incontrarli in silenzio.

Restano intatti, ma **da questa versione nessun codice li riapre più**: quello
che c'era dentro — i ricordi migrati dalla 1.x, ciò che era entrato da
`POST /api/knowledge`, i documenti indicizzati — non è più raggiungibile da
nessuna pagina e da nessuna chat. I file sono tuoi e restano tuoi; sono però
archivio, non più memoria viva del prodotto.

**Quello che ti sembrava di avere, però, non l'avevi.** Chi configurava Mayan
credeva di alimentare la chat: non la alimentava. La chat 2.0 costruisce il suo
contesto dal *nucleo* — l'anagrafe della casa, cosa è notevole adesso, cosa la
casa fa da sola, e ciò che le hai detto tu — e quell'archivio non lo apriva mai.
Nessuna pagina lo mostrava. E se avevi configurato un provider di embedding,
HIRIS spendeva ogni notte chiamate a quel servizio per riempire un cassetto che
nessuno riapriva.

### Una promessa che ritiriamo perché non era vera

L'opzione `mayan.sensitivity` diceva, testualmente, che il valore `sensitive`
**«nasconde il contenuto all'AI cloud»**. **Non era vero.**

Va detto con precisione cosa significa e cosa non significa, perché sono tre
cose diverse e vanno separate.

**1. Il modello con cui parli non ha mai letto i tuoi documenti.** Non è una
sfumatura: l'archivio in cui finivano non veniva riaperto da nessuna pagina e da
nessuna chat, e nei prompt di sistema non compare. Su questo la rassicurazione
regge intera.

**2. Il testo dei documenti veniva però mandato al servizio che calcola gli
embedding, per indicizzarlo.** Integrale, così come l'OCR lo aveva letto, senza
alcun mascheramento e **senza guardare il valore di `sensitivity`**: la
sensibilità veniva scritta nella riga dell'archivio, non usata per decidere cosa
uscisse. Dove finiva quel testo dipende da una sola opzione,
`memory.embedding_provider`:

- **vuoto** — è il valore **di fabbrica**, e chi non l'ha mai toccato ce l'ha
  ancora: HIRIS non calcolava nessun embedding e **non faceva nessuna chiamata di
  rete**. Il testo non usciva dall'add-on.
- **`model2vec`** — calcolo locale, dentro l'add-on: il testo non usciva di casa.
- **`ollama`** — con l'URL del tuo server impostato, il testo andava a quel
  server, sulla tua rete: non usciva di casa. (Senza URL, come senza chiave nel
  caso qui sotto, HIRIS ricadeva sul comportamento del valore vuoto: niente.)
- **`openai`** — con la chiave API impostata, **il testo dei documenti usciva in
  chiaro verso i server di OpenAI** (`api.openai.com`), esattamente come sarebbe
  uscito con `sensitivity: normal`. Lo stesso vale per i riepiloghi notturni
  delle 04:00 sullo stato della casa.

**Se vuoi sapere se questo ti riguarda, guarda `memory.embedding_provider` nella
Configurazione dell'add-on:** se è vuoto — il default — non ti riguarda. Se hai
scelto `openai`, il testo dei documenti che hai ingerito è passato di là.

**3. La difesa che l'etichetta prometteva non è mai esistita.** Il meccanismo che
avrebbe dovuto sostituire i dati personali con dei segnaposto esisteva nel codice
ma non veniva più invocato da nessuna parte, in nessuno dei due versi: nessun
testo veniva mai mascherato, e quindi non c'era neanche nulla di mascherato che
potesse essere smascherato per errore. `sensitive` e `normal` producevano lo
stesso identico comportamento.

Preferiamo dirlo che nasconderlo. La frase esce insieme all'opzione, e il codice
che la sosteneva a metà esce con lei: quando le difese torneranno, saranno
progettate sui rischi veri di questo prodotto, non ereditate da quello di prima.

### Embedding: le due opzioni restano, ma oggi non fanno niente

`memory.embedding_provider` e `memory.embedding_model` si leggono ancora e la
pagina **Modelli** le mostra, ma **da questa versione nessuna parte di HIRIS
calcola più embedding**: gli ultimi tre pezzi che li usavano escono tutti qui.
Le etichette nella configurazione lo dicono adesso a chiare lettere invece di
lasciartelo scoprire. Restano perché la ricerca per somiglianza è una decisione
**rimandata, non annullata**; quando verrà accesa, si configurerà da lì.

Esce invece `memory.rag_k`: era il numero di risultati di quella ricerca, e la
ricerca non c'è più.

---

## [2.0.1] — La CLI dentro l'immagine adesso ha un numero (2026-08-12)

**Due installazioni della stessa versione di HIRIS contengono adesso lo stesso
programma.** Prima non era garantito. L'immagine chiedeva «l'ultima 2.x» della
CLI di Claude — il programma che alimenta la chat quando usi l'abbonamento — e
quale fosse dipendeva dal giorno in cui l'immagine veniva costruita. Due
persone che installavano la stessa 2.0.0 a una settimana di distanza potevano
ritrovarsi con due programmi diversi sotto il cofano: se una delle due vedeva
un comportamento strano e l'altra no, non c'era modo di dire se la differenza
stesse lì.

Adesso la versione è scritta per intero: **2.1.228**. Cambia soltanto quando
qualcuno la cambia a mano, e allora esce con una versione nuova di HIRIS e con
una riga qui dentro che lo dice.

**Cosa cambia per te nell'uso di tutti i giorni: niente.** Cambia però da dove
arrivano gli aggiornamenti di quel programma: non più in silenzio a ogni
reinstallazione, ma dichiarati, insieme a un aggiornamento di HIRIS. E se ti
serve sapere quale CLI sta girando davvero — non quale dovrebbe — è scritta nel
log dell'add-on, nella riga `init del ponte`, subito dopo `cli=`.

**Il commento nel file di costruzione dell'immagine diceva una cosa falsa**:
che vincolare la CLI alla sola versione maggiore rendesse le build
riproducibili. Non le rendeva riproducibili — è esattamente il difetto che
questo rilascio chiude. Adesso quel commento dice cosa il vincolo fa davvero,
cosa costa tenerlo e come si aggiorna.


## [2.0.0] — HIRIS conosce e non agisce (2026-08-11)

**HIRIS conosce la tua casa, e c'è una chat per interrogarla.** È questa la
versione: non un assistente che promette di fare, ma uno che *sa* — e che dice
anche cosa non sa. Sotto, in due metà: prima ciò che HIRIS oggi sa e prima non
sapeva, poi ciò che non fa più.

### Quello che HIRIS adesso sa

**Conosce la casa come l'hai dichiarata tu.** All'avvio, e ogni volta che Home
Assistant segnala un cambiamento, HIRIS rilegge i registri della tua casa:
piani, aree, dispositivi, entità, etichette, categorie, integrazioni. Prima ne
conosceva un livello solo — un elenco piatto di entità con accanto il nome
dell'area; adesso sa che il termostato appartiene a un dispositivo, che quel
dispositivo sta in una stanza e che quella stanza sta su un piano. Il
significato non lo indovina e non lo compra da un modello: è quello che tu hai
già scritto in Home Assistant — i nomi, gli alias, le etichette, le categorie.

**Se un registro non risponde, non lo scambia per una casa vuota.** Un piano
che non c'è e un registro dei piani caduto producono la stessa lista vuota:
HIRIS le tiene distinte, conserva la casa di ieri invece di sostituirla con
dieci liste vuote, e scrive quali registri non hanno risposto.

**Sa anche cosa la casa fa già da sola.** Legge il corpo delle automazioni e
degli script direttamente dai file di configurazione di Home Assistant, e si
accorge che sono cambiati guardando la data di modifica dei file — l'unico
segnale che esista per gli script, per i quali Home Assistant non emette alcun
evento. Delle automazioni scritte a mano fuori da quei file conosce il nome ma
non il corpo: **lo sa e lo dice**, invece di credere che non esistano.

**Il nucleo: la stessa casa, sempre davanti.** Ogni turno di chat comincia da
un testo solo, ricomposto ogni volta: *La casa* (piani, aree, cosa c'è in
ciascuna), *Notevole adesso* (cosa è acceso, aperto, in allarme in questo
momento), *Ciò che la casa fa già da sola*, *Ciò che le persone hanno detto*.
Prima la stessa casa esisteva in cinque rappresentazioni diverse e nessuno le
vedeva tutte: la chat ne riceveva una, il resto del sistema un'altra. Adesso è
una sola. Il testo esatto che il modello riceve si può leggere anche da fuori,
sull'API dell'add-on: quello che vedi tu è quello che vede lui.

**E dichiara ciò che ignora.** Il nucleo ha una sezione sua — *Ciò che HIRIS
ignora* — dove finisce quello che non ha potuto leggere. Con Home Assistant
irraggiungibile non scrive «niente di notevole»: scrive che lo stato non è
stato letto, e che **non è la stessa cosa**. Se il nucleo supera la propria
dimensione massima, dice dentro sé stesso quanti elementi ha lasciato fuori,
invece di troncare in silenzio.

**Quattro strumenti in chat, e nessuno tocca la casa.** `cerca` (trova un'area,
un'entità o un dispositivo a partire da come lo chiami tu, e quando un nome è
ambiguo lo dichiara invece di scegliere il primo), `guarda` (il dettaglio di
una cosa sola — un'area, un'entità col suo **stato di adesso**, un'automazione
col suo corpo, un ricordo), `ricorda`, `richiama`. Sono quattro al posto dei
trentaquattro di prima, e **leggono soltanto**. Se HIRIS non riesce a guardare
lo stato vivo non restituisce un vuoto: marca il risultato come non letto.

**E adesso ricorda davvero.** Dirgli «d'inverno il soggiorno sta bene a 19.5»
lo fa salvare sul serio, e quel ricordo **ricompare nel nucleo del turno
successivo**, sotto *Ciò che le persone hanno detto*, con il nome di chi l'ha
detto. È la riparazione del difetto fondativo di HIRIS: la versione precedente
rispondeva «preso nota» e non salvava niente (vedi la voce `[1.1.0-beta.18]`
qui sotto), perché nessuno chiamava mai l'archivio.

**Il ricordo può essere agganciato alla casa.** Oltre alla frase — che si salva
sempre per intero, non riassunta — HIRIS può registrare a quale area o entità
si riferisce, che forza ha (preferenza, divieto, fatto, regola), un valore o un
intervallo e quando vale. Se aggancia il ricordo a qualcosa che nella tua casa
non esiste, **quell'aggancio non viene scritto** — ma la frase sì, per intero, e
lo scarto viene dichiarato: mai un ricordo mezzo inventato spacciato per buono.

**La prima pagina della configurazione adesso mostra cosa HIRIS sa.** Si
chiama *Cosa HIRIS sa* e ha preso il posto della vecchia Dashboard: quanti
piani, aree, dispositivi ed entità ha letto della tua casa, cosa la casa fa già
da sola (automazioni e script), quali plance ha visto, e — per intero, parola
per parola — **il testo del nucleo che il modello riceve a ogni turno**. Quello
che leggi tu è quello che legge lui.

**E quando non ha letto, lo dice.** Se un registro della casa non ha risposto,
o se HIRIS non ha ancora fatto la prima lettura, quella tessera non mostra uno
zero e non dice «tutto a posto»: dice **che non ha guardato**. Un numero mai
misurato e un numero misurato a zero non sono la stessa cosa, e ora sullo
schermo non si somigliano più.

**La Memoria si guarda e si corregge.** Configurazione → *Memoria*
(`#/memoria`) elenca tutto ciò che HIRIS ha imparato da te: la frase per
intero, chi l'ha detta, quando, a cosa è agganciata. Ogni voce si può
**correggere** o **cancellare**, con una conferma che ti rimette davanti la
frase esatta prima di toglierla. È la pagina promessa nella versione
`[1.1.0-beta.18]` («arriva nella prossima versione»): eccola. Gli agganci alla
casa e le condizioni si vedono ma non si modificano da qui.

### Quello che si tocca con le dita

**La chat non manda più messaggi che non hai scritto.** Premere **Maiusc+Invio**
per andare a capo faceva partire il messaggio; incollare due righe prese dal log
di Home Assistant lo faceva partire **e** saldava le due righe senza spazio
(«riga uno» e «riga due» diventavano «riga unoriga due»). Era l'unico gesto di
composizione che esiste in una chat, e faceva l'opposto di se stesso — su un
messaggio che non si può annullare e che consuma un turno del tetto di
sessione. Adesso Maiusc+Invio va a capo, l'incolla resta nel campo, e il
messaggio parte quando lo chiedi tu. Continua a funzionare il caso per cui
quella scorciatoia era nata: le tastiere dei telefoni che, invece di premere
Invio, infilano un a capo nel testo.

**Il bottone in alto a destra adesso dice cosa fa.** Si chiamava «Nuova conv.» e
non apriva niente di nuovo: cancellava. Adesso si chiama **Cancella la chat**, ha
l'icona di un cestino, e la conferma ti dice **quanto** stai per perdere — i
messaggi che vedi **e** i riassunti delle conversazioni passate, che HIRIS si
tiene da parte e usa nei turni successivi. È sempre stato così: non era mai
stato scritto. In più il bottone è **spento mentre HIRIS elabora**: premuto in
quel momento svuotava la conversazione, e la risposta in arrivo — già pagata in
token — finiva in un punto che nessuno vedeva. Spariva, e nessuno lo diceva.

**Mentre HIRIS elabora si vede una cosa sola.** Ce n'erano due, e quale vedessi
dipendeva da come il server aveva smaltito la domanda: una differenza che non
scegli, non capisci e non ti serve. Adesso è sempre il logo che pulsa con la
scritta che scorre nei colori del marchio. Il **cronometro non parte subito**:
compare dopo dieci secondi, così una risposta da tre secondi non viene
cronometrata. A trenta secondi l'attesa ammette di essere lunga. **A due minuti
ti dice se puoi chiudere la pagina** — e lo dice guardando che fine fa davvero la
tua domanda: se è stata affidata all'abbonamento la risposta arriva comunque in
cronologia e la ritrovi riaprendo; se sta rispondendo un provider a consumo,
chiudere la perde. Sono due frasi diverse perché sono due fatti diversi. E dove
HIRIS ha un tempo massimo lo annuncia prima di arrendersi; dove non ce l'ha, **lo
dice invece di promettere una fine che non arriverebbe**.

**Chi usa uno screen reader adesso viene avvisato.** Prima si mandava il
messaggio e non si sentiva più niente: nessun annuncio della presa in carico,
nessun annuncio della risposta, silenzio per minuti. Adesso la riga dell'attesa
è una regione annunciata, ed è la stessa in cui viene scritta la risposta:
arrivano tutte e due. Il cronometro invece resta muto di proposito — un
contatore dentro una regione annunciata verrebbe letto ogni secondo.

**Su tablet la pagina non salta più sotto il dito.** A ogni invio il campo di
scrittura si spegneva, quindi perdeva il fuoco, quindi la tastiera si chiudeva e
la pagina si allungava di colpo; alla risposta tutto risaliva. Adesso il campo
resta dov'è, in sola lettura, e **dice perché** non si può scrivere invece di
restare muto e inerte. Nella stessa fascia di larghezze l'intestazione della
chat non si spezza più in due righe, e le due schermate — chat e configurazione
— cambiano forma alla stessa larghezza invece che a due diverse.

**Adesso «non l'ho letto» si legge.** La frase con cui HIRIS dichiara di non
sapere una cosa era servita, sul tema chiaro, dal colore meno leggibile
dell'intera tavolozza: arancione pallido su bianco, sotto ogni soglia di
accessibilità. Cioè la frase per cui questo prodotto esiste era quella che si
faceva più fatica a leggere. Adesso è leggibile, e con lei gli errori, i badge
di stato, i sottotitoli, gli orari, i numeri di sezione e la scritta d'attesa —
in tutti e due i temi, non solo nel chiaro. Sotto i 1024 px — la larghezza che
l'add-on ha su un portatile con la barra di Home Assistant aperta — la colonna
del menu della configurazione non taglia più la propria intestazione a metà, e
le sue icone hanno un nome: prima erano sei disegni identici per dimensione,
senza etichetta, senza suggerimento al passaggio del mouse e senza nome per uno
screen reader.

**Dettagli che si notano solo se ci lavori dentro.** Le azioni di recupero
(«Riprova», «Correggi») hanno di nuovo l'aspetto di comandi invece che di
etichette, e «Dimentica» non è più l'elemento più pesante della riga: la cosa
distruttiva non deve essere la più invitante. Un bottone appeso al corpo di una
sezione non si stira più per tutta la larghezza facendosi scambiare per un campo
di testo. E lo stesso numero è scritto allo stesso modo nelle due schermate: il
riquadro «Utilizzo» della chat diceva `1.28M` e `€3.2149` dove la pagina
*Consumi* diceva `1.3M` e `€ 3.21` — sugli stessi identici dati, il che dava
ragione a chi sospettava che uno dei due stesse sbagliando. E le date si
scrivono dappertutto come nel resto del prodotto, `01/08/2026`, non come un ISO
tagliato a metà.

**La descrizione dell'opzione «Chat via abbonamento» negava una cosa che HIRIS
sa fare.** Diceva che su quel percorso la chat riceve la conoscenza della casa
«ma NON i suoi strumenti». Era vero fino a poco fa; poi gli strumenti sono stati
riattaccati anche a quel percorso, e il testo è rimasto indietro — nel pannello
di configurazione dell'add-on, in italiano e in inglese, e nel README. È lo
stesso difetto che questa versione ha passato la settimana a chiudere, girato al
contrario: di solito il testo promette ciò che il codice non fa, qui negava ciò
che il codice fa. Chi leggeva non avrebbe mai provato a chiedere alla chat in
abbonamento di cercare qualcosa. Adesso il testo dice come stanno le cose, in
tutti e due i casi: quando il collegamento riesce il modello ha i quattro
strumenti e guarda lo stato di adesso; quando non riesce risponde lo stesso con
ciò che sa, e **te lo dice in cima alla risposta** invece di far finta di aver
guardato. Le targhette sotto la risposta ti mostrano quali strumenti ha usato
davvero.

### Quello che HIRIS non fa più

**HIRIS non tocca più niente in casa tua.** Non accende, non spegne, non crea
automazioni né plance, non modifica scene, non chiede conferme — perché non c'è
più nessuna azione da confermare. Non è un guasto: è la scelta che dà il nome a
questa versione. HIRIS aveva trentaquattro strumenti per agire sulla casa e un
impianto di conferme perché non lo facesse di nascosto, e la promessa che non ha
mai mantenuto era proprio quella — diceva «fatto» quando non aveva fatto niente.
Meglio un assistente che sa e te lo dice, che uno che dice di aver fatto.

Ciò che è uscito **non c'è più nel prodotto**, e non è nascosto dietro
un'impostazione da riaccendere: è assenza di codice. La storia di Git lo
conserva per intero.

**E non ti parla più, se non gli parli tu.** Sono spariti il resoconto delle
08:00, i solleciti, la scansione di salute notturna, la sorveglianza continua
della casa, il saluto all'arrivo la sera, i suggerimenti che comparivano da soli
e le proposte da approvare. Da questa versione HIRIS ha **una bocca sola** — la
chat — e la apre solo se sei tu a cominciare. Se ti eri abituato a quelle voci,
il silenzio che senti non è un malfunzionamento: non c'è più niente che parli.

**Anche le notifiche sono uscite.** Nessun messaggio su Home Assistant, nessun
canale esterno. L'impostazione che li configurava non c'è più: se l'avevi
riempita, la trovi svanita dalla pagina di configurazione dell'add-on.

**I sensori di HIRIS in Home Assistant restano «non disponibile».** HIRIS
pubblicava via MQTT sette sensori per ogni assistente (consumi, budget, stato).
Non li pubblica più, ma Home Assistant conserva le entità già scoperte: le
vedrai `unavailable` per sempre finché non le togli tu, da *Impostazioni →
Dispositivi e servizi → MQTT*. È l'unica cosa di questo aggiornamento che
richiede un tuo gesto.

**La cronologia della chat riparte da zero.** Al primo avvio dopo
l'aggiornamento le conversazioni precedenti non ci sono più. È una decisione
esplicita, non una perdita accidentale: la conversazione ha cambiato forma sotto
i piedi (non è più legata a un assistente con un nome e un id) e trascinarsi
dietro il vecchio formato avrebbe significato rispondere con metà contesto senza
dirlo. Se HIRIS trova sul disco una cronologia della versione 1.x, lo **scrive
nel log** invece di farla sparire in silenzio. Ciò che gli avevi *detto di
ricordare* non è nella cronologia e **non si perde**.

**C'è un solo assistente, e la chat è quell'assistente.** Niente più selezione
del bot, niente più assistenti con un nome proprio e permessi diversi: si apre
la chat e si parla con HIRIS. Le impostazioni della conversazione (nome,
modello, prompt di sistema, forma della risposta, budget di ragionamento,
tetto di turni, restrizione alla casa) si cambiano dalla pagina
*Configurazione → Impostazioni chat* (`#/impostazioni`, GET/PUT
`api/impostazioni-chat`).

**Sono uscite sei pagine della configurazione.** *Chatbot* (lista ed
editor), *Agentbot*, *Nuovo* (la procedura guidata di creazione), *Task*,
*Proposte* e *Accessi Gateway* non esistono più, e con loro i pannelli Task,
Proposte e Conoscenza dentro la chat e le voci di menu che ci portavano.
Erano le pagine di un prodotto che agiva sulla casa: senza le azioni, le
approvazioni e gli assistenti multipli, non governavano più niente — e da mesi
si limitavano a mostrare liste vuote senza dire che erano vuote perché il
motore sotto non c'era più. Quello che resta è quello che funziona: *Cosa HIRIS
sa*, *Memoria*, *Modelli*, *Consumi*, *Storicizzazione*, *Impostazioni chat*.

**La schermata «Benvenuto in HIRIS» al primo avvio non c'è più.** Chiedeva di
creare un secondo assistente in un prodotto che ne ha uno solo: su
un'installazione nuova non trovava mai niente da offrire, e il pulsante «Crea»
falliva sempre con un errore — era la primissima cosa che un'installazione
nuova mostrava, ed era rotta. Ora si apre direttamente sulla chat, già pronta,
con l'assistente predefinito attivo. Il dare un nome e delle istruzioni proprie
a quell'assistente ha ora una pagina sua (*Configurazione → Impostazioni
chat*). Se il tuo browser aveva già visto la schermata, resta nel
suo `localStorage` una chiave inerte (`hiris_onboarding_v1`) che non serve più
a nulla: non viene ripulita, perché non c'è più codice che la legga.

**La card di HIRIS nelle tue dashboard non c'è più.** Se avevi messo la chat
di HIRIS dentro una dashboard di Home Assistant (la tessera
`custom:hiris-chat-card`), quella tessera **smette di funzionare**: la card è
uscita dal prodotto. Non è un guasto ed è una decisione, presa per una ragione
sola: la card verrà **rifatta da zero** come ultimo passo, quando il resto di
HIRIS sarà finito, invece di essere rattoppata a ogni cambiamento nel
frattempo. Fino ad allora si parla con HIRIS in un posto solo: aprendo
l'add-on. La tessera vuota rimasta nella dashboard va tolta da te — è l'unico
gesto che ti resta.

Di suo, HIRIS **disinstalla ciò che aveva installato**: al primo avvio dopo
l'aggiornamento toglie da Home Assistant la copia della card
(`<configurazione>/www/hiris/`) e la risorsa Lovelace che aveva registrato, e
scrive nel log che l'ha fatto. Toglie **soltanto** quelle: qualunque altra
risorsa nella tua dashboard — di un altro add-on, o messa da te — non viene
toccata, e se in quella cartella avevi file tuoi restano dove sono. Se Home
Assistant non risponde in quel momento, HIRIS non insiste e non fallisce
l'avvio: scrive nel log **quale** risorsa è rimasta e dove toglierla a mano
(*Impostazioni → Dashboard → Risorse*). Senza questa pulizia ti resterebbe in
dashboard una risorsa che punta a un file che non esiste più — un errore che
avresti scoperto tu.

Una traccia resta, ed è nel tuo browser: la card teneva la propria cronologia
in `localStorage` (chiavi `hiris.chat.<slug>.<id>`), separata da quella che il
server già salva. Quelle chiavi restano dove sono e diventano inerti — non c'è
più codice che le legga, e nessuna conversazione va persa: la cronologia della
chat dell'add-on è quella del server, e non è mai stata la stessa.

**Gli assistenti in più che avevi creato non vengono più caricati.** Il file che
li conteneva **resta intatto sul disco** — non è stato cancellato — e HIRIS ne
dichiara la presenza nel log all'avvio. Attenzione a una cosa: un prompt
personalizzato salvato sull'assistente predefinito **non viene trasferito** alla
chat nuova. Se ne avevi uno e ci tieni, riprendilo dal file prima di riscriverlo.

**La documentazione del prodotto vecchio non c'è più.** In `docs/` c'erano
quattordici guide — architettura, come funziona, casi d'uso, configurazione,
sicurezza, MQTT, modalità completamente locale, in italiano e in inglese — che
raccontavano **al presente** un HIRIS che agisce sulla casa: gli Agentbot, il
semaforo delle conferme, le notifiche, i sensori MQTT. Niente di tutto questo
esiste più: chi le apriva leggeva le istruzioni di un prodotto diverso da quello
che aveva installato. Sono state **cancellate**, non aggiornate e non marcate
come storiche — dopo questa pubblicazione le funzionalità principali verranno
**reinventate**, quindi quei testi non sarebbero un riferimento nemmeno per ciò
che arriva dopo, e un avviso in cima a una pagina sbagliata lascia comunque una
pagina sbagliata. La storia di Git le conserva per intero. Quello che resta da
leggere è questo CHANGELOG, il foglio `docs/prova-la-2.0.md` per chi prova
questa build, e i documenti di progetto in `docs/design/`, che portano una data
e si presentano per quello che sono.

### Meno cose, non solo più cose

- **Il «Test Run» non esiste più.** Non ha mai funzionato: ogni esecuzione vera
  falliva, ed era protetto da un controllo automatico che verificava una firma
  diversa da quella reale — cioè non lo provava affatto.
- **La pagina Consumi perde per intero la sezione per assistente.** Non mostra
  una riga a zero: la tabella è stata rimossa, perché HIRIS ha una chat sola e
  non c'è più nessun id per cui contare. Resta il **contatore complessivo** —
  richieste, token, costo — che però è vero **solo se stai usando una chiave
  API a consumo** (Claude, OpenAI, OpenRouter) o Ollama. Se usi
  l'**abbonamento** Claude, quei numeri non esistono: l'abbonamento non espone
  né i token né il costo della singola risposta. In quel caso la pagina te lo
  **dice** — «i consumi non si misurano sul percorso abbonamento» — invece di
  mostrare zeri o un errore. **Non è un consumo azzerato, è un consumo che non
  viene misurato.**
- Il tetto giornaliero dei messaggi di chat instradati sull'abbonamento resta,
  ed è l'unico freno rimasto.
- Dettaglio per chi ha scritto qualcosa sopra le API di HIRIS: l'evento `done`
  del flusso della chat non porta più il campo `agent_id`.

## [1.1.0-beta.18] — Adesso ricorda davvero (2026-08-05)

**Se gli dicevi una cosa, HIRIS non la teneva.** Rispondeva «preso nota» — e non
salvava niente. Non era un guasto: nel testo che lo governa non c'era **nessuna
riga** che gli dicesse quando ricordare. Aveva lo strumento e nessuna istruzione
per usarlo. In quattro mesi ha imparato da te **tre volte**, tutte e tre lo stesso
giorno, e solo perché gliel'avevi chiesto in modo esplicito.

Adesso basta dirglielo normalmente. *«D'inverno il soggiorno sta bene a 19.5»* è
un'affermazione, non un comando, e tanto basta.

**E quelle tre cose che sapeva erano già sparite.** Chi sei, come capire chi c'è
in casa, e che il sensore meteo esterno è guasto: erano state salvate a luglio con
una scadenza automatica di novanta giorni, ed erano già scadute — invisibili, senza
che nulla lo dicesse. **Questa versione le riporta indietro**, e toglie la scadenza:
ciò che HIRIS sa della tua casa non svanisce più perché è passato un trimestre.

**Ora se ne ricorda da solo.** Prima, anche i ricordi salvati riemergevano solo se
HIRIS decideva di andarseli a cercare. Adesso ciò che gli hai detto entra da sé
nelle conversazioni nuove e nei suoi ragionamenti — e resta distinto da ciò che ha
dedotto per conto suo, così duecento medie settimanali non seppelliscono le tre cose
che contano.

**E quello che dici lo sa HIRIS, non il singolo assistente.** Le tre cose di sopra
erano legate al chatbot con cui parlavi: un secondo assistente non avrebbe saputo del
sensore guasto, e avrebbe ricominciato a proporti soluzioni basate su sensori che non
esistono. Ora valgono ovunque, e ognuna porta il nome di chi l'ha detta. Ciò che è
marcato come riservato resta di chi l'ha scritto.

### Meno cose, non solo più cose

- **Un solo modo di ricordare.** C'erano due strumenti che facevano la stessa cosa
  scrivendo nella stessa tabella, con regole diverse e senza motivo: uno salvava
  subito ma legato a un assistente e con scadenza, l'altro chiedeva il permesso ma
  valeva per tutta la casa e non scadeva mai. Adesso è uno.
- **Via la coda di approvazione per i ricordi**: si salva e basta. La pagina che
  mostra ciò che HIRIS sa — con la possibilità di correggere e cancellare — arriva
  nella prossima versione.
- Via anche l'impostazione di conservazione, la pulizia periodica che non serviva più
  e alcune scritte che promettevano comportamenti non più veri.

### Corretto anche

- **Cancellare un assistente non cancella più ciò che sapeva la casa.** Prima
  spariva insieme a lui.
- Un assistente con permessi ristretti poteva salvare un ricordo e non ritrovarlo
  mai più.
- Un fatto lungo più di due righe veniva **tagliato a metà in silenzio** prima di
  arrivare al modello.
- Le scritte che dicevano «dichiarato da una persona di casa» ora dicono la verità:
  «salvato in conversazione».

## [1.1.0-beta.17] — HIRIS ricorda, e si ricorda da solo (2026-08-04)

**Se non hai mai configurato un fornitore di embedding — cioè, quasi certamente,
se non sai cosa sia — fino a ieri HIRIS non ricordava assolutamente nulla.**
Non «ricordava male»: rifiutava di scrivere. Ogni «ricordati che…» finiva contro
un requisito tecnico invisibile, e non lo diceva a nessuno.

Il caso peggiore era il resoconto delle 08:00. Le scadenze si leggono per data —
una semplice interrogazione sul calendario — e infatti il codice che le legge
**butta via** il dato tecnico che pretendeva in scrittura. Risultato: non si
scrivevano mai, e quel resoconto era **vuoto per sempre** su ogni installazione
appena fatta. E nella pagina **Memoria** si vedeva la cosa che HIRIS aveva
imparato, con accanto un pulsante «Approva» che rispondeva con un errore: la
vedevi, e non potevi tenerla.

**Ora ricorda.** Salvi una scadenza parlando in chat, la approvi, e alle 08:00
la ritrovi nel resoconto. Senza configurare niente.

**E soprattutto: si ricorda da solo.** Prima, anche i ricordi salvati riaffioravano
solo se HIRIS decideva di andarseli a cercare. Adesso ciò che gli hai detto in
passato entra da sé nelle conversazioni nuove e nei suoi ragionamenti: gli dici
una volta che preferisci 21 gradi in salotto, e non serve ripeterglielo.

**Con una regola che vale la pena conoscere, perché riguarda la fiducia.** Quando
HIRIS può confrontare i significati lo fa; quando non può, ti dà le cose più
recenti — e **lo dichiara**. Non ti presenterà mai «gli ultimi cinque ricordi»
spacciandoli per «i cinque più pertinenti». Se configuri un fornitore di embedding
la ricerca per significato torna a funzionare esattamente come prima, e le
etichette cambiano di conseguenza.

### Meno cose, non solo più cose

Questa versione **toglie** anche.

- **I collegamenti fra ricordi non esistono più.** HIRIS poteva collegare fra loro
  le cose che sapeva — e nessuna parte del programma leggeva più quei collegamenti.
  Erano lavoro (e spesa) per un archivio che nessuno apriva. Via la funzione, via la
  tabella.
- Insieme se ne vanno due letture che nessuno chiamava, un ramo di codice diventato
  irraggiungibile e alcuni commenti che spiegavano cose non più vere.

### Corretto anche

- **Un guasto dell'archivio non ti costa più l'annullamento.** Quando il Brain
  regola qualcosa da solo, lascia una traccia che ti permette di annullare. Se il
  servizio di embedding era configurato ma irraggiungibile, quella traccia non
  veniva scritta: la modifica restava applicata e **non era più annullabile**, senza
  che nulla lo dicesse.
- **La revisione quotidiana della casa non si interrompe più in silenzio** per un
  errore interno introdotto durante questi lavori.
- **La chat non dimentica più tutto** quando il servizio di embedding è configurato
  ma non risponde: prima, in quel caso, gli altri percorsi ricordavano e solo la
  chat perdeva la memoria.

## [1.1.0-beta.16] — HIRIS guarda la casa, e si accorge di cosa è cambiato (2026-08-04)

**Fino a ieri, quando HIRIS ragionava su qualcosa che era successo in casa, vedeva
una cosa sola: l'entità che si era mossa.** Una porta, una batteria, un consumo —
e nient'altro. Non sapeva quali stanze esistono, cosa c'è acceso altrove, se
quella porta è aperta da dieci minuti o da tre ore. Soprattutto: non ricordava
nulla di mezz'ora prima. Ogni volta ricominciava da capo.

**Ora HIRIS tiene un ritratto della casa e se lo porta dietro quando ragiona.**
Le stanze e cosa contengono, cosa è acceso e cosa è aperto in questo momento, e —
la parte che conta di più — **cosa è cambiato dall'ultima volta che ha guardato**.
Una casa che gli dice «sono queste sette cose a essere diverse da stamattina» è
una casa su cui può accorgersi di qualcosa, non solo rispondere.

**I rilevatori che scattano hanno una sezione tutta loro, ed è la prima.** Fumo,
gas, allagamento, guasto, manomissione: non finiscono più mescolati alle finestre
aperte. Un rilevatore che è scattato è la cosa più importante che una casa possa
dire, e adesso viene detta per prima.

Il ritratto si aggiorna da solo ogni quindici minuti e non chiama mai Home
Assistant per essere letto, quindi non aggiunge attesa a niente. Registra solo
stati che cambiano di rado — porte, luci, serrature, allarmi — e volutamente **non**
temperature, consumi, umidità: sono numeri che si muovono in continuazione, e
metterli lì dentro vorrebbe dire dire «è cambiato tutto» ogni volta, cioè niente.

### E prima di tutto questo: HIRIS ha smesso di dire cose che non erano vere

Un giro di correzioni su una sola cosa — **la distanza fra quello che HIRIS
dichiarava e quello che faceva davvero.**

- **Una serratura poteva essere aperta da una notifica.** Un dominio pericoloso
  classificato «giallo» produceva una notifica con il pulsante di approvazione, e
  quel tocco eseguiva l'azione **saltando il controllo di sicurezza** — a telefono
  bloccato, senza autenticazione. Ora i domini pericolosi sono forzati al livello
  che richiede sempre un codice.
- **Salvataggi, strumenti e guasti restavano muti.** Cose che non erano andate a
  buon fine venivano riferite come riuscite, o non venivano riferite affatto.
- **Reti di sicurezza promesse e inesistenti.** Alcuni messaggi dichiaravano
  protezioni che nessuna riga di codice applicava, sulla conferma e sul gateway.
- **Un identificativo sbagliato scavalcava il controllo** che invece scattava
  quando l'identificativo mancava del tutto.
- **L'inventario delle entità non si ricaricava** dopo un avvio fallito, e schede
  gemelle raccontavano la stessa cosa in modi diversi.
- **Il chip «eseguiti» contava zero** perché due punti del codice usavano
  vocabolari diversi per le stesse etichette di stato.

## [1.1.0-beta.15] — La memoria funziona davvero, e le notifiche si aprono (2026-08-02)

**Quando chiedevi a HIRIS di ricordare qualcosa, non lo ricordava.** «Ricordati
che la caldaia va revisionata a ottobre» → «salvato» → e quel dato non sarebbe
mai tornato indietro. Non era un errore occasionale: ciò che HIRIS impara nasce
in attesa di approvazione, la ricerca legge solo ciò che è approvato, e il modo
di approvare **non esisteva**. Nessun errore, nessun avviso: solo un ricordo che
non torna.

Ora nella chat, accanto a **Proposte** e **Task**, c'è la voce **Memoria** con il
numero di elementi in attesa: vedi cosa HIRIS ha imparato — il contenuto, quando,
da quale conversazione — e decidi se tenerlo o scartarlo. Approvato significa
richiamabile da quel momento in poi. Ciò che è marcato come **sensibile** resta
coperto finché non sei tu a chiedere di vederlo.

**Se hai usato «ricordati che…» in passato, quei dati sono ancora lì.** Non sono
andati persi: erano solo in attesa di un'approvazione che non potevi dare. Apri
la Memoria e li trovi ad aspettarti. Alcuni di quei ricordi erano stati salvati
senza l'indice che serve a ritrovarli: approvarli ora lo calcola, così
«approvato» significa davvero «richiamabile». Se in quel momento l'indice non si
può calcolare, l'approvazione **te lo dice e non avviene**, invece di lasciarti
un elemento approvato e muto: riprova quando il servizio è di nuovo disponibile.

Un caso restava scoperto anche con la coda: se HIRIS non ha un modo per indicizzare
il testo (nessun servizio di embedding configurato, o momentaneamente fuori uso),
salvare produceva comunque un elemento non richiamabile. Ora in quel caso il
salvataggio **fallisce e te lo dice**, invece di riuscire a vuoto.

**Le notifiche si aprono.** Su iPhone, toccare una notifica di HIRIS non apriva
HIRIS: compariva il selettore di sistema che propone di salvare il sito, e dietro
una pagina vuota. Ora il tocco apre HIRIS **dentro l'app di Home Assistant**,
senza passare dal browser e senza dipendere da come hai esposto Home Assistant
all'esterno. Vale anche per il pulsante **«Apri HIRIS»** delle richieste di
conferma — quello con cui si approva un'azione a rischio — che era rotto allo
stesso modo: la notifica che conta di più era proprio quella che non si apriva.

**Le proposte della Sentinella dicono il vero.** Quando la sorveglianza rileva
qualcosa e propone un rimedio, approvando si ottiene uno **script pronto
all'uso**, da lanciare quando vuoi. La descrizione però raccontava il rimedio
come se venisse eseguito subito. Ora dice cosa ottieni davvero approvando,
mantenendo la descrizione di ciò che è stato rilevato. E se la proposta non
riesce a essere salvata, ricevi comunque la notifica del problema invece di
restare senza l'una e senza l'altra.

**Una sola verità su cosa non funziona in casa.** «Entità non disponibile» veniva
calcolata in due modi diversi, e le due letture potevano contraddirsi: un
dispositivo già spento **prima** che HIRIS partisse poteva non comparire fra le
entità non disponibili, e uno tornato a funzionare mentre HIRIS era fermo poteva
restare segnalato per sempre. Ora il conteggio è uno solo, riletto dagli stati
reali di Home Assistant, e «da quanto tempo» è il tempo vero del dispositivo, non
quello da cui HIRIS se n'è accorto.

**I modelli preconfigurati** dei Chatbot (Energia, Sicurezza, Presenza, Clima,
Irrigazione) istruivano il modello a usare uno strumento che non esiste più: ogni
bot creato da un modello sprecava un tentativo a vuoto. Ora citano solo strumenti
reali, e reali su **entrambi** i modi di chattare — con la tua chiave e con
l'abbonamento — che non hanno gli stessi strumenti a disposizione. Dove uno
strumento esiste solo da una parte (le previsioni meteo), il testo dice cosa fare
quando non c'è.

Sotto il cofano, infine, la **Sentinella non si interrompe più** su una risposta
del modello di forma inattesa: ricade sul comportamento prudente previsto invece
di fermare il giro di sorveglianza, e nemmeno quando il modello scrive come testo
il numero di minuti dopo cui rispegnere un dispositivo — prima quel dettaglio
costava la proposta e la notifica insieme.

## [1.1.0-beta.14] — Le letture dal gateway remoto hanno un perimetro (2026-08-01)

Quando colleghi Claude a HIRIS tramite il gateway MCP, le **azioni** erano già
vincolate dal semaforo: Claude può comandare solo ciò che hai marcato verde. Le
**letture** no. Chiedere lo stato o lo storico di casa non è distruttivo, quindi
partivano senza alcun perimetro — e questo significava che ogni lettura vedeva
tutta la casa, serrature e allarme compresi. Non era una novità introdotta di
recente: era la condizione in cui il gateway ha sempre funzionato.

Ora c'è una **denylist di lettura**: un elenco di entità o domini che non escono
mai dal gateway. Di serie copre le cose che è ragionevole tenersi in casa —
**serrature, pannello d'allarme, telecamere e presenza** (`person`,
`device_tracker`, che rivelano quando la casa è vuota). Non è l'elenco dei domini
pericolosi del semaforo, che riguarda l'azione: una tapparella è rischiosa da
muovere ma innocua da leggere, una telecamera è l'opposto.

Il perimetro vale per **tutte** le letture, non solo per quelle nuove. Non basta
infatti controllare che cosa viene chiesto: parecchie letture non nominano
affatto un'entità (lo stato dell'intera casa, la cronologia degli eventi, le
segnalazioni di salute, l'elenco per stanza), quindi sarebbe bastato **omettere
un parametro** per aggirare il controllo. HIRIS filtra perciò anche le
**risposte**, dichiarando quando ha tolto qualcosa, così il modello sa che sta
vedendo una parte e può dirtelo. Lo stesso filtro copre l'elenco dei **task
pianificati**, che altrimenti avrebbe mostrato al gateway un promemoria come
«arma l'allarme alle 23» con l'entità e l'orario.

**Cambiamento di comportamento se già usi il gateway.** Se una lettura che prima
funzionava ora non restituisce certe entità, o se una richiesta che le nomina
viene rifiutata con un messaggio esplicito, è voluto. L'elenco è configurabile
dall'opzione **`execute_api_read_denylist`** nella configurazione dell'add-on:
puoi restringerlo, allargarlo, o **svuotarlo** del tutto per tornare al
comportamento precedente. Nulla di tutto questo tocca la chat dentro l'add-on,
che ha il suo perimetro e resta com'era.

Chiuso il perimetro, la **cronologia degli eventi** (`get_logbook`) torna
disponibile anche dal gateway: era rimasta fuori proprio perché avrebbe reso
enumerabile in blocco tutto ciò che è successo in casa, e ora non può più.

**Limite dichiarato.** La denylist filtra per entità. La **memoria testuale** di
HIRIS contiene testo libero, non identificativi: se un appunto salvato a mano
contiene un dato sensibile, nessuna denylist per entità può intercettarlo. Quel
caso non è coperto, e non vogliamo dare l'impressione che lo sia.

## [1.1.0-beta.13] — HIRIS vede lo stato di casa e del sistema, e te lo dice (2026-08-01)

Finora HIRIS teneva d'occhio la salute della casa, ma il risultato viveva solo
nella dashboard della configurazione: chiedere in chat «ci sono problemi?» non
serviva a niente. Ora le **segnalazioni del Brain** — batterie scariche, entità
non disponibili da giorni, automazioni rotte, domini pericolosi lasciati aperti,
entità senza area — sono leggibili nella conversazione, con gravità, evidenza e
rimedio suggerito.

HIRIS vede anche lo **stato del sistema**: add-on fermi o in errore, spazio
libero sul disco, salute delle singole integrazioni e **aggiornamenti
disponibili** per core, sistema operativo, Supervisor e add-on. Su
un'installazione senza Supervisor la parte relativa semplicemente non compare,
senza errori.

Sa inoltre raccontare **cosa è successo** — «cosa è successo ieri sera in
salotto?», «chi ha acceso il riscaldamento?» — leggendo il registro eventi di
Home Assistant, e sa **valutare una condizione al volo** con un template, utile
quando serve verificare qualcosa che gli altri strumenti non espongono.

**Tutto questo è in sola lettura, per scelta e non in attesa di un seguito.**
HIRIS vede che ci sono aggiornamenti e te li segnala, ma non li applica: non può
aggiornare, avviare, fermare o riavviare nulla, né direttamente né proponendotelo
per approvazione. Aggiornare il sistema resta una cosa che fai tu, dove la fai
oggi.

**Notifica per i problemi gravi.** Quando la scansione di salute — che gira ogni
30 minuti — rileva un problema **grave**, arriva una notifica push. Una sola:
finché quel problema resta lì, non torna a suonare. Torna a suonare solo se il
problema si era chiuso e si ripresenta, o se una segnalazione già aperta
**peggiora** fino a diventare grave (l'add-on che avevi spento e che poi si
guasta davvero). C'è un periodo di silenzio di 12 ore per assorbire i valori che
oscillano attorno a una soglia, e se un guasto solo apre molte segnalazioni in
un colpo arriva un unico messaggio di riepilogo invece di una raffica. Si
disattiva dall'opzione **"Salute del sistema — notifica i problemi gravi"**
(`brain_notify_high`) nella configurazione dell'add-on; le segnalazioni restano
comunque visibili.

**Azione richiesta se hai Chatbot con permessi personalizzati.** L'elenco degli
strumenti mostrato nella configurazione dei Chatbot era rimasto indietro rispetto
agli strumenti realmente disponibili: ne mostrava uno che non esiste più e ne
ometteva parecchi reali. Ora è allineato. I Chatbot **già salvati con una lista
esplicita di strumenti** però non ereditano le voci nuove: la loro lista è quella
che hai scelto tu, e resta tale. Se hai Chatbot di questo tipo, **riaprili e
risalvali** dalla pagina di configurazione, così raccolgono anche gli strumenti
nuovi. Vale in particolare per lo strumento di conferma delle azioni a rischio
(`confirm_pending`): su un Chatbot con **conferma richiesta** attiva e una lista
esplicita che non lo comprende, digitare il codice OTP non completa l'azione,
perché il modello non ha lo strumento per confermarla. Fallisce dalla parte
sicura — l'azione resta bloccata e non viene eseguita — ma è comunque un
malfunzionamento visibile. I Chatbot senza lista esplicita (tutti gli strumenti)
non sono interessati.

**Batterie: la soglia ora è unica al 15%.** Il resoconto giornaliero calcolava le
batterie scariche per conto suo, con una soglia configurabile che valeva **20%**
per impostazione predefinita, mentre la dashboard di salute usava **15%**: la
stessa casa, due risposte diverse a seconda di dove guardavi. Ora c'è una sola
fonte e una sola soglia, **15%**, uguale in chat, nella dashboard e nel resoconto.
Conseguenza pratica: le batterie fra il 15% e il 20% non compaiono più nel
resoconto giornaliero — non sono sparite, semplicemente non erano ancora da
sostituire secondo il criterio che HIRIS usa ovunque. Le batterie riflettono
l'ultima scansione del Brain, quindi con un ritardo massimo di 30 minuti.

## [1.1.0-beta.12] — Il ripristino di una plancia non dipende più dalla pagina aperta (2026-08-01)

Il pulsante per tornare indietro dopo una sostituzione di plancia viveva nella
memoria della pagina chat: se approvavi la proposta da un'altra schermata non
compariva mai, e bastava un aggiornamento del browser per perderlo. Lo snapshot
restava al sicuro sul disco, ma non avevi più un modo per raggiungerlo.

Ora l'elenco delle versioni ripristinabili arriva dal server, quindi vale
ovunque tu abbia approvato e sopravvive a qualsiasi ricaricamento. Le
sostituzioni delle **ultime 24 ore** restano in evidenza come un annullamento
immediato; quelle più vecchie compaiono in un elenco discreto con la data, da
cui puoi comunque ripristinare. Una versione ripristinata sparisce dall'elenco:
è tornata a essere la configurazione attuale della plancia.

## [1.1.0-beta.11] — Le plance si creano e si modificano per proposta (2026-08-01)

HIRIS puo' ora **creare una nuova plancia** (dashboard Lovelace) e **modificare
quelle esistenti**, ma non le scrive piu' di sua iniziativa: propone, e tu
approvi dalla sezione Proposte — esattamente come per le automazioni. Prima le
dashboard erano l'unico caso in cui la chat scriveva su Home Assistant senza
passare da una revisione.

Nuovi strumenti: `list_dashboards` ed `get_dashboard_config` per leggere le
plance esistenti, `propose_dashboard` per proporre una creazione o una
sostituzione. Le proposte di sostituzione lo dicono a chiare lettere, e prima
di sovrascrivere HIRIS salva uno **snapshot** della configurazione precedente:
se il risultato non convince, "Annulla" la ripristina con un click (ultimi 3
snapshot per plancia).

Rimossi gli strumenti di scrittura diretta delle dashboard
(`add_dashboard_view`, e il tipo `dashboard` da `create_ha_config`); script e
scene restano invariati.

## [1.1.0-beta.10] — Proposte nella chat + fix "Errore di rete" dalla Dashboard (2026-07-31)

**Bug.** Attivare una proposta dalla **Dashboard** dava "Errore di rete", mentre
dalla pagina Proposte funzionava. In realtà l'automazione **veniva attivata**:
la Dashboard riusava `applyProposal()` di `proposals.js`, cablato sul DOM della
pagina Proposte (`#pr-<id>`, `#proposals-list`). Dopo l'apply riuscito, sul DOM
della dashboard quegli elementi non esistono → `checkEmptyList()` cadeva su
`null.querySelector` → un falso `alert('Errore di rete')`. Risolto alla radice
con un **core condiviso solo-fetch** (`proposals-core.js`): ogni vista aggiorna
il proprio DOM, nessuna eredita quello di un'altra. Il peek della Dashboard ora
usa il core e si ricarica; aggiunta anche una guardia difensiva su
`checkEmptyList()`.

**Feature.** Le **Proposte** sono ora accessibili dalla **pagina chat**, con una
**voce di navigazione dedicata** accanto a "Task pianificati" (con badge del
numero in attesa) e un pannello Attiva/Rifiuta. Le proposte sono un'inbox di
azioni come i Task, e vivono dove operi ogni giorno. La pagina Proposte del
config resta disponibile; tutte le viste (chat, Dashboard, config) passano ora
dallo stesso core, quindi quella classe di bug non può ripresentarsi.

## [1.1.0-beta.9] — Chat: "in elaborazione" col logo HIRIS che pulsa + timer (2026-07-31)

La risposta via abbonamento mostrava il testo statico "HIRIS sta pensando…
(risposta in arrivo)". Ora al suo posto: il **logo HIRIS che pulsa**, la scritta
"HIRIS sta elaborando" che scorre **nei colori del logo**, e sotto un **timer che
conta i secondi** — così si vede a colpo d'occhio che sta lavorando e non è
bloccato. Alla risposta il timer si ferma e la bolla mostra il testo. Rispetta
`prefers-reduced-motion`.

## [1.1.0-beta.8] — Build stamp: sapere QUALE build gira (diagnosi cache) (2026-07-31)

Primo passo per chiudere i problemi di cache della live-verify: un **build stamp**
(hash del contenuto del frontend) esposto in `/api/health` e mostrato nell'header
della chat accanto alla versione (`v1.1.0-beta.8 · <stamp>`). Cambia a ogni
modifica del frontend, quindi permette di verificare **con certezza** cosa gira:
se lo stamp non cambia dopo un update → non è arrivato il codice nuovo (cache del
browser/CDN o container non ricostruito), non un bug di logica. HIRIS già serve la
shell `no-store` e gli asset fingerprintati; questo aggiunge l'osservabilità che
mancava per puntare il fix giusto.

## [1.1.0-beta.7] — Modifica automazioni: overwrite anche senza id (per alias) (2026-07-31)

La beta.5 fa scrivere le proposte in HA, ma se il config non riporta l'`id`
(l'LLM spesso lo omette "modificando") si creava un **doppione** invece di
sovrascrivere. Ora `create_automation`, quando manca l'id, **risolve per alias**:
se esiste UNA sola automazione con quel `friendly_name`, modifica quella (riusa
il suo id); solo se non c'è match (o è ambiguo) conia un id nuovo. Fail-safe: in
caso di errore nel lookup, comportamento invariato (nuova).

## [1.1.0-beta.6] — Chat: la conversazione resta + "sta elaborando" (2026-07-31)

- **La chat non sparisce più.** Tornando alla pagina chat dalla configurazione
  (reload pieno) la conversazione dell'agente attivo veniva persa: la history
  era salvata lato server (per Chatbot) ma non veniva mai ricaricata al boot.
  Ora l'agente attivo è ricordato (localStorage) e la sua history ricaricata.
- **Mentre HIRIS elabora:** un indicatore **stile code** (prompt col caret +
  barrette monospace animate) e l'**input bloccato** per tutta l'elaborazione —
  incluso il poll della risposta via abbonamento (prima l'input si riapriva
  troppo presto e si poteva inviare un secondo messaggio mentre HIRIS pensava).

## [1.1.0-beta.5] — Fix bug #2: le proposte di modifica automazioni ora scrivono in HA (2026-07-31)

Root cause (dai log diagnostici beta.3/4): il Chatbot proponeva l'automazione con
`type='automation'` invece di `'ha_automation'`; l'apply non riconosceva l'alias e
cadeva nel ramo "status-only" che marca la proposta applicata **senza scrivere in
HA** — "sembrava applicata" ma l'automazione non cambiava (né errore né duplicato).

- **Normalizzazione del tipo + fail-loud.** `automation`→`ha_automation` (e
  `agent`→`hiris_agent`) alla creazione; un tipo davvero sconosciuto ora viene
  **rifiutato con un errore** invece di essere salvato e perso nel no-op. Il ramo
  status-only logga un warning permanente se mai un tipo non gestito lo raggiunge.
- **Modifica che sovrascrive davvero.** L'`id` presente nel config (che l'LLM
  copia leggendo l'automazione) viene **preservato**, così approvare una modifica
  **sovrascrive** l'automazione esistente invece di duplicarla. Per creare una
  automazione NUOVA l'LLM omette l'`id`. Descrizione del tool aggiornata.
- Rimossi i log diagnostici temporanei `[DIAG]` di beta.3/beta.4.

## [1.1.0-beta.4] — Diagnostica bug #2, giro 2: tipo proposta (2026-07-31)

La beta.3 loggava solo dentro il ramo `ha_automation`, ma l'apply osservato NON
lo attraversava (proposta di altro tipo → ramo "status-only" che non scrive in
HA). Ora si logga il **tipo della proposta prima del branching** e il passaggio
nel ramo status-only. Sempre solo `[DIAG]` temporanei, nessun cambio di comportamento.

## [1.1.0-beta.3] — Build diagnostica (bug #2: overwrite automazioni) (2026-07-31)

Solo **logging diagnostico** temporaneo sul giro di applicazione di una proposta
`ha_automation` (cosa arriva a `create_automation`, se il config ha `id`/`trigger`/
`action`, e lo stato della risposta HA). Serve a individuare perché l'approvazione
non sovrascrive l'automazione esistente. Nessun cambiamento di comportamento; i
`[DIAG …]` verranno rimossi nel commit di fix.

## [1.1.0-beta.2] — Notifiche: apri HIRIS al tap + leggibilità (2026-07-31)

Dalla live-verify: le notifiche della Companion aprivano la Dashboard home ed
erano poco leggibili. Ora:

- **Il tap apre HIRIS.** Ogni push HIRIS porta un `clickAction`/`url` alla UI
  ingress dell'add-on (`/hassio/ingress/<slug>`, ricavato dal Supervisor); il
  pulsante "Apri HIRIS" del pending punta allo stesso path (prima era rotto).
  Se lo slug non è disponibile, il deep-link viene omesso (nessuna regressione).
  I pending rossi restano **solo-OTP**: il deep-link è navigazione, non approva.
- **Più leggibili.** Canale dedicato "HIRIS" e, per il testo lungo, un `subject`.
- **"Nuovo dall'ultima visita".** All'apertura, la Dashboard del Brain evidenzia
  (e scrolla su) gli elementi del feed più recenti della tua ultima apertura —
  così, qualunque notifica tu tocchi, vedi subito cosa è nuovo. Stato locale
  per-dispositivo; rispetta `prefers-reduced-motion`.

## [1.1.0-beta.1] — Agenti v1.1 Fase 2 + 2.5 (2026-07-31, build di verifica)

Build **dev/beta** per la live-verify sul campo — non è la release 1.1.0 (che
arriva a fine Fase 4, con tag). Introduce la **modalità obiettivo** reale e il
primo strato di conferma out-of-band per gli agenti autonomi.

- **Modalità obiettivo (Agente v1.1).** Un agente può lavorare per un
  **obiettivo** in linguaggio naturale: ragiona ed emette **Task dichiarativi**
  (mai chiamate composte al volo), dentro un **perimetro** — entità e servizi
  consentiti, tetto tier, budget token e scadenza per esecuzione. I Task emessi
  ereditano identità e perimetro dell'agente; l'esecuzione li fa rispettare. La
  modalità obiettivo gira su **pianificazione** (gli eventi restano alle regole).
- **Step-up per i Task autonomi.** Un'azione emessa **oltre il verde** non viene
  più saltata in silenzio: **chiede conferma** (tap/OTP) all'**owner**
  configurato (opzione `agent_owner` + canale privato in `notify_users`), e viene
  eseguita solo all'approvazione. Senza owner/canale privato fallisce-chiuso
  (saltata, loggata). I domini pericolosi e i tier "off" non sono confermabili.
- **Perimetro applicato a ogni verdetto.** Un'azione fuori dal perimetro viene
  saltata a qualsiasi tier (non solo sul verde).
- **`max_tier` onorato fino al verde** (nessuna fiducia progressiva in questa
  fase: la fiducia progressiva è la Fase 3).
- **Tetto token robusto.** Il budget per esecuzione morde anche sui backend che
  non dichiarano `usage` (stima conservativa dai caratteri); `deadline_min` resta
  il bound di durata.

## [1.0.0] — Prima versione definitiva (2026-07-29)

Chiude l'arco SP-1→SP-4: HIRIS non è più uno stage sperimentale, è un
add-on con un modello mentale stabile e una cornice front-end coerente.
Nessuna capacità nuova rispetto alla 0.102.x — questa release **consolida**
ciò che le release 0.99.x→0.102.x hanno già introdotto e chiude il rebuild
dell'editor che le sosteneva.

- **Tre entità AI con nomi definitivi.** **Chatbot** — conversazionale, a
  interrogazione: prompt libero, legge HA liberamente, le azioni passano dal
  semaforo. **Agentbot** — autonomo: agisce o segnala **da solo** su un
  proprio trigger (cron/interval/evento), contratto a **verdetto JSON**,
  azione **dichiarata in configurazione**, mai scelta dall'AI. **Brain** —
  il fulcro: ragiona, traccia le abitudini della casa e propone (nuovi
  Agentbot, automazioni HA, evoluzioni), preferendo segnalare-e-chiedere
  piuttosto che agire di testa propria.
- **Home del Brain (`#/`).** Stream dei ragionamenti (rationale del giro
  olistico, nessuna nuova chiamata LLM), segnalazioni da un health-scan a
  **5 controlli read-only** (entità non disponibili, batterie scariche,
  automazioni rotte, domini pericolosi in verde, entità senza area — si
  auto-risolvono quando il problema sparisce), e proposte in attesa di
  revisione, tutto in un unico stream.
- **Layer Modelli (`#/models`).** Attivazione provider esplicita (un
  provider è usato solo se attivo *e* credenziato), **Abbonamento Claude
  Max first-class** (sostituisce la vecchia accoppiata
  `chat_via_subscription`+`bridge_enabled`), catena di fallback unica
  riordinabile, e **modello per-entità**: ogni Chatbot e ogni Agentbot
  sceglie il proprio modello, il Brain il suo (`brain_model`).
- **Cornice unificata.** Un solo editor per Chatbot e Agentbot (stesso kit
  condiviso: dirty-tracking reale, guard di navigazione, selettore entità
  istanziabile — i puntelli legacy che tenevano insieme l'editor precedente
  sono stati smontati). Creazione **goal-first** (`#/nuovo`): l'utente
  scrive l'obiettivo in linguaggio naturale, HIRIS deriva il tipo giusto
  (Chatbot o Agentbot, euristica deterministica — nessuna chiamata LLM, e
  la scelta resta sempre modificabile), poi passa all'editor avanzato per
  rifinire. `#/chatbots/new` resta la via diretta per chi preferisce
  partire dall'editor vuoto. `knowledge_access` (scope memoria) è ora
  **configurabile dalla UI** invece che solo da API.
- **Sicurezza invariata.** Il **semaforo** resta l'unico gate delle azioni
  (tier + denylist domini pericolosi); l'Agentbot ragiona **senza tool
  liberi** (single-shot, ristretto a tool di sola lettura) e la sua azione
  è sempre dichiarata in configurazione, mai scelta dall'AI — la linea
  rossa fra prompt libero (Chatbot) e verdetto-JSON (Agentbot) è tenuta
  strutturalmente (due builder disgiunti su due endpoint disgiunti).
- **Qualità.** Alla suite Python si aggiunge una nuova suite di **test
  comportamentali front-end** (`node --test` + jsdom, DOM vero e
  interazione, non solo asserzioni di testo) eseguita in CI insieme a
  pytest.

**Nota operativa per chi aggiorna:**

- Chi arriva da una versione **≤ 0.101.x** ha già eseguito le migrazioni
  dati (rename `agent→chatbot`/`lente→agentbot`, `knowledge.db`,
  `chat_history.db`, MQTT) al passaggio per la 0.102.0 — vedi le note
  operative di quella release. Non c'è nessuna migrazione dati aggiuntiva
  per la 1.0.0: solo il front-end è stato ricostruito.
- **Aggiornare HIRIS e Retro Panel insieme**: Retro Panel **≥ 2.24.0**
  richiede HIRIS **≥ 0.102.0** (il proxy chiama `/api/chatbots`, non
  `/api/agents`).
## [0.102.1] — Fix: le proposte non falliscono più con un errore indefinito (2026-07-28)

### Corretto
- **Proposte di automazione**: quando il modello ometteva un campo obbligatorio nella
  chiamata allo strumento, l'errore risultante era un `KeyError` intercettato dal
  gestore generico — l'utente vedeva solo *"Strumento non riuscito. Riprova più tardi"*
  e la proposta non veniva mai creata. Ora il messaggio nomina il campo mancante
  (es. *"Campi obbligatori mancanti: routing_reason"*), così il modello può correggersi
  e riprovare.
- Stesso difetto chiuso **come classe**: ogni strumento a cui manchi un campo
  obbligatorio (`send_notification`, `call_ha_service`, `create_task`, …) ora riporta
  quale campo manca invece di un errore indistinto.
- Rimossa una fuga di dettagli interni (`str(exc)` grezzo) nel percorso di salvataggio
  delle proposte.

## [0.102.0] — SP-4 Fase A: rename profondo Chatbot/Agentbot (2026-07-28)

Rinominato in modo esteso `agente→Chatbot` e `lente→Agentbot` in tutto HIRIS
(entità, API, route, DB, storage, frontend, wire MQTT, plumbing interno) e
aggiornato Retro Panel in lockstep. **Comportamento invariato** — solo nomi:
stesso semaforo, stessi contratti Agentbot (verdetto-JSON senza tool) e
Chatbot (tool liberi senza trigger), stesso runner, stessa memoria, stesso
scheduling.

- **API/route:** `/api/agents`→`/api/chatbots`, `/api/lenses`→`/api/agentbots`,
  `#/agents`→`#/chatbots`, `#/sentinel` (lenti)→`#/agentbots`. Le route
  `/api/chat`, `/api/entities`, `/api/suggestions*`, `/api/sentinel/policy`,
  `/api/sentinel/timeline` (config/timeline Sentinella, non le lenti
  user-defined) restano invariate.
- **DB/storage:** colonna `knowledge_items.lens`→`chatbot_id`; colonne e indici
  `chat_store` (`agent_id`→`chatbot_id`, `idx_msg_agent/idx_sess_agent`→
  `idx_msg_chatbot/idx_sess_chatbot`); `agents.json`→`chatbots.json`,
  `sentinel_lenses.json`→`agentbots.json`. Migrazioni automatiche, idempotenti
  e non-fatali al boot: nessuna perdita dati, nessun intervento manuale
  richiesto.
- **Wire MQTT:** topic `hiris/agents`→`hiris/chatbots`, nuovo schema id
  discovery. **Le entità Home Assistant scoperte col vecchio schema vengono
  ripulite automaticamente e ricreate col nuovo** al primo avvio — un
  eventuale riordino delle entità HIRIS in Home Assistant dopo l'aggiornamento
  è atteso.
- **Chat-wire coerente:** il body di `/api/chat` accetta ora `chatbot_id` come
  chiave primaria, con `agent_id` mantenuto come fallback retro-compat — le
  dashboard Lovelace esistenti continuano a funzionare senza modifiche;
  la card `hiris-chat-card.js` scrive `chatbot_id` nelle nuove configurazioni.
- **Retro Panel aggiornato in lockstep** (v2.24.0): il proxy HIRIS chiama ora
  `/api/chatbots` invece di `/api/agents`.
- **Non rinominato (per design):** l'etichetta di origine richiesta
  `agent_id="mcp-gateway"/"unknown"` in `handlers_execute.py` /
  `handlers_gateway_pending.py` / `http_tools.py` (è un'origine, non un id di
  Chatbot); il subsystem `hiris/app/agent/runner.py` (poller della coda di
  ragionamento, non l'entità Chatbot); il prefisso discovery HA
  `"homeassistant"`; l'aggettivo "agentic" nei runner.

**⚠️ Note operative per l'aggiornamento:**

- **Aggiornare HIRIS e Retro Panel insieme.** L'API è cambiata: Retro Panel
  ≥ 2.24.0 richiede HIRIS ≥ 0.102.0 (il proxy RP chiama `/api/chatbots`, che
  non esiste sulle versioni HIRIS precedenti).
- **Aggiornamento non reversibile.** Le migrazioni automatiche riscrivono
  `knowledge.db` (schema v3) e `chat_history.db`, e rinominano
  `sentinel_lenses.json`→`agentbots.json` sul disco. Un downgrade a una
  0.101.x precedente **non è supportato** dopo l'aggiornamento — fare uno
  snapshot dell'add-on/HA prima di aggiornare.
- **Reset una-tantum atteso (non è un bug).** Al primo avvio dopo
  l'aggiornamento: il cooldown e il cap giornaliero degli Agentbot, e i
  timer di durata (`duration_min`) delle condizioni in corso, ripartono da
  zero (cambio di chiave interna `lens:*`→`agentbot:*`); le entità MQTT
  scoperte col vecchio schema (`hiris_<id>_*`) vengono ritirate e
  ripubblicate col nuovo schema (`chatbot_<id>_*`) — un eventuale riordino
  delle entità HIRIS in Home Assistant è quindi atteso.

## [0.101.0] — Brain come fulcro: home, stream ragionamenti, health-scan advisory (SP-3 v1) (2026-07-28)

**Home del Brain su `#/`:** supervisione casa + stream ragionamenti (cattura rationale del giro olistico, nessuna nuova chiamata LLM) + segnalazioni (health-scan a 5 check read-only: entità non disponibili, batterie scariche, automazioni rotte, domini pericolosi in verde, entità senza area).

- **Nuovi endpoint `/api/brain/feed|reasoning|advisories`:** aggregatore unificato, endpoint advisory con ack/dismiss.
- **Advisory sola-lettura:** non attuano mai; i fix passano dal percorso proposte→semaforo.
- **Feed unificato:** 4 sorgenti tipizzate + timestamp: rationale + health-scan + proposte + sentinel tracce.
- **Cattura rationale:** sanitizzato, retention-capped, no nuovo egress LLM.

---

## [0.100.0] — Layer Modelli: attivazione provider, una catena, modello per-entità e per-provider (SP-2) (2026-07-27)

Ridisegno della gestione dei modelli AI (retro-compatibile: nessun install
esistente cambia comportamento).

- **Attivazione provider esplicita:** toggle `provider_subscription/claude/openai/
  openrouter/ollama` nella config dell'addon. Un provider è usato solo se attivo
  E con credenziale. Su un install esistente (toggle a false) i provider attivi
  sono derivati dalle credenziali già presenti — comportamento invariato.
- **Abbonamento first-class:** il toggle `provider_subscription` sostituisce la
  vecchia accoppiata `chat_via_subscription`+`bridge_enabled` (che restano letti
  per retro-compat). Attivarlo abilita chat, Brain e Agentbot in `auto`
  sull'abbonamento. Il fail-safe della coda di ragionamento è preservato.
- **Una catena modello globale** con failover, al posto della doppia
  `chat_policy`/`automatic_policy`. Riordinabile; ricalcolata al boot includendo
  sempre tutti i provider attivi.
- **Modello per-entità:** ogni **Chatbot** e ogni **Agentbot** sceglie il proprio
  modello (nuovo campo per-Agentbot); il **Brain** ha il suo (`brain_model`).
- **Modello di default per-provider:** per Claude/OpenAI/OpenRouter scegli quale
  modello usare quando l'entità è in `auto` (Ollama usa il suo modello fisso).
- **Nuova sezione "Modelli"** (`#/models`): provider attivi + stato credenziale,
  catena, assegnazione per-entità, embeddings (dichiarati separati —
  l'Abbonamento non fa embeddings), con distinzione tra impostazioni applicate
  al riavvio e quelle live.
- **Sicurezza invariata:** semaforo, contratto Agentbot verdetto-JSON-senza-tool,
  gate egress memoria sensibile (che continua a fallire in sicurezza), loopback
  MCP e token OAuth. Nessun segreto esposto dalle API.


## [0.99.5] — Rinomina AI: Chatbot / Agentbot / Brain (SP-1a) (2026-07-27)

Fondazione dei nomi (SP-1 della north-star). Rinominato **solo il testo
visibile** delle entità AI, senza toccare codice interno, API, route o DB:

- **Chatbot** = assistente conversazionale, a interrogazione (chiedi → risponde).
- **Agentbot** = entità autonoma/proattiva, agisce o segnala da sola su trigger.
- **Brain** = il core che ragiona, traccia le abitudini e propone nuovi Agentbot,
  automazioni HA ed evoluzioni.

Aggiornati: navigazione/breadcrumb, editor e lista Chatbot, viste proattive,
pagina chat + card Lovelace, dropdown modelli, pagine consumi/task, e
`PRODUCT.md`. Identificatori, endpoint `api/agents`, route `#/agents`/`#/sentinel`
e la colonna DB restano invariati: **nessuna rottura**, i dati esistenti non
sono toccati. Il wizard di onboarding usa il termine neutro "assistente" perché
copre più tipi.


## [0.99.4] — Diagnostica errori chat abbonamento (2026-07-27)

- Il runner chat via abbonamento ora, se `claude -p` fallisce, logga stdout+stderr
  e restituisce il dettaglio dell'errore (auth/quota/ecc.) invece del muto
  "[errore runner]" — sia nel log sia nella risposta, per diagnosi.


## [0.99.3] — Chat via abbonamento self-contained (MCP interno + runner in-addon) (2026-07-27)

Passo verso un'app unica: la chat via abbonamento può ora girare **interamente
dentro l'addon**, senza il gateway esterno. **Opt-in, spenta di default** — chi
usa la chat con API key non è toccato.

- **MCP interno:** l'addon espone i propri tool via un server MCP su `127.0.0.1`
  (solo loopback), che inoltra alla execute-API interna — allowlist e **semaforo
  invariati**.
- **Runner in-addon:** l'immagine include node + Claude CLI; un worker interno
  consuma la coda di ragionamento e lancia `claude -p` (autenticato via il nuovo
  campo secret **`claude_code_oauth_token`**, da `claude setup-token`) contro
  l'MCP interno. Si attiva solo con `chat_via_subscription: true` + token.
- **Kill-switch/audit** in-memory sul percorso MCP.
- Nessuna esposizione pubblica, nessun OAuth: tutto su loopback. Il gateway
  esterno non è più necessario per questo percorso (dismissione separata).

## [0.99.2] — Fix modifica automazioni via proposta (2026-07-26)

- **Approvare una proposta di *modifica* automazione ora sovrascrive davvero
  l'automazione esistente in Home Assistant**, invece di crearne una duplicata
  lasciando l'originale invariata. Prima l'apply coniava sempre un id nuovo;
  ora riusa l'id dell'automazione da modificare (dal parametro esplicito o dalla
  config). Una proposta di automazione *nuova* nata copiando una esistente non
  può più sovrascrivere per errore l'originale (l'id viene rimosso se non stai
  esplicitamente modificando). Rilevante per la chat con tool HA reali.

## [0.99.1] — Residui di robustezza/privacy pre-1.0 (2026-07-26)

Patch sulla RC 0.99: chiusi i tre residui low-impact rimasti dalla review, con
revisione indipendente (Fable) = *ready to merge*.

- **Privacy step-up:** l'OTP di conferma viene inviato solo a un dispositivo
  privato per-utente; un servizio `notify` condiviso/globale (o
  `persistent_notification`) non riceve più il codice — in quel caso l'azione
  ricade sul flusso "richiede conferma" senza mai esporre il segreto.
- **Mayan:** un errore di scrittura dei chunk dopo la creazione del documento
  esegue il rollback dell'item (che ora ripulisce anche i chunk orfani), così
  il documento viene ritentato intero al giro successivo invece di restare un
  gap parziale permanente; un doppio errore viene loggato senza interrompere il
  resto del batch.
- **Messaggi:** l'avviso di circuito aperto distingue backend cloud
  ("Il servizio AI") da locale ("Il backend locale"); errore generico di
  dispatch tutto in italiano.

_Nota infra (non tocca l'addon): il runner del gateway MCP chat-via-abbonamento
su .31 girava una build precedente al ramo chat — redeployato; la chat via
abbonamento ora risponde correttamente._

## [0.99.0] — Chiusura finding medium/low pre-1.0 (2026-07-26)

Release candidate verso la 1.0: chiusi **tutti i finding medium e low** della
review multi-agente dell'intera codebase (i critical/high erano già stati
chiusi nella 0.90.0). Review finale whole-branch indipendente (Fable): nessun
finding critical o important, esito **pronto al merge**.

- **Robustezza task/lenti:** finestra oraria che scavalca la mezzanotte gestita
  correttamente (le finestre notturne non scadono più per errore); una finestra
  degenere `from==to` ora scade invece di restare attiva per sempre; le lenti
  memorizzate ma non più valide vengono loggate quando scartate (niente sparizioni
  silenziose); cron con valori fuori range rifiutato alla creazione.
- **Sicurezza difesa-in-profondità:** sanitizer anti-injection ampliato (marcatori
  strutturati, forme flesse di override/bypass); filtro storico HA con quoting;
  `limit` negativo sui log del sentinella limitato all'intervallo `[1,200]`;
  errori di dispatch generici verso il chiamante (dettaglio solo nei log server).
- **Concorrenza:** cleanup dei task su snapshot sotto lock; riferimenti forti ai
  task immediati; circuit-breaker e avviso di troncamento sui percorsi di chat.
- **Frontend:** id nei pulsanti passati via data-attribute (niente interpolazione
  di stringa JS); escaping quote-safe condiviso.
- **Infra/deps:** dipendenze principali con cap di versione; `run.sh` con guardie
  su jq, formato CIDR e pre-flight dei provider LLM (avvisi chiari all'avvio).
- **Mayan:** un fallimento transitorio dell'embedder non marca più il documento
  come ingerito (verrà ritentato al prossimo giro).

## [0.90.0] — Hardening di sicurezza pre-1.0 (2026-07-25)

Release intermedia verso la 1.0: dopo una **review completa multi-agente
dell'intera codebase**, sono state chiuse **tutte le vulnerabilità critiche e
alte** individuate, ciascuna con fix + revisione indipendente.

- **Semaforo rafforzato:** anche l'attivazione di automazioni e degli helper
  (input_boolean/number/text/select) passa ora dal controllo tier; le azioni
  vengono eseguite esattamente sulle entità autorizzate (niente più diffusione
  a tutto il dominio quando l'ambito è una singola entità).
- **Approvazione step-up più sicura:** l'approvazione delle azioni sensibili
  richiede l'interfaccia HIRIS (un umano), non il token di servizio usato dal
  gateway — così un componente automatico non può auto-approvarsi.
- **Isolamento dei dati:** niente accesso incrociato tra utenti agli elementi
  privati del second-brain; nessuna fuga di dati personali tra conversazioni;
  gli strumenti di lettura rispettano gli ambiti configurati; corretto un caso
  di SSRF/percorso e uno di possibile mescolamento di dati tra richieste.
- **Validazione e robustezza:** soglie dei rilevatori e configurazione
  validate prima di essere applicate; failover automatico tra modelli LLM se
  un backend è irraggiungibile; i task pianificati non restano più bloccati.
- **Chat via abbonamento più reattiva** (lato infrastruttura).

## [0.38.0] — UI/UX hardening pre-1.0 (2026-07-25)

- **Configurazione più chiara:** rimosso un campo inutilizzato (Primary Model),
  descrizioni corrette (incluso il toggle Debug, che da solo non apre la porta —
  la porta si mappa nella sezione Rete), strategie LLM distinte, e valori
  numerici ora validati.
- **App più robusta:** le pagine sconosciute mostrano un fallback invece di
  restare bloccate; se una sezione non carica, ora lo dice invece di mostrare
  trattini vuoti o una falsa schermata di primo avvio.
- **Pulizia e privacy:** rimossi residui di sviluppo e sostituito il servizio di
  notifica di esempio personale con uno neutro predefinito.
- **Accessibilità:** filtri e campi dei form ora usabili da tastiera e con
  etichette associate; menu laterale con stato annunciato agli screen reader.

## [0.37.0] — Maggiordomo: briefing e scadenze (Slice 7 verso 1.0) (2026-07-25)

- **Il maggiordomo:** ogni mattina un unico riepilogo in linguaggio naturale
  delle scadenze imminenti (dai tuoi documenti) e dello stato notevole della
  casa (porte/finestre aperte, batterie scariche) — al posto delle vecchie
  notifiche ripetute una per scadenza.
- **Promemoria urgenti, non ripetuti:** le scadenze di oggi/domani/scadute
  ricevono un avviso puntuale, una sola volta per soglia.
- **A richiesta in chat:** puoi chiedere "cosa devo fare oggi?" e ottenere lo
  stesso riepilogo.
- Privacy: le scadenze sensibili entrano nel riepilogo solo quando
  l'elaborazione resta locale — sia nel briefing del giorno sia nella richiesta
  in chat (che rispetta anche la configurazione di accesso ai dati sensibili
  dell'agente). Il riepilogo segnala quante scadenze riservate ha nascosto.

## [0.36.1] — Hardening anti-injection italiano (2026-07-25)

- Il filtro anti-manipolazione che protegge il cervello dalle istruzioni
  nascoste nei dati ora riconosce anche le formule italiane ("ignora le
  istruzioni", "dimentica tutto", "agisci come…"), non solo quelle inglesi —
  senza intaccare i testi legittimi (es. "il sistema ha ignorato l'evento").

## [0.36.0] — Ragionamento consapevole (Slice 6b verso 1.0) (2026-07-24)

- **Il cervello ora ragiona con memoria:** quando la sentinella valuta un
  evento (o durante il controllo giornaliero "va tutto bene?"), tiene conto
  degli insight e delle preferenze rilevanti che ha imparato sulla tua casa,
  non solo del dato grezzo del momento.
- **Privacy per progettazione:** le informazioni marcate come sensibili
  entrano nel ragionamento solo quando l'elaborazione resta locale; con un
  modello cloud il cervello usa solo informazioni non sensibili.

## [0.35.1] — Fast-follow ciclo cognitivo (2026-07-24)

- Il cervello ora mantiene una sola riga di taratura annullabile per rilevatore
  (le tarature ripetute superano le precedenti, niente più righe "Annulla"
  bloccate).

## [0.35.0] — Ciclo cognitivo: soglie auto-apprese (Slice 6 verso 1.0) (2026-07-24)

- **Soglie auto-apprese:** il cervello tara le soglie di rilevamento (v1: consumo)
  sulla base dei dati reali della tua casa invece che su valori fissi — solo per i
  rilevatori già attivi, con limiti di sicurezza, e con un annullamento.
- **Spiegabilità:** ogni configurazione/taratura automatica del cervello lascia una
  traccia in memoria, così puoi chiedere in chat "perché hai cambiato X?" e ottenere
  la spiegazione.
- Il ragionamento consapevole (il cervello che consulta insight e preferenze durante
  la valutazione) arriva in una versione successiva.

## [0.34.0] — Lenti definite dall'utente (Slice 5b verso 1.0) (2026-07-24)

- **Crea le tue lenti:** oltre ai detector predefiniti, ora puoi definire lenti
  custom dalla pagina Sentinella — scatto su **evento** (quando un'entità supera
  una soglia, con durata opzionale) o a **tempo** (cron/interval), con
  ragionamento AI opzionale (un tuo prompt) e un'azione (notifica o un servizio).
  Le azioni passano sempre dal semaforo (target deterministico dalla tua config;
  l'AI decide solo se/come avvisare, mai cosa attuare).

## [0.33.0] — Lenti e Personas (Slice 5 verso 1.0) (2026-07-24)

- **Modello unificato:** niente più due paradigmi. Il livello proattivo è la
  Sentinella (detector/situazioni "lenti", tarabili); la chat è configurata con
  **Personas** (prompt, tool, memoria, politica chat). Ritirata la vecchia macchina
  di azioni/regole/stati degli agenti autonomi (sostituita dalla pipeline sicura
  della Sentinella con il semaforo).
- Le lenti definite dall'utente (trigger e prompt personalizzati) arrivano in una
  versione successiva.
- Le installazioni pre-esistenti con agenti autonomi legacy mantengono solo i campi
  persona (chat): i vecchi comportamenti autonomi sono sostituiti dalla Sentinella,
  senza migrazione automatica dei comportamenti custom.

## [0.32.0] — Chat via abbonamento (Slice 4b verso 1.0) (2026-07-24)

- **La chat può girare sull'abbonamento Claude** (opzione `chat_via_subscription`,
  default off): quando attiva, i messaggi sono elaborati in modo asincrono da un
  runner esterno via `claude -p` (a costo zero di token metered), con la chat che
  mostra "risposta in arrivo" e la recupera al termine. Cap chat giornaliero
  separato e una sola risposta in volo per conversazione.
- Con l'opzione off la chat resta sincrona come prima (nessun cambiamento).

## [0.31.0] — Due politiche di routing LLM (Slice 4 verso 1.0) (2026-07-24)

- **Due politiche separate** per la scelta del provider AI: una per il ragionamento
  **automatico** (sentinella, agenti proattivi/schedulati) e una per la **chat**
  interattiva — configurabili come ordine di backend (es. `claude,ollama`) dalle
  opzioni dell'add-on (`automatic_policy` / `chat_policy`). Vuote = usano la
  strategia esistente (nessun cambiamento per chi non le imposta).
- Il modello per-agente resta come override esplicito quando serve.

## [0.30.0] — Memoria unificata (Slice 3 verso 1.0) (2026-07-23)

- **Un unico substrato di memoria:** la memoria di lavoro per-agente confluisce nel
  second brain (KnowledgeStore) con scoping unificato — personale (owner), condivisa
  (home) e di lavoro dell'agente (lens). `save_memory`/`recall_memory` restano come
  alias. Migrazione automatica una-tantum della memoria esistente (nessuna perdita).
- La conoscenza personale è ora correttamente **per-utente** (non più tutta "home").
- Il filtro `kinds` di `knowledge_access` è finalmente attivo.
- Rinominato il DB delle classificazioni entità in `home_map.db` (toglie l'ambiguità
  con il knowledge store).

## [0.29.0] — Step-up di conferma dalla chat (Slice 2 verso 1.0) (2026-07-23)

- **Conferma out-of-band per le azioni a rischio richieste in chat:** un'azione
  gialla/rossa o su un dominio pericoloso richiesta a un assistente viene congelata
  e confermata dal telefono dell'utente — **tap** sulla notifica (primario) o
  **codice OTP** digitato in chat (fallback, tool `confirm_pending`). L'azione
  eseguita è quella congelata: l'assistente non può alterarla, solo sbloccarla.
- **Notifiche per-utente:** mappa persona HA → servizio notify (con fallback globale),
  così la conferma arriva al telefono di chi sta chattando.
- **Inbox unica** "Da approvare": i pending di chat e gateway nello stesso elenco.
- **Sicurezza:** azioni con target per area/dispositivo/label sui percorsi non
  confermati sono ora bloccate (fail-closed), per non aggirare gli override per-entità.

## [0.28.0] — Semaforo universale (Slice 1 verso 1.0) (2026-07-23)

- **Semaforo universale (Slice 1 verso 1.0):** il semaforo (tiers/entity_tiers)
  e la denylist domini pericolosi sono ora il gate UNICO su ogni `call_ha_service`
  — chat, agenti, gateway, sentinella e task differiti passano tutti dallo stesso
  controllo (`hiris/app/security/semaphore.py`).
- **Fail-closed:** un dominio non configurato nel semaforo (`off`) blocca l'azione
  anche da chat. Configura le categorie dalla pagina gateway perché le azioni siano
  eseguibili. Le letture non sono mai gated.
- Le azioni yellow/red richieste in modo **non confermato** (chat/agente diretti) sono
  per ora bloccate; il flusso di **conferma umana esistente del gateway** ("Approva" dalla
  notifica) continua a eseguirle, inclusi i domini pericolosi quando approvati out-of-band
  (`tier_confirmed`). Lo step-up di conferma dalla chat arriva nella Slice 2.

## [0.27.0] — Cervello auto-proponente + selettore entità (2026-07-23)
- **Selettore di entità** nella pagina Sentinella: scegli le entità dalla lista filtrata
  per tipo (niente più entity id scritti a mano). Nuova API `/api/entities`.
- **Cervello auto-proponente**: la scansione olistica confronta l'inventario della casa con
  la configurazione attuale, trova buchi di copertura e **auto-configura** nuovi detector
  (marcati "brain", con undo dalla pagina "Suggerimenti"). Le opportunità di gestione
  diventano proposte di automazione (approvazione umana — le automazioni HA girano fuori
  dal semaforo). Grounding + cap anti-runaway; il cervello non tocca mai la config utente.

## [0.26.0] — Ponte push→abbonamento: coda di ragionamento (scheletro olistica) (2026-07-22)

- **Nuova fondazione: coda di ragionamento (`ReasoningQueue`)** + API
  `/api/reasoning/claim` e `/api/reasoning/submit` (nonce monouso). Con
  `bridge_enabled`, la scansione olistica non ragiona più inline: accoda un job
  che un runner esterno (abbonamento Claude) drena e a cui restituisce la
  Decisione — eseguita da HIRIS con il semaforo (il runner non bypassa la
  sicurezza).
- **Fallback**: i job non serviti entro la scadenza vengono ragionati dal
  provider metered/locale (con cap), così il cervello resta vivo se il runner è
  giù. Opzioni addon `bridge_enabled`/`bridge_deadline_min`/`bridge_fallback`.
- Solo la scansione olistica passa dal ponte in questa versione; i tool gateway
  e il container runner arrivano nei rilasci successivi.

## [0.25.0] — Cervello proattivo: preparazione contestuale (fetta 3) (2026-07-22)

- **Nuova capacità: preparazione al rientro serale.** Quando la presenza passa
  fuori→casa ed è sera (sole sotto l'orizzonte o dopo un'ora configurata), HIRIS
  attiva una scena configurata (luci esterne/ingresso + clima) — con autonomia
  graduata sul semaforo (verde+opt-in per farlo da solo, altrimenti propone).
- Trigger a evento in tempo reale (transizione di presenza), distinto dal
  guardiano anomalie e dalla ronda situazioni; cooldown anti-flapping.
- Sicurezza: unico attuatore gated da semaforo + denylist; target deterministico
  dalla config (una scena HA); default prudente (agisci-auto spento).
- Config: sezione "Preparazione" nella pagina Sentinella. La prossimità
  (anticipazione prima dell'arrivo) è un'estensione futura opzionale.

## [0.24.0] — Cervello proattivo: valutatore di situazioni (fetta 2) (2026-07-21)

- **Nuova capacità: valutazione olistica e periodica delle situazioni di casa.** Una
  ronda deterministica (zero-AI) costruisce una foto della casa (presenza, meteo,
  temperatura esterna, allarme, salute HA) e sveglia il cervello solo quando una
  situazione scatta.
- **3 situazioni iniziali**: caldo forte + nessuno in casa → avvia irrigazione per
  N minuti (prima azione autonoma "verde", opt-in, con spegnimento programmato);
  tutti fuori + allarme disinserito → allerta (l'allarme non si arma mai in
  autonomia — denylist); scansione olistica AI (rate-capata) per gli imprevisti.
- **Sicurezza**: unico attuatore (l'esecutore) gated da semaforo + denylist; azione a
  target deterministico dalla config; default prudente (agisci-auto spento).
- **Config**: sezione "Situazioni" nella pagina Sentinella; intervallo ronda addon.

## [0.23.0] — Cervello proattivo: Sentinella anomalie (fetta 1) (2026-07-20)

- **Nuova capacità: livello cognitivo proattivo.** Un guardiano deterministico
  (zero-AI) sorveglia lo stato della casa in tempo reale e sveglia un ragionamento
  AI solo quando un segnale supera soglia/durata, con debounce, cooldown e cap
  giornaliero rigido.
- **4 detector**: aperture prolungate, catena del freddo (frigo/freezer),
  consumo anomalo, batterie scariche. Configurabili dalla nuova pagina "Sentinella".
- **Autonomia graduata sul semaforo**: verde → agisci-e-notifica (opt-in, spento
  di default); giallo → proponi; rosso/off → solo allerta. Ogni azione è
  rivalidata dal semaforo lato server (anti prompt-injection).
- **Osservabilità**: timeline eventi (segnale → esito) nella pagina Sentinella.
- **Opzioni addon**: cap risvegli/giorno, pausa tra risvegli, azioni automatiche
  su domini verdi.

## [0.22.1] — Fix creazione dashboard da chat: tetto token e costruzione incrementale (2026-07-17)

- **Fix: la creazione di dashboard/script da chat sembrava riuscire ma non
  produceva nulla.** La chiamata con l'intero config Lovelace superava il limite
  di output (max_tokens 4096): la generazione si troncava a metà e il runner
  restituiva solo il testo del preambolo senza eseguire la creazione. Ora la chat
  ha un tetto di output più alto (16000 token — è un tetto, non aumenta il costo
  delle risposte normali), i troncamenti vengono segnalati con un messaggio chiaro
  invece del falso "creata", e le dashboard grandi si costruiscono in modo incrementale.
- **Nuovo strumento chat `add_dashboard_view`**: aggiunge una vista/stanza alla
  volta a una dashboard esistente, così case con molte stanze non superano mai il
  limite di token in una singola risposta.
- **`create_ha_config`** guida il modello a creare prima la dashboard con poche
  viste e poi aggiungere le stanze una alla volta.
- **Modelli locali (OpenRouter/Ollama)**: stessa gestione del troncamento
  (`finish_reason=length`) del percorso Claude.
- **Fix: rollback dashboard orfana.** Se `lovelace/config/save` fallisce dopo la
  creazione, la dashboard vuota appena creata viene eliminata, evitando che i
  tentativi successivi falliscano per sempre su un url_path ormai esistente.
- **Cap `max_tokens` per tipo di agente**: chat fino a 16000, agenti
  proattivi/reattivi restano a 8192 (costo, latenza, sicurezza prompt-injection).

## [0.22.0] — Generazione config HA da chat e MCP (dashboard, script, scene) (2026-07-17)

- **Nuova capacità: HIRIS crea dashboard Lovelace, script e scene su Home Assistant.**
  Nuovo tool `create_ha_config` (chat-only). Da chat HIRIS l'artefatto viene scritto
  subito su HA; dal gateway MCP viene salvato come **proposta pending** che l'operatore
  approva dalla pagina Proposte (con anteprima del config), rispecchiando il semaforo di
  sicurezza già esistente per `call_ha_service`.
- **Write layer HA**: `create_script`/`create_scene` via REST config API (+ reload);
  `create_dashboard` via WebSocket Lovelace (`lovelace/dashboards/create` + `config/save`).
  Dashboard sempre additive (nuova voce in sidebar, non tocca quelle esistenti).
- **Validazione condivisa** in `config_tools.py`: slug/id, config non vuoto, cap dimensione,
  presenza di `views` per le dashboard. Identica per il percorso chat (scrittura diretta)
  e MCP (proposta).
- **Sicurezza**: da MCP il tool non viene mai eseguito direttamente (intercettato prima del
  dispatch → proposta); non disponibile agli agent non-chat (proattivi/reattivi restano
  read-only); output non fidato nella UI review escapato (stored-XSS chiuso).
- **Perché**: generare plance, scene e script in linguaggio naturale, mantenendo il
  controllo umano quando la richiesta arriva da un canale esterno (MCP).

## [0.21.2] — Notifiche persistenti Home Assistant (send_notification) (2026-07-01)

- **Nuova capacità: notifiche persistenti nel dashboard HA.** `send_notification`
  ora supporta il canale **`ha_persistent`** (→ `persistent_notification.create`,
  con `title` e `notification_id`; rimozione via `dismiss` passando `notification_id`
  e `message` vuoto). Anche il canale `ha_push` ora invia il `title`.
- **Perché**: un task creato via MCP gateway per creare una notifica persistente non
  veniva eseguito — `persistent_notification` non è tra le categorie del semaforo
  (tier `off`), i task rifiutano le `call_ha_service` senza `entity_id`, e non
  esisteva alcun percorso per emettere `persistent_notification`. Le notifiche sono
  informative e non azionano dispositivi: ora hanno un canale dedicato, fuori dai
  cancelli di attuazione ("sempre permesse").
- **Execute-API**: `send_notification` è sempre esposto (indipendente da
  `EXECUTE_API_TOOLS`), così il gateway può sempre raggiungere l'utente.
- **Osservabilità**: i risultati di rifiuto dell'execute-API ora includono
  `"ok": false` (non più scambiabili per successo dal chiamante MCP).
- Guida `create_task` aggiornata: usare `send_notification` per le notifiche, mai
  `call_ha_service` su `persistent_notification`/`notify`.
- Nuovi test `tests/test_notifications.py` + copertura execute-API. 764 test.
- **Nota**: richiede anche il redeploy del MCP gateway per esporre a Claude il nuovo
  tool `send_notification` e la descrizione aggiornata.

## [0.21.1] — Fix cache-busting asset: menu /config Storicizzazione + Accessi Gateway (2026-07-01)

- **Bugfix**: nella pagina /config i menu del drawer *Storicizzazione* (`#/history`)
  e *Accessi Gateway* (`#/gateway`) non entravano — un `main.js` cachato dal browser
  (privo delle registrazioni delle route) veniva servito ancora dopo l'upgrade.
- **Causa**: il cache-busting iniettava un unico `?v=VERSION` globale su tutti gli
  asset; cambiava solo al bump di versione, quindi ogni modifica JS/CSS senza bump
  riusava lo stesso URL e browser/HA-Ingress servivano il file stale.
- **Fix**: `_inject_version()` ora inietta un fingerprint **per singolo file**
  (`?v=<hash-contenuto>`, cache invalidata per mtime) — qualunque modifica al file
  cambia l'URL e forza il refetch, senza dipendere dal bump di versione. Aggiunto
  anche `Cache-Control: no-cache` sugli asset `/static/` (revalidation, difesa in
  profondità contro il proxy HA Ingress).
- Nuovo test `tests/test_cache_busting.py`. 754 test.

## [0.21.0] — Semaforo per-entità + pip-audit (Road to 1.0, Blocker 3) (2026-06-29)

- **Granularità per-entità del semaforo**: oltre al livello per-dominio, ora puoi
  impostare override per singola entità (off/green/yellow/red) — l'entità batte il
  dominio. Es. dominio Interruttori verde ma `switch.cancello off`, oppure dominio
  off con `switch.lampada green`. UI: riquadro "Override per entità" in *Accessi
  Gateway*. Chiude il residuo "sharp" dell'audit (domini eterogenei).
- **Enforcement a tenuta** (audit adversariale + fix): un'entità `off` dentro un
  dominio verde è bloccata sia per azione diretta sia (bypass chiuso) per azione
  **schedulata in un task** — i task possono contenere solo azioni verdi. La
  risoluzione del tier è entity-aware sul confine execute-API.
- **Sicurezza dipendenze**: `pip-audit` sulle dipendenze dirette pulito; floor di
  `aiohttp` alzato a `>=3.14.1` (CVE-2026-54274). Audit transitivo definitivo →
  in CI sull'immagine (Blocker 4).
- 749 test.

## [0.20.0] — Data layer robusto: WAL + migrazioni schema (Road to 1.0, Blocker 2) (2026-06-29)

Fondazione per la sicurezza dei dati negli aggiornamenti dell'addon. Nessun
cambiamento funzionale visibile; cambia come i DB SQLite vengono aperti e versionati.

- Nuovo helper condiviso `storage.connect()` / `storage.init_schema()`. Tutti i 7
  store (`chat`, `history`, `knowledge`, `vault`, `knowledge_db`, `proposals`,
  `memory`) ora aprono con: **WAL** (resilienza a crash/black-out + letture
  concorrenti mentre cattura/scheduler scrivono), **busy_timeout=5000** (niente
  "database is locked"), `synchronous=NORMAL`, `foreign_keys=ON`.
- **Versioning schema** via `PRAGMA user_version` + runner di migrazioni
  idempotente, con baseline degli store esistenti (nessuna perdita dati). Oggi
  tutti a versione 1; i prossimi cambi di schema avranno migrazioni sicure.
- 736 test (incl. WAL/migrazioni). Nessun vincolo FK negli schemi → `foreign_keys`
  è no-op oggi, pronto per il futuro.

## [0.19.0] — Apply reale proposte + hardening sicurezza semaforo (2026-06-29)

A valle di un audit di sicurezza adversariale sul semaforo (nessun bypass verso
domini giallo/rosso/off; l'enforcement server-side regge come backstop alla
prompt-injection):

- **Apply reale delle proposte**: attivare una proposta `ha_automation` ora **crea
  davvero** l'automazione in Home Assistant (config API + reload), prima il click
  "Attiva" marcava solo lo stato senza scrivere su HA. Resta **human-gated**
  (route `/api/proposals/.../apply` dietro auth UI, irraggiungibile da MCP) e
  scrive solo se HA accetta la config (altrimenti resta pending, ritentabile).
- **Hardening execute-API**:
  - `create_task`: **deny-by-default** sui tipi di action (solo
    call_ha_service/send_notification/create_task; tipi sconosciuti rifiutati alla
    creazione).
  - `call_ha_service`: **fail-closed** sui broadcast — con whitelist attiva una
    call senza entity target è bloccata (niente azioni a tappeto).
  - **Tetto hard server-side** dei tool execute-API: nessun tool fuori
    dall'allowlist (READ/PROPOSE/call_ha_service/create_task) è dispatchabile,
    anche se l'env `EXECUTE_API_TOOLS` lo elencasse.
- **Gateway**: `cancel_task` richiede **sempre** conferma umana, indipendente da
  `CONFIRM_ACTIONS` (evita la disattivazione silenziosa di task di sicurezza);
  `create_task` resta attivo come da scelta utente.
- 731 test HIRIS / 88 gateway. Richiede update addon HA a 0.19.0 + redeploy gateway.

## [0.18.0] — Lettura config automazioni + fix proposte/task via MCP (2026-06-29)

- Nuovo tool **get_automation_config**: legge la configurazione (YAML-equivalente)
  di un'automazione creata da UI in HA, così Claude/HIRIS può mostrarla e
  spiegarla. (Le automazioni scritte a mano in YAML non passano dall'API HA → errore chiaro.)
- **Fix via MCP**: i tool di proposta/pianificazione (create_automation_proposal,
  save_knowledge, list_tasks, create_task, cancel_task) erano nel catalogo del
  gateway ma non nell'allowlist execute-API di HIRIS → venivano respinti ("tool
  not exposed by policy"). Ora derive_execute_policy li espone (create_task/
  cancel_task restano gated dal semaforo del gateway).

## [0.17.1] — Fix: layout chat immune alla cache CSS stantia (2026-06-28)

- **Bugfix layout chat su desktop**: con una `hiris-chat.css` vecchia in cache del
  browser (precedente al drawer, v0.14.5) il div `#sidebar-overlay` — non più
  nascosto da quella CSS — occupava una cella della griglia `#app`, spingendo la
  sidebar nella colonna larga e la chat in una colonna stretta da 280px (sidebar
  in alto a tutta larghezza, chat compressa a sinistra).
- **Fix**: `style="display:none"` inline sugli overlay drawer (`#sidebar-overlay`
  in chat, `#sidenav-overlay` in config) → l'overlay non ruba mai una cella della
  griglia, **anche con CSS in cache vecchia**. Il JS lo imposta a `block`
  all'apertura del drawer, quindi il comportamento mobile è invariato.
- Diagnosi e fix verificati a video (riproduzione con CSS pre-drawer + immunità
  confermata a 1920px; drawer mobile 390px funzionante). NB: un hard-refresh
  (Ctrl+Shift+R) risolve comunque la vista corrente, essendo cache.

## [0.17.0] — Storico → second brain: digest notturno di insight (2026-06-28)

- Nuovo job notturno (04:00) che distilla lo storico (HistoryStore) in **insight
  testuali** salvati nel second brain (KnowledgeStore), ricercabili via
  recall_knowledge. Un riepilogo settimanale per entità storicizzata
  (media/ore attive + Δ% settimana-su-settimana), aggiornato (superseded) ogni notte.
- **Regole deterministiche, zero token** (nessuna chiamata LLM). Dati di
  presenza/sicurezza marcati sensitive (rispettano l'egress privacy del brain).
- Completa la Fase 3 dello storico (2a/2b/2c già in v0.16.0).

## [0.16.0] — Storico proprietario HIRIS: cattura + Storicizzazione + analisi a lungo termine (2026-06-27)

Completa lo **storico ibrido** (Fasi 2a/2b/2c): oltre a recorder+statistics di HA
(v0.15.0), HIRIS ora **conserva in proprio** lo storico delle entità che scegli,
anche oltre la retention di HA — base per analisi a lungo periodo via `get_history`.

- **`HistoryStore`** (SQLite locale): cattura eventi di stato, li compatta in
  **riepiloghi giornalieri permanenti** (numerici: min/max/media; on/off: durate e
  transizioni) e pota i grezzi oltre la retention. Timestamp normalizzati UTC,
  cattura crash-proof, chiusura pulita allo shutdown.
- **Cattura opt-in**: nuova pagina config **"Storicizzazione"** per scegliere cosa
  registrare (per categoria + entità extra/escluse + retention). **Default: nulla**
  viene storicizzato finché non abiliti tu — zero impatto su chi non la usa.
- **`get_history`** legge automaticamente lo store per le entità storicizzate
  (recorder/statistics per il resto), così Claude analizza trend di presenza,
  irrigazione, clima ecc. anche su mesi.
- **Compattazione notturna** schedulata (03:30) con retention dalla policy.
- API `/api/history/policy` protetta dai middleware auth/CSRF come il resto.
- Verificato a video (desktop 1440 + iPhone 390) prima del rilascio; 704 test verdi.

## [0.15.0] — Storico via MCP: get_history (recorder + statistics) (2026-06-27)

Nuova capability: **dati storici accessibili via MCP** e nella chat HIRIS.
Fase 1 dello storico ibrido (Fase 2 = HistoryStore proprietario + cattura + config
"Storicizzazione"; Fase 3 = digest verso il second brain).

- Nuovo tool **`get_history(entity_ids, days, resolution)`**: trend storici
  **compressi** (min/max/media) leggendo il **recorder HA** (recente) e le
  **Long-Term Statistics HA** (mesi, via WebSocket `recorder/statistics_during_period`),
  senza nuovo storage. Entità numeriche → `buckets` aggregati; entità on/off →
  `samples` downsamplati. Output uniforme `{id, source, resolution, unit, buckets|samples}`.
- Tier **READ** → fuori dal semaforo; con il fix v0.14.9 vede tutte le entità.
  Esposto sia a Claude/MCP (catalogo gateway) sia ai runner LLM della chat HIRIS.
- **Token-safe**: output sempre limitato (cap a 500 punti/bucket per entità con
  downsampling, aggregazione per giorno/ora). Cap input: ≤20 entità, ≤365 giorni.
- **Hardening**: validazione formato `entity_id` (`domain.object_id`) per evitare
  injection nei query param della history API; rifiuto di `days` booleano.
- Routing automatico: recente/raw → recorder; range lungo numerico → statistics;
  se le statistics mancano → fallback recorder con flag `partial` (mai troncamento
  silenzioso).

## [0.14.9] — Gateway: le letture non sono più filtrate dal semaforo azioni (2026-06-27)

**Bugfix.** Da Claude/MCP, chiedere stati di entità non controllabili (es. *"dammi
le temperature delle stanze"*) tornava **vuoto** appena una categoria del semaforo
era impostata a verde.

- **Causa**: `derive_execute_policy` deriva `allowed_entities` dai soli **domini
  azione verdi** (`light.*`, `climate.*`, …). Il dispatcher applicava quel
  whitelist **anche alle read tool** (`get_home_status`, `get_entity_states`),
  filtrando via tutto ciò che non era un dominio-azione verde — inclusi tutti i
  `sensor.*` (temperature). Con semaforo non configurato `allowed_entities` era
  `None` → nessun filtro, e le letture funzionavano.
- **Fix** (`handlers_execute.py`): le read tool del gateway ignorano
  `allowed_entities`/`allowed_services`; solo i tool che mutano stato portano il
  whitelist. Principio: **le azioni sono sotto semaforo, le entità si leggono
  sempre.** Letture non distruttive → nessun indebolimento della safety azioni.
- Test: nuovo `test_execute_read_bypasses_action_whitelist` +
  `test_execute_action_passes_whitelists` (era codificato il comportamento
  errato). 99 test gateway/security/tools verdi.

## [0.14.8] — Mobile config: editor agente senza overflow orizzontale (2026-06-27)

Verificato a video (render headless a viewport iPhone 390×844) **prima** della
pubblicazione: `scrollWidth` da 452 → 389 ≤ 390, `main` da 451 → 382, nessuno
scroll orizzontale.

- **Editor agente: fix overflow orizzontale** (≤768px). La colonna `1fr` del
  grid `.app-shell` cresceva al min-content del contenuto (`min-width:auto`)
  spingendo la larghezza a 452px. Aggiunto `min-width:0` su
  `main / .page-main / .editor-grid / .editor-content` per consentire lo shrink,
  più `.log-list { overflow-x:auto }` per i blocchi log lunghi.
- **Anchor-nav nascosta** su mobile (la barra àncore laterale non serve nel
  layout a colonna singola e contribuiva all'overflow).
- **Barra azioni sticky a tutta larghezza** (`left:0`) — prima era ancorata alla
  griglia desktop e finiva fuori viewport.

## [0.14.7] — Mobile config: sidebar a drawer + dashboard senza overflow (2026-06-27)

Verificato a video (render headless a viewport iPhone) **prima** della pubblicazione.

- **Config: sidebar → drawer a scomparsa** (≤768px). Il rail da 64px mangiava
  spazio; ora un hamburger nel chrome apre la sidebar come drawer (con overlay e
  label visibili), e il contenuto usa **tutta la larghezza**. Si chiude su tap
  voce/overlay. (Fix specificità: regole `!important` perché la media query
  precedeva la definizione base `.side-nav`.)
- **Dashboard: card template responsive** — erano forzate a `repeat(3,1fr)`
  inline → overflow orizzontale e sottotitolo tagliato su iPhone. Ora
  `auto-fit/minmax(150px)` → wrappano, niente scroll orizzontale.

## [0.14.6] — Mobile: header chat riprogettato (no sovrapposizioni) (2026-06-27)

- L'header della chat su mobile (≤720px) era affollato (logo + versione +
  sottotitolo + Nuova conv. + pill agente + Task + tema) → elementi
  sovrapposti. **Riprogettato minimale**: restano solo **☰ menu · HIRIS ·
  nuova conversazione (icona) · tema**. Logo/versione/sottotitolo/pill
  agente/Task **nascosti** (agenti, Configurazione e Task sono nel drawer).
  Padding con safe-area iOS.

## [0.14.5] — Mobile: menu a scomparsa + fix overflow Accessi Gateway (2026-06-27)

### Chat (mobile)

- **Hamburger ☰** nell'header HIRIS che apre la sidebar come **drawer a
  scomparsa** (con overlay): da iPhone in verticale ora si raggiungono la lista
  agenti e **Configurazione** (prima la sidebar era `display:none` e la config
  era irraggiungibile). Chiusura su tap agente/voce o overlay. Safe-area iOS.

### Accessi Gateway (mobile)

- Righe responsive: `flex-wrap` + controlli flessibili (niente più larghezze
  fisse 220/240px) → niente **scroll orizzontale** su iPhone. `select`/input a
  **44px** (target touch), label a 15px.

Solo front-end (HTML/CSS/JS), nessun cambiamento backend.

## [0.14.4] — Semaforo operativo: flusso Giallo/Rosso (notifica + approvazione) (2026-06-27)

Il comportamento dei livelli del semaforo, **solo sul percorso del gateway**
(Claude); chat HIRIS e agenti restano diretti.

### Flusso approvazione

- L'execute-API instrada `call_ha_service` per **tier**: 🟢 esegue subito ·
  🟡 trattiene + **notifica azionabile** (Approva/Nega) sull'iPhone ·
  🔴 trattiene + notifica informativa (conferma solo in HIRIS).
- Store comandi-in-sospeso (`gateway_pending.json`): **nonce monouso + scadenza
  5 min**, esecuzione vincolata al singolo comando approvato (whitelist scoped).
- `ha_client`: sottoscrive `mobile_app_notification_action` → il bottone
  "Approva" sull'iPhone esegue il comando (mappa azione→nonce).
- Endpoint `/api/gateway/pending` (list/approve/reject) + sezione
  **"Approvazioni in attesa"** nella pagina Accessi Gateway.
- **Servizio notifica configurabile** (default `notify.iphone_bet`) dalla pagina.

### Test

- `tests/test_gateway_pending.py` (nonce monouso, scadenza, approva/rifiuta,
  evento iPhone) + routing tier in `test_execute_api.py`. Suite: 647 passati.

## [0.14.3] — Semaforo categorie + conteggi + provenienza (2026-06-27)

### Accessi Gateway

- **Semaforo a 4 livelli** per categoria: Off / 🟢 Verde / 🟡 Giallo / 🔴 Rosso
  (Giallo/Rosso configurabili; il flusso notifica si attiva nel prossimo update).
- **Categorie complete** (22: luci, scene, script, clima, tapparelle, media,
  interruttori, ventilazione, aspirapolvere, umidificatori, scaldabagno, valvole,
  sirene, tagliaerba, selettori, numeri, pulsanti, interruttori virtuali,
  automazioni, telecomandi, serrature, allarme).
- **Conteggio dispositivi** per categoria dalla cache entità (`EntityCache.
  domain_counts()`); le categorie senza dispositivi sono attenuate.
- Dicitura chat "Configura agenti" → **"Configurazione"**.

### Provenienza

- L'execute-API registra l'**origine** (`origin` → `agent_id`, validato) di ogni
  chiamata: gateway/Claude vs chat HIRIS vs agente schedulato.

### Test

- `tests/test_gateway_policy.py`, `tests/test_execute_api.py`. Suite verde.

## [0.14.2] — Pagina "Accessi Gateway" (permessi a categorie) (2026-06-26)

Nuova sezione nell'interfaccia `/config` per scegliere **a click** cosa il
gateway MCP (Claude) puo' comandare, per **categoria** (Luci, Climatizzazione,
Scene…), al posto del CSV nelle opzioni dell'add-on.

### UI

- Voce di menu **"Accessi Gateway"** + rotta `#/gateway` + pagina dedicata:
  ogni categoria con scelta **🟢 Verde / Off**, salvataggio, nomi leggibili.
- Branding `Agent Designer` → **Configurazione**; larghezza contenuto
  `/config` 1140 → 1440px.

### Backend

- `GET/POST /api/gateway/policy` + persistenza `/data/gateway_policy.json`.
- La policy UI deriva l'`execute_policy` (categoria Verde → `dominio.*`
  eseguibile) e **sovrascrive il CSV** delle opzioni; caricata all'avvio e
  aggiornata al salvataggio (mutazione in place, no deprecation aiohttp).
- v1: livelli Verde/Off; 🟡 Giallo / 🔴 Rosso (notifica/conferma) in arrivo.

### Test

- `tests/test_gateway_policy.py` (derivazione, persistenza, endpoint). Suite: 635 passati.

## [0.14.1] — Hardening auth per esposizione a tunnel (CR-1 + CSRF) (2026-06-26)

Preparazione sicura all'accesso dell'execute-API da un secondo host (gateway MCP
su .31) via tunnel cifrato, senza esporre la porta sulla LAN e senza rompere i
consumer esistenti (card custom + proxy Retro Panel).

### Sicurezza

- **CR-1 (X-Ingress-Path spoofing) chiuso.** `internal_auth_middleware` ora
  concede il bypass-ingress solo se `X-Ingress-Path` è presente **E** l'IP
  sorgente è in una CIDR Supervisor fidata (nuova opzione
  `supervisor_ingress_cidr`, default `172.30.32.0/23`). Prima bastava il
  formato dell'header: chiunque raggiungesse la porta poteva falsificarlo e
  bypassare `internal_token` su tutta la API. Stesso pattern già in produzione
  in Retro Panel.
- **Esenzione CSRF per client server-to-server.** `csrf_middleware` ora esenta
  le richieste con un `X-HIRIS-Internal-Token` valido (non sono un vettore CSRF
  browser). Sblocca i `POST/PUT` autenticati col token del gateway MCP e del
  proxy Retro Panel senza `X-Requested-With`.
- **Execute-API coerente.** `/api/execute` valida `X-HIRIS-Internal-Token`
  (header HIRIS-nativo) invece di `Authorization: Bearer`, mantenendo il check
  indipendente come difesa-in-profondità (resta sicuro anche se l'ingress fosse
  falsificato).

### Test

- Nuovi test CR-1 (ingress da IP non fidato non bypassa; token sempre valido),
  esenzione CSRF (token valido/non valido), header execute-API. Suite: 627 passati.

## [0.14.0] — Execute-API per il gateway MCP (2026-06-26)

Aggiunta una piccola **execute-API non-LLM** che permette al gateway MCP
(app separata su .31) di pilotare tool HIRIS curati a IA = zero. HIRIS resta
l'unico punto di enforcement: rivalida ogni chiamata, il gateway non può
ampliare i privilegi.

### Nuovo endpoint

- `POST /api/execute` — gated da `internal_token` (confronto timing-safe
  `hmac.compare_digest`, fail-closed se il token non è impostato). Applica una
  **allowlist server-side** dei tool eseguibili (vuota = nessuno) e le whitelist
  `allowed_entities` / `allowed_services`, poi chiama `ToolDispatcher.dispatch`
  (`cloud=True`). Valida il body JSON e la forma di `tool`/`input`.
- `app["execute_policy"]` e `app["tool_dispatcher"]` esposti su `create_app`.

### Configurazione addon

- Nuove opzioni `execute_api_tools` / `execute_api_entities` /
  `execute_api_services` (CSV) + schema + export in `run.sh` + label IT/EN.
- Versione `0.13.0` → `0.14.0`.

### Test

- `tests/test_execute_api.py`: 9 casi (auth, allowlist 403, pass-through
  whitelist, fail-closed, JSON/input non validi). Suite completa: 623 passati.

## [0.10.15] — Fix HTTP 401 nella Lovelace card (ingress session) (2026-05-08)

User: "Errore: HTTP 401" sulla custom card dopo l'aggiornamento. Diagnosi:
le rotte `/api/hassio_ingress/<token>/...` non sono autenticate dal Bearer
token utente — richiedono il cookie `ingress_session` creato da
`POST /api/hassio/ingress/session`. Il riavvio del container al deploy di
v0.10.14 ha invalidato la sessione esistente nel browser → 401 finché l'utente
non riapriva il pannello sidebar dell'addon.

### Card fix

- `_ensureIngressSession(hass)`: helper module-level che chiama
  `hass.callApi('POST', 'hassio/ingress/session')` con cache 4 minuti
  (stesso intervallo del refresh che fa HA frontend). Coalesce su singolo
  in-flight per evitare race su mount multiplo.
- `_hirisFetch(hass, url, opts)`: wrapper attorno a `fetch()` che chiama
  `_ensureIngressSession()` prima della call e, su 401, force-refresh della
  sessione + retry una volta. `credentials: 'same-origin'` esplicito così il
  browser invia sempre il cookie ingress.
- Sostituite le 4 fetch ingress (`_fetchStatus`, `_sendMessage`,
  `_toggleAgent`, editor `_loadAgents`) col wrapper.
- `connectedCallback` + primo `set hass()` triggerano subito la creazione
  sessione, così la prima POST/GET dopo un restart parte autenticata.
- Visibility change da hidden→visible → force-refresh sessione (cookie può
  scadere mentre la tab è in background).

### Default attivo dopo restart

- `set hass()`: lo switch HA viene letto solo se in stato definito
  (`'on'`/`'off'`). `'unavailable'`/`'unknown'`/missing → `_enabled = true`
  ottimistico, così l'utente non deve mai abilitare manualmente l'agente
  dopo un restart dell'addon. Backend già parte con `enabled=True` di
  default, ora la UI riflette quell'intento esplicitamente.

## [0.10.14] — Lovelace card overhaul: persistence, markdown, switch (2026-05-08)

User: "prendiamo la card Lovelace, fai un'analisi front end UI UX se è
migliorabile" → audit con 19 punti → "fai la 10.14 fixando tutto".

`hiris-chat-card.js` riscrittura sostanziale (custom element + editor):

### High

- **Storia chat persistente** (H1): conversazione salvata in `localStorage`
  per `(slug, agent_id)`, retention max 60 messaggi. Sopravvive a refresh
  dashboard / mount/unmount card. Nuovo bottone "↺ pulisci conversazione".
- **Polling visibility-aware** (H2): listener `visibilitychange` sospende
  il polling 30s quando la tab è hidden, riprende su visible con refresh
  immediato. Risparmia quote API (natura OpenRouter `:free`).
- **Toggle come switch HA-style** (H3): track + thumb, `role="switch"` +
  `aria-checked`. Sostituisce le emoji 🟢/⚪ poco discoverable.
- **Budget bar threshold colors** (H4): verde fino 50%, accent fino 80%,
  ambra 80-94%, rosso ≥95%. Percentuale numerica leggibile.
- **Markdown rendering safe** (H5): `**bold**`, `*italic*`, `` `code` ``,
  newlines preservati. Parser su testo già escapato → nessuna XSS surface.
- **Accessibility** (H6): `role="log" aria-live="polite"` su area messaggi,
  `aria-label` su bottoni icon-only (toggle, send, copy, regen, clear),
  `role="meter"` con `aria-valuemin/max/now` su budget, `aria-hidden` su
  SVG decorative, `aria-label` su tutti i field dell'editor.

### Medium

- **Composer textarea auto-grow** (M1): da `<input>` a `<textarea>` che
  cresce 1→6 righe. Enter invia, Shift+Enter (o Cmd/Ctrl/Alt) nuova riga.
- **Avatar grouping** (M2): l'icona HIRIS appare solo sul primo bubble
  della raffica assistant — riduce visual noise nelle risposte multi-blocco.
- **Messages height responsive** (M3): da `220px` fisso a `max-height: 60vh`
  con `min-height: 180px`. Override via config `height: <css>`.
- **Quick replies onboarding** (M4): nuovo campo `suggestions: [...]`
  configurabile (max 6) → chip cliccabili nello stato vuoto. Stub
  predefinito con 3 prompt italiani.
- **Toggle undo snackbar** (M5): optimistic UI + snackbar 5s con "Annulla"
  per ripristinare lo stato precedente. Niente più click accidentali
  irrecuperabili.
- **Copy / Regenerate** (M6): hover su bubble assistant mostra "📋 copia"
  e "🔄 rigenera" che ri-invia il prompt utente corrispondente.
- **Stato di errore visibile sui bubble** (M6 bonus): assistant bubble con
  testo errore ottiene background rosso tinted + border, vs prima testo
  generico nello stesso stile dei messaggi normali.

### Low / Cosmetic

- **Font Google caricato 1 volta** (L1): module-level injection su
  `document.head`, deduplicato via `data-hiris-font` flag. Era replicato
  in HirisCard + Editor.
- **Stylesheet montato 1 volta** (L2): `<style>` mosso da `_render()` a
  `connectedCallback()` — niente più re-parse del CSS ad ogni token SSE.
- **Unconfigured copy** (L3): "Apri il menu della card (… in alto a destra)
  e seleziona Modifica" invece di "Clicca ✏️" (non sempre visibile mobile).
- **Mobile portrait <360px** (L4): nasconde title nel header, padding
  ridotto su composer + header.
- **Status pill labels italiano** (L5): `idle → pronto`, `running → in
  esecuzione`, `error → errore`, `unavailable → offline` (era misto IT/EN).
- **SVG send con `aria-hidden`** (L6): decorative, non viene letto da SR.
- **Editor: nuovi field "Suggerimenti iniziali" + "Altezza area chat"**.

### Tooling

- `.smoke-test/card-mockup.html`: pagina HTML standalone con 4 stati
  della card (light/dark × empty/populated/disabled/error) per validazione
  visiva senza HA. Utile per regression test rapidi senza rebuild addon.

### Files toccati

- `hiris/config.yaml`: bump `0.10.14`
- `hiris/app/static/hiris-chat-card.js`: refactor completo (~1100 LOC)
- `hiris/app/static/config/agent-editor.js`: V6_CACHE_BUST `0.10.14`
- `.smoke-test/card-mockup.html`: dev tool

---

## [0.10.13] — Audit UX: status visibility, label/typo cleanup (2026-05-08)

User: "Se apri la tab agenti capisci subito quali sono attivi?" → audit
completo grafico app reale + "Chiudi tutti i bug segnalati".

### Critical / High

- **Log status mismatch** (`agent_engine.py:925`): agente che riceve
  "Errore temporaneo del servizio AI…" (string return su `APIError`) veniva
  loggato con `success=True`. Aggiunto check upstream-error che marca il
  record come fail (✗ rosso invece di ✓ verde nei log dashboard + editor).
- **Sidebar badge "0"**: `nav-tasks-count` / `nav-proposals-count` ora si
  nascondono quando count=0 (classe `.is-empty` in `hiris-config.css`,
  toggle in `main.js` + `tasks-route.js`). Niente più "Task 0" che fa
  pensare a tab vuota.
- **Lista agenti** (già v0.10.12): badge `● Attivo / ○ Disabilitato /
  ⏸ in pausa`, opacity 0.55 sui disabled, sort attivi-prima, summary chips.
- **Consumi per agente**: `/api/agents` ora include `usage` per-agent
  (`requests / input_tokens / output_tokens / cost_eur / last_run`) letto
  dal runner — fixa "0 run · 0 tok" su tutti gli agenti.
- **Dashboard typo**: `disabilitatoi` → `disabilitati` (plurale italiano).
- **"Vai alla chat" unstyled**: `btn-ghost` → `btn` (ora ha border
  visibile come secondary action accanto al primary "+ Nuovo agente").
- **"P2" label** in tile "Prossimi trigger" → "presto" + descrizione
  user-friendly invece di reference roadmap interna.

### Medium

- **Consumi page**: stesso pattern badge della lista agenti (Attivo /
  Disabilitato / pausa) applicato anche al breakdown per-agente, con sort.
- **Btn-danger sul reset contatori globali** (era neutro).
- **Proposals tab**: count inline "In attesa N / Archivio N" visibile.
- **Tasks row dedupe**: `agentName · label` mostra label solo se diversa
  dal nome agente (era "Monitor energia · Monitor energia").
- **Drawer Notifica**: aggiunto campo `Destinatario` (es. notify.mobile_app_*
  per HA push, vuoto = URLs Apprise globali) — prima la action `notify`
  non aveva modo di specificare target nel drawer UI.

### Files toccati

- `hiris/config.yaml`: bump `0.10.13`
- `hiris/app/agent_engine.py`: success-flag fix per upstream-error string
- `hiris/app/api/handlers_agents.py`: include `usage` payload nel response
- `hiris/app/static/config/agent-editor.js`: V6_CACHE_BUST `0.10.13`
- `hiris/app/static/config/dashboard.js`: typo, btn-ghost→btn, P2→presto
- `hiris/app/static/config/main.js`: nav badge `.is-empty` toggle
- `hiris/app/static/config/usage-route.js`: badge stato + btn-danger + sort
- `hiris/app/static/config/proposals-route.js`: count nei tab
- `hiris/app/static/config/tasks-route.js`: dedupe label + nav-badge empty
- `hiris/app/static/config/script-action.js`: campo Destinatario su notify
- `hiris/app/static/hiris-config.css`: `.nav-badge.is-empty`

---

## [0.10.12] — Lista agenti: badge stato esplicito (2026-05-08)

User: "Se apri la tab agenti capisci subito quali sono attivi?" → no.
Dot 8x8px quasi invisibile, nessun badge testuale, no row dimming, no toggle.

- `agents-list.js`: badge esplicito `● Attivo / ○ Disabilitato / ⏸ in pausa`,
  opacity 0.55 sui disabled, sort attivi-prima, summary chips count.
- `hiris-config.css`: stili `.agent-badge`, `.agents-summary .chip`, grid
  4-column su `.dl-row.agent-row`.

---

## [0.10.11] — Debug expose port toggle (per testing esterno) (2026-05-07)

User: "Possiamo inserire una modalità DEBUG attivabile dal config che
espone la porta? Se la disattivo la porta viene chiusa".

Aggiunto toggle UI per esporre temporaneamente la porta 8099 sulla LAN per
sessioni di sviluppo / diagnostica esterna (es. Playwright headless da host
esterno, curl da workstation, debug da remoto).

### Implementazione

- `config.yaml`:
  - `ports: {"8099/tcp": null}` — port mappable da HA UI (default null = non
    esposta). User imposta `8099` come host port nella sezione Network di
    HA Settings → Add-ons → HIRIS → Configuration.
  - `ports_description`: spiegazione inline visibile in HA UI sezione Network.
  - Nuova opzione `debug_expose_port: false` (toggle) + schema `bool`.
- `run.sh`: legge `debug_expose_port`, se `true` logga warning multilinea ad
  ogni avvio addon con istruzioni complete (set port mapping + risk note).
- `translations/{it,en}.yaml`: nome opzione `🛠 Debug — esposizione porta
  (DEV ONLY)` + descrizione completa con warning sicurezza.

### UX flow

**Per attivare debug** (utente):
1. Settings → Add-ons → HIRIS → Configuration
2. Scroll a `🛠 Debug — esposizione porta` → toggle ON
3. Sezione **Network** sotto → imposta `8099/tcp` = `8099`
4. Save → Restart addon
5. Verifica: `curl http://<ha-host-ip>:8099/config.html` ritorna 200

**Per disattivare** (post-debug):
1. Toggle OFF
2. Sezione Network → svuota campo `8099/tcp`
3. Save → Restart

### Sicurezza

Esponendo la porta in HTTP plain (no HTTPS), chiunque sulla LAN può chiamare
`/api/*`. L'unica barriera è `internal_token` se settato. Default off + log
warning chiaro + descrizione UI esplicita evitano misuse.

### Test

- pytest 562/562 passed
- Schema yaml validato (HA Hass.io schema validator)

## [0.10.10] — Trigger UI fixes (2026-05-07)

User report 4 bug nella sezione Trigger:
1. **Periodico**: input number con arrows native non in linea col design
2. **Cambio stato entità**: campo stringa free-text — utente vuole autocomplete
3. **Cron**: chip "Ogni giorno alle 06:00" appare ma non cliccabile/modificabile
4. **Manuale**: option mai implementata, da rimuovere

### Fix

1. **Periodico CSS** (`hiris-config.css`): `.nt-num-input` rimuove arrows
   native via `appearance: textfield` + `::-webkit-inner/outer-spin-button`.
   Width 80px center-aligned. Range `min=1 max=1440` (24h).
2. **Cambio stato entità autocomplete** (`agent-editor.js populateIdentita`
   + `rewireLegacyAfterMount`): input ora ha dropdown suggestions sotto.
   Pattern stesso di permessi.js entity-search ma scope locale.
   Fetch `api/entities?q=` con debounce 250ms, max 30 risultati.
   Click suggestion fill input. Outside-click + ESC chiudono.
   CSS `.nt-entity-suggestions` con max-height + scroll.
3. **Cron chip diagnostic** (`cron-popover.js`): aggiunto console.log su
   click + try/catch + alert se `HirisPopover` undefined o errore.
   Future debug istantaneo. Se persiste in v0.10.10 → user vede output
   console + alert con causa.
4. **Manuale rimosso**: `<option value="manual">` eliminato dal select
   `#new-trigger-type`. Triggers esistenti con `type='manual'` non
   vengono toccati lato backend.

### Test

- pytest 562/562 passed
- node -c syntax OK

Bump 0.10.9 → 0.10.10 + V6_CACHE_BUST sync.

## [0.10.9] — Frontend runAgent timeout 90s → 600s (2026-05-07)

User console v0.10.8: `[v6] runAgent error: AbortError: signal is aborted
without reason at agent-editor.js:692:46`. Test Run su agente IRRIGAZIONE
con modello locale gemma4:e4b abortiva al frontend dopo 90s.

### Root cause

`window.runAgent` aveva hardcoded `setTimeout(ctrl.abort, 90000)` (90s)
ma backend è configurato per timeout molto più lunghi:
- `_AGENT_RUN_TIMEOUT` fallback su `OLLAMA_REQUEST_TIMEOUT * 1.2` (v0.10.4)
- User `local_model.request_timeout=600` o `800` → backend permette 720-960s
- Frontend cuttava a 90s anche se backend lavorava → AbortError visibile

### Fix

- `FRONTEND_RUN_TIMEOUT_MS = 600000` (10 min) — allineato al backend.
- Banner "attendere fino a 10 minuti" (era 90s).
- Timeout error message aggiornato con suggerimento debug (Ollama logs).

### Test

- pytest 562/562 passed
- node -c syntax OK

Bump 0.10.8 → 0.10.9 + V6_CACHE_BUST sync.

## [0.10.8] — Test Run feedback visivo + sidebar/sticky-bar redesign (2026-05-07)

Due richieste user combinate in unica release:

1. Test Run "logga in console l'avvio ma 1) nessuna evidenza del test in
   corso 2) la sezione test non si compila 3) posso premere N volte il
   pulsante 4) non sono certo il test venga lanciato".

2. Sidebar footer "non esteticamente corretto": rimuovi voce duplicata
   "Vai alla chat" + icona luna sbagliata. Sposta link Chat in cima
   (sotto HIRIS, sopra Configurazione). Stringi sticky bar simmetrica
   alla parte centrale del page-main: Annulla a sinistra, TestRun/
   Elimina/Salva a destra.

### Root cause (systematic debugging Phase 1)

CSS spinner usava selector legacy `#run-btn`:
```css
#run-btn.running .spinner { display: inline-block; }
```
Ma in v6 il bottone è `#btn-test-run`. Lo spinner non veniva MAI mostrato →
zero feedback visivo. User vedeva solo log console + nessuna animazione →
impressione di "non funziona" → click multipli.

Inoltre `runAgent` non scrollava alla sezione Test Run, quindi l'output
appariva sotto il viewport user (sezione 08, dopo Log esecuzioni in 07).

### Fix

1. **CSS spinner**: regole estese a `#btn-test-run` (oltre `#run-btn` legacy):
   - `.running` → opacity ridotta + cursor not-allowed + **pointer-events:none**
     (impedisce nativamente click multipli)
   - `.spinner` visibile via `inline-block` quando `.running` aggiunto
   - Border-color usa `currentColor` (funziona su qualsiasi tema/colore bottone)

2. **Banner "Test Run in corso"**: nuovo atom CSS `.run-running-banner`
   con icon spinner + testo "Test Run in corso… l'agente sta elaborando,
   attendere fino a 90s." Inserito in cima a `sc-body-run` quando user clicca.
   Il banner viene rimosso a fine esecuzione (success/error/timeout).

3. **JS `window.runAgent`**:
   - Flag `_runInFlight` globale → previene esecuzione doppia anche se click
     handler logga prima del check (race condition).
   - Bottone label cambia in `⏱ In esecuzione…` (visivamente diverso dal
     `▶ Test Run` di base).
   - `requestAnimationFrame` + `scrollIntoView({behavior:'smooth',block:'start'})`
     IMMEDIATO → user vede subito il banner + section Test Run.
   - Console.log esteso (`fetch starting`, `response status=N`, `done`/`error`)
     per debug futuro.
   - Gestione errori: response con `data.error` colorata `run-error-text`,
     prefisso `✗`. Success colorato `✓ ESEGUITO` in verde.
   - `cleanupRunning()` reset stato bottone in TUTTI i path
     (success/error/timeout) — niente più bottone bloccato in stato running.
   - Pre/post output: `<pre>` ora ha sfondo + padding + min-height 60px →
     visibile anche con output vuoto/errore.

### Sidebar redesign

- **Chat link in cima**: voce nav `<a href="./">` con icona speech-bubble,
  inserita SOTTO il brand HIRIS, SOPRA il label "Configurazione".
- **Rimossa voce duplicata in fondo**: vecchia "Vai alla chat" con icona luna
  (sbagliata, era theme toggle icon) eliminata. Niente più nav-spacer.
- **Niente più sezione "Sistema"** vuota (la voce Settings era stata già
  rimossa in v0.10.5).

### Sticky bar redesign — wrap pattern + simmetria

- **Outer `.sticky-actions-wrap`**: position fixed bottom, full-width da
  sidebar a viewport-right. Background blur + border-top → la "barra"
  visiva continua per tutta la larghezza.
- **Inner `.sticky-actions`**: `max-width: var(--shell-content-max)` (1140px)
  + `margin: 0 auto` → contenuto centrato simmetricamente alla `.editor-content`.
- **Layout interno**:
  ```
  [Annulla]  ........spacer.........  [▶ Test Run] [Elimina] [Salva]
  ```
- **Rimosso "Salvato ✓" / "Modifiche non salvate" status text** dalla bar.
  Lo stato dirty/saved è ora indicato dal solo pulsante Salva (`disabled` =
  saved, enabled = pending). Pattern Stripe/Linear: visivamente più pulito,
  meno rumore. `setupStickyActions` aggiornato (`var status` rimosso, guard
  `if (btnSave)` aggiunto).

### Test

- pytest 562/562 passed
- node -c syntax OK

Bump 0.10.7 → 0.10.8 + V6_CACHE_BUST sync.

## [0.10.7] — Route #/tasks per Task pianificati (2026-05-07)

User feedback: "in tutto questo aggiornamento/restyle dove sono finiti i task?"

Gap del v6 redesign: i Task pianificati esistono in chat (`index.html`
sidebar "Task pianificati") + backend (`handlers_tasks.py` + `task_engine.py`)
ma il designer v6 (`config.html`) **non aveva alcuna route** per loro.
Mea culpa nel design doc originale.

### Implementato

- **Voce side-nav "Task"** con icon clock + badge `nav-tasks-count` (count
  task pending), inserita sotto "Consumi" prima del nav-spacer.
- **Route `#/tasks`** mount via `HirisTasksRoute.mount()`:
  - 5 filter chip: tutti / ⏱ in attesa / ✓ eseguiti / ✗ falliti / ⊘ cancellati
    con counter dinamici aggiornati ad ogni render.
  - Lista task: time created / status / agent name / label / trigger summary.
  - Click row → expand inline (pattern log-row v6, accordion).
  - Detail mostra: meta-chip trigger/actions/executed-at/error/parent-task,
    block result (preformattato) se presente, bottone "⊘ Cancella" SOLO per
    task pending, bottone "{} copia raw JSON" sempre.
  - Refresh on demand (↻ aggiorna).
  - Sort: pending+failed prima, poi by created_at desc.
- **Side-nav badge sync**: `nav-tasks-count` aggiornato anche dopo cancel
  (no full reload necessario).

### Backend

- **Zero modifiche**. Endpoints esistenti (`api/tasks` GET con filtri,
  `api/tasks/:id` GET single, `api/tasks/:id` DELETE cancel) usati as-is.

### File

- **Nuovo**: `hiris/app/static/config/tasks-route.js` (~210 LOC)
- **Modificati**: `config.html` (nav voice + script include), `main.js`
  (route handler + nav active 'tasks' + badge fetch), `agent-editor.js`
  (V6_CACHE_BUST 0.10.6 → 0.10.7), `config.yaml` (version bump)

### Test

- pytest 562/562 passed
- node -c syntax OK

## [0.10.6] — Hotfix regressione cleanup v0.10.5 (2026-05-07)

User report v0.10.5 console: due regressioni introdotte dal cleanup.

### Bug 1: `ReferenceError: renderList is not defined`

`agent-form.js openAgent()` linea 142 chiamava ancora `renderList()` ma la
funzione era stata rimossa dal cleanup v0.10.5 (target #agent-list shim
invisibile). Il banner errore "Step openAgent failed" appariva all'apertura
di ogni agente.

**Fix:** rimossa anche la call `renderList()` da openAgent. Commento aggiunto
per spiegare che la lista agenti è ora gestita da agents-list.js sulla
route #/agents.

### Bug 2: `TypeError: Cannot set properties of null (setting 'value')` in `_setModelValue`

`api.js _setModelValue()` (linea 48) faceva `sel.value = val` senza null
guard. Quando `loadModels()` fetch async era in flight e l'utente cambiava
route, `#f-model` veniva rimosso dal DOM e `sel` diventava null al callback.

**Fix:** added `if (!sel) return` guards in `_setModelValue` e all'inizio
di `loadModels`. La function diventa no-op se l'editor non è montato.

### Test

- pytest 562/562 passed
- node -c syntax OK

Bump 0.10.5 → 0.10.6 + V6_CACHE_BUST sync.

## [0.10.5] — Drawer/popover loading + anchor nav + sidebar count + settings + sticky align (2026-05-07)

User feedback su v0.10.4 + console output. Audit systematic-debugging ha
trovato **bug critico mai notato**: drawer.js e popover.js NON ERANO MAI
CARICATI dalla v0.10.0 in poi. Spiegava perché +Aggiungi azione e cron chip
popover non funzionavano.

### Bug critici fixati

1. **`drawer.js` + `popover.js` mai caricati** (CRITICAL, presente fin da v0.10.0)
   - `config.html` non aveva i `<script>` static per questi atom
   - `agent-editor.js LEGACY_SCRIPTS` aveva solo `cron-popover.js`, NON
     i base atom `popover.js` né `drawer.js`
   - Conseguenza: `HirisDrawer` e `HirisPopover` erano `undefined`
   - **+Aggiungi azione** non apriva nulla (script-action.js HirisActionDrawer.open fallisce silently)
   - **Cron chip click** non apriva il popover preset (cron-popover.js HirisPopover.open fallisce)
   - Bug mai catturato perché test browser-based di Phase 3 testavano i moduli isolati ma nessun test integration end-to-end ne ha verificato il caricamento globale
   - **Fix**: aggiunti `<script src="static/config/drawer.js">` e
     `<script src="static/config/popover.js">` in config.html PRIMA di
     agent-editor.js

2. **Anchor nav causa router warnings + service worker errors + remount loop**
   - Click `<a class="anchor-link" href="#sec-X">` cambiava URL hash
   - Browser fires `hashchange` → router.resolveRoute → no route match per `#sec-X` → console.warn
   - HA Ingress service worker prova a fetch `config#sec-X` → 404 → "Uncaught (in promise) Object"
   - Quando user navigava back → remount agent-editor → invalidava reference a `#run-output` → output Test Run non appariva
   - **Fix**: `setupAnchorNav` ora intercetta click anchor con `e.preventDefault()` + `scrollIntoView({behavior:'smooth'})`. Hash invariato, nessun service worker hit, no remount.

3. **Sidebar "Agenti" badge "—" invece del count**
   - main.js mountChrome usava `loadAgents()` (in agent-form.js, legacy)
   - Legacy modules sono caricati solo quando user apre l'editor → al boot `loadAgents` undefined → typeof check skip → badge resta "—"
   - **Fix**: fetch diretto `api/agents` in mountChrome, popola badge + HirisState + window.agents global

4. **Settings menu placeholder "Implementata in Phase 11" confondeva**
   - **Fix**: rimosso voce nav "Impostazioni" da config.html. Re-aggiungeremo quando avrà contenuto reale.

5. **Sticky-actions bar misaligned**
   - v0.10.4 fix usava `left: var(--shell-sidebar-w); right: 0` che spannava la bar da sidebar-edge a viewport-right-edge ignorando il max-width centrato del page-main (1140px)
   - **Fix**: padding-left/right calcolato dinamicamente per allineare il contenuto della bar al page-main centrato.

### Test Run output

Bug Test Run "non si popola" è probabilmente effetto collaterale del **remount loop** causato dall'anchor nav (#3 sopra). Risolto il remount, `out` reference resta valida durante l'intera vita del fetch → output appare.

Se persiste in v0.10.5, il diagnostic logging in console.log `[v6] TestRun clicked, ...` mostra runAgent=function — andremo a debug interno della funzione.

### Dead code cleanup (eseguito in v0.10.5)

- **`tabs.js` ELIMINATO** (~50 LOC): file mai più caricato dopo Phase 4 v6 long-form. Conteneva `switchTab`, `resetToFirstTab`, theme toggle duplicato, version footer fetcher.
- **`agent-form.js` ridotto 333 → 211 LOC** (-122): rimossi handler IIFE `#new-btn`/`#save-btn`/`#delete-btn`/`#run-btn` (erano shimmati a div invisibili, sostituiti da `window.saveAgent`/`runAgent`/`deleteAgent` in agent-editor.js + `initNewAgent` path), rimossa funzione `renderList` (target `#agent-list` shim), rimossa querySelector `#agent-tabs .tab-btn` (markup tab orizzontale rimosso in v6). `loadAgents` resta ma non chiama più `renderList`. `showAgentMode` ora target `#sec-azioni` v6 invece del `#tab-azioni` legacy.
- **`logs.js` ridotto 87 → 60 LOC** (-27): rimossi `toggleLogRow` e click delegate su `#log-body` per `.log-expand-btn`/`.log-thinking-btn` (classi non esistono in v6 — `HirisLogRow.render` produce markup `.log-row`/`.lr-collapsed`/`.lr-detail` con click handler proprio). Rimossi IIFE listener `input` su `#f-strategic`/`#f-prompt` (gestiti ora da `rewireLegacyAfterMount`). Funzioni `updateTokenCounter` e `loadContextPreview` ora null-safe.
- **`addLegacyShims` ridotto da 11 a 5 ID stub** (`no-selection`, `form`, `form-title`, `delete-btn`, `usage-reset-btn`). Rimossi `new-btn`/`save-btn`/`run-btn`/`agent-list`/`agent-tabs`/`tab-azioni` perché i loro consumatori legacy sono stati eliminati.
- **Visibility `btn-delete` per default agents**: aggiornato `agent-editor.js mount()` post-resolveAgent per nascondere il pulsante Elimina su agenti default (es. HIRIS, `is_default=true`).

### Pending v0.10.6+ (se servono)

- `api/scripts` endpoint backend (script picker oggi vuoto, fallback input text)
- Field UI per `fallback_action` e `allowed_endpoints` (orphan in dataclass) — o rimozione dal backend

### Test

- pytest 562/562 passed
- node -c syntax OK su tutti i file modificati

## [0.10.4] — 300s timeout + sticky bar + theme toggle + chat redundant badge (2026-05-07)

User segnala 5 categorie bug. Audit deep ha individuato root cause per ognuno
+ extra dead code. Fix mirati:

### 1. **Bug critico — 300s timeout sui modelli locali ignorato** (HIGH)

User imposta `local_model.request_timeout` a 600 → 800s in HA addon ma riceve
sempre "Timeout dopo 300s — il modello non ha risposto in tempo".

**Root cause** (`hiris/app/agent_engine.py:20`):
```python
_AGENT_RUN_TIMEOUT = int(os.environ.get("AGENT_RUN_TIMEOUT", "300"))
```
La env var `AGENT_RUN_TIMEOUT` è **mai esportata in `run.sh`** → cade sempre
sul default 300. La user setting `local_model.request_timeout` viene
correttamente esportata come `OLLAMA_REQUEST_TIMEOUT` (usata dall'OpenAI SDK
client) ma **non viene letta dal wrapper outer `asyncio.wait_for`**, che cuttava
sempre a 300s anche se il modello locale completava in 500s.

**Fix:** `_AGENT_RUN_TIMEOUT` ora cade su `OLLAMA_REQUEST_TIMEOUT × 1.2` (con
floor 300s) quando `AGENT_RUN_TIMEOUT` non è esplicitamente settata. User che
imposta `local_model.request_timeout=800` ora ha `_AGENT_RUN_TIMEOUT=960`
(800 × 1.2). Margin 20% garantisce che il client SDK timeout scatti per
primo (errore localizzato) invece dell'asyncio wrapper outer (errore generico).

### 2. **Sticky-actions bar layout broken**

CSS bug: `.sticky-actions { position: sticky; bottom: 0; margin: ... -X -X -X }`
dentro `.editor-content` con `align-items:start` causava posizionamento
sbagliato + flicker.

**Fix:** `position: fixed` con `left: var(--shell-sidebar-w)` allinea la bar
alla sidebar v6 (responsive a viewport). `padding-bottom: 80px` su
`.editor-content` previene che la bar copra l'ultima section-card.

### 3. **Log row ANCORA esploso** (defense-in-depth)

Audit conferma codice CSS corretto v0.10.3 — il problema era cache stale.
Ora belt-and-suspenders triplo:
- `.lr-detail { display: none !important }` (CSS)
- `.log-row.expanded .lr-detail { display: flex !important }` (CSS specifico)
- `<div class="lr-detail" style="display:none">` inline (log-row.js)

Anche con cache stale di v0.10.2, il pattern `display:none` inline sul
container resta. La nuova regola `!important + .expanded .lr-detail` sblocca
solo quando expanded.

### 4. **Theme toggle "quadrato" + FOUC** (designer + chat)

- **Designer**: nuovo atom `.btn-icon-only` (36px circolare, transparent,
  hover background). Template `tpl-page-chrome` ora usa questo invece di
  `.btn .btn-ghost`. Icone partono `style="visibility:hidden"` invece di
  `display:none` — `paint()` setta `visibility: visible/hidden` per la icona
  giusta, eliminando FOUC.
- **Chat**: `#theme-toggle` da `border-radius: var(--r-sm)` (quadrato) a
  `border-radius: 50%` (circolare), no border default, hover state coerente
  con designer.

### 5. **Chat — badge "connesso" ridondante**

`#agent-pill` mostrava già il pallino verde "live" indicando connessione.
Il `#conn-dot` con testo "connesso" duplicava info → rumore visivo.

**Fix:** `#conn-dot { display: none }` di default. La classe `.offline` lo
rivela come error chip. Quindi il badge appare SOLO quando offline, mentre
in stato normale (happy path) la connessione è indicata implicitamente
dall'avatar verde dell'agent-pill.

### 6. **Breadcrumb mostra ID invece di nome agente** (cosmetico)

`agent-editor.js mount()` aggiorna ora `chrome-here` con `'Agenti / ' + agent.name`
dopo che `resolveAgent` carica l'oggetto. Il bare ID rimane fallback solo
durante il caricamento iniziale di pochi ms.

### 7. **Audit dead code (info, fix in v0.10.5+)**

Identificato:
- `tabs.js` mai più caricato — pronto per cancellazione
- `agent-form.js` IIFE handlers `#save-btn`/`#delete-btn`/`#run-btn`/`#new-btn` —
  shimmati ma puntano a div invisibili → dead. setupStickyActions chiama
  saveAgent/runAgent/deleteAgent globali che è il path live.
- `agent-form.js` `renderList` — `#agent-list` è shim → dead path.
- `logs.js` `toggleLogRow` + click delegate su `.log-expand-btn` — quelle
  classi non esistono in v6, dead.
- `api/scripts` endpoint **non implementato backend** — `script-action.js`
  fa fetch e fallisce silenziosamente. Picker script vuoto.
- 2 campi Agent dataclass orphan: `fallback_action`, `allowed_endpoints` —
  esistono backend, no UI.

Cleanup pianificato per v0.10.5+ insieme a `api/scripts` decision.

### Test

- pytest 562/562 passed
- node -c syntax OK su tutti i file modificati
- Backend agent_engine.py modifica: prima volta che tocchiamo backend in v6
  redesign. Solo 1 cambio (calcolo default `_AGENT_RUN_TIMEOUT`),
  retro-compat completa (env var override prevale).

### User action

Hard reload browser (Ctrl+Shift+R) post-update per forzare fetch CSS/JS
freschi. Da v0.10.4 il client-side cache-bust più aggressivo previene la
ricomparsa.

## [0.10.3] — Log row collapse di default + diagnostic buttons (2026-05-07)

Due bug user reportati:
1. Sezione log dell'editor appariva ESPLOSA con tutti i dettagli visibili
   invece di compatta + apribile su click.
2. Pulsanti Test Run, Salva, Elimina sembravano non funzionare.

### Fix bug 1 — Log row collapse default

CSS bug in hiris-config.css: `.lr-detail` era `display: flex` di default
invece di `display: none`. La classe `.log-row.expanded` aggiungeva solo
gli stili visivi accent ma il dettaglio era sempre visibile.

### Causa root

Il CSS atom `.lr-detail` (in `hiris-config.css` riga 1593) era `display: flex`
di default invece di `display: none`. La classe `.log-row.expanded` aggiungeva
solo gli stili visivi accent (border + box-shadow) ma il dettaglio era già
visibile, quindi tutti i log apparivano espansi all'apertura.

### Fix

```css
.lr-detail {
  display: none;             /* nascosto di default */
}
.log-row.expanded .lr-detail {
  display: flex;             /* visibile solo quando il row è espanso */
  margin-top, padding-top, border-top, animation… (immutati)
}
```

Click sulla riga aggiunge `.expanded` (logica già in log-row.js) → detail
diventa visibile con animazione slideIn. Click su altra riga collapse la
prima e espande la seconda (accordion). ESC chiude.

### Fix bug 2 — Diagnostic logging pulsanti sticky-actions

Code review statico ha confermato che `window.saveAgent`/`runAgent`/
`deleteAgent` sono correttamente definiti dentro l'IIFE di `agent-editor.js`
(prima della chiusura). I click handler in `setupStickyActions` chiamano
`if (typeof saveAgent === 'function') saveAgent()` che dovrebbe risolvere via
window. Tuttavia user reports che i pulsanti "non funzionano" — diagnosi
necessaria run-time.

Aggiunto **diagnostic console.log** in OGNI click handler:
- Save: logga agentId, typeof saveAgent, typeof buildPayload, return value, promise resolve/reject
- Test Run: logga typeof runAgent, currentId, errori try/catch
- Delete: logga typeof deleteAgent, errori try/catch

Se la funzione globale non è definita, alert + console.warn istruisce su
hard reload (cache stale). Se la funzione throw, alert con messaggio.

Aprendo DevTools console (F12) e cliccando un pulsante, l'output dirà
ESATTAMENTE cosa fallisce: typeof check, throw nella funzione, fetch failure,
ecc. Future debug saranno immediati.

Bump version 0.10.2 → 0.10.3 + V6_CACHE_BUST sync.

## [0.10.2] — Defensive guards + cache-bust + chat link fix (2026-05-07)

User segnala che v0.10.1 aveva ancora il banner "Errore caricamento editor:
Cannot read properties of null (reading 'style')" e un nuovo bug: il bottone
"Vai alla chat" usciva dall'iframe Ingress di Home Assistant.

### Diagnosi

Audit statico ha confermato che il codice v0.10.1 è clean: tutti gli `.style`
access nei moduli legacy puntano a ID coperti dallo shim oppure creati dai
populate*() di agent-editor.js. Il TypeError persistente è quasi certamente
**browser cache stale**: il tablet HA serviva ancora `agent-editor.js` v0.10.0
(senza `addLegacyShims`) anche dopo l'update dell'addon a v0.10.1.

Causa root: la cache-bust HIRIS (`_inject_version` che appende `?v=VERSION`)
agisce solo sui `<script>` del HTML response. Gli script caricati DINAMICAMENTE
da `agent-editor.js loadScript()` (templates, cron, triggers, agent-form, ecc)
NON ricevevano il cache-bust → browser caching aggressivo li manteneva alla
versione precedente.

### Fix

- **Cache-bust client-side** in `agent-editor.js loadScript()`: appende
  `?v=V6_CACHE_BUST` a OGNI dynamic-loaded script. La costante è hardcoded
  in `agent-editor.js` (top) e va bumpata ad ogni release. Forza re-fetch
  sicuro anche con caching aggressivo.
- **Diagnostic logging step-by-step** in `mount()`: ogni passo (clear outlet,
  clone template, populate*, addLegacyShims, ensureLegacy, populateTemplateSelector,
  loadModels, rewireLegacyAfterMount, setupStickyActions, openAgent) è wrapped
  in `step(name, fn)` che logga su console.error il nome dello step se throw,
  e il banner errore mostra "Step: <stepName> · v0.10.2" + suggerimento hard
  reload. Future debug saranno immediati.
- **Null guards difensivi** in `agent-form.js` openAgent + new-btn handler +
  save-btn/delete-btn/run-btn IIFE binding: TUTTI i `getElementById(...).style`
  e `.addEventListener` ora protetti con `var x = getElementById(...); if (x)`.
  Belt-and-suspenders: anche con cache stale, l'app degrada gracefully invece
  di throware.
- **Chat link `target="_top"` rimosso** da side-nav (config.html) e dashboard
  (dashboard.js): il link "Vai alla chat" navigava la TOP frame causando
  uscita dall'iframe Ingress di HA. Senza target, naviga nell'iframe → resta
  in HA.

### Test

- pytest 562/562 passed
- node -c syntax OK su agent-editor.js, agent-form.js, dashboard.js

### User action

Per chi era su v0.10.1 con cache stale: dopo update a v0.10.2 fare hard reload
del browser (Ctrl+Shift+R su PC, clear cache via Settings su tablet) per
forzare fetch del nuovo agent-editor.js. Da v0.10.2 in poi, il cache-bust
client-side previene la ricomparsa del problema.

## [0.10.1] — Hotfix wiring legacy↔v6 (2026-05-07)

Fix comprehensive di **9 bug** di disconnessione tra il long-form v6 e i moduli
legacy (templates, triggers, permessi, action-editor, logs, usage, agent-form):

### Bug fixed

1. **Crash apertura agente** (Cannot read properties of null reading 'style'):
   `agent-form.js openAgent()` accedeva a ID legacy non più presenti
   (`#no-selection`, `#form`, `#form-title`, `#delete-btn`, `#agent-list`,
   `#agent-tabs`, `#tab-azioni`). + `agent-editor.js` passava string id
   invece di agent object.
2. **Templates dropdown vuota**: `populateTemplateSelector()` non veniva
   mai chiamato dal v6 boot (era nel vecchio `main.js` rimosso).
3. **Trigger type switch non funziona**: listener `change` su
   `#new-trigger-type` bound IIFE-time alla prima istanza del nodo, stale
   ad ogni successivo mount perché populate ricrea l'innerHTML del sc-body.
4. **Form si congela al 2° open editor**: stesso pattern del bug 3 affetta
   tutti i 23 listener IIFE-time (triggers, permessi domain pills, entity
   search, f-type/f-action-mode/f-model/f-states change, token counter,
   usage budget buttons).
5. **Save/TestRun/Delete sticky-actions inerti**: `agent-form.js:245` faceva
   `getElementById('save-btn').addEventListener` ma v6 usa `#btn-save`
   → TypeError → IIFE crashava prima di registrare anche `run-btn` /
   `delete-btn`. setupStickyActions cercava `saveAgent`/`runAgent`/
   `deleteAgent` come globali che non venivano definite.
6. **Crash IIFE su `#usage-reset-btn`**: `usage.js:74` setava `.onclick`
   su id legacy global rimosso in v6 → TypeError.
7. **Crash IIFE su `#run-btn`**: stesso pattern, v6 usa `#btn-test-run`.
8. **Path "Nuovo agente" form vuoto**: la sequenza di reset (clear fields,
   `_triggersLoad([])`, `_entitySelectorLoad([])`, `_actionsLoad([])`,
   `buildToolChecks([])`, `buildActionChecks([])`, `_buildTriggerOnChecks`,
   `showAgentMode('agent')`, ecc) era nel `#new-btn` IIFE handler, mai
   chiamato in v6.
9. **Model dropdown vuota**: `loadModels()` non veniva mai chiamato.

### Fix (tutti in `agent-editor.js`)

- **`addLegacyShims` esteso** con `save-btn`, `run-btn`, `usage-reset-btn`
  per evitare TypeError IIFE.
- **`rewireLegacyAfterMount()`**: rebinda via `.onchange/.onclick/.oninput`
  i 23 listener IIFE-time sui nodi v6 attuali ad ogni mount.
- **`populateTemplateSelector()` + `loadModels()`** chiamati dopo
  `ensureLegacy()` (idempotenti, OK al re-mount).
- **`initNewAgent()`** replica la sequenza di reset del vecchio `#new-btn`
  IIFE handler quando `mount(null)`.
- **Globali `window.saveAgent` / `runAgent` / `deleteAgent`** definite in
  agent-editor.js (riusano `buildPayload()` da agent-form.js) — sticky-actions
  callback ora collegate a logica reale.
- **`resolveAgent(agentId)`**: id → agent object via HirisState cache o
  fetch `api/agents`, popola anche `window.agents` per renderList() legacy.

### Test

- pytest 562/562 passed (zero regressioni backend)
- node -c syntax OK su agent-editor.js (733 LOC, +400 vs v0.10.0)

## [0.10.0] — Agent Designer v6 redesign (2026-05-07)

Refactor completo della pagina `config.html` (Agent Designer) come applicazione
multi-route con long-form editor.

### Highlights

- **Multi-route hash router** (`#/`, `#/agents`, `#/agents/:id`, `#/proposals`,
  `#/usage`, `#/settings`) — deep-link supportato, navigazione naturale.
- **Long-form editor** — i 6 tab orizzontali sostituiti da 9 section-card
  scrollabili con anchor nav a destra (IntersectionObserver active state) e
  sticky save bar in fondo.
- **Log row v6** — click ovunque sulla riga espande inline (accordion, una sola
  aperta), mid-truncation per testo lungo, filter chips
  (tutti / ok / err / thinking), copia summary + copia raw JSON, ESC chiude.
- **Action editor in drawer** — il builder azioni esce dall'inline e si apre
  come drawer da destra full-height.
- **Nuovo tipo azione "▶ Esegui script HA"** — wrapper friendly su
  `call_service domain=script` con script picker + variables JSON.
- **Cron chip + popover** — i 5 select inline diventano un chip
  `Ogni giorno alle 06:00` che apre un popover con 6 preset
  (orario/mattino/sera/lunedì/weekend/custom).
- **Dashboard adaptive** — stato vuoto = onboarding + template gallery, stato
  popolato = 4 stat tile + log cross-agent + proposte peek + prossimi trigger.
- **Proposte automazione** — terminologia allineata: badge `→ automazione HA`,
  buttons `Attiva` / `Rifiuta`, una proposta attivata genera una automation HA
  nativa (semantica esistente, ora chiara nella UI).

### Internal

- 13 nuovi moduli JS in `hiris/app/static/config/`: `state.js`, `router.js`,
  `dashboard.js`, `agent-editor.js`, `agents-list.js`, `log-row.js`,
  `drawer.js`, `popover.js`, `script-action.js`, `cron-popover.js`,
  `proposals-route.js`, `usage-route.js`.
- Token v6 additivi in `hiris-theme.css` (spacing scale 4-base, typography
  ramp, layout dims, elevations). Zero rinomine v5.
- Atom CSS v6 in `hiris-config.css`: `.app-shell`, `.section-card`,
  `.anchor-nav`, `.sticky-actions`, `.drawer`, `.popover`, `.log-row`, ecc.
- Translations IT+EN: ~50 nuove chiavi sotto namespace `designer.*`.
- Test browser-based in `tests/static/test_*.html` per moduli JS chiave
  (state, router, drawer, popover, log-row).
- Backend Python: zero modifiche. Suite 562/562 passed invariata.
- Chat surface (`index.html`, `hiris-chat-card.js`): zero impatto.

### Migration

- Nessuna migration richiesta. Schema agent invariato.
- URL `config.html` → ridireziona a `#/`. Bookmark `#/proposals` etc. valido.
- Action `script` salvata come `call_service domain=script`, retro-compat completa.

### Removed

- File backup `config.legacy.html` (era temporaneo per consultazione).
- Regole CSS legacy obsolete (`.tab-btn`, `.agent-tabs`).

### Reference

- Design doc: `docs/superpowers/specs/2026-05-07-hiris-agent-designer-v6-design.md`
- Implementation plan: `docs/superpowers/plans/2026-05-07-hiris-agent-designer-v6.md`

## [0.9.10] — 2026-05-05

### Added — Gestione consapevole modelli OpenRouter `:free`

OpenRouter è il provider HIRIS dedicato all'uso gratuito. I modelli `:free`
hanno però quote giornaliere basse (specialmente con account a $0 di
credito) e vengono routinariamente rate-limited dai provider upstream
(Venice, Together, ecc.). v0.9.10 introduce tre meccanismi per non
bruciare quota e per dare visibilità all'utente:

- **Badge `• free` nel dropdown modelli** (`static/config/api.js`): ogni
  modello con suffisso `:free` viene mostrato con marker visibile + tooltip
  *"quota giornaliera bassa e rate-limit upstream frequenti, sconsigliato
  per agenti schedulati"*.
- **Warning bloccante al save di agente autonomo su `:free`**
  (`handlers_agents._validate_free_model_for_agent_type`): `POST/PUT
  /api/agents` rifiuta con HTTP 400 se `agent.type == "agent"` e
  `agent.model.endswith(":free")`. L'utente può accettare il rischio
  ripetendo il save con `confirm_free_for_agent: true` nel payload. Chat
  agent su `:free` restano consentiti senza attriti (uso a basso volume).
- **Backoff automatico per agente su rate-limit ripetuti**
  (`agent_engine`): nuovo `_record_rate_limit_failure()` /
  `_is_in_rate_limit_pause()`. Quando un agente schedulato riceve
  `AGENT_RATE_LIMIT_THRESHOLD=3` risposte rate-limited entro
  `AGENT_RATE_LIMIT_WINDOW_SEC=600s`, viene messo in **cooldown** per
  `AGENT_RATE_LIMIT_COOLDOWN_SEC=3600s`. Le esecuzioni schedulate durante
  il cooldown vengono saltate (no chiamata al runner) e logged.
- **Toggle "Nascondi modelli :free di OpenRouter"** in *Settings →
  Add-ons → HIRIS → Configurazione*, posizionato subito sotto la chiave
  OpenRouter. Quando attivo, i `:free` non compaiono affatto nel dropdown
  modelli. Implementato come `hide_free_models: bool` in `config.yaml`,
  esportato come `HIRIS_HIDE_FREE_MODELS` da `run.sh`. Stessa env var
  resta disponibile per chi preferisce gestirla via shell.
- **UI checkbox "accetto rischi free-tier"** nel Designer agente
  (`config.html` + `agent-form.js`): nel tab Modello compare un checkbox
  visibile solo quando `type=agent` E `model` termina con `:free`. Quando
  spuntato il save include `confirm_free_for_agent: true` bypassando il
  warning server-side. Caricamento di agente esistente con `:free` →
  pre-checkato (perché il save passato è andato a buon fine).

### Added — Configurazione timeout Ollama da addon UI
- Nuovo campo `local_model.request_timeout` (int, default 120, range
  10–1800) in `config.yaml` schema/options. `run.sh` lo esporta come
  `OLLAMA_REQUEST_TIMEOUT` letto da `OpenAICompatRunner`. Compare
  automaticamente in *Settings → Add-ons → HIRIS → Configurazione*. Utile
  per hardware lento (Pi 5 con `gemma2:9b` in genere richiede 240–300s
  contro il default 120). Translations IT/EN aggiornate.

### Test
- Suite: 543 + 19 nuovi = 562 test, tutti pass.
- Fix #11 e #12 sono modifiche solo a UI/config addon (no logica Python
  nuova) → nessun test aggiunto, copertura esistente sufficiente.

## [0.9.9] — 2026-05-05

### Fixed — Tre buchi residui dopo v0.9.8 (validazione, history, UX errori)

v0.9.8 ha fermato la creazione di nuovi turni "tossici" ma:
- la **chat history già salvata** prima dell'upgrade continuava a essere
  rispedita al modello ad ogni turno → degradazione persistente,
- gli **agenti già configurati** con `nousresearch/hermes-3-llama-3.1-405b:free`
  continuavano a fallire con HTTP 404 finché l'utente non cambiava modello,
- gli errori `429 rate-limited upstream` dei modelli OpenRouter `:free` si
  presentavano come opaco "Errore temporaneo del servizio AI" senza
  istruzioni utili.

#### Fix
- **`chat_store.load_history()`**: filtra automaticamente i messaggi assistant
  tossici (tool-call leakate via pattern `<id><non-ASCII>`, errori sintetici
  noti, prefissi credit-exhausted / tool-leak). Quando un assistant è
  scartato anche il suo user immediatamente precedente viene rimosso, per
  non lasciare turni orfani senza risposta. **Nessuna azione richiesta agli
  utenti**: chat esistenti si auto-puliscono al prossimo caricamento.
- **`PUT/POST /api/agents`**: nuovo `is_openrouter_model_tool_capable()` in
  `handlers_models.py` consulta il campo `supported_parameters` di
  OpenRouter. Se il modello non supporta i tool, il save viene rifiutato
  con HTTP 400 e un messaggio che spiega perché e suggerisce alternative.
  Modelli non-OpenRouter (Claude/OpenAI/Ollama) non triggherano nessuna
  chiamata di rete extra.
- **`handlers_chat.py`**: dopo `runner.chat()` / streaming, se la response
  matcha il filtro tossico, NON viene persistita in chat_store (né user
  né assistant). Future turni non ereditano più storia degradata.
- **`OpenAICompatRunner`**: nuovo `parse_upstream_rate_limit()` traduce
  `qwen/...:free is temporarily rate-limited upstream` in messaggio
  italiano azionabile (suggerisce retry, modello a pagamento, o aggiunta
  API key del provider su openrouter.ai).

### Test
- Suite: 521 + 22 nuovi = 543 test, tutti pass.

## [0.9.8] — 2026-05-05

### Fixed — OpenRouter quality regressions (multi-causa)
Quattro bug indipendenti emersi insieme su agenti chat con OpenRouter
(`mistralai/mistral-large` e modelli `:free`) causavano risposte degradate
o incoerenti turno dopo turno. Tutti corretti in un singolo release.

- **Tool-call leakati come testo** (CRITICO): alcuni provider routati da
  OpenRouter (Mistral, Hermes) non traducono i token speciali nativi del
  modello (es. `[TOOL_CALLS]`) nello schema OpenAI `tool_calls`. La risposta
  arrivava come `content` testuale del tipo `get_ha_healthיׂ{"sections":["all"]}`
  e veniva persistita pari pari in chat history, inquinando il prompt dei
  turni successivi (il modello vedeva la propria robaccia e degradava
  ulteriormente). Fix: nuovo helper `detect_leaked_tool_call()` in
  `OpenAICompatRunner` rileva il pattern `<tool_name><non-ASCII>` e — se il
  nome combacia con un tool effettivamente disponibile — sostituisce la
  risposta con un messaggio chiaro all'utente (cambia modello / disattiva
  tool). Stesso check anche in `chat_stream` con evento SSE
  `discard_collected` per pulire i token già renderizzati nella Lovelace
  card. 8 test regressivi.
- **Mojibake nel context casa**: `proxy/semantic_context_map.py` conteneva
  letterali doppio-encodati (UTF-8 bytes letti come CP1252 e ri-encodati
  come UTF-8): `Umidità` → `UmiditÃ\xa0`, `·` → `Â·`, `°` → `Â°`,
  `→` → `â†→`, `—` → `â€—`, `₂` → `â‚‚`, `×` → `Ã—`. 22 sostituzioni
  applicate. Il context era visibile direttamente nel system prompt di
  ogni turno e degradava le risposte. 3 test di regressione che vietano
  marker mojibake nelle label `ENTITY_TYPE_SCHEMA`, nei concept
  `CONCEPT_TO_TYPES` e nell'output di `get_context()`.
- **Modelli OpenRouter senza tool support nei suggeriti**: il preset
  includeva `nousresearch/hermes-3-llama-3.1-405b:free` che fallisce con
  HTTP 404 `"No endpoints found that support tool use"` su ogni chiamata.
  Fix: `_fetch_openrouter_models` ora filtra usando il campo
  `supported_parameters` di OpenRouter (`tools` o `function_calling`).
  Il preset hermes-3 è stato rimosso. Nuovo file
  `tests/test_handlers_models_openrouter.py` con 8 test.
- **`max_tokens=4096` rigido vs credito OpenRouter limitato**:
  l'errore HTTP 402 `"can only afford 3907"` si propagava come
  `"Errore temporaneo del servizio AI"` opaco. Fix: nuovo
  `parse_afford_limit()` estrae il limite affrontabile dal messaggio,
  e `chat()` / `chat_stream()` riprovano una volta con `max_tokens`
  clampato (-5% safety). Se anche il retry fallisce, errore esplicito
  che indica all'utente di abbassare `max_tokens` dell'agente o
  aggiungere credito.

### Test
- Suite: 496 + 25 nuovi = 521 test, tutti pass.

## [0.9.7] — 2026-05-05

### Fixed (regression hotfix)
- **TypeError su agent non-Claude**: agent autonomi configurati su modelli
  Ollama / OpenAI / OpenRouter crashavano con `TypeError:
  OpenAICompatRunner.chat() got an unexpected keyword argument
  'thinking_budget'` al primo trigger. Regressione introdotta in v0.9.5
  quando il parametro `thinking_budget` è stato aggiunto a `ClaudeRunner`
  per Anthropic Extended Thinking; `LLMRouter` forward `**kwargs` a tutti i
  runner ma `OpenAICompatRunner` non aveva il parametro nella firma.
  Fix: `OpenAICompatRunner.chat`/`chat_stream`/`run_with_actions` ora
  accettano `thinking_budget: int = 0` come parametro silentemente
  ignorato (non esiste un equivalente nell'API OpenAI-compatible).
  `OpenRouterRunner` eredita da `OpenAICompatRunner` → fix automatica.
- 3 test regressivi aggiunti in `test_openai_compat_runner.py`.

## [0.9.6] — 2026-05-05

### Added — OpenRouter provider
- Nuovo backend **OpenRouter** (`hiris/app/backends/openrouter_runner.py`)
  come quarto provider HIRIS, accanto a Claude / OpenAI / Ollama.
  OpenRouter ([openrouter.ai](https://openrouter.ai/)) è un proxy unificato
  che dà accesso a 200+ modelli con una sola API key, inclusi modelli
  gratuiti marcati `:free` (Llama 3.3 70B, Gemma 3 27B, Qwen 2.5 72B,
  DeepSeek Chat, Mistral Nemo, Hermes 3 405B).
- Configurazione: nuovo campo `openrouter_api_key` nelle opzioni dell'addon
  (`config.yaml` + `run.sh` + `translations/{en,it}.yaml`).
- Routing: il prefix `openrouter:` o `openrouter/` davanti al model name
  (es. `openrouter:meta-llama/llama-3.3-70b-instruct:free`) instrada a
  OpenRouter via `LLMRouter`. Strategy chain aggiornata a
  `claude > openai > openrouter > ollama` (balanced/quality_first) e
  `ollama > openrouter > openai > claude` (cost_first).
- `/api/models` espone la lista live dei modelli OpenRouter disponibili
  con preset curati (12 modelli più richiesti) + tutti i `:free` aggiuntivi.

### Fixed — Ollama hang con modelli reasoning (Gemma 4, Qwen QwQ, DeepSeek R1...)
- Bug: agent autonomi configurati su modelli Ollama con thinking-by-default
  timeoutavano dopo 300s con 0/0 token e nessun log diagnostico — il modello
  restava bloccato emettendo solo blocchi `thinking` mentre `content` restava
  vuoto, fino a quando httpx 120s + 2 retry SDK (~360s) superavano il wrapper
  `agent_engine` 300s.
- Fix: tre interventi in `OpenAICompatRunner` quando `fixed_model` (Ollama):
  1. `extra_body={"think": False}` passato via OpenAI SDK a tutte le chiamate
     (`chat`, `chat_stream`, `simple_chat`). I modelli senza thinking lo
     ignorano, quelli con thinking lo disattivano.
  2. `max_retries=0` sul AsyncOpenAI client per Ollama (default SDK = 2).
     Il primo errore/timeout viene loggato e ritornato invece di hang × 2.
     Cloud OpenAI mantiene il retry default (rete cloud più affidabile).
  3. Logging info pre/post chiamata Ollama (model, iter, agent, tools,
     msg_chars, finish_reason, content_len, tool_calls). Per future indagini.

### Added — Documentazione privacy
- Nuova sezione **"Provider AI e privacy"** in `docs/guida-configurazione.md`
  e `docs/configuration-guide.md`, con:
  - Tabella decisione "quale provider scegliere" per use case
  - Tabella privacy per provider (cosa esce di casa, giurisdizione, costo,
    link policy) per Claude / OpenAI / OpenRouter / Ollama
  - Definizione di "cosa intende HIRIS per messages" per chat vs agent autonomi
  - Lista esplicita di "cosa NON esce mai" per nessun provider
- Disclaimer privacy aggiunto alle descrizioni dei campi cloud nelle
  translations IT/EN: l'utente vede in UI HA addon il dettaglio "i dati
  passano da X (giurisdizione Y) — vedi policy Z".

### Tests
- 4 nuovi test in `test_openai_compat_runner.py` (max_retries 0/2,
  extra_body presence/absence per Ollama vs OpenAI cloud)
- 6 nuovi test in `test_llm_router.py` (routing prefix colon/slash,
  Claude precedence, strategy chain, prefix strip helper, runner init)
- Suite ora 493/493 pass

## [0.9.5] — 2026-05-05

### Added
- **Extended Thinking** support per agente. Nuovo campo `thinking_budget`
  sull'Agent (default 0 = disabilitato). Quando >0 e il modello e'
  thinking-capable (sonnet-4.5+/opus-4+) il runner passa
  `thinking={"type":"enabled","budget_tokens":N}` a `messages.create`.
  - I thinking blocks vengono catturati dal runner e salvati in
    `execution_log[].thinking_blocks` (troncati a 2000 char/block).
  - Designer UI: nuovo `<select>` Extended Thinking budget con preset
    0 / 2048 / 4096 / 8192 / 16384.
  - Execution log UI: chip pill `💭 thinking` accanto a ogni row con
    blocchi presenti; click apre un pannello mono con il chain-of-thought
    numerato per step.
  - Validation difensiva (handlers + runner): blocca budget < 1024 o
    >= max_tokens, ignora silenziosamente su modelli non capable invece
    di fallire con un 400 Anthropic.
  - Chat handler include `debug.thinking_blocks[]` nella response JSON
    quando thinking e' attivo (consumabile dal client per debug).

### Changed (perf)
- **Prompt cache reorder** in `claude_runner.chat()`: i prompt di
  comportamento (`RESTRICT_PROMPT`, `REQUIRE_CONFIRMATION_PROMPT`,
  `response_mode` prompts) ora precedono il `context_str` query-dependent.
  Anthropic richiede cache contigue dall'inizio: prima questi blocchi
  cadevano *dopo* il context_str non-cached e venivano riemessi fresh.
  Ora il cache breakpoint si estende a includerli (cumulativo). Risparmio
  tipico: ~250 input token aggiuntivi cached per richiesta su agenti con
  `restrict_to_home` + `response_mode='compact'`.

### Tests
- 14 nuovi test (4 dataclass `thinking_budget`, 10 runner
  `_build_thinking_param` + integration). Suite ora 483 pass.

## [0.9.4] — 2026-05-05

### Fixed (security)
- **CVE-2026-34450** + **CVE-2026-34452**: bump floor `anthropic` da
  `>=0.55.0` a `>=0.87.0`. I due CVE affettano il "Local Filesystem
  Memory Tool" della SDK anthropic nelle versioni 0.55-0.86:
  - CVE-2026-34450 (file permissions 0o666 → leak state agente)
  - CVE-2026-34452 (path validation race → sandbox escape via symlink)

  HIRIS non usa `client.beta.memory.*` (il nostro `memory_tool` è un
  MemoryStore SQLite custom indipendente dall'SDK), quindi non eravamo
  direttamente vulnerabili. Tuttavia il range `>=0.55,<1.0` permetteva
  l'installazione di SDK con la feature vulnerabile presente. Floor
  alzato per igiene security.

## [0.9.3] — 2026-05-04

### Fixed (security)
- **CVE-2026-22815, 34513-34520, 34525**: bump `aiohttp` da `>=3.10.11` a
  `>=3.13.4`. Chiude 10 CVE pubblicati il 2026-04-01: trailer DoS,
  DNS cache DoS, CRLF injection multipart, Windows UNC SSRF/NTLMv2 leak,
  multipart bypass DoS, multipart memory DoS, cookie/proxy-auth leak su
  cross-origin redirect, response splitting, null byte/control char in
  response headers, duplicate Host headers.
- **CVE-2026-28684**: bump `python-dotenv` da `==1.0.1` a `>=1.1.0`.
  Chiude vulnerabilità Link Following.

### Changed (deps refresh)
- `anthropic` da `==0.40.0` (pinned, 57 release indietro) a
  `>=0.55.0,<1.0.0`. Le API in uso (`AsyncAnthropic`, `messages.create`,
  `APIStatusError`) sono stabili da 0.30+, no breaking attesi.
- `apscheduler` da `==3.10.4` a `>=3.11.0,<4.0.0` (3.x stable, 4.x ancora alpha).
- `pytest` da `==8.3.2` a `>=9.0.0,<10.0.0`.
- `pytest-asyncio` da `==0.23.8` a `>=1.0.0,<2.0.0`. La suite usa già
  `@pytest.mark.asyncio` esplicito su ogni test → strict mode 1.x compat.
- `pytest-aiohttp` da `==1.0.5` a `>=1.1.0,<2.0.0`.
- `openai` da `>=1.0.0` (range troppo ampio) a `>=2.0.0,<3.0.0`. API in
  uso (`AsyncOpenAI` con api_key/base_url/timeout) invariata tra 1.x e 2.x.
- `httpx` da `>=0.27.0` a `>=0.28.0,<1.0.0`.

### Removed (dead deps)
- `aiohttp-cors` rimosso dai requirements: era pinned a `==0.7.0` ma mai
  importato dal codice (zero match grep su `aiohttp_cors` / `aiohttp.cors`
  in `hiris/app/`).

### Improved
- `Dockerfile` cache buster aggiornato da `"HIRIS v0.6.12"` (stantio dalle
  release 0.7→0.9.2) a `"HIRIS v0.9.3 — full deps refresh"`. Forza il
  rebuild del layer pip install nel container HA Supervisor in modo che
  le nuove versioni vengano effettivamente installate.

### Verified
- Suite di test 469/469 pass su environment locale che gira già le
  versioni target (aiohttp 3.13.3, openai 2.33.0, httpx 0.28.1,
  pytest 9.0.2, pytest-asyncio 1.3.0).

## [0.9.2] — 2026-05-04

### Fixed (security)
- **SEC-022** `trigger_automation` / `toggle_automation` ora rispettano
  `allowed_services` e `allowed_entities` per agente. Prima un agente con
  whitelist limitata (es. `light.*`) poteva firare qualsiasi automation HA.
- **SEC-022b** `automation_id` validato contro injection: regex `^[a-z0-9_]+$`
  prima di costruire `entity_id` per call_service.
- **SEC-023** Middleware auth interno non si fida più della sola presenza
  dell'header `X-Ingress-Path`: ora valida il pattern reale di HA Supervisor
  (`/api/hassio_ingress/<token>/...`).
- **SEC-024** `SemanticContextMap` ora sanitizza `friendly_name`, `state`,
  `hvac_mode`, `media_title`, area name, e knowledge_db annotations da HA
  prima di iniettarle nel system prompt della chat (prima il filtro era
  applicato solo agli agent autonomi → vector di prompt-injection persistente).
- **SEC-025** Nuovo CSRF middleware globale: richiede `X-Requested-With` su
  POST/PUT/DELETE `/api/*`. Tutti i fetch client lato HIRIS lo inviano.
- `tools/http_tools.py` non logga più la query string dell'URL (token leak).

### Fixed (bug)
- **F-CRIT-1** Task DELETE usa path relativo `api/tasks/...` invece di assoluto
  `/api/tasks/...` (sotto HA Ingress il path assoluto faceva 404).
- **F-CRIT-2** Onboarding: tipi agent allineati a backend (`chat`/`agent`),
  payload `triggers` (plurale) corretto invece di `trigger`. Prima i Monitor
  preset venivano creati senza alcun trigger schedulato.
- **F-ALTO-1** Race condition in `setActiveAgent`: switching rapido tra agenti
  prima del completamento della fetch history non popola più la chat sbagliata.
- `agent_engine.delete_agent` ora pulisce `memory_store` e chat history
  associati (no più dati orfani in `/data/hiris_memory.db` e `/data/chat_history.db`).
- Locking thread-safe per `_save()` JSON in `agent_engine`, `task_engine`,
  `health_monitor`, `semantic_context_map`: due chiamate concorrenti non
  corrompono più il file `.tmp` durante `os.replace`.

### Changed (perf)
- HTML statici (`index.html`, `config.html`) cached a startup invece di
  `open().read()` sync per request — non blocca più l'event loop.

### Removed (dead code)
- `hiris/app/backends/claude.py` (`ClaudeBackend` mai importato in produzione).
- `hiris/app/proxy/home_profile.py` (sostituito da `SemanticContextMap`).
- `KnowledgeDB.record_correlation` / `record_query_hit` mai chiamati.
- `SemanticContextMap.add_entity` / `remove_entity` mai chiamati.
- Selettori CSS `.badge.{chat,monitor,reactive,preventive,cron}` mai emessi.
- Token CSS `--p-indigo` / `--p-blue` / `--p-cyan` / `--p-teal` mai referenziati.

### Improved (a11y)
- Tap target ≥44px (WCAG 2.5.5) su touch device per `#theme-toggle`,
  `.task-cancel-btn`, `.entity-chip .chip-remove`, `.action-item .ai-remove`.
- Lovelace card rispetta `prefers-reduced-motion` (animazione `iris-breathe`,
  `bounce`, `spin` disattivate via media query nel template Shadow DOM).

### Improved (qualità)
- `addEventListener` al posto di `.onclick` / `.onchange` in `agent-form.js`
  (no overwrite silenzioso se più handler vengono attaccati).
- Save / delete agent nel designer mostra ora un messaggio di errore se la
  fetch fallisce (prima falliva in silenzio).
- 7 punti `except Exception: pass` ora loggano almeno a debug/warning.
- Funzione `escapeHtml()` deduplicata in `index.html` (rimasta solo `esc()`).
- Cleanup git: rimossi 4 worktree e 4 branch locali integrati + 4 branch
  remoti orfani (`origin/claude/*`); repo ora ha solo `master`.

### Tests
- Nuovo `tests/test_handlers_smoke.py` (14 test) per handler API senza
  copertura: `status`, `config`, `tasks`, `health`, `run_agent`.
- Nuovi test in `tests/test_security.py` per SEC-022, SEC-022b, SEC-025.
- Nuovi test in `tests/test_internal_auth_middleware.py` per SEC-023.
- Nuovi test in `tests/test_semantic_context_map.py` per SEC-024.
- Suite passata da 446 a 469 test (+23 net; +25 added, –2 obsoleti).

## [0.9.1] — 2026-05-03

### Changed — chat surface aligned to v5 mockup
- **Greeting time-of-day**: l'header del welcome ora dice
  "Buongiorno / Buon pomeriggio / Buonasera / Buonanotte" in base all'ora,
  invece del generico "Ciao". Si aggiorna ogni ora.
- **Agent picker pill** in alto a destra: pillola con avatar gradient
  (violet → fuchsia, prima lettera del nome agente), nome agente troncato
  a 140px, dot live verde. Sostituisce il vecchio "header-title plain".
  Si aggiorna automaticamente quando si seleziona un agente.
- **Quick chips con icona emoji** sul welcome: ⚡ Stato casa, 🌡 Temperatura
  camere, 💡 Consumi energia, ☀️ Briefing del mattino. Più riconoscibili
  a colpo d'occhio.
- **Tool calls come chip pill mono inline** invece del vecchio `<details>` con
  freccia espandi. Click sul chip apre/chiude un pannello arg sotto.
  Allineato al mockup v5.

### Fixed
- Cache-busting confermato funzionante: tutti gli asset (`hiris-chat.css?v=`,
  `static/config/*.js?v=`) ricevono il `?v=VERSION` via `_inject_version()`,
  garantendo refresh dopo upgrade dell'addon.

## [0.9.0] — 2026-05-03

### Changed — Design system v5 (UI overhaul)
- **Tipografia**: stack passato da Inter Tight a **Geist** (sans + Geist Mono),
  con fallback graceful su Inter Tight / system. Mono usato solo nei blocchi
  codice (system prompt, valori tecnici, log).
- **Palette**: tokens iris OKLCH (`hiris-theme.css`) raffinati; nuovo accent
  `--iris-glow` per ombre-luce, atom `.toggle` riusabile in stile iOS,
  petali iris (`--p-violet`/`--p-fuchsia`/…) per gradient send-button.
- **Top chrome moderno** in `index.html` e `config.html`: logo iris animato
  (breathing 6s), brand + version + breadcrumb, theme toggle persistente in
  localStorage (cascade: localStorage > server config > system).
- **Chat (`index.html`)**: greeting con gradient iris→fucsia su "come posso
  aiutarti?", suggerimenti come pill rotonde, input bar ovale con send button
  gradient, bubble user in iris-tint (non più solid accent), theme toggle.
- **Designer (`config.html`)**: spec sheet con tabs moderne (sliding underline
  iris), system prompt come blocco code-styled, contesto come chip filled/outlined,
  azioni primarie con `box-shadow` iris glow, runs timeline.
- **Lovelace card (`hiris-chat-card.js`)**: Shadow DOM aggiornato — header con
  iris breath + glow ambient, send button gradient, user bubble in iris-tint,
  font Geist con fallback.

### Added — Modular split (frontend)
- **CSS estratto** dagli inline `<style>` in file dedicati:
  - `static/hiris-chat.css` (549 righe)
  - `static/hiris-config.css` (1 095 righe — sezione legacy + sezione v5)
- **JS modulare** del Designer suddiviso in `static/config/`:
  - `api.js` — fetch + helpers (esc, fmtNum, fmtTok, applyTheme, loadModels, loadUsage)
  - `templates.js` — TEMPLATES + TOOLS + ACTIONS + populateTemplateSelector
  - `cron.js` — preset, builder, _cronDesc/Apply/InitUI
  - `triggers.js` — _agentTriggers + render/load/value
  - `permessi.js` — buildToolChecks, buildActionChecks, entity selector + domain pills
  - `action-editor.js` — _agentActions + ae-* editor handlers
  - `logs.js` — renderExecutionLog, toggleLogRow, token counter, context preview
  - `usage.js` — loadAgentUsage + budget/toggle/reset handlers
  - `proposals.js` — pending/archived workflow
  - `agent-form.js` — CRUD orchestration: openAgent, save/delete/run, buildPayload
  - `tabs.js` — switchTab, theme toggle, version footer
  - `main.js` — bootstrap
- **Risultato**: `config.html` da 2 779 → 473 righe (−83%); logica invariata,
  solo riorganizzazione di delivery (classic scripts, no bundler, scope globale).
- **Strategic doc** `PRODUCT.md` aggiunto al root (impeccable design context).

### Fixed
- `applyTheme()` ora rispetta `localStorage` come prima sorgente, evitando
  che il config server-side sovrascriva la preferenza utente al refresh.

## [0.8.9] — 2026-05-03

### Fixed
- **Startup crash con OpenAI/Ollama configurato**: `OpenAICompatRunner.__init__`
  passava `total=` a `httpx.Timeout`, che non accetta quel kwarg
  (`TypeError: Timeout.__init__() got an unexpected keyword argument 'total'`).
  Sostituito con argomento posizionale (`httpx.Timeout(timeout, connect=5.0)`),
  comportamento equivalente all'intent originale. Regressione introdotta in 0.8.7.

## [0.8.8] — 2026-05-02

### Fixed
- **Ollama streaming**: `chat_stream` riscritta con `stream=True` e assemblea fragmenti
  tool-call da chunk SSE — i token ora arrivano in tempo reale invece di buffered
- **JSON argomenti malformati**: quando un modello locale invia argomenti JSON non validi,
  viene restituito un errore esplicito al modello invece di passare `{}` al tool
- **Disambiguazione eval_instruction**: etichetta "Comandi AZIONI" ora include
  "(vanno scritti in testo nel blocco AZIONI:, NON come tool calls)" — riduce le
  chiamate spurie come tool OpenAI da parte di Ollama
- **`misfire_grace_time=60`** sui job interval (era già presente su cron) — evita
  skip silenzioso se l'agente parte con ritardo
- **Ollama health check all'avvio**: `server.py` verifica `/api/tags` e logga un warning
  se Ollama non è raggiungibile o il modello non è scaricato, senza bloccare lo startup
- **`MAX_TOOL_ITERATIONS`** e **`OLLAMA_MAX_TOOL_ITERATIONS`** configurabili via env
  (default 10/5)
- **Usage tracking**: log debug quando un modello locale non ritorna informazioni sui token

## [0.8.7] — 2026-05-02

### Fixed
- **Ollama/modelli locali**: `AsyncOpenAI` ora usa `httpx.Timeout(120s)` per Ollama
  (configurabile via `OLLAMA_REQUEST_TIMEOUT`), eliminando i hang fino a 600s su hardware lento
- **Agent engine**: `asyncio.wait_for(300s)` su ogni run di agente (configurabile via
  `AGENT_RUN_TIMEOUT`) come ceiling assoluto; risolve la cascata di
  `max instances reached` che bloccava APScheduler per ore
- **Tool dispatcher**: messaggio di errore direttivo per tool sconosciuti (es. `search_entities`)
  con istruzione esplicita a non inventare nomi; riduce loop di allucinazione sui modelli locali
- **Ollama tool injection**: lista esplicita dei tool disponibili iniettata nel system prompt
  per i modelli locali, prevenendo chiamate a tool inesistenti

## [0.8.6] — 2026-05-01

### Added
- Cron builder ibrido nell'editor agenti: 13 preset comuni, builder visuale
  a 5 campi (min/ora/giorno/mese/sett.) e preview live in italiano;
  i chip nel trigger list mostrano la descrizione leggibile
- Supporto dominio `valve` (HA 2023.9+): classificazione in SemanticContextMap,
  attributi `current_position`/`reports_position` in EntityCache, pill "valvole"
  nel tab Permessi, azione `valve.*` nella whitelist; template irrigazione
  aggiornato con `open_valve`/`close_valve`

### Fixed
- MQTT: errori di autenticazione (code 135/134/5/4) ora loggati con livello
  ERROR e backoff massimo; errori di rete mantengono il backoff esponenziale
- CSS cache-busting: `?v=VERSION` iniettato nei path CSS/JS al serve time,
  forza invalidazione cache browser ad ogni release

## [0.8.5] — 2026-05-01

### Added
- Navigazione a schede nel pannello editor agenti: Identità · Istruzioni · Modello · Permessi · Azioni · Stato. Il tab Azioni si nasconde automaticamente per agenti di tipo "chat".

### Fixed
- Ripristinata palette Iris (OKLch) nella pagina Agent Designer: i blocchi `:root` hex legacy nell'inline `<style>` di `config.html` sovrascrivevano `hiris-theme.css`, rendendo inefficace il restyling grafico.

## [0.8.4] — 2026-04-30

### Changed
- Prompt engineering: `BASE_SYSTEM_PROMPT` ridotto a 5 righe eliminando la lista tool ridondante (già presente negli schemi JSON del parametro `tools`)
- Tool definitions ora cachate via `cache_control` sull'ultimo tool — risparmio su ogni chiamata con configurazione agente stabile
- Tool results vecchi nell'agentic loop compressi a 300 char (si mantengono completi solo gli ultimi 2 set) — riduce il context bloat su catene lunghe di tool calls
- Session summary riscritta come digest conversazionale (ultimi 3 scambi U→A, 120 char ciascuno) invece di troncamento dell'ultima risposta
- `context_str` strutturato con header espliciti (`## Memoria rilevante`, `## Sessioni precedenti`, `## Contesto casa`) per disambiguare la provenienza dei dati
- History truncation basata su token stimati (~6000) invece di conteggio fisso a 30 messaggi — evita esplosioni di contesto con risposte lunghe

## [0.8.3] — 2026-04-30

### Fixed
- `HealthMonitor`: ogni sezione del refresh (error_log, config_entries, system_info, updates) ora è isolata in un proprio try/except — un endpoint non disponibile non blocca più le altre sezioni
- `get_error_log()`: gestisce 403/404 gracefully invece di propagare l'eccezione
- MQTT: strip whitespace dalle credenziali lette da bashio (causa principale del codice 135 "Not Authorized"); client ID fisso `"hiris"` invece di UUID casuale; log di debug con host/user/password_len ad ogni tentativo di connessione

## [0.8.2] — 2026-04-30

### Changed
- `hiris-chat-card`: applicato Iris design system alla Shadow DOM (token `--i-*`, font Inter Tight + JetBrains Mono, bubble chat allineate a `index.html`, composer con focus ring, status pill)
- `hiris-chat-card`: dropdown agenti filtrato solo su `type === 'chat'` con hint "Solo agenti di tipo Chat"

## [0.8.1] — 2026-04-30

### Changed
- Iris design system: nuovo `hiris-theme.css` con palette oklch a 6 petali, tipografia Inter Tight + JetBrains Mono, light/dark automatico
- `index.html` completamente riscritto con il nuovo layout Iris (sidebar 280px, bubble chat, welcome screen con gradient, onboarding con radial glow)
- `config.html` aggiornato tramite `hiris-config-override.css` — zero modifiche alla logica JS esistente
- CSP aggiornata per consentire Google Fonts CDN (`fonts.googleapis.com`, `fonts.gstatic.com`)

## [0.8.0] — 2026-04-30

### Added
- **HealthMonitor**: hybrid health snapshot for HA — real-time unavailability tracking via WebSocket `state_changed` + full refresh every 30 minutes via APScheduler; persists to `/data/ha_health.json` across restarts
- **ProposalStore**: async SQLite store for automation proposals with 7-day archive / 30-day delete lifecycle; states: `pending → applied|rejected` (permanent) or `archived` (after 7d) → deleted (after 30d)
- **Tool `get_ha_health(sections)`**: reads the HealthMonitor snapshot — unavailable entities, integration errors, error log summary, pending HA updates, system info; available to all agent types (in `EVALUATION_ONLY_TOOLS`)
- **Tool `create_automation_proposal(...)`**: agents can propose new HA automations or HIRIS agents for human review instead of executing changes directly; chat agents only
- **REST API**: `GET /api/health/ha`, `POST /api/health/ha/refresh`, `GET /api/proposals`, `GET /api/proposals/{id}`, `POST /api/proposals/{id}/apply`, `POST /api/proposals/{id}/reject`
- **Agent Designer UI**: "Proposte automazione" section with pending/archived tabs; apply (with confirmation dialog) and reject actions; animated row feedback before removal

### Fixed
- **Security — XSS**: `renderProposals` replaced inline `onclick` handlers with `data-pid` attributes and `addEventListener`; `p.id` now escaped via `escHtml()` in HTML attribute context
- **Security — CSRF**: `apply` and `reject` POST endpoints require `X-Requested-With: XMLHttpRequest` header (403 otherwise); frontend fetch calls include the header
- **Validation**: `GET /api/proposals?status=` returns 400 for values outside `pending|applied|rejected|archived`
- **Code quality**: `HealthMonitor.start()` simplified — removed redundant `scheduler` parameter, always uses `self._scheduler`; `except Exception as exc:` cleaned to `except Exception:`
- **UX**: "Attiva" button shows confirmation dialog; `checkEmptyList()` uses active tab label; apply/reject show animated feedback before removing row
- **UI**: `proposal-desc` upgraded from single-line `white-space: nowrap` to 2-line `-webkit-line-clamp: 2`; load errors shown in red distinct from empty state; routing_reason labeled "Motivo:"

### Changed
- `docs/ROADMAP.md` removed from git tracking (added to `.gitignore`); Roadmap section removed from README
- All documentation updated: new tools, new components, new data stores, version headers to 0.8.0

## [0.7.0] — 2026-04-29

### Changed
- Refactored agent model to two types: **chat** (conversational NL) and **agent** (autonomous agentic loop with structured output)
- Post-review fixes to two-agent-type migration (naming, validation, UI consistency)

### Fixed
- Entity ACL bypass: agents can no longer access entities outside their allowed areas
- Prompt injection protection added to user-supplied fields
- CSP headers hardened on all aiohttp responses
- Dead code removed from agent runner and tool dispatcher

## [0.6.16] — 2026-04-29

### Added
- **Custom agent states** (`states` field): each non-chat agent can now declare its own VALUTAZIONE vocabulary instead of the fixed `OK|ATTENZIONE|ANOMALIA`; defaults unchanged for existing agents — fully backward compatible
- **`response_mode` per agent** (`auto` / `compact` / `minimal`): controls verbosity of agent responses; `minimal` uses key:value output for chat and a single-line motivation for non-chat agents
- **Irrigation agent template** ("Irrigazione Giardino"): preventive agent (`0 5 * * *`) that reads precipitation history + soil moisture + 48h forecast and schedules valve on/off via `create_task()`; uses `SKIP|LEGGERA|PIENA` states
- **SemanticContextMap**: added `precipitation`, `soil_moisture`, `weather` entity types; added concepts `irrigazione`, `irrigare`, `sprinkler`, `pioggia`, `piovuto`, `precipitazione`, `umidità suolo`, `giardino`, `meteo`, `previsioni`
- **Docs**: irrigation use case added to `docs/use-cases.md` and `docs/casi-duso.md`; tips sections updated to document custom states

### Changed
- **config.html**: trigger-on checkboxes are now dynamically generated from the agent's `states` field; "Modalità risposta" dropdown added; template selector now applies `type`, `cron`, `states`, `trigger_on` when a template is chosen; `f-states` blur listener rebuilds checkboxes preserving current selections

## [0.6.15] — 2026-04-29

### Changed
- **`config.yaml`**: sidebar icon changed from `mdi:robot` to `mdi:home-automation`

## [0.6.14] — 2026-04-29

### Added
- **`scripts/doc_check.py`**: documentation consistency checker run automatically before every release as step 3c; detects stale config key names (auto-fixes with `--fix`), broken cross-links, missing version headers, untracked docs, and README documentation table gaps; bypass with `--skip-doc-check` for emergencies
- **`scripts/release.py`**: `--skip-doc-check` flag added; step 3c calls `doc_check.py --fix` before the git-clean check so any auto-fixable stale keys are repaired and committed in the same release commit

### Fixed
- **`scripts/release.py`**: `_VERSIONED_DOCS` entry `ROADMAP.md` corrected to lowercase `roadmap.md` to match the actual filename (was working on Windows due to case-insensitive FS but would fail on Linux)

## [0.6.13] — 2026-04-29

### Added
- **`docs/full-local-mode.md`** / **`docs/full-local-mode-it.md`**: new guide for running HIRIS with zero cloud dependencies — Ollama model recommendations (Qwen2.5:27b, Mistral Small 3.1), full configuration example, performance comparison vs Claude, known limitations
- **`docs/mqtt-integration.md`**: new guide for MQTT auto-discovery — all published entities (`status`, `budget_remaining_eur`, `tokens_used_today`, `enabled`, `last_result`, `run_now`), control via MQTT topics, dashboard example, budget-warning automation example

### Fixed
- **README.md**: configuration table now uses correct nested key names (`local_model.url`, `local_model.model`, `mqtt.host`) — flat underscore names were stale since v0.6.6
- **README.md**: local-only mode note corrected — when `local_model.url` + `local_model.model` are set, HIRIS runs fully offline with Ollama (full agentic loop, all agent types); the old note said AI calls were always disabled when `claude_api_key` was empty
- **README.md**: Multi-provider LLM section clarified — automatic model selection (Sonnet for chat, Haiku for monitors) applies only when Claude is the provider; Ollama model is configured per-agent in the designer UI

## [0.6.12] — 2026-04-29

### Added
- **`model2vec` embedding provider**: fully local, no server, no API key required — the only embedding option compatible with Alpine Linux (HA add-ons); models are downloaded from HuggingFace Hub on first startup and cached in `/config/hiris/models/huggingface/`; recommended model is `minishlab/potion-base-8M` (~30 MB)
- **`run.sh`**: `HF_HOME` environment variable set to `/config/hiris/models/huggingface` so HuggingFace models persist across add-on restarts
- **Docs**: `docs/configuration-guide.md` and `docs/guida-configurazione.md` updated — Option C section replaced with model2vec (was fastembed); model2vec marked as recommended local option for HA add-ons

### Changed
- **`requirements.txt`**: replaced `fastembed>=0.3.0` with `model2vec>=0.8.0`
- **`Dockerfile`**: removed best-effort fastembed install step (model2vec installs cleanly on Alpine via musllinux wheels)
- **Translations** (`en.yaml`, `it.yaml`): embedding provider and model descriptions updated to mention model2vec

## [0.6.11] — 2026-04-29

### Fixed
- **Docker build failure**: `fastembed` depends on `onnxruntime` which has no pre-built wheels for Alpine Linux (musl libc) — the add-on image failed to build on all platforms; removed `fastembed` from `requirements.txt` and moved it to a best-effort `pip install || true` step in `Dockerfile` so the build never fails
- **`embeddings.py`**: `build_embedding_provider("fastembed")` now checks if fastembed is importable at startup and falls back to `NullEmbedder` with a log warning if not installed, instead of crashing on first use

## [0.6.10] — 2026-04-28

### Fixed
- **`run.sh`**: `bashio::config --raw` is not a valid bashio flag and caused 12 jq compile errors on every startup; replaced with `jq -c '.apprise_urls // []' /data/options.json` which reads the array directly from the HA options file — Apprise URLs were being silently ignored before this fix

## [0.6.9] — 2026-04-28

### Fixed
- **Chat input (`index.html`)**: textarea now grows dynamically as you type without ever showing a scrollbar (`overflow-y: hidden`); height cap raised to 40% of viewport height instead of the fixed 8rem/128px limit

## [0.6.8] — 2026-04-28

### Added
- **fastembed embedding provider**: fully local RAG with no external server or API key required; uses ONNX Runtime (ARM64/amd64 compatible); models cached in `/config/hiris/models/`; default model `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` supports 50+ languages including Italian
- `fastembed>=0.3.0` added to `requirements.txt`
- Configuration guide updated with Option C (fastembed) section; translations updated with fastembed in provider description

## [0.6.7] — 2026-04-28

### Added
- **Configuration guide** (`docs/configuration-guide.md` / `docs/guida-configurazione.md`): step-by-step setup for Apprise notifications (Telegram, ntfy, Gotify, email, Discord, WhatsApp) and Memory/RAG (OpenAI embeddings, Ollama local embeddings, tuning parameters)
- README: links to new configuration guide docs

## [0.6.6] — 2026-04-28

### Changed
- **Config restructure**: options now grouped into logical nested sections (`local_model`, `mqtt`, `memory`) instead of flat underscore-prefixed keys; HA UI renders each group as a collapsible section
- **`run.sh`**: updated all `bashio::config` calls to dotted path notation (`mqtt.host`, `local_model.model`, etc.); added missing `LLM_STRATEGY` export (was always defaulting to `balanced` regardless of config UI)
- **Translations**: added `hiris/translations/en.yaml` and `hiris/translations/it.yaml` with human-readable labels and descriptions for all 18 configuration options in both English and Italian

## [0.6.5] — 2026-04-28

### Fixed
- **Chat UI (`index.html`)**: added `_isLoading` flag — Enter key can no longer trigger a second request while a response is in progress; send button shows a CSS spinner during generation
- **Lovelace card**: text typed in the input field is now preserved across streaming re-renders (previously lost on every token); send button shows a spinner and `title="Elaborazione…"` while loading; input placeholder changes to "Elaborazione…" during generation

## [0.6.4] — 2026-04-28

### Fixed
- `ClaudeRunner.__init__()` crashed on startup due to spurious `entity_cache` and `semantic_map` kwargs passed from `server.py` (introduced in v0.6.3)

## [0.6.3] — 2026-04-28

### Added
- **LLMRouter strategy**: `strategy` param (`balanced` / `quality_first` / `cost_first`) controls backend preference order; wired via `LLM_STRATEGY` env var and `llm_strategy` config option
- **LLMRouter fallback**: when `model="auto"`, if the primary backend raises an exception the next backend in the strategy chain is tried automatically
- `backends/pricing.py`: centralized USD/MTok pricing table for all supported models (Claude 4.x, GPT-4o/4.1/o-series, Ollama free); replaces duplicate `_PRICING` dicts in `ClaudeRunner` and `OpenAICompatRunner`

## [0.6.2] — 2026-04-28

### Fixed
- **SSRF**: `http_tools` now blocks IPv4-mapped IPv6 addresses (`::ffff:127.x`) and always disables redirects (redirects bypassed `_PinnedResolver`)
- **Entity leakage**: `allowed_entities` filter now applied to `get_home_status`, `get_entities_on`, `get_entities_by_domain` (was only enforced on `get_entity_states`)
- **Prompt injection**: RAG memories marked as untrusted data in system context; `debug.tools_called` response redacted to tool names only
- **Path traversal**: `agent_id` validated with regex in chat history handler
- **Auth bypass**: middleware now denies non-ingress requests by default when no `internal_token` is configured
- `ClaudeRunner.run_with_actions` now includes action instructions in augmented prompt (was inconsistent with `OpenAICompatRunner`)
- `openai_compat_runner`: imports hoisted to module top (were dynamic per-call)
- `handlers_agents`: `_validate_agent_payload()` validates type/name/trigger/budget on create and update

### Removed
- Dead `entity_cache`/`semantic_map` params from `ClaudeRunner` (unreachable branch in production)
- Dead `set_notify_config()` / `_notify_config` from `AgentEngine` (written, never read)

## [0.6.1] — 2026-04-28

### Added
- **Sprint D — Multi-provider LLM**: supporto OpenAI e Ollama per-agente; `OpenAICompatRunner`
  con loop agentico completo (tool use, `run_with_actions`); `ToolDispatcher` condiviso tra tutti
  i runner; `LLMRouter` ridisegnato come router reale; endpoint `/api/models` con lista dinamica
  (fetch live da OpenAI, `/api/tags` per Ollama); dropdown modello con `<optgroup>` per provider;
  `_PRICING_OAI` per tracking costi OpenAI/Ollama
- **Sprint C — Memory-RAG**: tabella `agent_memories` in SQLite; tool `recall_memory` / `save_memory`;
  RAG pre-injection nelle chat; `EmbeddingProvider` Protocol + `OpenAIEmbedder` + `OllamaEmbedder`
  + `NullEmbedder`; job APScheduler retention 03:00 UTC; config: `memory_embedding_provider`,
  `memory_embedding_model`, `memory_rag_k`, `memory_retention_days`, `history_retention_days`
- **Sprint B — Tool Expansion**: tool `create_calendar_event`; layer Apprise (80+ canali via
  `apprise_urls`); `EVALUATION_ONLY_TOOLS` frozenset; `Agent.trigger_on` + `AgentEngine._execute_agent_actions`;
  `on_fail: continue|stop` per azione; `TaskEngine` trigger `immediate`; UI: trigger_on checkboxes,
  on_fail dropdown, editor azioni child (wait/verify)
- **Sprint A — HA-Bridge**: MQTT 2-way subscribe (`hiris/agents/+/{enabled,run_now}/set`);
  nuove entità MQTT `last_result`, `budget_remaining_eur`, `tokens_used_today`, `run_now`;
  tool `http_request` con security strutturata (AllowedEndpoint, DNS pinning, RFC1918 DENY_NETS);
  `Agent.allowed_endpoints`

### Fixed
- **Sprint 0 — Bugfixes critici**: `handlers_agents.py` / `handlers_usage.py` usa
  `get("llm_router") or get("claude_runner")`; stub `app/ha_client.py` rimosso; `SemanticContextMap`
  persist/load JSON su restart; `EUR_RATE` centralizzato in `config`; MQTT pubblica stato su
  cambio `enabled`
- I/O file non bloccante: `_save()`, `_save_usage()`, `SemanticContextMap.save()` via
  `run_in_executor`

## [0.5.16] — 2026-04-27

### Fixed
- Lovelace card: server writes `hiris-ingress.json` to `/local/hiris/` at startup so the card discovers the real Supervisor ingress URL — resolves all card 503 errors
- Lovelace card: chat streaming hang fixed — timeout now covers the entire stream lifecycle; `streaming` flag cleared when stream closes even without SSE `done` event
- Lovelace card: replaced blinking cursor with animated typing indicator (HIRIS icon + three bouncing dots) matching the add-on's direct chat UI
- Lovelace card: removed duplicate status indicator from header — only the enable/disable toggle button remains in the top-right
- Lovelace card: switched all API calls from `hass.callApi()` to `fetch()` with explicit Authorization header
- Lovelace card: SyntaxError and constructor render crash blocking the HA card picker
- Docker: `config.yaml` now copied into the container so `read_version()` returns the correct version string instead of "unknown"

## [0.5.15] — 2026-04-27

### Fixed
- La card Lovelace restituiva HTTP 503 per tutte le chiamate API anche con il add-on attivo: il Supervisor HA assegna ad ogni add-on un token casuale come percorso ingress (`/api/hassio_ingress/{token}/`) invece dello slug, quindi il vecchio URL hardcoded `/api/hassio_ingress/hiris/` non veniva riconosciuto da HA
- All'avvio HIRIS interroga il Supervisor (`/addons/self/info`) per ottenere il proprio `ingress_url` reale e lo scrive in `/homeassistant/www/hiris/hiris-ingress.json` (file statico pubblico, nessuna auth richiesta)
- La card legge questo file una volta prima della prima chiamata API e usa l'URL corretto per tutte le operazioni; se il file non è disponibile usa l'URL basato sullo slug come fallback
- `HirisChatCardEditor._loadAgents()` migrato da `hass.callApi()` a `fetch()` con auth esplicita (stesso motivo)

## [0.5.14] — 2026-04-27

### Fixed
- `_fetchStatus()` e `_toggleAgent()` ora usano `fetch()` con auth esplicita invece di `hass.callApi()`: quest'ultimo fallisce su alcuni HA/Supervisor con percorsi di ingress, mostrando "HIRIS non disponibile" anche quando il backend è raggiungibile
- Il messaggio di errore nel chat ora mostra la causa reale dal body JSON del backend (es. "Claude runner not configured — set CLAUDE_API_KEY") invece del generico "HTTP 503"
- Estratti i metodi helper `_hirisUrl(path)` e `_authToken()` per eliminare la duplicazione della logica di autenticazione

## [0.5.13] — 2026-04-27

### Fixed
- `config.yaml` ora viene copiato nel container Docker (`COPY config.yaml /usr/lib/hiris/config.yaml`): `read_version()` restituiva sempre `"unknown"` in produzione perché il file non era presente, rendendo l'URL della risorsa Lovelace sempre `/local/hiris/hiris-chat-card.js?v=unknown` e vanificando il cache-busting introdotto in v0.5.12

## [0.5.12] — 2026-04-27

### Fixed
- La risorsa Lovelace ora viene registrata come `/local/hiris/hiris-chat-card.js?v=VERSION` invece dell'URL senza versione: ad ogni aggiornamento dell'add-on il vecchio URL viene rimosso e quello nuovo creato, forzando il browser a ricaricare il JS aggiornato (cache-busting)
- Migrazione automatica da tre tipi di URL obsoleti: vecchio ingress URL, vecchio URL senza versione, vecchio URL con versione diversa

## [0.5.11] — 2026-04-27

### Fixed
- `set hass()` in `HirisCard` non guardava contro `hass` null/undefined — il card picker di HA istanzia gli elementi e chiama il setter prima di `setConfig`, causando `TypeError` che HA interpreta come "card rotta" e rimuove silenziosamente dal picker
- `set hass()` in `HirisChatCardEditor` idem — impediva il caricamento dell'editor di configurazione
- `_loadAgents()` ora verifica `this._hass` prima di chiamare `callApi`
- `_sendMessage()` ora esce anticipatamente se `this._hass` non è disponibile
- `parseFloat` sul budget ora usa `Number.isFinite` per evitare `NaN.toFixed(2)` in template
- `customElements.define()` ora guarda con `customElements.get()` prima di registrare: se il file viene caricato due volte (hot reload HA) la `define()` non lancia più `NotSupportedError` che bloccava la `window.customCards.push()` sottostante
- `window.customCards.push()` ora deduplica con `.find()`: nessuna doppia registrazione nel picker
- `titleInput.oninput` → `onchange` nell'editor: HA chiama `setConfig` → `_render()` → `innerHTML` ricreato ad ogni tasto, causando perdita del focus; con `onchange` il focus si perde solo al blur
- `getCardSize()` ora restituisce 2 in stato non configurato (era 6: riservava troppo spazio verticale)

## [0.5.10] — 2026-04-27

### Fixed
- `SyntaxError: Identifier 'msgs' has already been declared` in `hiris-chat-card.js`: variabile `msgs` dichiarata due volte nella stessa funzione `_render()`, impediva il parsing del file e rendeva la card completamente invisibile in HA
- Rimosso `this._render()` dai costruttori di `HirisCard` e `HirisChatCardEditor`: il card picker di HA istanzia gli elementi custom prima di connetterli al DOM, causando ricorsione Shadow DOM tramite i mutation observer di Lit (`Maximum call stack size exceeded`)
- Aggiunto `connectedCallback` a `HirisChatCardEditor` in modo che il primo render avvenga nel momento corretto del lifecycle

## [0.5.9] — 2026-04-27

### Fixed
- `get_area_registry()` e `get_entity_registry()` migrati da REST
  (`/api/config/*/list`, restituiva 404 via Supervisor) a WebSocket
  (`config/area_registry/list`, `config/entity_registry/list`);
  il tool Claude `get_area_entities` ora funziona e le aree/stanze
  sono disponibili come contesto per gli agenti

## [0.5.8] — 2026-04-27

### Added
- **Lovelace card picker** — `window.customCards` registration, visual editor
  (`hiris-chat-card-editor`), `getStubConfig` returning `hiris-default`; card
  now appears in the HA "Add Card" picker without manual YAML

### Fixed
- **Lovelace resource registration** — switched from REST API
  (`/api/lovelace/resources`, returned 404 in many HA setups) to WebSocket API
  (`lovelace/resources/create/delete`); works in all storage-mode configurations
- **Card JS deployment** — add-on copies `hiris-chat-card.js` to
  `<ha-config>/www/{slug}/` on startup so `/local/{slug}/hiris-chat-card.js`
  resolves without authentication; probes `/config` then `/homeassistant`
- **Stale ingress URL migration** — removes old `/api/hassio_ingress/` resource
  automatically and registers the new `/local/` URL in its place
- `config:rw` added to add-on map (`config.yaml`) — required for www deployment
- `getCardSize()` implemented; `preview: false` set to prevent HA from
  attempting live renders in the picker

## [0.5.7] — 2026-04-27

### Fixed
- `_deploy_card_to_www()` ora prova sia `/config` che `/homeassistant` per trovare la directory di configurazione HA (il Supervisor monta il volume `config:rw` su `/config` nelle versioni correnti, non su `/homeassistant`); la funzione usa il percorso che contiene effettivamente `configuration.yaml` o `.storage`
- Aggiunta funzione `_find_ha_config_dir()` che individua il percorso corretto in modo robusto tra le versioni di Supervisor

## [0.5.6] — 2026-04-26

### Fixed
- `map: homeassistant:rw` replaced with `map: config:rw` — `homeassistant` is not a recognized HA Supervisor volume key and was silently ignored, leaving `/homeassistant` unmounted inside the container; the card copy appeared to succeed but wrote to the ephemeral container filesystem instead of the HA host, so `/local/hiris/hiris-chat-card.js` always returned 404
- `_deploy_card_to_www()` now verifies the HA config volume is actually mounted (checks for `configuration.yaml` or `.storage` at `/homeassistant`) before copying; logs a clear ERROR with actionable instructions if not, instead of silently "succeeding" with no visible failure

## [0.5.5] — 2026-04-26

### Fixed
- `setConfig` lancia eccezione su config null (contratto HA), resetta messaggi/polling al cambio agente
- Token SSE in `_sendMessage` usa `auth.accessToken` (HA 2024+) con fallback a `data.access_token`
- Rimossa costante `EUR_RATE` inutilizzata

## [0.5.4] — 2026-04-26

### Fixed
- Aggiunto `getCardSize()` → HA alloca la griglia correttamente senza mostrare shimmer di caricamento permanente
- `preview: false` nel registro `window.customCards` → il picker non tenta un render live (che richiede HIRIS attivo)
- `_fetchStatus()` usa `_patchStatus()` invece di `_render()` quando il DOM è già inizializzato → preserva il testo digitato nella chat
- `set hass()` usa `_patchStatus()` per aggiornamenti MQTT → nessuna sostituzione DOM su ogni cambio entity

## [0.5.3] — 2026-04-26

### Fixed
- Lovelace card JS ora servita via `/local/hiris/hiris-chat-card.js` invece dell'URL ingress (che richiedeva auth e restituiva 401 al browser)
- Aggiunto `map: homeassistant:rw` in `config.yaml` per consentire la copia del JS in `/homeassistant/www/hiris/` all'avvio
- Migrazione automatica: l'URL ingress stale viene eliminata da Lovelace resources e sostituita con quella `/local/`

## [0.5.2] — 2026-04-26

### Added
- Lovelace card picker: registrazione custom card, visual editor e stato "unconfigured"
- Lovelace card picker integration completa (v0.6.0 feature set)

### Fixed
- Code review findings post-picker integration

## [0.5.1] — 2026-04-25

### Added
- **Lovelace card auto-registration** — on startup HIRIS calls `POST /api/lovelace/resources` (via Supervisor token) to register `hiris-chat-card.js` as a UI module; idempotent, graceful in YAML-mode HA
- **Single-source versioning** — version read dynamically from `config.yaml` at runtime; `server.py` and `handlers_status.py` no longer hardcode it
- **Release script** — `scripts/release.py`: 10-step mechanical release executor (semver validation → changelog check → tests → git tag → GitHub Release); supports `--dry-run` and `--skip-tests`

## [0.5.0] — 2026-04-25

### Added
- **X-HIRIS-Internal-Token middleware** — HMAC-validated auth for inter-add-on requests (non-Ingress)
- **Enriched `/api/agents` response** — includes `status`, `budget_eur`, `budget_limit_eur` for Lovelace dashboard
- **SSE streaming for `/api/chat`** — Server-Sent Events path when `stream: true` or `Accept: text/event-stream`; Phase 1 pseudo-streaming (full response sliced into 80-char tokens)
- **`hiris-chat-card.js`** — vanilla JS Lovelace custom card (shadow DOM, 30s polling, SSE streaming, budget bar, toggle enable/disable)
- **MQTT Discovery publisher** — publishes `sensor.hiris_*_status/budget_eur/last_run` and `switch.hiris_*_enabled` via aiomqtt; exponential backoff reconnect; discovery messages queue during initial backoff

### Changed
- `config.yaml`: added `internal_token`, `mqtt_host`, `mqtt_port`, `mqtt_user`, `mqtt_password` options
- `AgentEngine`: tracks running/error agent status; publishes MQTT state on each run

## [0.4.2] — 2026-04-24

### Fixed
- `internal_token` option uses `password` schema in `config.yaml` (masked in HA UI)
- HMAC comparison uses `hmac.compare_digest` (constant-time, prevents timing attacks)

## [0.4.0] — 2026-04-23

### Added
- **SemanticContextMap** — replaces EmbeddingIndex; organizes entities by area using `device_class` + domain classification; ~60% token reduction vs previous RAG
- **KnowledgeDB** — SQLite persistence for entity classifications, agent annotations, entity correlations
- **TaskEngine** — shared deferred-task system; 4 trigger types (`delay`, `at_time`, `at_datetime`, `time_window`); 3 action types; task persistence in `/data/tasks.json`
- **LLM Router** — routes standard inference to Claude, offloads `classify_entities()` to local Ollama when `LOCAL_MODEL_URL` configured
- **Task UI** — "Task" tab with pending-count badge; active + recent task list; cancel button; auto-refresh every 30s

### Removed
- `EmbeddingIndex` — replaced by `SemanticContextMap`
- `search_entities` Claude tool — removed with EmbeddingIndex dependency

## [0.3.0] — 2026-04-23

### Added
- **SemanticContextMap** — replaces EmbeddingIndex RAG and SemanticMap snippet; organizes all HA entities by area using native `device_class` + domain classification
- **ENTITY_TYPE_SCHEMA** — maps (domain, device_class) → (entity_type, label_it) for 30+ entity types, based on HA documentation
- **ContextSelector** — keyword-based query: extracts area + concept→type matches from user message, injects only relevant sections
- **Two-tier prompt injection** — compact home overview always present (~80 token); area/type detail expanded on match (~150 token); ~60% token reduction vs previous RAG
- **KnowledgeDB** — SQLite persistence for entity classifications, agent annotations, entity correlations, query patterns
- **Unified permission boundary** — `visible_entity_ids` from `SemanticContextMap.get_context()` used to validate all entity tool calls; consistent `allowed_entities` enforcement
- **EntityCache enriched** — `domain`, `device_class`, and typed attributes (hvac_mode, brightness, current_position, etc.) stored per entity for all domains

### Removed
- `EmbeddingIndex` — replaced by `SemanticContextMap` + `ContextSelector`
- `SemanticMap.get_prompt_snippet()` — replaced by `SemanticContextMap._format_overview()` + `_format_detail()`
- `search_entities` Claude tool — removed with EmbeddingIndex dependency

## [0.2.3] — 2026-04-22

### Added
- **TaskEngine** — shared deferred-task system available to all agent types (chat, monitor, reactive, preventive)
- **4 trigger types** — `delay` (minutes from now), `at_time` (wall-clock HH:MM local time), `at_datetime` (ISO datetime), `time_window` (poll every N min within a HH:MM–HH:MM window)
- **Optional condition** — entity state check at trigger time with operators `<`, `<=`, `>`, `>=`, `=`, `!=`; task skipped (not failed) if condition unmet
- **3 action types** — `call_ha_service`, `send_notification`, `create_task` (chaining: child task inherits `agent_id`, sets `parent_task_id`)
- **Task persistence** — tasks saved to `/data/tasks.json` with atomic write; pending tasks rescheduled on restart
- **Automatic cleanup** — terminal tasks (done/skipped/failed/expired/cancelled) deleted after 24h via hourly APScheduler job
- **3 Claude tools** — `create_task`, `list_tasks`, `cancel_task` available in `allowed_tools` per agent
- **REST API** — `GET /api/tasks`, `GET /api/tasks/{id}`, `DELETE /api/tasks/{id}`
- **Task UI** — "Task" tab in sidebar with pending-count badge; active task list + recent (24h) list; Annulla button for pending tasks; auto-refresh every 30s
- **Python 3.13** — upgraded base image from `3.11-alpine3.18` to `3.13-alpine3.21`

### Fixed
- `at_datetime` trigger called removed `_run_task_async` method — changed to `_execute_task`
- `_check_time_window` stored naive local timestamp in `executed_at` — now UTC-aware
- `create_task` tool dispatch now enforces agent's `allowed_services` whitelist on all `call_ha_service` actions before scheduling (previously bypassable via deferred tasks)
- Task UI: `label`, `result`, `error`, `status`, and `id` fields now HTML-escaped before injection into innerHTML (XSS prevention)
- `EntityCache`: added `get_state(entity_id)` method required by `TaskEngine` condition evaluation

## [0.2.2] — 2026-04-22

### Fixed
- `get_weather_forecast`: cast `hours` parameter to `int` to handle Claude passing it as string
- `get_energy_history`: cast `days` parameter to `int` for the same reason

## [0.2.1] — 2026-04-22

### Fixed
- `EntityCache.get_state()` method missing — caused `AttributeError` in `SemanticMap.get_prompt_snippet()` on production

## [0.2.0] — 2026-04-22

### Added
- **Semantic Home Map** — automatic rule-based + LLM-assisted classification of all HA entities into semantic roles (energy_meter, solar_production, climate_sensor, lighting, appliance, presence, door_window, etc.)
- **LLM Router** — thin routing layer that forwards standard inference to Claude and offloads `classify_entities()` to a local Ollama model when `LOCAL_MODEL_URL` is configured
- **LLM Backend abstraction** — `LLMBackend` ABC with `ClaudeBackend` and `OllamaBackend` implementations
- **Semantic prompt snippet** — structured home context injected into every Claude call (energy, climate, lights summary with live state)
- **SemanticMap persistence** — classification saved to disk and reloaded on startup; LLM re-classifies only unknown entities
- **HAClient entity registry listener** — SemanticMap updates automatically when new entities are added to HA
- **`get_home_status` enriched** — returns semantic labels from SemanticMap instead of raw entity IDs
- **Energy tools read SemanticMap** — `get_energy_history` resolves entity IDs from SemanticMap; no manual configuration needed
- **Config options** — `primary_model`, `local_model_url`, `local_model_name` in `config.yaml`
- **SSRF protection** — `OllamaBackend` validates URL and blocks cloud metadata endpoints (169.254.169.254, etc.)

### Security
- **CVE-2024-52304** — upgraded `aiohttp` to `>=3.10.11` (HTTP request smuggling)
- **CVE-2024-42367** — same upgrade covers path traversal via static routes
- **Prompt injection sanitization** — control characters stripped from entity names, states, units, and action fields before injection into system prompt (`handlers_chat.py`, `semantic_map.py`)
- **asyncio race condition** — `SemanticMap._classify_unknown_batch()` protected with `asyncio.Lock`
- **JSON schema validation** — `LLMRouter._parse_classify_response()` validates role against allowlist, clamps confidence, truncates fields; truncates raw response to 100 KB before parse
- **WebSocket reconnect** — `HAClient._ws_loop` now reconnects automatically after any disconnect (10 s backoff); listener callback exceptions are isolated

---

## [0.1.9] — 2026-04-22

### Added
- **RAG pre-fetch** — before each Claude call, HIRIS tokenizes the user message, finds semantically related entities via `EmbeddingIndex` (keyword overlap), fetches their live states from `EntityCache`, and injects them into the system prompt under "Entità rilevanti"
- `EmbeddingIndex` — in-memory keyword index built from entity names and IDs; no ML dependency
- `EntityCache` — in-memory entity state cache updated in real time from HA WebSocket events

### Fixed
- Include climate entity temperatures in EntityCache
- Default agent system prompt updated with correct tool signatures

---

## [0.1.8] — 2026-04-22

### Fixed
- Mobile UI: `100dvh` viewport height, `font-size: 16px` (prevents iOS auto-zoom), 44px send button, `enterkeyhint: send` on message input, safe-area insets for notch/home-bar

---

## [0.1.7] — 2026-04-22

### Added
- **Per-agent usage tracking** — token counts (input/output) and estimated cost in USD tracked per agent and model; reset endpoint available
- **Budget auto-disable** — agent auto-disables when cumulative cost (USD × 0.92) reaches `budget_eur_limit`; logs reason
- **Global usage endpoint** — `GET /api/usage` returns total tokens and cost across all agents
- **Agent usage endpoints** — `GET /api/agents/{id}/usage`, `POST /api/agents/{id}/usage/reset`

### Fixed
- Count global request tokens once per `chat()` call, not once per tool iteration
- Truncate conversation history to last 30 messages sent to Claude API

---

## [0.1.6] — 2026-04-21

### Added
- **Chat persistence** — server-side conversation history stored per agent in `/data/chat_history_<agent_id>.json`
- **Max chat turns** — `max_chat_turns` field on agent; chat returns `{error: "max_turns_reached"}` when limit is hit
- **Chat history endpoints** — `GET /api/agents/{id}/chat-history`, `DELETE /api/agents/{id}/chat-history`
- **New conversation button** — UI clears client-side history and calls delete endpoint
- **Turn counter** — displayed in chat UI header
- **`icon.png`** — add-on icon for HA Supervisor store
- `script.*` added to allowed action domains in agent designer

### Fixed
- Notify channel value corrected from `ha` to `ha_push` in Action Builder
- `agent_id` sanitized in chat store path to prevent path traversal

---

## [0.1.5] — 2026-04-21

### Added
- **Action Builder** — visual step editor for agent actions in the Config UI; supports `call_ha_service`, `send_notification`, and `trigger_automation` actions
- **Per-agent entity chips** — quick entity selector in agent designer; entities filtered by `allowed_entities` patterns
- **`strategic_context`** field on agents — house/family context prepended to every Claude system prompt

### Fixed
- Agent designer improvements merged from feature branch
- Four issues from final branch review

---

## [0.1.4] — 2026-04-20

### Added
- **Chat NL UI** — full conversation interface at `/` with real-time assistant responses, sidebar for agent selection, message history display
- **Agents CRUD API** — `GET/POST /api/agents`, `GET/PUT/DELETE /api/agents/{id}`, `POST /api/agents/{id}/run`
- **Agent Designer UI** — step-based editor at `/config` for creating and editing agents
- **`require_confirmation` mode** — Claude must ask user before executing `call_ha_service`
- **`restrict_to_home` mode** — agent refuses off-topic questions
- **`allowed_entities` filter** — glob-pattern entity whitelist per agent
- **`allowed_services` filter** — glob-pattern service whitelist per agent
- **Default agent seed** — `hiris-default` chat agent created automatically on first startup
- **Execution log** — last 20 runs logged per agent with tokens, tool calls, result summary, `eval_status`, `action_taken`

---

## [0.1.3] — 2026-04-20

### Added
- **Claude agentic loop** — multi-turn tool use loop (max 10 iterations) with retry logic (429/529: 5s → 15s → 45s → error)
- **8 built-in tools**: `get_entity_states`, `get_area_entities`, `get_home_status`, `get_energy_history`, `get_weather_forecast`, `call_ha_service`, `send_notification`, `get_ha_automations`, `trigger_automation`, `toggle_automation`
- **Notify tools** — HA push, Telegram, Retro Panel toast
- **Automation tools** — list, trigger, toggle HA automations
- **Weather tools** — Open-Meteo forecast (no API key needed)
- **Energy tools** — HA History API integration
- **HA tools** — entity states and area grouping

### Fixed
- `AsyncAnthropic` client initialization
- Error handling in chat dispatch and tool calls
- Weather tools zip safety, unused imports

---

## [0.1.2] — 2026-04-19

### Added
- **AgentEngine** — APScheduler-based scheduler for `monitor` and `preventive` agents, WebSocket listener for `reactive` agents, CRUD persistence to `/data/agents.json`
- **Structured response parsing** — `VALUTAZIONE: [OK|ATTENZIONE|ANOMALIA]` and `AZIONE:` fields stripped from agent output and saved to execution log
- REST API handlers for chat, agent CRUD, and status endpoints
- Comprehensive API test coverage

### Fixed
- Cron expression parsing, `last_run` tracking, WebSocket startup, task error callbacks

---

## [0.1.1] — 2026-04-19

### Added
- **HA Client** — REST client for `/api/states`, `/api/services`, History API; WebSocket client for `state_changed` events with auto-reconnect
- Module restructure: `proxy/`, `tools/`, `api/` sub-packages

### Fixed
- HA client error logging, automations endpoint, async WebSocket startup

---

## [0.0.2] — 2026-04-18

### Added
- Restructured app into `proxy/tools/api` module layout
- Static file serving with 503 guard when UI not yet built

---

## [0.0.1] — 2026-04-18

### Added
- Phase 0 scaffold: HA add-on structure with `config.yaml` (ingress, `stage: experimental`)
- `Dockerfile` based on Python 3.11 HA base image
- `build.yaml`: HA Supervisor base-image declarations for `aarch64` and `amd64`
- `run.sh` entrypoint using bashio for configuration reading
- `aiohttp` server on port 8099
- `GET /` placeholder UI, `GET /api/health` → `{"status": "ok"}`
- `hacs.json`: HACS custom repository metadata
- MIT licence
