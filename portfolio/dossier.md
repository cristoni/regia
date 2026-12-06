---
formato: 1
slug: "regia"
nome: "Regia"
alias: ["regia", "it.regia.app"]
repository: "cristoni/regia"
codice: "aperto"
licenza: "MIT"
stato: "archiviato"
tipo: "SoftwareApplication"
categoria: "MultimediaApplication"
piattaforme: ["Windows", "Linux"]
lingue: ["it"]
inizio: "2026-09-08"
pubblicato: "2026-10-31"
aggiornato: "2026-10-31"
ruolo: "Raccolta dei requisiti e direzione tecnica; il codice è scritto interamente da agenti IA"
committente:
  descrizione: "L'organizzazione di un evento di Halloween: una casa degli orrori con più stanze"
  citabile: false
stack:
  - nome: "TypeScript"
    ruolo: "Linguaggio di motore, guscio e interfaccia, in modalità strict con cinque tsconfig controllati separatamente"
    versione: "5.9.3"
    fonte: "package.json, package-lock.json, tsconfig.engine.json"
  - nome: "Node.js"
    ruolo: "Runtime del motore headless e del thread audio (worker_thread); serve la 24 perché il worker nasce da un file .ts"
    versione: ">=24"
    fonte: "package.json (engines), CLAUDE.md"
  - nome: "Electron"
    ruolo: "Guscio desktop: una finestra che apre l'interfaccia servita dal motore su HTTP/WebSocket"
    versione: "33.4.11"
    fonte: "package.json, package-lock.json, src/shell/main.ts"
  - nome: "WebCodecs (VideoDecoder)"
    ruolo: "Decodifica hardware dell'H.264 delle Telecamere nell'interfaccia, disegnata su canvas"
    fonte: "src/ui/video/decodificatore.ts, docs/adr/0004-electron-e-typescript.md"
  - nome: "Zod"
    ruolo: "Schema del file di progetto: unica fonte di verità dei tipi del dominio"
    versione: "3.25.76"
    fonte: "package.json, src/engine/dominio/progetto.ts"
  - nome: "ws"
    ruolo: "WebSocket fra motore e interfacce (istantanea di stato, comandi, video)"
    versione: "8.21.3"
    fonte: "package.json, src/engine/api/servitore.ts"
  - nome: "Vite"
    ruolo: "Build dell'interfaccia, scritta senza framework"
    versione: "6.4.3"
    fonte: "package.json, src/ui/vite.config.ts"
  - nome: "electron-builder"
    ruolo: "Pacchetti: portabile e installer NSIS su Windows, AppImage e tar.gz su Linux"
    versione: "26.15.3"
    fonte: "package.json, electron-builder.yml"
  - nome: "tsx"
    ruolo: "Esecuzione dei test (node:test) e del motore in sviluppo senza compilare"
    versione: "4.23.13"
    fonte: "package.json"
fonti:
  pubblicato: "Proprietario: l'evento di Halloween in cui Regia è stata usata si è svolto il 31 ottobre 2026"
link:
  - titolo: "Repository su GitHub"
    url: "https://github.com/cristoni/regia"
    tipo: "codice"
---

<!--
Dossier di Regia, scritto il 6 dicembre 2026 dal branch claude/dossier-portfolio.
Le fonti sono percorsi nel repository cristoni/regia. In docs/fatti-verificati.md ogni riga è
marcata «sorgente», «misurato» o «surrogato»: qui diventano evidenza letto, misurato, surrogato.
Nessuna misura è stata rifatta per questo dossier, tranne gli screenshot (vedi Media).
-->

## Contesto {#contesto}

```sintesi
testo: "Applicazione desktop con cui un operatore, da un solo PC, guarda le stanze di una casa degli orrori e ci fa partire suoni, usando telefoni Android come altoparlanti e come telecamere."
fonte: "CONTEXT.md, CLAUDE.md"
```

```problema
testo: |
  Una casa degli orrori con 3–8 stanze: in ogni stanza telefoni Android che fanno da telecamera
  (app android-ip-camera) o da altoparlante collegato via jack a una cassa (app Snapdroid,
  client Snapcast). Un operatore nascosto deve vedere tutte le stanze e far partire un urlo o un
  botto solo nella stanza dove sono i visitatori, per ore, senza internet e senza altro hardware.
  I test preliminari del committente avevano già mostrato i guasti concreti: un flusso Snapcast
  alimentato solo quando serve passa idle→playing a ogni suono e i telefoni perdono la sincronia;
  FLAC su Android recente non suona e non dà errori; la registrazione dal pannello web del
  telefono ricodifica e perde fotogrammi; snapserver non ha binari Windows.
fonte: "project.md §1, §2.1, §2.2"
evidenza: letto
```

```motivazione
testo: "Il committente ha consegnato un documento di progetto (v1.0, settembre 2026) per un evento di Halloween; Regia è la risposta a quel documento, corretta dove il documento si è rivelato sbagliato."
fonte: "project.md, docs/scostamenti-dal-documento-di-progetto.md"
evidenza: letto
```

```pubblico
testo: |
  Due persone diverse in due momenti diversi. Nel pomeriggio (il Setup) qualcuno con competenze
  informatiche di base accende i telefoni, crea le Zone e abbina i dispositivi alle stanze. Di sera
  (l'Evento) l'Operatore, non necessariamente tecnico, sta in una stanza buia davanti al PC e
  preme i pulsanti: lì niente finestre bloccanti, niente riavvii, niente silenzi.
chi: ["Operatore durante l'Evento", "Chi prepara la casa nel Setup", "Committente: organizzazione dell'evento"]
fonte: "CONTEXT.md (Operatore, Setup, Evento), project.md §2.1"
evidenza: letto
```

```obiettivi
obiettivi:
  - "Un Flusso audio continuo per ogni Zona (fino a 12), con Sottofondo in loop ed Effetti mescolati, che non si interrompe mai durante l'Evento"
  - "Anteprima video di tutte le Telecamere in griglia e registrazione sul PC senza ricodifica"
  - "Abbinare telefoni e stanze in fretta con Identifica: un suono breve sull'Altoparlante, un lampo di torcia sulla Telecamera"
  - "Il file di progetto come unica verità: chiudendo e riaprendo, tutto si ricollega da solo"
  - "Funzionare per sei ore di fila, solo su LAN, senza account né cloud"
non-obiettivi:
  - "Nessun software aggiuntivo sui telefoni: solo le due app open source esistenti"
  - "Nessun server Snapcast riscritto dentro Regia"
  - "Nessuna scoperta automatica del server via mDNS: l'indirizzo si scrive a mano (o via QR, in Fase 2)"
  - "Nessuna interfaccia che contatti un telefono direttamente: tutto passa dal motore"
fonte: "project.md §3, §6; docs/adr/0001, 0002, 0003, 0004"
evidenza: letto
```

```requisito
testo: "§4.2 opzione 1: compilare snapserver nativo per Windows, «da valutare per prima» e obbligatoria se riesce."
esito: "abbandonato"
motivo: |
  Il CMakeLists.txt di Snapcast definisce BUILD_SERVER solo `if(NOT WIN32)`, con il commento
  «no Windows server for now», e la CI upstream compila su Windows solo il client. Compilarlo
  vorrebbe dire portare e mantenere un progetto C++ su una piattaforma che upstream non supporta.
  Letta al contrario, la stessa riga dice che su Linux il server gira nativo: è quello che Regia
  fa dal 10 settembre 2026.
fonte: "docs/adr/0002-il-server-audio-non-gira-nativo-su-windows.md; docs/scostamenti-dal-documento-di-progetto.md"
evidenza: letto
```

```requisito
testo: "§8.1: su un PC Windows 11 pulito, server acceso e primo telefono collegato in meno di 15 minuti, senza terminale."
esito: "cambiato"
motivo: |
  Su Windows è irraggiungibile: WSL2 richiede Virtual Machine Platform, la virtualizzazione da BIOS
  e un riavvio. Diventa «installazione assistita con un riavvio, poi 15 minuti». Su Linux quei tre
  ostacoli non ci sono, ma resta un comando per installare snapserver, con una trappola:
  `apt install snapserver` su Ubuntu 24.04 dà la 0.27.0, che Regia rifiuta di avviare.
fonte: "docs/scostamenti-dal-documento-di-progetto.md; docs/adr/0003-regia-si-porta-la-propria-distro-wsl.md"
evidenza: letto
```

```requisito
testo: "§8.3 e §6: audio dai telefoni entro 1,5 s dalla pressione del pulsante (obiettivo 1 s)."
esito: "cambiato"
motivo: |
  Con `buffer = 2000` ms (scelto per l'affidabilità su Wi-Fi) è impossibile per costruzione, e
  l'anticipo di scrittura si somma al buffer. Il criterio diventa: l'audio parte entro
  `latenzaAttesaMs()` (buffer più anticipo, oggi 2,2 s) più 200 ms, in modo ripetibile per 50
  pressioni consecutive. Conta la costanza, non la brevità.
fonte: "docs/adr/0007-formato-audio-pcm-stereo-buffer-2000.md; docs/scostamenti-dal-documento-di-progetto.md"
evidenza: letto
```

```requisito
testo: "§8.5: 6 Telecamere a 640×480 con almeno 10 fps, con anteprima MJPEG da `/video/m.jpeg`."
esito: "cambiato"
motivo: "L'endpoint vero è `/video/mjpeg`, e Regia usa H.264 decodificato con WebCodecs (circa un decimo della banda). Il criterio va riscritto su H.264, con il vincolo esplicito di una sola connessione per Telecamera in totale, anteprima e registrazione comprese."
fonte: "docs/scostamenti-dal-documento-di-progetto.md; docs/adr/0004-electron-e-typescript.md"
evidenza: letto
```

```requisito
testo: "§3.8.3: rilevamento automatico del server da Snapdroid via mDNS, «che Snapserver già pubblica»."
esito: "abbandonato"
motivo: "Su Windows avahi/Bonjour non sono compilati in snapserver. Su Linux ci sarebbero, ma Regia tiene `mdns_enabled = false` per scelta: una scoperta che funziona su metà delle macchine insegnerebbe una procedura che sul PC Windows della casa non vale, e pretenderebbe un avahi-daemon che Regia non installa."
fonte: "docs/adr/0002-il-server-audio-non-gira-nativo-su-windows.md (correzione del 10 settembre 2026)"
evidenza: letto
```

```requisito
testo: "§3.3 e §3.7: evitare la registrazione lato telefono perché ricodifica; registrare sul PC con ffmpeg `-c copy`."
esito: "rispettato"
motivo: "Rispettato nel risultato ma corretto nel motivo: a ricodificare è il pannello web (MediaRecorder), mentre l'app espone anche `/record/start` che scrive MP4 senza ricodifica. Regia registra comunque sul PC, sdoppiando l'unica connessione già aperta per l'anteprima (ADR 0009)."
fonte: "docs/adr/0009-si-registra-sul-pc-sdoppiando-il-flusso.md"
evidenza: letto
```

```requisito
testo: "§7: registrazione con audio prevista in Fase 2; in Fase 1 solo video."
esito: "cambiato"
motivo: "Implementata in anticipo su richiesta: l'audio di `/audio` del telefono entra nel file come AAC a 96 kbit/s accanto al video non ricodificato."
fonte: "docs/fatti-verificati.md, sezione «L'audio nelle registrazioni»"
evidenza: letto
```

```requisito
testo: "§1: un'applicazione per Windows 11."
esito: "cambiato"
motivo: "Dal 10 settembre 2026 Regia gira anche su Linux, dove snapserver è un processo nativo accanto al motore; il PC della casa usato nelle prove di settembre è una Ubuntu 26.04."
fonte: "docs/adr/0011-dove-gira-snapserver-e-una-sede-non-un-if.md; docs/fatti-verificati.md, sezione «Su una Ubuntu vera, 18 settembre 2026»"
evidenza: letto
```

```requisito
testo: "§6: password delle Telecamere cifrate con le API di Windows (DPAPI)."
esito: "rispettato"
motivo: "DPAPI funziona senza moduli nativi, via Windows PowerShell e System.Security.Cryptography.ProtectedData; la password non finisce mai in chiaro su disco né nel file esportato."
fonte: "src/engine/sicurezza/dpapi.ts; docs/fatti-verificati.md, sezione «Identifica, registrazione e DPAPI»"
evidenza: misurato
```

```requisito
testo: "Fase 3: controllo dell'app da un tablet in rete."
esito: "aperto"
motivo: "Il motore è già headless e con `--rete` serve l'interfaccia vera a tutta la LAN; un tablet sarebbe un secondo client identico. Non risulta provato su un tablet."
fonte: "src/engine/avvia.ts; CLAUDE.md"
evidenza: letto
```

```vincolo
testo: "Solo le due app open source esistenti sui telefoni (Snapdroid e android-ip-camera): niente software proprio sul campo. Ogni comportamento dei telefoni va scoperto leggendone il sorgente o misurandolo."
natura: "tecnico"
fonte: "project.md §1; docs/adr/0001-flusso-audio-continuo-per-zona.md"
```

```vincolo
testo: "Nessuna connessione a internet: tutto su LAN. Esclude `apt install` al momento del Setup e qualunque servizio cloud."
natura: "tecnico"
fonte: "project.md §1, §6; docs/adr/0003-regia-si-porta-la-propria-distro-wsl.md"
```

```vincolo
testo: "Un solo telefono durante lo sviluppo e due per le prove pre-evento, contro i sei o più chiesti dai criteri di accettazione: il collaudo quotidiano si fa con dispositivi finti."
natura: "hardware"
fonte: "docs/adr/0008-il-banco-di-prova-e-fatto-di-dispositivi-finti.md"
```

```vincolo
testo: "La banda Wi-Fi, non la CPU, è il collo di bottiglia: 8 Altoparlanti in PCM stereo sono 11,3 Mbit/s continui anche a casa vuota, più 6–12 Mbit/s di video H.264, cioè 12–23 Mbit/s su 14 client. Il Setup deve pretendere 5 GHz e il PC via cavo."
natura: "tecnico"
fonte: "docs/adr/0007-formato-audio-pcm-stereo-buffer-2000.md; docs/scostamenti-dal-documento-di-progetto.md"
```

```vincolo
testo: "Licenze: Snapcast è GPL-3.0, android-ip-camera MIT, ffmpeg LGPL nella build in bundle. Oggi nessun pacchetto di Regia contiene snapserver, quindi l'obbligo GPL non è innescato, per scelta scritta."
natura: "legale"
fonte: "project.md §6; docs/adr/0003-regia-si-porta-la-propria-distro-wsl.md (correzione del 10 settembre 2026)"
```

```vincolo
testo: "La distinzione fra Setup ed Evento decide da sola molte scelte: quello che nel pomeriggio è gratis (riavviare snapserver, due secondi di silenzio) di sera è vietato."
natura: "tempo"
fonte: "CONTEXT.md (Evento); docs/adr/0005-il-file-di-progetto-e-la-verita-snapserver-e-una-proiezione.md"
```

```alternativa
nome: "Snapweb nel browser come player"
url: "https://github.com/snapcast/snapweb"
testo: "Client web di Snapcast: ogni scheda con Play attivo è un client audio."
limite: "Schede dimenticate producono audio doppio; utile al massimo come diagnostica."
fonte: "project.md §2.2"
```

```alternativa
nome: "Registrazione dal pannello web di android-ip-camera"
url: "https://github.com/DigitallyRefined/android-ip-camera"
testo: "Il pannello registra lo stream renderizzato nel browser con MediaRecorder."
limite: "Ricodifica: scatti e fotogrammi persi anche a bassa risoluzione."
fonte: "project.md §2.2; docs/adr/0004-electron-e-typescript.md"
```

```alternativa
nome: "Suoni precaricati sul telefono, comandati da un trigger"
testo: "Pagina web servita dal PC o app Android dedicata che riproduce file locali: latenza di circa 50 ms, nessun mixer, nessuna banda a riposo."
limite: "Richiede software sul telefono, contro la premessa del progetto; una pagina in Chrome con lo schermo acceso in una stanza buia non resta viva per ore come il foreground service di Snapdroid."
fonte: "docs/adr/0001-flusso-audio-continuo-per-zona.md"
```

```alternativa
nome: "go2rtc"
url: "https://github.com/AlexxIT/go2rtc"
testo: "Suggerito dal committente come componente per ricevere e ridistribuire i flussi video."
limite: "Non serve: il motore apre già una sola connessione per Telecamera e sdoppia i byte H.264 verso decoder e ffmpeg."
fonte: "project.md §4.5; docs/adr/0009-si-registra-sul-pc-sdoppiando-il-flusso.md"
```

```contributo
testo: |
  Regia mette insieme due app Android esistenti e uno snapserver non modificato in un sistema
  che regge una serata intera, e lo fa con un metodo dichiarato: ogni comportamento di Snapcast,
  dei telefoni, di WSL e di ffmpeg è stato letto nel sorgente o misurato, ed è scritto in un
  registro con la sua forza (`docs/fatti-verificati.md`, 1.264 righe). Le novità tecniche
  rispetto all'approccio del documento di progetto: un Flusso PCM continuo per Zona prodotto da
  13 mixer in un thread dedicato; la riconciliazione di Snapcast come funzione pura; una sola
  connessione per Telecamera sdoppiata fra decoder hardware e ffmpeg; un muxer MPEG-TS proprio
  che data i fotogrammi; un'astrazione (la Sede) che rende la stessa app nativa su Linux e
  virtualizzata su Windows senza un `if` nel motore.
fonte: "docs/fatti-verificati.md; docs/adr/"
evidenza: letto
```

## Architettura {#architettura}

```componente
nome: "Motore headless"
responsabilita: |
  Progetto, comandi, servitore HTTP/WebSocket, RPC verso snapserver, video, ffmpeg. Non importa
  niente di Electron: espone stato, comandi e video su WebSocket (`/regia`) e manda a ogni client
  un'istantanea completa dello stato ogni 100 ms, non delle differenze (con 12 Zone sono pochi
  kilobyte e non può desincronizzarsi). Si avvia anche senza finestra con `--rete` per la LAN.
tecnologie: ["Node.js", "TypeScript", "ws", "Zod"]
percorso: "src/engine/"
fonte: "CLAUDE.md, sezione Architettura; src/engine/index.ts; src/engine/avvia.ts"
```

```componente
nome: "Thread audio"
responsabilita: "Tutti i mixer e tutti gli scrittori TCP verso snapserver, in un worker_thread. Il confine con il thread principale porta comandi, non campioni: i Suoni li legge dalla cache `.pcm` su disco. Esiste per una misura: sul thread principale lo scrittore restava indietro di oltre mezzo secondo sotto carico."
tecnologie: ["worker_threads", "net"]
percorso: "src/engine/audio/"
fonte: "src/engine/audio/lavoratore.ts; docs/adr/0004-electron-e-typescript.md"
```

```componente
nome: "Mixer di Zona"
responsabilita: "Produce senza interruzioni, per ogni Zona, la somma di Sottofondo in loop, Effetti attivi o silenzio digitale, in blocchi da 20 ms, con il volume di Zona applicato dentro il mix e dissolvenze di 15 ms all'inizio e alla fine di ogni voce. Buffer preallocati: nessuna allocazione nel ciclo."
tecnologie: ["PCM 16 bit"]
percorso: "src/engine/audio/mixer.ts"
fonte: "src/engine/audio/mixer.ts; src/engine/dominio/progetto.ts (dissolvenzaMs)"
```

```componente
nome: "Cadenza e Scrittore"
responsabilita: "La Cadenza decide quanti blocchi scrivere contando contro l'orologio monotono, con un anticipo fisso; lo Scrittore tiene una sola socket per porta, scrive sempre multipli di 4 byte, e ha un tetto in tempo vero sull'attesa di scarico."
tecnologie: ["TCP"]
percorso: "src/engine/audio/cadenza.ts, src/engine/audio/scrittore.ts"
fonte: "src/engine/audio/cadenza.ts; docs/fatti-verificati.md, sezione «Il percorso verso la distro»"
```

```componente
nome: "Sede"
responsabilita: |
  L'unico posto che sa dove gira snapserver: `SedeWsl` su Windows (una distro WSL raggiunta con
  `wsl.exe`), `SedeLocale` su Linux (il PC stesso). Dà l'indirizzo dei Flussi, dice se serve il
  ponte (`serveIlPonte`), trova il binario e ne legge la versione, scrive file ed esegue comandi,
  e quando qualcosa manca restituisce motivo e rimedio insieme.
tecnologie: ["WSL2", "bash"]
percorso: "src/engine/snapcast/sede.ts"
fonte: "docs/adr/0011-dove-gira-snapserver-e-una-sede-non-un-if.md; src/engine/snapcast/sede.ts"
```

```componente
nome: "Supervisore di snapserver"
responsabilita: "Genera `snapserver.conf`, avvia snapserver con `setsid`, lo adotta se è già acceso e suo, verifica che risponda a `Server.GetStatus` con i Flussi del progetto, e su Linux nomina il servizio di sistema che occupa le porte. Una riconfigurazione fallita non lascia mai uscire l'eccezione: scrive nel Diario e riprova ogni otto secondi."
tecnologie: ["JSON-RPC", "systemd"]
percorso: "src/engine/snapcast/supervisore.ts"
fonte: "src/engine/snapcast/supervisore.ts; docs/adr/0011 (correzione del 18 settembre 2026)"
```

```componente
nome: "Riconciliatore"
responsabilita: "Funzione pura che confronta il progetto (voluto) con `Server.GetStatus` (osservato) e produce le azioni RPC; si richiama finché il piano non è vuoto."
tecnologie: ["TypeScript"]
percorso: "src/engine/snapcast/riconciliatore.ts"
fonte: "src/engine/snapcast/riconciliatore.ts; docs/adr/0005"
```

```componente
nome: "Generatore di configurazione"
responsabilita: "Scrive una sorgente `tcp://` per Zona (porte 4953+n) più quella dei non assegnati, con `codec=pcm`, `sampleformat=44100:16:2`, `buffer=2000`, `idle_threshold=2000`, `send_to_muted=true`, mDNS spento; host numerico, porte verificate prima dell'avvio."
tecnologie: ["snapserver.conf"]
percorso: "src/engine/snapcast/configurazione.ts"
fonte: "src/engine/snapcast/configurazione.ts; docs/fatti-verificati.md, sezione «Snapserver 0.35: configurazione»"
```

```componente
nome: "Ponte di rete"
responsabilita: "Inoltro TCP in spazio utente da `0.0.0.0` all'IP della distro sulle porte 1704, 1705 e 1780, aperto solo su Windows e solo se la porta non è già servita; non inoltra mai verso loopback."
tecnologie: ["net"]
percorso: "src/engine/rete/ponte.ts"
fonte: "docs/adr/0010-il-ponte-di-rete-fa-parte-di-regia.md"
```

```componente
nome: "Gestore delle Telecamere"
responsabilita: "Apre l'unica connessione a `/video/h264` di ogni Telecamera, la spezza in unità NAL (Annex-B), la ridistribuisce a interfacce e registratore, legge `/info.json` per batteria, segnale e torcia, gestisce Identifica e i Lampi con i comandi della torcia in fila per telefono."
tecnologie: ["HTTP", "H.264 Annex-B"]
percorso: "src/engine/telecamere/"
fonte: "src/engine/telecamere/gestore.ts, cliente.ts, annexb.ts"
```

```componente
nome: "Registratore"
responsabilita: "Un ffmpeg per Telecamera in registrazione: MPEG-TS su stdin prodotto da un muxer proprio (`MuxTs`) con PTS presi dall'orologio, audio da una pompa su socket TCP di loopback, segmenti MP4 ogni N minuti, chiusura con `stdin.end()` e mai con `kill()`."
tecnologie: ["ffmpeg", "MPEG-TS", "MP4"]
percorso: "src/engine/registrazione/"
fonte: "src/engine/registrazione/registratore.ts, ts.ts, pompa-audio.ts"
```

```componente
nome: "Interfaccia"
responsabilita: |
  Sette schermate (Produzione, Dispositivi, Zone, Suoni, Registrazioni, Impostazioni, Setup
  guidato) costruite una volta e aggiornate in posto: niente framework, perché ricostruire
  l'albero a ogni istantanea distruggerebbe le canvas delle Telecamere e i VideoDecoder dietro.
  Le derivazioni pure stanno in `viste.ts` e sono le uniche parti collaudate dell'interfaccia.
tecnologie: ["DOM", "WebCodecs", "Vite"]
percorso: "src/ui/"
fonte: "CLAUDE.md, sezione Architettura; src/ui/nucleo/dom.ts; src/ui/nucleo/viste.ts"
```

```componente
nome: "Guscio Electron"
responsabilita: "Avvia il motore e apre una finestra sul suo indirizzo, con lucchetto di istanza singola; se il motore non parte mostra l'errore e chiude invece di restare un processo senza finestra."
tecnologie: ["Electron"]
percorso: "src/shell/main.ts"
fonte: "src/shell/main.ts; docs/fatti-verificati.md, sezione «Il portabile che non si apre»"
```

```componente
nome: "Banco di prova"
responsabilita: "Script che girano dentro la Sede contro uno snapserver vero: Altoparlanti finti (snapclient con player nullo), prova degli stream che passano a playing, riconciliazione dal vero, carico che blocca il thread principale."
tecnologie: ["snapclient 0.35", "tsx"]
percorso: "banco/"
fonte: "banco/; CLAUDE.md, sezione «Il banco di prova»"
```

```flusso
nome: "Pressione di un pulsante Suono"
passi:
  - "L'Operatore preme un Suono nel riquadro di una Zona; l'interfaccia manda il comando sul WebSocket"
  - "Il thread principale lo inoltra al thread audio, senza campioni"
  - "Il mixer della Zona aggiunge una voce letta dalla cache .pcm, con dissolvenza d'apertura"
  - "Lo scrittore manda i blocchi alla sorgente tcp:// della Zona, circa 200 ms avanti all'orologio"
  - "snapserver data i blocchi quando li legge e li distribuisce agli Altoparlanti del gruppo della Zona"
  - "I telefoni suonano dopo buffer più anticipo: 2,2 s, sempre uguali"
testo: "Se nessun telefono ascolta, il Flusso non si ferma: il mixer continua a scrivere, e un Altoparlante che si riconnette riprende a metà. Se snapserver legge più lento (orologio della distro storto), il Passo del Flusso scende sotto il 100% e compare nel riquadro della Zona."
fonte: "CONTEXT.md (Flusso, Passo del Flusso); docs/adr/0007; src/engine/audio/"
```

```flusso
nome: "Identifica su un Altoparlante"
passi:
  - "Regia mette in muto con Client.SetVolume gli altri client del gruppo"
  - "Manda il segnale di identificazione nello stream del gruppo, come un Effetto"
  - "Li riaccende a segnale finito"
testo: "Il client identificato non cambia mai gruppo, quindi nessuno si risincronizza. Se qualcosa muore a metà, la passata periodica di riconciliazione riafferma i volumi dal file di progetto e un telefono rimasto muto torna a posto da solo in pochi secondi."
fonte: "docs/adr/0006-identifica-zittendo-gli-altri.md; docs/fatti-verificati.md, sezione «Identifica, registrazione e DPAPI»"
```

```flusso
nome: "Avvio del server audio"
passi:
  - "La Sede trova snapserver e ne legge la versione; sotto la 0.33 si ferma"
  - "Il generatore scrive snapserver.conf nella Sede, con le porte verificate"
  - "snapserver parte con setsid e sopravvive alla chiusura di Regia"
  - "Il supervisore chiede Server.GetStatus e controlla che il server abbia i Flussi del progetto"
  - "Su Windows si apre il ponte verso l'IP della distro; su Linux no"
  - "Il riconciliatore consolida i gruppi finché il piano non è vuoto"
testo: "Se risponde un server senza i nostri Flussi (per esempio uno snapserver.service di sistema che tiene le porte), Regia spegne il proprio, dice chi tiene le porte e come spegnerlo, e passa a caduto invece di dichiararsi acceso."
fonte: "src/engine/snapcast/supervisore.ts; docs/adr/0011"
```

```flusso
nome: "Registrazione di una Telecamera"
passi:
  - "Il REC si accende; ffmpeg nasce al primo byte che arriva, non all'accensione"
  - "MuxTs trattiene tutto fino al primo fotogramma chiave, che porta SPS e PPS"
  - "Ogni fotogramma riceve un PTS dall'orologio di Regia, riportato a zero sul primo"
  - "La pompa audio parte al primo chiave e versa /audio su una socket di loopback"
  - "ffmpeg copia il video senza ricodifica, codifica l'audio in AAC e scrive segmenti MP4"
testo: "Se il Wi-Fi cade, lo stdin si chiude in modo ordinato e il file resta leggibile; quando il telefono torna si apre un file nuovo con il REC ancora acceso. Un cambio di geometria del video chiude il segmento e ne apre un altro, perché un MP4 copiato dichiara una sola dimensione."
fonte: "docs/adr/0009, 0012, 0014; src/engine/registrazione/"
```

```modello-dati
nome: "Il file di progetto"
testo: |
  Un `progetto.json` scritto in modo atomico (file temporaneo e rinomina) a ogni modifica, con
  Zone, Altoparlanti, Telecamere, Suoni e tre gruppi di impostazioni. L'appartenenza a una Zona
  vive sul dispositivo e non come elenco nella Zona, così «appartiene a una sola Zona» è vero per
  costruzione. Gli Altoparlanti sono indicizzati sull'id del client Snapcast, stabile per
  dispositivo: è la chiave con cui un telefono riavviato ritrova la sua Zona. Lo stesso file si
  apre su Windows e su Linux; il campo `server.distro` su Linux si ignora.
schema: |
  zZona = { id, nome (≤40), colore #rrggbb, ordine, volume 0..2,
            sottofondoId | null, suoniAbilitati: elenco di id | null }
  zAltoparlante = { id (client Snapcast), nome, zonaId | null, volume, muto,
                    latenzaMs −10000..10000, vistoIl }
  zTelecamera = { id, nome, host, porta, https, utente | null,
                  passwordCifrata (DPAPI) | null, zonaId | null,
                  rotazione 0|90|180|270 = 0 }
  zSuono = { id, nome, file, colore, categoria | null, guadagno,
             durataMs | null, tastoRapido | null, ordine }
  audio = { bufferMs 2000, codec pcm, frequenza 44100, canali 2,
            portaBaseFlussi 4953, bloccoMs 20, dissolvenzaMs 15,
            anticipoMs 200, idleThresholdMs 2000 }
fonte: "src/engine/dominio/progetto.ts; src/engine/progetto/archivio.ts"
```

```infrastruttura
testo: |
  Applicazione desktop, nessun server in rete. Su Windows: un portabile e un installer NSIS
  (111 MB l'uno nella prima build) con guscio, motore, interfaccia e ffmpeg; snapserver sta in una
  distro WSL2 scelta nelle Impostazioni. Su Linux: AppImage e tar.gz, costruiti su Linux perché
  `vendor/ffmpeg` contiene il binario della piattaforma che costruisce; snapserver 0.35 va
  installato a parte. Il `.deb` è escluso dai bersagli apposta (non dichiarerebbe la dipendenza
  giusta), ma il committente ne ha costruito uno a parte, ed è quello che ha retto la prova sul
  desktop Ubuntu. Tutto sulla LAN locale: porte 1704/1705/1780 per Snapcast, 4953+n per i
  Flussi, 4444 sui telefoni, 7333 per l'interfaccia.
servizi: ["snapserver 0.35 (nella Sede)", "WSL2 (solo Windows)", "LAN Wi-Fi dedicata"]
fonte: "electron-builder.yml; docs/fatti-verificati.md, sezioni «Il primo pacchetto» e «Il pacchetto Linux»"
```

```dispositivo
nome: "Telefoni Android come Altoparlanti"
ruolo: "Con Snapdroid, collegati via jack a una cassa amplificata: riproducono il Flusso della loro Zona. Appartengono a una sola Zona; un telefono può essere insieme Altoparlante e Telecamera. Uno o più per stanza: il documento prevede 3–8 stanze, Regia ammette fino a 12 Zone."
fonte: "CONTEXT.md (Altoparlante, Telefono); project.md §2.1, §3.1"
```

```dispositivo
nome: "Telefoni Android come Telecamere"
ruolo: "Con android-ip-camera: H.264 Annex-B su `/video/h264` (un IDR al secondo, nessun B-frame), audio mono 44,1 kHz su `/audio`, stato su `/info.json`, torcia per Identifica e per i Lampi. Fino a 6 per i criteri di accettazione; nelle prove, uno o due."
fonte: "docs/fatti-verificati.md, sezione «android-ip-camera»; project.md §8"
```

```dispositivo
nome: "Pixel 10"
ruolo: "Il telefono di sviluppo: ha suonato il primo Flusso di Regia e ha fatto da Telecamera nella prima serata con un telefono vero (9 settembre 2026). Espone cinque obiettivi, identificati da coppie come 0:2."
quantita: 1
fonte: "docs/fatti-verificati.md, sezioni «Misurato su un Pixel 10 vero» e «Le misure che restano al telefono vero»"
```

```dispositivo
nome: "PC di regia"
ruolo: "Esegue Regia e, nella Sede, snapserver. Sviluppo su un PC Windows con WSL2; le prove di settembre sulla macchina del committente, una Ubuntu 26.04 con sessione GNOME."
quantita: 1
fonte: "docs/fatti-verificati.md, sezione «Su una Ubuntu vera, 18 settembre 2026»"
```

```dispositivo
nome: "Router Wi-Fi dedicato"
ruolo: "Rete locale dell'evento, con il PC collegato via cavo. Nella prova del 18 settembre usava la stessa sottorete del Wi-Fi di casa, e il kernel sceglieva una rotta sola per entrambe."
quantita: 1
fonte: "docs/fatti-verificati.md, sezione «I Suoni che non trovano ffmpeg sul PC Linux»"
```

```integrazione
nome: "Snapcast (snapserver 0.35)"
uso: |
  Distribuisce l'audio sincronizzato agli Altoparlanti. Regia lo alimenta con una sorgente
  `tcp://` per Zona e lo controlla in JSON-RPC sulla 1705. Non viene modificato. Se non risponde,
  le Zone restano «Flusso in collegamento» e il supervisore riprova; se risponde un server che non
  ha i Flussi del progetto, non viene adottato.
url: "https://github.com/snapcast/snapcast"
fonte: "src/engine/snapcast/; docs/fatti-verificati.md"
```

```integrazione
nome: "Snapdroid"
uso: "Client Snapcast sui telefoni Altoparlante. Apre prima la porta di controllo 1705 e cinque secondi dopo la 1704 (misurato), quindi la sezione di controllo TCP va tenuta accesa. Con FLAC su Android recente non suona e non dà errori: si usa PCM."
url: "https://github.com/snapcast/snapdroid"
fonte: "docs/fatti-verificati.md, misura 3; project.md §2.2"
```

```integrazione
nome: "android-ip-camera"
uso: "App delle Telecamere. Regia usa `/video/h264`, `/audio`, `/info.json`, `/control/start` e i comandi `?torch=`; letta nel sorgente (v0.12.0, v0.13.1, v0.14.0) per scoprire comportamenti non documentati, come la torcia persistente fra i riavvii."
url: "https://github.com/DigitallyRefined/android-ip-camera"
fonte: "src/engine/telecamere/cliente.ts; docs/fatti-verificati.md"
```

```integrazione
nome: "ffmpeg (build LGPL in bundle)"
uso: "Decodifica dei Suoni in PCM con cache su disco e registrazione delle Telecamere. Si usa il binario in bundle e non quello del PATH, perché sulla macchina di sviluppo il PATH conteneva uno shim Chocolatey che, ucciso, lasciava orfano il vero ffmpeg."
url: "https://github.com/BtbN/FFmpeg-Builds"
fonte: "strumenti/prendi-ffmpeg.ts; src/engine/media/ffmpeg.ts; docs/adr/0009"
```

```integrazione
nome: "WSL2"
uso: "La Sede su Windows: snapserver gira in una distro raggiunta con `wsl.exe`. In NAT, la configurazione di fabbrica, le porte si vedono solo da 127.0.0.1, da cui il ponte di Regia. Se WSL manca, il Setup lo dice con il rimedio giusto (installazione e riavvio, oppure solo un'altra distro)."
url: "https://learn.microsoft.com/windows/wsl/"
fonte: "docs/adr/0010, 0011; src/engine/snapcast/sede.ts"
```

```sicurezza
testo: |
  Ambiente chiuso e «sicurezza minima» per contratto, ma con tre scelte esplicite: il motore
  ascolta solo su loopback e si apre alla LAN solo con `--rete` (per non esporre il controllo
  dell'audio di tutta la casa al Wi-Fi degli ospiti); le password delle Telecamere sono cifrate
  con DPAPI e non entrano mai nel file esportato; nessuna interfaccia contatta direttamente un
  telefono. La finestra Electron gira con `sandbox: true`, per cui i file scelti dall'utente
  viaggiano come byte su HTTP e non come percorsi.
fonte: "src/engine/avvia.ts; src/engine/dominio/progetto.ts; src/engine/sicurezza/dpapi.ts; CLAUDE.md"
```

## Metodo {#metodo}

```algoritmo
nome: "Cadenza di scrittura senza deriva"
testo: |
  Decide quanti blocchi da 20 ms scrivere a ogni risveglio. Non usa `setInterval`, che garantisce
  «almeno» e accumula errore: conta sempre contro l'orologio assoluto quanti blocchi sarebbero
  dovuti uscire dall'avvio, meno quelli già scritti. Tiene separati due conti: quanto Flusso il
  tempo reale ha consumato (la differenza è ritardo) e quanto ne vogliamo avere davanti (la
  differenza è lavoro, non ritardo). Oltre un tetto di recupero rinuncia: finge di aver scritto i
  blocchi saltati ma non fa avanzare il mixer, quindi il Flusso non ha buchi, è indietro. Il
  ritardo si espone come ritmo (ms al secondo su 30 s), non come totale. Su Windows i timer
  hanno risoluzione 15,6 ms: ci si sveglia ogni mezzo anticipo e si scrivono più blocchi.
pseudocodice: |
  trascorso   = adesso - avvio
  perOrologio = floor(trascorso / blocco) + 1
  conAnticipo = floor((trascorso + anticipo) / blocco) + 1
  ritardo = perOrologio - scritti
  se ritardo > recuperoMassimo / blocco:
      saltati = ritardo - recuperoMassimo / blocco
      registra ritardo saltati * blocco      # passo perso, non audio perso
      scritti += saltati                     # il mixer non avanza
  blocchi = max(0, conAnticipo - scritti)
  scritti += blocchi
  restituisci blocchi
complessita: "O(1) per risveglio"
fonte: "src/engine/audio/cadenza.ts"
```

```algoritmo
nome: "Riconciliazione progetto → Snapcast"
testo: |
  Funzione pura: riceve il progetto e lo stato osservato e restituisce un piano di azioni RPC.
  Il problema è meno banale di quanto sembri perché in Snapcast non si possono creare gruppi:
  ogni client che si connette ne riceve uno con un UUID scelto dal server, il gruppo rimasto vuoto
  sparisce, e togliere un client da un gruppo gliene crea uno nuovo con un id che si scopre solo
  dopo. Quindi non si assegna un gruppo a una Zona, si adotta un gruppo che c'è già, e si
  richiama finché il piano è vuoto. Chi provoca un cambiamento non riceve la notifica di quel
  cambiamento: si rilegge lo stato, non si aspetta l'eco. Un client scollegato si sistema lo
  stesso, così torna già al posto giusto.
complessita: "Lineare nel numero di client e gruppi; più passate solo quando nascono gruppi nuovi"
fonte: "src/engine/snapcast/riconciliatore.ts; docs/fatti-verificati.md, sezione «Verificato contro una 0.35 vera»"
```

```algoritmo
nome: "Spezzatore Annex-B"
testo: "Taglia il flusso H.264 in unità NAL cercando i codici di avvio. Il codice successivo va cercato a partire dal terzo byte, non dal secondo: un codice lungo 00 00 00 01 contiene un codice corto 00 00 01 dal suo secondo byte, e cercando da 1 ogni NAL veniva tagliata dopo un byte e il decoder non partiva mai. La stringa del codec per WebCodecs (avc1.PPCCLL) si ricava dai tre byte dopo l'intestazione della NAL di tipo 7 (SPS)."
complessita: "O(n) sui byte"
fonte: "src/engine/telecamere/annexb.ts; docs/fatti-verificati.md, sezione «Il percorso verso la distro»"
```

```meccanica
nome: "Tredici Flussi per dodici Zone"
testo: "Oltre a un Flusso per Zona ne esiste uno per gli Altoparlanti non assegnati, e ha bisogno di un mixer vivo come gli altri: senza scritture la lettura di snapserver resta pendente e, quando Identifica finalmente ci scrive, si completa con un riferimento temporale vecchio di minuti e risincronizza tutti i telefoni non ancora assegnati. Il silenzio dei non assegnati è silenzio prodotto."
fonte: "docs/adr/0005 (correzioni); CLAUDE.md"
```

```meccanica
nome: "Lampi e torcia fissa"
testo: |
  Sulla cella di ogni Telecamera ci sono tre Lampi («flash» 300 ms, «1 sec», «5 sec») e una torcia
  fissa. L'ultimo premuto decide quando la luce si spegne. I comandi vanno in fila per telefono
  (chiave host:porta), perché due richieste in volo possono arrivare nell'ordine sbagliato e un
  «off» che scavalca l'«on» lascerebbe la torcia accesa. Regia è la sola ad accendere la torcia:
  una torcia che il telefono dice accesa senza un Lampo in corso viene spenta al giro successivo di
  `/info.json`, perché la preferenza è persistente e sopravvive a una Regia uccisa.
fonte: "CONTEXT.md (Lampo); docs/fatti-verificati.md, sezione «La torcia e i Lampi»"
```

```meccanica
nome: "Passo del Flusso"
testo: "Invece di un contatore di «ms persi», che prometteva all'Operatore audio mancante che non c'era, l'interfaccia mostra quanto il Flusso di una Zona sta al passo col tempo reale, e solo quando scende sotto soglia («Flusso al 97%»)."
fonte: "CONTEXT.md (Passo del Flusso); docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»"
```

```meccanica
nome: "Rotazione dichiarata"
testo: "L'Operatore dichiara con un clic per quarto di giro come è montata ogni Telecamera. Regia gira il disegno sulla canvas (il VideoDecoder non se ne accorge, quindi niente nero) e scrive nel file MP4 la matrice di visualizzazione; al telefono non manda niente. Una registrazione in corso tiene la rotazione con cui è partita."
fonte: "docs/adr/0014-la-rotazione-la-dichiara-l-operatore-e-la-applica-regia.md"
```

```formula
nome: "Latenza dal pulsante al suono"
latex: "L = B + A"
testo: "B è il `buffer` di snapserver (2000 ms), A l'anticipo di scrittura (200 ms): snapserver data i blocchi quando li legge, quindi l'audio fermo in coda nella socket ritarda il proprio timestamp. L = 2,2 s, ed è il valore che `latenzaAttesaMs()` mostra nella barra di stato."
fonte: "docs/adr/0007 (correzioni); docs/fatti-verificati.md"
```

```formula
nome: "Banda audio a riposo"
latex: "R = n \\cdot f_s \\cdot b \\cdot c = 8 \\cdot 44100 \\cdot 16 \\cdot 2 \\,\\text{bit/s} \\approx 11{,}3\\,\\text{Mbit/s}"
testo: "n Altoparlanti, frequenza di campionamento f_s, bit per campione b, canali c. Il Flusso è continuo, quindi la banda si paga anche a casa vuota; Opus (circa dieci volte meno) e mono (metà) restano da provare con Snapdroid."
fonte: "docs/adr/0007-formato-audio-pcm-stereo-buffer-2000.md"
```

```codice
titolo: "Il cuore della Cadenza: ritardo e anticipo contati separatamente"
linguaggio: "typescript"
file: "src/engine/audio/cadenza.ts"
codice: |
  dovuti(): EsitoCadenza {
    if (this.avviataA === null) throw new Error('cadenza non avviata')

    const trascorso = this.adesso() - this.avviataA
    const perOrologio = Math.floor(trascorso / this.bloccoMs) + 1
    const conAnticipo = Math.floor((trascorso + this.anticipoMs) / this.bloccoMs) + 1

    let ritardoMs = 0
    const ritardo = perOrologio - this.scritti
    const massimo = Math.max(1, Math.floor(this.recuperoMassimoMs / this.bloccoMs))
    if (ritardo > massimo) {
      const saltati = ritardo - massimo
      ritardoMs = saltati * this.bloccoMs
      this.ritardoTotaleMs += ritardoMs
      this.riallineamenti++
      this.recenti.push({ quando: this.adesso(), ms: ritardoMs })
      // Si finge di aver scritto anche i saltati: il mixer non avanza sopra
      // di loro. Il Flusso non ha buchi, e indietro.
      this.scritti += saltati
    }

    const blocchi = Math.max(0, conAnticipo - this.scritti)
    this.scritti += blocchi
    return { blocchi, ritardoMs }
  }
testo: "Venti righe che decidono se dopo sei ore il Flusso è ancora in pari. Confondere i due conti farebbe scattare un riallineamento sul riempimento iniziale dell'anticipo, cioè a ogni avvio. I commenti originali sono accorciati."
permalink: "https://github.com/cristoni/regia/blob/ade42b63c129ca27f68cc1953a8a49399114493d/src/engine/audio/cadenza.ts#L96-L135"
fonte: "src/engine/audio/cadenza.ts"
```

## Decisioni {#decisioni}

```decisione
id: "flusso-continuo-per-zona"
titolo: "Ogni Zona ha un Flusso audio continuo prodotto da un mixer in Regia"
contesto: "Un flusso Snapcast alimentato solo quando serve passa idle→playing a ogni suono, e i client perdono la sincronia e smettono di suonare (verificato dal committente)."
scelta: "Regia scrive PCM ininterrottamente per ogni Zona: Sottofondo, Effetti o silenzio digitale. La sorgente non si chiude mai durante l'Evento."
alternative: ["Far partire un file quando serve", "Suoni precaricati sui telefoni con un trigger (latenza ~50 ms)"]
motivo: "Snapcast non tollera il flusso intermittente; i suoni sul telefono richiedono software proprio sul campo, contro la premessa del progetto."
conseguenze: "Genera il componente più grosso del progetto, un motore di mixaggio in tempo reale, e una banda audio pagata anche a casa vuota; la latenza ha come pavimento il buffer."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0001-flusso-audio-continuo-per-zona.md"
```

```decisione
id: "niente-snapserver-nativo-windows"
titolo: "Il server audio non si compila nativo per Windows"
contesto: "Il documento chiedeva di valutare per prima la compilazione nativa di snapserver con vcpkg."
scelta: "Opzione chiusa: su Windows snapserver gira in WSL2. mDNS considerato non disponibile."
alternative: ["Port di snapserver a Windows con vcpkg", "Docker Desktop"]
motivo: "BUILD_SERVER è definito solo `if(NOT WIN32)` e la CI upstream compila su Windows solo il client: sarebbe un port da mantenere a ogni aggiornamento."
conseguenze: "Da qui nascono WSL, il ponte di rete e metà della complessità di rete di Regia; la stessa riga di CMake rende poi possibile la versione Linux nativa."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0002-il-server-audio-non-gira-nativo-su-windows.md"
```

```decisione
id: "distro-wsl-propria"
titolo: "Su Windows il server audio sta in una distro WSL2 che Regia si porta dietro"
contesto: "Serve snapserver su Windows senza internet e senza dipendere dalle distro dell'utente; l'apt di Ubuntu 24.04 dà la 0.27, con un formato di configurazione diverso."
scelta: "Un rootfs Debian minimale con il .deb ufficiale di snapserver 0.35, registrato con `wsl --import Regia-Snapserver`."
alternative: ["apt install snapserver in una distro esistente", "Server Snapcast reimplementato dentro Regia"]
motivo: "Versione bloccata e identica ovunque, nessun contatto con le altre distro, disinstallazione pulita. Il server dentro Regia avrebbe dato un solo .exe ma dipeso da Snapdroid, una scatola nera che si aggiorna da sola."
conseguenze: "Il criterio §8.1 diventa irraggiungibile su Windows. Questa distro non è ancora nel pacchetto: oggi la distro si sceglie nelle Impostazioni, e su Linux l'ADR non si applica."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0003-regia-si-porta-la-propria-distro-wsl.md"
```

```decisione
id: "electron-typescript-headless"
titolo: "Electron e TypeScript, con un motore headless servito via WebSocket"
contesto: "Il timore era che JavaScript non reggesse il video; ma la registrazione «inguardabile» dei test era la ricodifica del pannello web, che nessuna architettura considerata usa."
scelta: "Electron e TypeScript; il motore non importa Electron e serve l'interfaccia su HTTP/WebSocket, con un'istantanea completa dello stato ogni 100 ms."
alternative: ["Rust", ".NET", "Tauri", "IPC fra main e renderer di Electron"]
motivo: "Il mixer sono ~2 MB/s di somme a 16 bit, alla portata di tutti e tre; il rischio sta nell'integrazione, dove conta la familiarità con lo stack. .NET avrebbe richiesto Media Foundation al posto di WebCodecs. Headless rende il collaudo uno script e il tablet un secondo client identico."
conseguenze: "Il mixer va tenuto fuori dal thread che ridisegna le anteprime; l'interfaccia è un browser dedicato, e Regia funziona anche senza finestra."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0004-electron-e-typescript.md; src/engine/avvia.ts"
```

```decisione
id: "progetto-verita-snapserver-proiezione"
titolo: "Il file di progetto è la verità, Snapcast è una proiezione"
contesto: "Snapserver ricorda gruppi, nomi e volumi in un suo file di stato; i criteri chiedono che un telefono riavviato torni da solo nella sua Zona e che riaprendo l'app tutto si ricolleghi."
scelta: "Le associazioni client→Zona vivono in progetto.json; un riconciliatore puro ri-spinge lo stato voluto a ogni connessione, aggiornamento e riavvio. Gli stream nascono da una configurazione generata: cambiare le Zone riavvia snapserver, solo durante il Setup."
alternative: ["Pool fisso di 12 stream mai toccati", "Stream.AddStream a runtime", "Un gruppo per client"]
motivo: "Gli stream portano il nome vero della Zona, che chi prepara i telefoni vede in Snapdroid; Stream.AddStream è già stato rimosso una volta (CVE-2023-36177); un gruppo per Zona garantisce la sincronia fra casse della stessa stanza per costruzione."
conseguenze: "Bisogna consolidare gruppi che nascono da soli con UUID imprevedibili e richiamare finché il piano è vuoto."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0005-il-file-di-progetto-e-la-verita-snapserver-e-una-proiezione.md"
```

```decisione
id: "identifica-zittendo"
titolo: "Identifica zittisce gli altri invece di spostare il client"
contesto: "Il documento suggeriva di spostare il client su uno stream «identifica» per due secondi; cambiare stream vuol dire risincronizzarsi, cioè proprio il guasto dei test."
scelta: "Il client non si muove mai: si mettono in muto gli altri del gruppo, si suona nello stream del gruppo, si riaccendono. Una sola Identifica alla volta."
alternative: ["Stream di identificazione dedicato", "Un gruppo per ogni client non assegnato"]
motivo: "Nessun cambio di stream e latenza pari a quella di un Effetto. Richiede `send_to_muted = true`, altrimenti i client muti uscirebbero dal flusso."
conseguenze: "A inizio Setup un'Identifica tocca il volume di tutti i non assegnati (circa 140 chiamate RPC per dieci identificazioni); la protezione è la passata periodica che riafferma i volumi dal progetto."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0006-identifica-zittendo-gli-altri.md"
```

```decisione
id: "pcm-stereo-buffer-2000"
titolo: "PCM stereo 44,1 kHz e buffer di 2000 ms"
contesto: "FLAC su Snapdroid e Android recente non suona; il buffer è anche ciò che assorbe le esitazioni del Wi-Fi."
scelta: "`sampleformat=44100:16:2`, `codec=pcm`, `buffer=2000`, `idle_threshold=2000`, scritture sempre multiple di 4 byte. Codec, formato e buffer restano impostazioni."
alternative: ["buffer 1000 ms", "Opus", "Mono"]
motivo: "È la combinazione già verificata sul campo; si sceglie l'affidabilità di sei ore sopra la latenza. Opus e mono vanno misurati con i telefoni, non adottati per fede."
conseguenze: "Il criterio di latenza da 1,5 s va riscritto; 11,3 Mbit/s di audio continuo con 8 Altoparlanti."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0007-formato-audio-pcm-stereo-buffer-2000.md"
```

```decisione
id: "banco-di-dispositivi-finti"
titolo: "Il banco di prova è fatto di dispositivi finti"
contesto: "Un telefono in sviluppo, due per le prove, contro i sei chiesti dai criteri di accettazione."
scelta: "Altoparlanti finti (snapclient con player nullo e hostID diversi) e Telecamere finte (un servizio che serve un file H.264 in loop e un /info.json plausibile); il motore si pilota da script."
alternative: ["Collaudo solo con telefoni veri"]
motivo: "Le 50 pressioni consecutive del criterio §8.3 sono uno script, non un dito."
conseguenze: "Gli snapclient per Windows non si sincronizzano con un server Linux, quindi i finti girano dentro la Sede. Restano al telefono vero: Opus, mono, latenza reale, risparmio energetico."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0008-il-banco-di-prova-e-fatto-di-dispositivi-finti.md"
```

```decisione
id: "registrare-sul-pc-sdoppiando"
titolo: "Si registra sul PC, sdoppiando la connessione già aperta"
contesto: "Il documento voleva una connessione per Telecamera per l'anteprima e accettava una seconda per la registrazione."
scelta: "Una sola connessione a `/video/h264` per Telecamera; gli stessi byte vanno ai decoder delle interfacce e allo stdin di ffmpeg con `-c copy`. ffmpeg non contatta mai il telefono."
alternative: ["Registrazione nativa del telefono (/record/start)", "Seconda connessione di ffmpeg al telefono"]
motivo: "Con lo sdoppiamento la registrazione costa quasi nulla; il vantaggio del telefono (continuità durante una caduta di rete) non vale gigabyte da scaricare da sei telefoni a fine serata."
conseguenze: "Una caduta del Wi-Fi lascia un buco nel girato; il file si chiude pulito e la registrazione riprende su un file nuovo."
data: "2026-09-08"
stato: "attiva"
fonte: "docs/adr/0009-si-registra-sul-pc-sdoppiando-il-flusso.md"
```

```decisione
id: "thread-audio"
titolo: "Mixer e scrittori in un worker_thread"
contesto: "Con quattro scrittori, otto client e il server sulla stessa macchina, lo scrittore sul thread principale restava ogni tanto indietro di oltre mezzo secondo e rinunciava a un pezzo di Flusso."
scelta: "Tutti i mixer e gli scrittori TCP in un thread audio dedicato; il confine trasporta comandi, i campioni il thread audio li legge dalla cache su disco. Il worker non viene mai staccato con unref()."
alternative: ["Mixer sul thread principale", "Processo audio separato"]
motivo: "Misurato: bloccando il thread principale per 28,4 s su 40, i Flussi hanno perso 0 ms."
conseguenze: "Un Sottofondo da 31 MB non viene né copiato né duplicato; con unref() l'avvio si blocca per sempre, regola scritta in CLAUDE.md."
data: "2026-09-09"
stato: "attiva"
fonte: "docs/adr/0004 (Conseguenze); docs/fatti-verificati.md, sezione «Il percorso audio, misurato da capo a fondo»; commit 8aaa36c"
```

```decisione
id: "ponte-di-rete"
titolo: "Il ponte di rete fa parte di Regia, e alla distro si parla per indirizzo"
contesto: "In NAT, la configurazione di fabbrica di Windows, WSL espone le porte solo su 127.0.0.1: il telefono non vede snapserver. Il `mirrored` della macchina di sviluppo si è rotto da solo dopo un aggiornamento di Windows."
scelta: "Regia apre da sé un inoltro TCP in spazio utente da 0.0.0.0 all'IP della distro, solo se la porta è libera; tutto ciò che va al server audio va all'IP della distro, mai a 127.0.0.1."
alternative: ["Pretendere networkingMode=mirrored", "netsh portproxy chiesto nel Setup", "Telefoni direttamente all'IP della distro"]
motivo: "mirrored non è il default e può sparire con un aggiornamento; portproxy vuole l'amministratore; l'IP NAT della distro non è raggiungibile dalla LAN e cambia a ogni riavvio."
conseguenze: "Snapserver vede i telefoni all'indirizzo del PC, quindi l'interfaccia scrive «via ponte» invece di un indirizzo falso."
data: "2026-09-09"
stato: "attiva"
fonte: "docs/adr/0010-il-ponte-di-rete-fa-parte-di-regia.md"
```

```decisione
id: "sede"
titolo: "Dove gira snapserver è una Sede, non un if"
contesto: "Su Linux snapserver gira sulla macchina stessa come l'utente di login; portare Regia su Linux voleva dire decidere dove mettere quella differenza."
scelta: "Un'interfaccia Sede in un solo file, con SedeWsl e SedeLocale scelte da sedeDi() in base alla piattaforma; il supervisore non contiene più nessun process.platform né wsl.exe. Due membri separati: indirizzoFlussi() e serveIlPonte."
alternative: ["Due rami if nel supervisore", "Un secondo eseguibile per Linux", "Un container anche su Linux"]
motivo: "Con i rami in linea il test «il server non può partire» avrebbe avviato un server vero su un Linux con snapserver installato; con la Sede iniettabile dice ciò che vuole dire. Tenere uniti indirizzo e bisogno del ponte avrebbe fatto scrivere nel Diario «i telefoni potrebbero non vedere il server audio» su un sistema funzionante."
conseguenze: "datadir e cartella di lavoro vengono dalla Sede (XDG_RUNTIME_DIR su Linux); cancello di versione sotto la 0.33; un server già acceso si adotta solo se ha i Flussi del progetto; il formato di progetto resta uno solo per le due piattaforme."
data: "2026-09-10"
stato: "attiva"
fonte: "docs/adr/0011-dove-gira-snapserver-e-una-sede-non-un-if.md; commit a052ef0"
```

```decisione
id: "server-estraneo"
titolo: "La prova che il server è nostro sono i Flussi del progetto"
contesto: "Sulla Ubuntu del committente uno snapserver.service di sistema teneva le porte: il nostro snapserver partiva lo stesso, sordo, e Regia si dichiarava accesa sul server di sistema, con «Stream not found» 98 volte in 7 minuti."
scelta: "A ogni collegamento collegaEVerifica() controlla che il server abbia i Flussi del progetto, prima di toccare qualunque stato, e fallisce con un errore con nome (ServerEstraneo). Se dopo l'avvio risponde un altro, il nostro si spegne e il messaggio nomina il servizio e il comando per fermarlo."
alternative: ["pgrep sul processo", "Una risposta qualsiasi a Server.GetStatus", "Log senza errori"]
motivo: "Il processo esiste e il server risponde anche quando il server sbagliato tiene le porte."
conseguenze: "Avvio rifiutato in 1,8 s con un messaggio che dice chi tiene le porte; il client RPC ora segue la porta di controllo delle impostazioni."
data: "2026-09-18"
stato: "attiva"
fonte: "docs/adr/0011 (correzione del 18 settembre 2026); docs/fatti-verificati.md, sezione «Su una Ubuntu vera»"
```

```decisione
id: "pts-di-regia"
titolo: "I tempi del video registrato li mette Regia, con un muxer MPEG-TS proprio"
contesto: "Con due ingressi (video H.264 grezzo datato dall'orologio, audio datato dai campioni) il muxer di ffmpeg ordinava per DTS, affamava il video e produceva una diapositiva a ~3,9 fps; nessuna opzione di interleave colmava un divario di un epoch."
scelta: "MuxTs dà a ogni fotogramma un PTS preso dall'orologio al momento dell'emissione, riportato a zero sul primo, e trattiene tutto fino al primo fotogramma chiave; un solo ffmpeg legge quel TS più l'audio."
alternative: ["-max_interleave_delta 0", "-thread_queue_size 4096", "wallclock su tutti e due gli ingressi", "Catena di due ffmpeg"]
motivo: "Misurato: mediana fra fotogrammi 42–46 ms contro 327 ms, audio in ogni segmento, zero avvisi."
conseguenze: "Assume una slice per fotogramma, come già il conteggio degli fps; lo zero dell'audio si sposta sul primo chiave."
data: "2026-09-11"
stato: "attiva"
fonte: "docs/fatti-verificati.md, sezione «La linea temporale del video registrato»; src/engine/registrazione/ts.ts; commit 0dd43f1, be0595c"
```

```decisione
id: "risoluzione-fissa-al-rec"
titolo: "Regia fissa la risoluzione della Telecamera durante la registrazione"
contesto: "Con streamRes adattivo il telefono cambia geometria a metà stream; un MP4 copiato dichiara una sola dimensione e i lettori rigidi (Windows Media Player, Foto) si bloccano: il file «un solo frame» del committente."
scelta: "All'accensione del REC Regia mandava ?resolution=1280x720 al telefono (poi esteso a più momenti e a una geometria scelta in base al sensore), con il taglio-segmento come rete di sicurezza."
alternative: ["Campo risoluzione nel progetto", "Solo taglio-segmento", "Ri-ancorare lo zero dell'audio"]
motivo: "Un valore concreto toglie l'adattività; misurato: una sola geometria per tutta la ripresa."
conseguenze: "Regia riscriveva la preferenza dell'Operatore a ogni apertura del flusso."
data: "2026-09-13"
stato: "sostituita"
sostituita-da: "risoluzione-dell-operatore"
fonte: "docs/adr/0012-regia-fissa-la-risoluzione-durante-la-registrazione.md; commit 8a27f88"
```

```decisione
id: "orientamento-dal-video"
titolo: "L'orientamento di una Telecamera si legge dal video"
contesto: "Una Telecamera girata durante l'Evento cambia forma alla cella e geometria alla registrazione; /info.json non dice il verso del video."
scelta: "Leggere la geometria dell'SPS di ogni fotogramma chiave e segnalare un cambio di orientamento nel Diario e sulla cella per un minuto."
alternative: ["Confrontare la geometria invece dell'orientamento", "Avviso persistente", "Chiedere un campo all'upstream"]
motivo: "Nella modalità byte-buffer dell'app, un telefono in piedi dichiara 720x1280."
conseguenze: "Sul telefono della casa (modalità surface) l'app impagina l'immagine verticale dentro un fotogramma orizzontale fisso: la rilevazione non può scattare, e Regia scriveva «orizzontale» sotto un'anteprima verticale."
data: "2026-09-19"
stato: "sostituita"
sostituita-da: "rotazione-dichiarata"
fonte: "docs/adr/0013-l-orientamento-di-una-telecamera-si-legge-dal-video.md"
```

```decisione
id: "rotazione-dichiarata"
titolo: "La rotazione la dichiara l'Operatore e la applica Regia"
contesto: "L'orientamento non esce dal telefono in nessuna forma; ma chi monta i telefoni sa come li ha messi, e restano lì tutta la sera."
scelta: "Un campo rotazione (0/90/180/270 orari) nel progetto; Regia gira la canvas dell'anteprima e scrive la matrice di visualizzazione nell'MP4 con -display_rotation, senza ricodificare e senza mandare niente al telefono. ffmpeg nasce al primo byte invece che all'accensione del REC."
alternative: ["Mandare ?rotate= al telefono", "Ricodificare con transpose", "Rotazione CSS della canvas", "Rotazione per Zona"]
motivo: "Ruotare alla sorgente non cambia la geometria in modalità surface e sulle app precedenti alla 0.13.1 non tocca lo stream; ricodificare costa CPU e qualità; la rotazione CSS non cambia la scatola della cella."
conseguenze: "Il campo ha un default, quindi non alza la versione del progetto; una registrazione in corso tiene la rotazione con cui è partita; i lettori rigidi vanno verificati."
data: "2026-09-26"
stato: "attiva"
fonte: "docs/adr/0014-la-rotazione-la-dichiara-l-operatore-e-la-applica-regia.md; commit 928c4a0"
```

```decisione
id: "risoluzione-dell-operatore"
titolo: "La risoluzione torna dell'Operatore"
contesto: "Una geometria calcolata per tutti non va bene per tutti: telefoni con obiettivi diversi e stanze con reti diverse; l'Operatore la cambiava nell'app e Regia la rimetteva com'era."
scelta: "Regia non manda più ?resolution= in nessun momento; la risoluzione si sceglie telefono per telefono nell'app. Se è adattiva, all'accensione del REC il Diario avverte che ogni cambio di geometria aprirà un file nuovo."
alternative: ["Mantenere la risoluzione imposta da Regia"]
motivo: "Richiesta di chi usa Regia."
conseguenze: "Con una risoluzione adattiva il taglio-segmento torna a essere la regola: una ripresa in più file, nessuno bloccato nei lettori rigidi."
data: "2026-10-31"
stato: "attiva"
fonte: "docs/adr/0012 (correzione del 31 ottobre 2026); commit 1f41ea0"
```

```decisione
id: "mdns-spento"
titolo: "mDNS spento anche dove ci sarebbe"
contesto: "Su Linux snapserver pubblicherebbe il servizio via avahi; su Windows no."
scelta: "`mdns_enabled = false` su entrambe le piattaforme: l'indirizzo del server si scrive a mano in Snapdroid, e il Setup lo mostra per ogni interfaccia di rete."
alternative: ["mDNS acceso su Linux"]
motivo: "Una procedura imparata su un PC Linux non deve cambiare davanti al PC Windows con i visitatori dentro; e mdns_enabled pretende un avahi-daemon che Regia non installa né verifica."
conseguenze: "Il QR con l'indirizzo resta previsto per la Fase 2."
data: "2026-09-10"
stato: "attiva"
fonte: "docs/adr/0002 (correzione del 10 settembre 2026)"
```

```decisione
id: "interfaccia-senza-framework"
titolo: "Un'interfaccia senza framework, aggiornata in posto"
contesto: "L'istantanea di stato arriva dieci volte al secondo."
scelta: "Le schermate si costruiscono una volta e si aggiornano in posto; un helper (Elenco) tiene allineate le liste per chiave; le derivazioni pure stanno in viste.ts."
alternative: ["Un framework a componenti che ricostruisce l'albero"]
motivo: "Ricostruire l'albero distruggerebbe le canvas delle Telecamere e i VideoDecoder: un secondo di nero per cella, dieci volte al secondo."
conseguenze: "Il codice che tocca il DOM è sottile apposta; si collaudano solo le derivazioni."
data: "2026-09-08"
stato: "attiva"
fonte: "CLAUDE.md, sezione Architettura; src/ui/nucleo/dom.ts"
```

## Analisi {#analisi}

```misura
metrica: "Flusso perso con il thread principale bloccato"
valore: 0
unita: "ms"
evidenza: misurato
metodo: "Thread principale bloccato per 28,4 s su 40, con blocchi singoli fino a 119 ms, quattro Flussi attivi verso uno snapserver vero; rifatta dopo le modifiche allo Scrittore (28,1 s bloccati, 0 ms, 0 cadute)."
ambiente: "PC Windows di sviluppo, snapserver 0.35 in una distro WSL2"
data: "2026-09-09"
campione: "40 s, 4 Flussi"
riproduci: "npm run banco:carico -- 40"
fonte: "docs/fatti-verificati.md, sezioni «Il percorso audio» e «Identifica, registrazione e DPAPI»; banco/carico-dal-vero.ts"
```

```misura
metrica: "Sincronia fra Altoparlanti finti (scarto massimo)"
valore: 14
unita: "µs"
evidenza: misurato
metodo: "Quattro snapclient Linux nella stessa distro dello snapserver, diff to server riportato dai client: fra 7 e 14 µs."
ambiente: "Distro WSL2 Ubuntu, snapserver e snapclient 0.35"
data: "2026-09-08"
campione: "4 client"
fonte: "docs/fatti-verificati.md, sezione «Il banco di prova»"
```

```misura
metrica: "Scarto d'orologio del snapclient.exe per Windows contro uno snapserver Linux"
valore: -1.78885e+12
unita: "ms"
evidenza: misurato
metodo: "diff to server riportato dal client: circa meno 56 anni, l'ordine di grandezza dell'epoch Unix. Lo stesso client compilato per Linux riporta 0,008 ms."
ambiente: "PC Windows di sviluppo"
data: "2026-09-08"
fonte: "docs/fatti-verificati.md, sezione «Il banco di prova»; docs/adr/0008"
```

```misura
metrica: "Anticipo dello scrittore sull'orologio, scrittura continua"
valore: 200
unita: "ms"
evidenza: misurato
metodo: "Quattordici secondi di scrittura continua su quattro sorgenti: 711 blocchi e 2.450 KB per sorgente, scarto sempre positivo, zero buchi e zero cadute."
ambiente: "Distro WSL2, quattro Zone, quattro Altoparlanti finti, buffer 2000"
data: "2026-09-08"
campione: "14 s, 4 sorgenti"
riproduci: "npx tsx banco/prova-flusso.ts"
fonte: "docs/fatti-verificati.md, sezione «Il percorso audio, misurato da capo a fondo»"
```

```misura
metrica: "Finestra TCP raggiunta scrivendo «finché arriva contropressione»"
valore: 600
unita: "KB"
evidenza: misurato
metodo: "Scrittura guidata dall'evento drain invece che dall'orologio: circa 3,4 s di audio in volo, senza un errore da nessuna parte."
ambiente: "PC Windows di sviluppo, snapserver in WSL2"
data: "2026-09-08"
fonte: "docs/fatti-verificati.md, sezione «Snapserver 0.35: la sorgente TCP sotto il mixer»"
```

```misura
metrica: "Orologio monotono della distro WSL rispetto a Windows"
valore: 0.96487
unita: "rapporto"
evidenza: misurato
metodo: "38,780 s di /proc/uptime contro 40,192 s misurati sul PC; clocksource tsc grezzo, con hyperv_clocksource_tsc_page disponibile e non selezionato."
ambiente: "PC Windows di sviluppo, distro WSL2"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»"
```

```misura
metrica: "Ritmo di lettura di snapserver sulla sorgente TCP"
valore: 169797
unita: "B/s"
evidenza: misurato
metodo: "Contro i 176.400 B/s nominali di 44100:16:2 (96,26%): snapserver scandisce le letture sul proprio orologio. Ne seguono 128 KB (circa 730 ms) fermi in coda e buchi di circa 25 ms al secondo."
ambiente: "Distro WSL2 con orologio lento del 3,5%"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»"
```

```misura
metrica: "Discontinuità nella forma d'onda in uscita da un client"
valore: 43
unita: "al secondo"
evidenza: misurato
metodo: "Ventuno secondi catturati dal player di uno snapclient nel gruppo della Zona, tono di 440 Hz analizzato campione per campione: 917 salti da 0,45 o 0,91 ms, -457 ms su 21 s (-2,2% di forma d'onda). Intonazione e livello restavano esatti: l'RMS secondo per secondo non lo avrebbe mostrato."
ambiente: "Distro WSL2 con orologio lento, Pixel 10 collegato"
data: "2026-09-09"
campione: "21 s"
fonte: "docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»"
```

```misura
metrica: "Latenza effettiva pulsante→suono con l'orologio della distro"
valore: 2.9
unita: "s"
evidenza: misurato
metodo: "Buffer più anticipo più i 730 ms di coda permanente, contro i 2,2 s dichiarati da latenzaAttesaMs()."
ambiente: "Distro WSL2"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»"
```

```misura
metrica: "Ritardo del Flusso su un orologio solo (Sede locale Linux)"
valore: 0
unita: "ms/s"
evidenza: misurato
metodo: "ritardoMsAlSecondo minimo e massimo su 40 s, due Zone; scarto fermo fra 199 e 219 ms. Conferma a metà la previsione: la forma d'onda in uscita non è stata guardata."
ambiente: "Ubuntu 26.04, snapserver 0.35 di Regia, due snapclient nativi con player nullo"
data: "2026-09-18"
campione: "40 s"
fonte: "docs/fatti-verificati.md, sezione «Il percorso audio intero su questa macchina»"
```

```misura
metrica: "Anteprima di una Telecamera vera"
valore: 20
unita: "fps"
evidenza: misurato
metodo: "Pixel 10, /video/h264 sdoppiato dal motore e decodificato con WebCodecs nella pagina; stabile, senza artefatti."
ambiente: "PC Windows di sviluppo, Pixel 10"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «Il percorso verso la distro»"
```

```misura
metrica: "Intervallo fra fotogrammi chiave del telefono"
valore: 1
unita: "s"
evidenza: misurato
metodo: "Una I ogni 20 fotogrammi a 20 fps; su circa 11 s a 720x480, 11 fotogrammi I e 209 P, nessun B-frame."
ambiente: "Pixel 10"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «Misurato su un Pixel 10 vero»"
```

```misura
metrica: "Peso di /video/snapshot con streamRes a 720x480"
valore: 1.9
unita: "MB"
evidenza: misurato
metodo: "Lo scatto esce 4000x3000 anche con snapshotRes impostato su stream: inutilizzabile come anteprima."
ambiente: "Pixel 10"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «Misurato su un Pixel 10 vero»"
```

```misura
metrica: "Scarto fra traccia video e audio in una registrazione"
valore: 77
unita: "ms"
evidenza: surrogato
metodo: "24,81 s di video e 24,88 s di audio con la pompa che parte al primo byte di video; partendo all'avvio di ffmpeg lo scarto era 5 s. Sorgente sintetica, telefono non in rete."
ambiente: "PC Windows di sviluppo, ffmpeg in bundle"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «L'audio nelle registrazioni»"
```

```misura
metrica: "Mediana dell'intervallo fra fotogrammi registrati con i PTS di Regia (la più alta dei tre segmenti)"
valore: 46
unita: "ms"
evidenza: surrogato
metodo: "90 s a segmenti da 30 s: 3 segmenti da circa 900 fotogrammi, audio in ogni segmento, zero avvisi; il percorso precedente dava 327 ms di mediana e una raffica finale di 2.340 fotogrammi. H.264 e audio sintetici."
ambiente: "ffmpeg in bundle N-126482"
data: "2026-09-11"
campione: "90 s"
fonte: "docs/fatti-verificati.md, sezione «La linea temporale del video registrato»"
```

```misura
metrica: "Silenzio in testa alle registrazioni dopo la cura (prima: 5,2 s)"
valore: 0
unita: "s"
evidenza: misurato
metodo: "ffmpeg sondava l'MPEG-TS per circa 5 s prima di aprire l'ingresso audio; con -analyzeduration 200000 e -probesize 100000 il collegamento scende a circa 516 ms, dentro i 500 ms di coda, e il silenzio inventato va a 0,00 s (tracce 13,94 s video e 13,83 s audio)."
ambiente: "Telefoni veri della prova del committente, moduli MuxTs e PompaAudio"
data: "2026-09-13"
fonte: "docs/fatti-verificati.md, sezione «Registrazioni difettose dalla prova reale»; commit 66f76aa"
```

```misura
metrica: "Silenzio inventato nell'audio in doppia registrazione"
valore: 1.42
unita: "s su 60 s"
evidenza: misurato
metodo: "Due Telecamere registrate insieme, geometria fissata: l'audio di un telefono esce con buchi sparsi, l'altro 0 s; la consegna di rete era nominale. Causa probabile la contesa sul thread principale; cura non ancora scelta."
ambiente: "Telefoni veri della prova del committente"
data: "2026-09-13"
fonte: "docs/fatti-verificati.md, sezione «Registrazioni difettose dalla prova reale»"
```

```misura
metrica: "Tempo per rifiutare un server audio estraneo"
valore: 1.8
unita: "s"
evidenza: misurato
metodo: "Avvio con snapserver.service di sistema attivo: Regia spegne il proprio snapserver, nomina il servizio e passa a caduto."
ambiente: "Ubuntu 26.04 del committente"
data: "2026-09-18"
fonte: "docs/fatti-verificati.md, sezione «Su una Ubuntu vera»"
```

```misura
metrica: "Accensione del server audio sulla Sede locale"
valore: 1.5
unita: "s"
evidenza: misurato
metodo: "Da server.avvia ad acceso con tre Flussi; i client compaiono con l'indirizzo vero e passano a scollegati entro un secondo dalla loro morte."
ambiente: "Ubuntu 26.04, porte alternative"
data: "2026-09-18"
fonte: "docs/fatti-verificati.md, sezione «Il percorso audio intero su questa macchina»"
```

```misura
metrica: "Durata di un Altoparlante «collegato» dopo che la rete è sparita"
valore: 9
unita: "minuti"
evidenza: misurato
metodo: "Cavo verso il router staccato: snapserver se ne accorge solo quando il TCP rinuncia alle ritrasmissioni (tcp_retries2 = 15). Osservati Send-Q 62.604, 64.644 byte ritrasmessi e ultimo dato ricevuto circa 9 minuti prima, con lo stato ancora collegato."
ambiente: "Ubuntu 26.04, telefono Altoparlante vero"
data: "2026-09-18"
fonte: "docs/fatti-verificati.md, sezione «I Suoni che non trovano ffmpeg sul PC Linux»"
```

```misura
metrica: "Larghezza utile in un fotogramma 1280×720 con telefono in piedi"
valore: 405
unita: "px su 1280"
evidenza: misurato
metodo: "Fotogrammi chiave decodificati, colonne non nere contate: 437 e 438 px di nero ai lati. Con 960x1280 o 720x960 il fotogramma è pieno."
ambiente: "Telefono della casa, obiettivo posteriore"
data: "2026-09-19"
fonte: "docs/fatti-verificati.md, sezione «Le bande nere del telefono»"
```

```misura
metrica: "Overhead dell'audio nelle registrazioni"
valore: 5
unita: "kB/s"
evidenza: misurato
metodo: "Stesso girato con e senza audio: 395 kB contro 271 kB; video sempre -c:v copy, audio AAC a 96 kbit/s."
ambiente: "ffmpeg in bundle"
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, sezione «L'audio nelle registrazioni»"
```

```misura
metrica: "Dimensione del portabile Windows"
valore: 111
unita: "MB"
evidenza: misurato
metodo: "Portabile e installer NSIS Windows 111 MB ciascuno; su Linux AppImage 162 MB e tar.gz 154 MB. ffmpeg da solo pesa 133–143 MB."
ambiente: "electron-builder 26.15.3, Electron 33.4.11"
data: "2026-09-10"
riproduci: "npm run dist:win; npm run dist:linux"
fonte: "docs/fatti-verificati.md, sezioni «Il primo pacchetto» e «Il pacchetto Linux»"
```

```confronto
titolo: "Quattro modi di dire «snapserver è acceso», e quale regge"
colonne: ["Prova", "Inganno osservato", "Regge?"]
righe:
  - ["connect() sulla porta riesce", "Un ponte da 0.0.0.0 a 127.0.0.1 si collega a se stesso; gli inoltri WSL su loopback sopravvivono al processo morto", "no"]
  - ["pgrep trova snapserver", "Il nostro snapserver vive sordo, senza porte di controllo, accanto a un servizio di sistema", "no"]
  - ["Risposta a Server.GetStatus", "Risponde anche lo snapserver.service di sistema, con i suoi stream", "no"]
  - ["Risposta con i Flussi del progetto", "Nessuno osservato", "sì"]
metodo: "Guasti osservati sulla macchina di sviluppo (WSL) e sulla Ubuntu del committente."
data: "2026-09-18"
nota: "È la regola che CLAUDE.md riassume così: una connect() che riesce non prova che snapserver stia leggendo."
fonte: "docs/adr/0010, 0011; docs/fatti-verificati.md"
```

```confronto
titolo: "Registrazione a due ingressi: tentativi e risultato"
colonne: ["Variante", "Esito misurato"]
righe:
  - ["H.264 grezzo con wallclock + audio della pompa", "Video a ~3,9 fps, poi raffica alla chiusura"]
  - ["-max_interleave_delta 0", "Fallisce su 90 s: il divario è di un epoch, il tetto ~2147 s"]
  - ["-thread_queue_size 4096", "Fallisce su 90 s"]
  - ["wallclock su entrambi gli ingressi", "Video sano, audio solo nell'ultimo segmento, 4700+ correzioni di DTS"]
  - ["Catena di due ffmpeg", "L'epoch arriva fino in fondo"]
  - ["MuxTs con PTS di Regia", "Mediana 42–46 ms, audio in ogni segmento, zero avvisi"]
metodo: "Esperimenti con l'ffmpeg in bundle su H.264 e audio sintetici e su due file veri del campo."
data: "2026-09-11"
fonte: "docs/fatti-verificati.md, sezione «La linea temporale del video registrato»"
```

```confronto
titolo: "Geometria chiesta al telefono e bande nere (telefono in piedi, obiettivo posteriore)"
colonne: ["Geometria chiesta", "Immagine utile", "Nero"]
righe:
  - ["1280x720", "405×720", "437 + 438 px ai lati"]
  - ["1280x960", "720×960", "280 px per lato"]
  - ["720x1280", "720×960", "160 px sopra e sotto"]
  - ["960x1280", "960×1280", "nessuno"]
  - ["720x960", "720×960", "nessuno"]
metodo: "Fotogrammi chiave ricevuti da Regia, decodificati, righe e colonne non nere misurate."
data: "2026-09-19"
nota: "L'obiettivo dà 3:4 in verticale e riempie solo una geometria 3:4: la regola è il rapporto. Dal 31 ottobre la geometria la sceglie l'Operatore nell'app, e questa tabella resta la sua guida."
fonte: "docs/fatti-verificati.md, sezione «Le bande nere del telefono»"
```

```serie
titolo: "Durata dei Lampi: nominale e luce vista nell'anteprima"
file: "dati/lampi-torcia.csv"
grafico: "barre"
x:
  colonna: "lampo"
  etichetta: "Pulsante"
y:
  - colonna: "durata_nominale_s"
    etichetta: "Durata nominale"
    unita: "s"
  - colonna: "luce_osservata_s"
    etichetta: "Luce vista in anteprima"
    unita: "s"
metodo: "Luminosità media (YAVG) dei fotogrammi arrivati a Regia; lo scarto costante di ~0,3 s è il viaggio dell'«off» verso un telefono in doze (conferma dell'«on» in 82–191 ms). Valori circa."
data: "2026-09-26"
fonte: "docs/fatti-verificati.md, sezione «La torcia e i Lampi»"
```

```serie
titolo: "Test automatici nel tempo"
file: "dati/test-nel-tempo.csv"
grafico: "linee"
x:
  colonna: "data"
  etichetta: "Data"
y:
  - colonna: "test"
    etichetta: "Test della suite"
    unita: "test"
metodo: "Conteggi riportati nei documenti al momento delle esecuzioni: 224 sul primo checkout Linux, 237 dopo la revisione architetturale, 260 sulla Ubuntu del committente, 309 dopo l'ultimo commit di codice."
data: "2026-10-31"
fonte: "docs/fatti-verificati.md (10 e 18 settembre); docs/architecture-reviews/2026-09-10-revisione-architetturale.md; CLAUDE.md; commit 1f41ea0"
```

```qualita
aspetto: "test"
testo: |
  Suite con il runner nativo di Node (node:test) caricato con tsx, concorrenza 1 perché ogni
  motore avvia un thread audio. I test d'insieme pilotano il motore vero via WebSocket, con
  Telecamere finte HTTP e una Sede finta iniettata; 5 test di registrazione si saltano senza
  ffprobe. Su Linux non deve esserci uno snapserver vivo sulla 1705, o la suite non esce.
strumento: "node:test, tsx"
valore: "309 test (dichiarati al 31 ottobre 2026)"
data: "2026-10-31"
fonte: "package.json (script test); CLAUDE.md; commit 1f41ea0"
```

```qualita
aspetto: "revisione"
testo: |
  Revisione architetturale del 10 settembre 2026 con il metodo dei moduli profondi (Ousterhout):
  ogni candidato passato per quattro controlli (Contrarian, Simplifier, Architect, Hacker), cinque
  proposte di cui tre cancellazioni, poi un «grill» incrociato fra Claude e Codex che ha trovato un
  baco vero: importando un progetto, un id di Suono riusato poteva far suonare l'audio del progetto
  vecchio. Tutte implementate l'11 settembre.
strumento: "Revisione con agenti IA (Claude, Codex)"
valore: "5 proposte, 4 candidati scartati, 1 baco trovato"
data: "2026-09-11"
fonte: "docs/architecture-reviews/2026-09-10-revisione-architetturale.md"
```

```qualita
aspetto: "altro"
testo: "Typecheck rigoroso su cinque progetti TypeScript separati (motore, test del motore, guscio, interfaccia, test dell'interfaccia) con strict, noUncheckedIndexedAccess ed exactOptionalPropertyTypes; la revisione riporta nessun TODO e nessun any in src/. Il controllo dei tipi sui test, aggiunto l'11 settembre, ha trovato due errori preesistenti."
strumento: "tsc"
valore: "5 tsconfig"
data: "2026-09-11"
fonte: "package.json (typecheck); tsconfig.engine.json; docs/architecture-reviews/2026-09-10-revisione-architetturale.md"
```

```qualita
aspetto: "altro"
testo: "Registro dei fatti: ogni vincolo tecnico ha una riga marcata come letto nel sorgente upstream, misurato o surrogato, con la fonte; le previsioni sono scritte come tali e le conferme parziali dicono quale metà manca. Le decisioni corrette restano negli ADR, con la correzione in fondo."
strumento: "docs/fatti-verificati.md, docs/adr/"
valore: "1.264 righe, 14 ADR"
data: "2026-09-26"
fonte: "docs/fatti-verificati.md; docs/adr/"
```

```prova-utenti
titolo: "Prima serata con un telefono vero"
metodo: "Regia intera (motore, interfaccia, snapserver vero) sulla macchina di sviluppo con un Pixel 10 come Altoparlante e Telecamera e quattro Altoparlanti finti."
risultati: "Un telefono vero ha suonato il Flusso di Regia e ha ripreso a 20 fps. Emersi gli inoltri fantasma di WSL, il ponte che parlava con se stesso e l'orologio lento della distro: da qui l'ADR 0010 e il Passo del Flusso."
data: "2026-09-09"
fonte: "docs/fatti-verificati.md; commit 2e8dbf3"
```

```prova-utenti
titolo: "Prova del committente con due telefoni"
metodo: "Rete Wi-Fi dedicata, PC con il portabile Windows, due telefoni, due registrazioni in contemporanea."
risultati: "Un file buono con 5 s di silenzio in testa e uno inutilizzabile (video bloccato, audio robotico). Diagnosi: risoluzione adattiva che cambia a metà stream, sondaggio lungo di ffmpeg, contesa sotto doppio carico. Ne sono venuti l'ADR 0012 e il sondaggio corto; l'audio robotico resta aperto."
data: "2026-09-13"
fonte: "docs/fatti-verificati.md, sezione «Registrazioni difettose dalla prova reale»"
```

```prova-utenti
titolo: "Il PC Linux della casa: «le telecamere sì, l'audio no»"
metodo: "Il committente ha installato Regia 0.2.2 sulla sua Ubuntu 26.04 la sera del 16 settembre; il 18 il giro è stato ripetuto con il motore headless contro lo stesso sistema."
risultati: "Un snapserver.service di sistema teneva le porte e Regia si dichiarava accesa sul server sbagliato; i Suoni non si importavano perché la libreria cercava ffmpeg nel PATH. Ne sono venuti il controllo sui Flussi (ServerEstraneo) e l'uso dell'ffmpeg in bundle anche per i Suoni."
data: "2026-09-18"
fonte: "docs/fatti-verificati.md, sezioni «Su una Ubuntu vera» e «I Suoni che non trovano ffmpeg»"
```

```prova-utenti
titolo: "L'evento di Halloween"
metodo: "Uso reale durante l'evento, con 6 telefoni in 5 Zone."
risultati: "Secondo il proprietario, i problemi della serata sono stati tutti sul video: la qualità del segnale non uniforme fra le zone della location e la qualità del video al buio. L'audio non è citato fra i problemi."
data: "2026-10-31"
fonte: "proprietario (6 dicembre 2026)"
evidenza: dichiarato
```

```esperimento
titolo: "Altoparlanti finti con snapclient.exe su Windows"
ipotesi: "Il client ufficiale per Windows può fare da Altoparlante finto sullo stesso PC (ADR 0008)."
testo: "snapclient.exe contro lo snapserver nella distro."
esito: "fallito"
risultato: "Scarto d'orologio di un epoch Unix, ogni chunk scartato. Gli Altoparlanti finti girano dentro la Sede; su Linux i client nativi si sincronizzano a ±0,01 ms."
data: "2026-09-08"
fonte: "docs/adr/0008 (correzione); docs/fatti-verificati.md"
```

```esperimento
titolo: "Sweep dell'anticipo di scrittura"
ipotesi: "Un anticipo troppo piccolo provoca risincronizzazioni dei client."
testo: "Anticipo a 50, 100, 200, 400 e 1000 ms, venti secondi ciascuno, con Altoparlanti finti."
esito: "parziale"
risultato: "Nessuna risincronizzazione e nessun chunk perso a nessun valore. La versione chiesta (dieci minuti per valore, tredici socket, attraverso il ponte e con telefoni veri) resta da fare."
data: "2026-09-08"
fonte: "docs/fatti-verificati.md, sezione «Il percorso audio» e misura 2"
```

```esperimento
titolo: "Il ponte in spazio utente su un Windows in NAT"
ipotesi: "Un inoltro senza privilegi basta a far raggiungere snapserver a un telefono."
testo: "Inoltro da 0.0.0.0 alla distro dopo che mirrored si era rotto da solo."
esito: "riuscito"
risultato: "Il Pixel 10 si è collegato e ha suonato il Flusso; il primo ponte inoltrava a 127.0.0.1 e parlava con se stesso, da cui la regola dell'IP della distro."
data: "2026-09-09"
fonte: "docs/fatti-verificati.md, misura 1; docs/adr/0010"
```

```esperimento
titolo: "Ruotare il registrato con i metadati"
ipotesi: "-metadata:s:v:0 rotate=90, la strada dei forum, scrive la rotazione nell'MP4."
testo: "Ispezione dell'atomo tkhd del file prodotto."
esito: "fallito"
risultato: "Matrice identità: l'opzione viene accettata e ignorata. Funziona -display_rotation, opzione dell'ingresso, che però gira in senso antiorario: la rotazione oraria di Regia entra col segno invertito."
data: "2026-09-19"
fonte: "docs/fatti-verificati.md, sezione «Ruotare il registrato senza ricodificare»"
```

```esperimento
titolo: "Accorgersi della rotazione dal video"
ipotesi: "La geometria dell'SPS scambia gli assi quando il telefono viene girato."
testo: "Telefono della casa girato fisicamente con Regia viva, poi ?rotate=90."
esito: "fallito"
risultato: "In modalità surface l'app impagina il contenuto in una geometria fissa: stream identico, /info.json invariato, scatto sempre orizzontale. Ne è nata la rotazione dichiarata."
data: "2026-09-19"
fonte: "docs/adr/0013 (correzione); docs/fatti-verificati.md"
```

```esperimento
titolo: "La Sede locale dentro un kernel Linux vero"
ipotesi: "SedeLocale trova snapserver, lo avvia nativo e non apre il ponte."
testo: "Prova dentro la distro Ubuntu della macchina di sviluppo, come root e senza telefoni; nella stessa sessione il percorso Windows è stato riverificato."
esito: "riuscito"
risultato: "Quattro Flussi dichiarati, porte in ascolto su 0.0.0.0, ponte chiuso, datadir in XDG_RUNTIME_DIR, server estraneo non adottato. Che i telefoni raggiungano il server senza ponte è stato confermato solo il 18 settembre, e con il server sbagliato."
data: "2026-09-10"
fonte: "docs/fatti-verificati.md, sezione «La Sede locale»"
```

## Processo {#processo}

```tappa
data: "2026-09-08"
titolo: "Analisi prima del codice"
testo: "Il primo commit contiene CONTEXT.md, otto ADR e gli scostamenti dal documento di progetto; nella stessa notte modello di dominio, mixer con 18 test, cadenza, protocollo, e il riconciliatore verificato contro uno snapserver 0.35 vero."
fonte: "git log (aa600a7, 2a1ba1d, 9e009e4)"
```

```tappa
data: "2026-09-09"
titolo: "Regia intera per la prima volta, e il primo .exe"
testo: "Un telefono vero ha suonato e ripreso; mixer spostato nel thread audio; il primo pacchetto Windows con tutto dentro tranne WSL2."
fonte: "git log (8aaa36c, 2e8dbf3, 9d79064)"
```

```tappa
data: "2026-09-10"
titolo: "Regia gira anche su Linux"
testo: "La Sede separa dove gira snapserver dal resto del motore; revisione architetturale del codice."
fonte: "git log (a052ef0); docs/adr/0011; docs/architecture-reviews/"
```

```tappa
data: "2026-09-11"
titolo: "Registrazione senza diapositiva"
testo: "I PTS del video li mette Regia; il muxer trattiene fino al primo fotogramma chiave."
fonte: "git log (0dd43f1, be0595c)"
```

```tappa
data: "2026-09-13"
titolo: "Correzioni dalla prova reale del committente"
testo: "Risoluzione fissata al REC con taglio-segmento (ADR 0012) e sondaggio corto di ffmpeg."
fonte: "git log (8a27f88, 66f76aa)"
```

```tappa
data: "2026-09-18"
titolo: "Prima prova sulla Ubuntu della casa"
testo: "Scoperto il servizio di sistema che rende sordo il nostro snapserver; Suoni con l'ffmpeg in bundle."
fonte: "docs/fatti-verificati.md, sezione «Su una Ubuntu vera, 18 settembre 2026»"
```

```tappa
data: "2026-09-26"
titolo: "Versione 0.2.4"
testo: "Rotazione dichiarata dall'Operatore (ADR 0013 e 0014), Lampi e torcia fissa sulla griglia."
fonte: "git log (928c4a0, 39807f7, 7a665ed); package.json"
```

```tappa
data: "2026-10-31"
titolo: "Regia all'evento di Halloween"
testo: "Regia è stata usata all'evento per cui è nata, con 6 telefoni in 5 Zone. È la prima e unica pubblicazione: da qui il progetto è archiviato."
fonte: "proprietario (6 dicembre 2026)"
evidenza: dichiarato
```

```tappa
data: "2026-10-31"
titolo: "La risoluzione torna dell'Operatore"
testo: "Ultimo commit di codice: Regia smette di imporre la risoluzione alle Telecamere; 309 test."
fonte: "git log (1f41ea0)"
```

```tempo
testo: "Il grosso del lavoro sta in 19 giorni, dall'8 al 26 settembre 2026 (31 commit, 11 il primo giorno), più una correzione il 31 ottobre. Stima dalla storia dei commit, non dichiarata."
quantita:
  valore: 3
  unita: "settimane"
fonte: "git log"
evidenza: stimato
```

```sviluppo-ia
strumenti: ["Claude Code", "Codex"]
testo: |
  Il repository è organizzato per lavorare con agenti: CLAUDE.md descrive architettura, vincoli e
  comandi; CONTEXT.md è il glossario del dominio; docs/agents/ dice dove stanno le issue (markdown
  in .scratch/, fuori da git) e quali documenti valgono. La revisione architetturale del 10
  settembre è stata condotta con agenti e poi sottoposta a un confronto incrociato Claude ↔ Codex.
  Il proprietario ha raccolto i requisiti e diretto il lavoro tecnico (le prove sul campo, le
  misure da fare, le decisioni) e non ha scritto codice: il codice è degli agenti. Nella storia
  git 32 commit su 34 portano il nome del proprietario e due portano Claude come autore.
quota: "Tutto il codice: 0 righe scritte dal proprietario"
fonte: ["proprietario (6 dicembre 2026)", "CLAUDE.md", "docs/agents/", "docs/architecture-reviews/2026-09-10-revisione-architetturale.md", "git log"]
evidenza: dichiarato
```

```lezione
testo: "Una connect() riuscita, un processo vivo o una risposta qualsiasi non provano che dall'altra parte ci sia il servizio giusto: la prova è una risposta che contiene qualcosa di nostro. È stata imparata tre volte, da tre guasti diversi."
fonte: "docs/adr/0010, 0011; docs/fatti-verificati.md"
evidenza: letto
```

```lezione
testo: "Le parole dell'interfaccia sono misure: «ms persi» e «Flusso interrotto» descrivevano un fenomeno vero con un nome falso e mandavano l'Operatore a cercare audio mancante. Rinominato in «Passo del Flusso», e misurato a ritmo invece che come totale."
fonte: "docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»; CONTEXT.md"
evidenza: letto
```

```lezione
testo: "Una prova sul server audio non vale niente senza guardare l'età del processo: il primo pacchetto sembrava avviare snapserver, ma stava raggiungendo quello di sette ore prima, sopravvissuto grazie a setsid."
fonte: "docs/fatti-verificati.md, sezione «Il primo pacchetto»; commit 7ac6672"
evidenza: letto
```

```lezione
testo: "Guardare l'RMS secondo per secondo non basta a dire che un flusso audio è integro: 43 tagli al secondo erano invisibili al livello e udibili come una raspa. Si guarda la fase."
fonte: "docs/fatti-verificati.md, sezione «L'orologio della distro detta il ritmo»"
evidenza: letto
```

## Limiti e sviluppi {#limiti}

```limite
testo: "Nessun pacchetto contiene snapserver: su Windows serve una distro WSL già preparata e scelta nelle Impostazioni, su Linux snapserver 0.35 va installato a parte (l'apt di Ubuntu 24.04 dà la 0.27, rifiutata). Senza, Regia parte ma il server audio resta spento."
fonte: "CLAUDE.md; electron-builder.yml"
```

```limite
testo: "Su Windows snapserver vede i telefoni all'indirizzo del ponte, quindi l'indirizzo di un Altoparlante non serve a riconoscerlo; su Linux sì."
fonte: "docs/adr/0010"
```

```limite
testo: "Un Altoparlante resta «collegato» per minuti dopo che la rete sotto di lui è sparita, perché snapserver se ne accorge solo quando il TCP rinuncia. Cura non scelta."
fonte: "docs/fatti-verificati.md, sezione «I Suoni che non trovano ffmpeg sul PC Linux»"
```

```limite
testo: "In doppia registrazione l'audio di un telefono può uscire con buchi di silenzio (1,42 s su 60 s), probabilmente per contesa sul thread principale. Cura non ancora scelta."
fonte: "docs/fatti-verificati.md, sezione «Registrazioni difettose dalla prova reale»"
```

```limite
testo: "Su Linux il pkill di Regia spegne anche uno snapserver acceso a mano dallo stesso utente, senza chiedere."
fonte: "docs/adr/0011, Conseguenze"
```

```limite
testo: "Il pacchetto Linux non ha un'icona propria (usa quella di Electron); il tar.gz non parte senza il chrome-sandbox con SUID, e l'AppImage non è stato visto aprirsi su un desktop vero."
fonte: "docs/fatti-verificati.md, punto 10 di «Da misurare su una macchina Linux vera»"
```

```limite
testo: "All'evento la qualità del segnale video non è stata uniforme fra le Zone della location: la copertura Wi-Fi decide quanto bene arriva ogni Telecamera."
fonte: "proprietario (6 dicembre 2026)"
evidenza: dichiarato
```

```limite
testo: "Al buio il video dei telefoni è di qualità scarsa: Regia non elabora l'immagine (il video si copia senza ricodifica) e dipende da sensore, esposizione e luce della stanza."
fonte: ["proprietario (6 dicembre 2026)", "docs/adr/0009-si-registra-sul-pc-sdoppiando-il-flusso.md"]
evidenza: dichiarato
```

```rischio
testo: "La banda Wi-Fi: PCM stereo continuo più video H.264 sono 12–23 Mbit/s su 14 client, al limite su 2,4 GHz condivisi."
fonte: "docs/adr/0007"
```

```rischio
testo: "Risparmio energetico dei telefoni durante sei ore di Evento: nessun dispositivo finto lo mette alla prova."
fonte: "docs/adr/0008, «Cosa i finti non possono dire»"
```

```rischio
testo: "Snapdroid e android-ip-camera si aggiornano per conto loro: un cambiamento di comportamento (come la PR #101 sulla rotazione) può arrivare durante la stagione."
fonte: "docs/adr/0003; docs/fatti-verificati.md, sezione «L'orientamento delle Telecamere»"
```

```rischio
testo: "Windows Media Player e Foto, già severi con le geometrie che cambiano, non sono stati verificati sulla matrice di rotazione degli MP4."
fonte: "docs/fatti-verificati.md, sezione «Ruotare il registrato senza ricodificare»"
```

```sviluppo-futuro
testo: "Misure ancora da fare con telefoni veri: sweep dell'anticipo da dieci minuti per valore, latenza reale pulsante→suono, Opus e mono con Snapdroid (dieci volte e metà della banda)."
stato: "pianificato"
fonte: "docs/fatti-verificati.md, «Le misure che restano al telefono vero»; docs/adr/0008"
```

```sviluppo-futuro
testo: "Fase 2 del documento di progetto: sequenze e ripetizioni automatiche, ducking del Sottofondo, QR con l'indirizzo del server per i telefoni."
stato: "pianificato"
fonte: "project.md §7; src/ui/schermate/setup.ts"
```

```sviluppo-futuro
testo: "Fase 3: tablet come secondo client del motore, trigger da sensori, telecamere RTSP."
stato: "idea"
fonte: "project.md §7"
```

```sviluppo-futuro
testo: "Un pacchetto che si porti dentro snapserver (la distro dell'ADR 0003 su Windows, un .deb su Linux), da decidere insieme agli obblighi GPL-3.0 che innescherebbe."
stato: "idea"
fonte: "docs/adr/0003 (correzione del 10 settembre 2026)"
```

## Media e design {#media}

```immagine
file: "media/produzione.png"
ruolo: "copertina"
alt: "La schermata Produzione di Regia in tema scuro: in alto tre celle video con i pulsanti REC, flash, 1 sec, 5 sec e on/off e la riga con zona, risoluzione, fps, batteria e Wi-Fi; sotto quattro riquadri di Zona (Ingresso, Cantina, Soffitta, Corridoio) con pulsanti colorati dei Suoni, volume e STOP; a sinistra il menu e il pulsante STOP TUTTO."
didascalia: "La schermata dell'Evento: anteprime delle Telecamere in alto, un riquadro per Zona con i Suoni sotto. Progetto dimostrativo con Telecamere finte e server audio spento."
origine: "Screenshot dell'interfaccia vera servita dal motore headless (npm run build:ui, poi node dist/engine/avvia.js) su http://127.0.0.1:7333, Chromium via Playwright a 1600×900 con deviceScaleFactor 2, il 2026-12-06. Telecamere finte che servono H.264 sintetico generato con ffmpeg, Suoni sintetici; snapserver assente, quindi i bordi rossi e «server spento»."
diritti: "Del proprietario"
```

```immagine
file: "media/setup-guidato.png"
ruolo: "screenshot"
alt: "La schermata Setup guidato: passi numerati Controllo dell'ambiente, Avvio del server audio, I telefoni, Rilevamento dei dispositivi, con righe colorate di esito (rossa per snapserver che manca, gialla per ffmpeg dal PATH) e il pulsante Avvia il server audio."
didascalia: "Il Setup guidato non blocca e non ha un ordine obbligatorio: è l'elenco delle cose da aver guardato a fine pomeriggio, con accanto il pulsante che le fa. Qui la Sede è il PC Linux e snapserver manca."
origine: "Screenshot come la copertina, stesso progetto dimostrativo, il 2026-12-06, in un container Linux senza snapserver."
diritti: "Del proprietario"
```

```diagramma
titolo: "Architettura di Regia"
alt: "Il PC di regia con interfaccia, motore diviso in thread principale e thread audio, ffmpeg e la Sede con snapserver, collegati ai telefoni Altoparlante e Telecamera e a un tablet futuro."
didascalia: "Tre processi o thread, e il confine che cambia natura fra le piattaforme è la Sede."
sorgente: "diagrammi/architettura.mmd"
fonte: "CLAUDE.md, sezione Architettura"
```

```diagramma
titolo: "Una connessione per Telecamera, tre destinazioni"
alt: "Il flusso H.264 di una Telecamera entra una sola volta nel motore e si divide verso i decoder delle interfacce e verso il muxer che alimenta ffmpeg insieme all'audio."
didascalia: "Nessuna interfaccia e nessun ffmpeg contatta mai un telefono direttamente."
sorgente: "diagrammi/percorso-video.mmd"
fonte: "docs/adr/0004, 0009; src/engine/registrazione/"
```

```diagramma
titolo: "La Sede su Windows e su Linux"
alt: "Due riquadri: su Windows il motore raggiunge snapserver in una distro WSL all'IP della distro e i telefoni passano dal ponte; su Linux snapserver è nativo, i flussi vanno a 127.0.0.1 e i telefoni arrivano direttamente."
didascalia: "La differenza fra le piattaforme sta tutta qui."
sorgente: "diagrammi/sede.mmd"
fonte: "docs/adr/0010, 0011"
```

```diagramma
titolo: "Il ciclo di riconciliazione"
alt: "Il progetto e lo stato osservato entrano in una funzione pura che produce azioni RPC; le azioni cambiano lo stato, che si rilegge finché il piano è vuoto."
didascalia: "Il file di progetto è la verità, Snapcast una proiezione."
sorgente: "diagrammi/riconciliazione.mmd"
fonte: "docs/adr/0005; src/engine/snapcast/riconciliatore.ts"
```

```identita-visiva
testo: "Tema scuro obbligatorio per una stanza buia, contrasto alto e pulsanti grandi adatti al touchscreen; accento arancione per la selezione e il pulsante principale, colori dei Suoni e delle Zone scelti dall'utente. Nessuna icona propria dell'applicazione."
fonte: "project.md §5.1; src/ui/stile.css; docs/fatti-verificati.md (icona di Electron)"
```

## Riferimenti {#riferimenti}

```riferimento
titolo: "Snapcast"
natura: "libreria"
url: "https://github.com/snapcast/snapcast"
licenza: "GPL-3.0"
nota: "Server audio sincronizzato, letto nel sorgente (configurazione, sorgente TCP, JSON-RPC, CMake, pacchetto Debian) e usato non modificato alla 0.35."
```

```riferimento
titolo: "Snapdroid"
natura: "libreria"
url: "https://github.com/snapcast/snapdroid"
licenza: "GPL-3.0"
nota: "Client Snapcast per Android sui telefoni Altoparlante."
```

```riferimento
titolo: "android-ip-camera"
natura: "libreria"
url: "https://github.com/DigitallyRefined/android-ip-camera"
licenza: "MIT"
nota: "App delle Telecamere, letta nel sorgente alle v0.12.0, v0.13.1 e v0.14.0."
```

```riferimento
titolo: "FFmpeg Builds (BtbN)"
natura: "libreria"
url: "https://github.com/BtbN/FFmpeg-Builds"
licenza: "LGPL"
nota: "Origine del binario ffmpeg in bundle, scaricato da strumenti/prendi-ffmpeg.ts."
```

```riferimento
titolo: "A Philosophy of Software Design"
natura: "libro"
autori: "John Ousterhout"
nota: "Il metodo dei moduli profondi usato nella revisione architetturale."
```

```riferimento
titolo: "WebCodecs"
natura: "documentazione"
url: "https://www.w3.org/TR/webcodecs/"
nota: "VideoDecoder per l'H.264 delle Telecamere; con Annex-B il campo description va omesso."
```

## Riservato {#riservato}

```non-pubblicare
testo: "Il nome della rete Wi-Fi di casa, il nome utente di sistema e gli indirizzi IP dei telefoni che compaiono in docs/fatti-verificati.md (sezioni del 18 e 19 settembre)."
motivo: "Dati della rete e della macchina del committente, non necessari al racconto."
```

```non-pubblicare
testo: "Il nome del committente e dell'evento."
motivo: "Il proprietario ha detto che il committente non è citabile."
```

## Approfondimenti {#approfondimenti}

```approfondimento
titolo: "Il fantasma su 127.0.0.1"
testo: |
  Per mesi la connessione verso snapserver dentro WSL è passata da `127.0.0.1`, e funzionava. Poi
  la prima serata con un telefono vero ha mostrato due inganni sovrapposti. Primo: gli inoltri che
  WSL crea sul loopback di Windows **sopravvivono al processo che ascoltava**. Morto snapserver,
  `connect()` su `127.0.0.1:4953` continuava a riuscire, i byte partivano, e nessuno li leggeva:
  `ss` dentro la distro non mostrava nemmeno la connessione. Il thread audio scriveva un Flusso
  perfetto dentro un fantasma. Secondo: `0.0.0.0` contiene `127.0.0.1`, quindi il ponte che
  ascoltava su `0.0.0.0:1705` e inoltrava a `127.0.0.1:1705` si collegava a se stesso, accettava
  connessioni all'istante e non rispondeva mai. Il supervisore adottava il proprio ponte come se
  fosse snapserver e non avviava mai quello vero.

  Da lì due regole che oggi valgono in tutto il codice: alla distro si parla per indirizzo IP, mai
  per loopback, e una connessione riuscita non prova niente. Su Linux la prima regola si capovolge
  (`127.0.0.1` è la risposta giusta perché non ci sono inoltri fantasma) ed è uno dei motivi per
  cui la differenza fra piattaforme è stata raccolta in un'interfaccia, la Sede, invece di essere
  dedotta dall'indirizzo.
fonte: "docs/fatti-verificati.md, sezione «Il percorso verso la distro»; docs/adr/0010, 0011"
```

```approfondimento
titolo: "Due orologi e una raspa"
testo: |
  Sintomo riferito dall'Operatore: «i ms persi salgono in continuazione». La causa non stava nel
  codice di Regia ma nel tempo. L'orologio monotono della distro WSL andava il 3,5% più lento di
  quello di Windows (clocksource `tsc` grezzo invece di quello sincronizzato con Hyper-V), e
  snapserver scandisce le letture della sorgente TCP sul proprio orologio: leggeva 169.797 B/s
  invece di 176.400. Il buffer di ricezione restava fisso al tetto, 128 KB cioè circa 730 ms di
  audio fermi in coda, e da lì il ritmo lo dettava la contropressione, non la Cadenza: lo scrittore
  restava indietro, si riallineava, e il ritardo cresceva di circa 25 ms al secondo per sempre.

  Il danno vero era a valle e non si vedeva nei livelli: catturando l'uscita di un client e
  guardando un tono di 440 Hz campione per campione, 917 discontinuità in 21 secondi, 43 al
  secondo, per un totale di -2,2% di forma d'onda. Il client tagliava per stare in pari. La
  previsione scritta allora, che su Linux con un orologio solo tutto questo sarebbe sparito, è
  stata confermata a metà il 18 settembre (ritardo a zero, scarto fermo); la forma d'onda non è
  ancora stata guardata.
fonte: "docs/fatti-verificati.md, sezioni «L'orologio della distro detta il ritmo» e «Da misurare su una macchina Linux vera», punto 2"
```

```approfondimento
titolo: "Il portabile che non si apriva"
testo: |
  Il portabile Windows 0.2.0 a volte mostrava «ffmpeg.dll non è stato trovato» e a volte non
  mostrava niente. Erano due guasti, uno causa dell'altro. Un motore di sviluppo dimenticato teneva
  la porta 7333; il motore del pacchetto prendeva `EADDRINUSE`, ma nel guscio la promessa di avvio
  non aveva un `catch`: la finestra, che nasce dopo il motore, non arrivava mai, e il processo
  restava vivo tenendo il lucchetto di istanza singola, così ogni lancio successivo moriva in
  silenzio. Davanti a un'app che «non si apre» si fa doppio clic, e qui entrava il secondo guasto:
  lo stub NSIS del portabile estrae ogni lancio nella stessa cartella di `%TEMP%` e per prima cosa
  la cancella, portando via i file all'istanza ancora in estrazione. La documentazione di
  electron-builder promette la cartella per lancio con `unpackDirName: false`; il codice della
  26.15.3 la dà solo con `true`. Cura: un guscio il cui fallimento parla, e `true`.
fonte: "docs/fatti-verificati.md, sezione «Il portabile che non si apre»; electron-builder.yml"
```

```approfondimento
titolo: "Le trappole di snapserver lette nel sorgente"
testo: |
  Una parte del lavoro è stata leggere il C++ di snapserver 0.35 per trovare comportamenti non
  documentati che, ignorati, si sarebbero scoperti a metà serata:

  - l'host di una sorgente `tcp://` deve essere un IP numerico, perché finisce in
    `make_address()`, che lancia su `localhost`;
  - in modalità server la sorgente accetta una sola connessione: una seconda resta nel backlog del
    kernel con `connect()` riuscita, e i suoi byte possono essere riprodotti minuti dopo;
  - ogni scrittura deve essere multipla di 4 byte, o L e R si invertono per sempre;
  - `idle_threshold` di default (100 ms) fa lampeggiare lo stato idle/playing, ed era metà del
    guasto dei test del committente; portarlo a 2000 non costa niente;
  - una sola porta occupata fra le tredici impedisce l'avvio dell'intero server con un opaco
    `Invalid argument`;
  - snapserver non ricarica la configurazione a caldo: SIGHUP lo spegne;
  - `Client.SetLatency` tronca in silenzio al `buffer`;
  - sotto la 0.33 la sezione di controllo TCP aveva un altro nome, e una versione vecchia
    ignorerebbe metà del file senza un errore.
fonte: "docs/fatti-verificati.md, sezioni su Snapserver 0.35"
```

```approfondimento
titolo: "Il glossario come strumento di progetto"
testo: |
  Regia ha un linguaggio del dominio scritto e difeso: Zona, Altoparlante, Telecamera, Suono,
  Effetto, Sottofondo, Flusso, Identifica, Lampo, Sede, Ponte, Diario, Setup, Evento. Per ogni
  termine il glossario dice anche le parole da evitare («Zona», mai «gruppo» o «stream», che sono
  termini di Snapcast). Il dominio si scrive in italiano e la meccanica in inglese. La distinzione
  più produttiva è fra Setup ed Evento: nel pomeriggio un riavvio del server o due secondi di
  silenzio non costano niente, di sera sono vietati, e da questa regola discendono la
  configurazione generata con riavvio, l'assenza di finestre bloccanti in Produzione e il Flusso
  che non si ferma mai.
fonte: "CONTEXT.md; CLAUDE.md, Convenzioni"
```

```approfondimento
titolo: "Regia all'evento di Halloween"
testo: |
  Regia è stata usata all'evento di Halloween per cui è nata, con **6 telefoni in 5 Zone**.
  Secondo il proprietario i problemi della serata sono stati due, tutti e due sul video: la
  qualità del segnale attraverso le varie zone della location, e la qualità del video al buio.
  Nessuno dei due riguarda l'audio, cioè la parte di Regia che ha richiesto più lavoro (il Flusso
  continuo, il thread audio, la riconciliazione con Snapcast).

  I due problemi corrispondono a limiti già noti dal progetto: la banda Wi-Fi era indicata fin
  dall'analisi come il vero collo di bottiglia (ADR 0007), e il video si registra e si mostra così
  come esce dal telefono, senza elaborazione (ADR 0009). L'evento si è svolto il 31 ottobre 2026,
  lo stesso giorno dell'ultimo commit di codice.
fonte: ["proprietario (6 dicembre 2026)", "docs/adr/0007-formato-audio-pcm-stereo-buffer-2000.md", "docs/adr/0009-si-registra-sul-pc-sdoppiando-il-flusso.md"]
evidenza: dichiarato
```
