---
# Dossier di un progetto per il portfolio ultimoconfine.com, formato 1.
# Va in portfolio/dossier.md, nella radice del repository del progetto. Gli allegati stanno
# accanto: portfolio/media/, portfolio/dati/, portfolio/diagrammi/, portfolio/conversazioni/.
#
# Come si usa questo modello:
# - è il catalogo completo: tieni solo i campi e i blocchi per cui hai materiale vero, ripeti i
#   blocchi che servono più volte (una `decisione` per ogni scelta, una `misura` per ogni numero);
# - i campi segnati `# facoltativo` si possono togliere; gli altri sono obbligatori, e senza uno di
#   loro il controllo rifiuta il blocco (anche dentro una lista: `stack` vuole nome e fonte);
# - i testi tra parentesi quadre sono segnaposto: l'import rifiuta un dossier che ne ha ancora;
# - testi con l'apostrofo tra virgolette doppie, testi lunghi con `|` e il testo sotto, rientrato;
# - ogni dato ha una fonte; quello che non sai diventa una `domanda`, mai un dato inventato.
formato: 1
# Minuscole, cifre e trattini; di solito il nome del repository.
slug: "[slug]"
nome: "[Nome pubblico del progetto]"
# Altri nomi: di lavoro, nel codice, vecchi.
alias: ["[nome di lavoro]"]  # facoltativo
# Dove si usa o si vede il progetto; togli la riga se non è online.
url: "[https://…]"  # facoltativo
repository: "[owner/repo]"  # facoltativo
# aperto | chiuso
codice: "[aperto | chiuso]"  # facoltativo
licenza: "[MIT, tutti i diritti riservati…]"  # facoltativo
# online | in arrivo | archiviato
stato: "[online | in arrivo | archiviato]"
# SoftwareApplication (un'app o un servizio da usare) | CreativeWork (un'opera da leggere, guardare o giocare al tavolo)
tipo: "[SoftwareApplication | CreativeWork]"
# Categoria schema.org, se c'è: WebApplication, GameApplication, MultimediaApplication…
categoria: "[WebApplication]"  # facoltativo
piattaforme: ["[web, Android, iOS, Windows, Linux, macOS…]"]  # facoltativo
# Lingue dell'interfaccia o dell'opera, come codici: it, en, pt-BR.
lingue: ["[it]"]  # facoltativo
# Date AAAA-MM-GG: primo commit, prima pubblicazione, ultimo aggiornamento importante.
inizio: "[AAAA-MM-GG]"  # facoltativo
pubblicato: "[AAAA-MM-GG]"  # facoltativo
aggiornato: "[AAAA-MM-GG]"  # facoltativo
# Il ruolo del proprietario: tutto da solo, solo il backend, direzione del progetto…
ruolo: "[Ruolo del proprietario nel progetto]"  # facoltativo
# Solo se il progetto è stato fatto per qualcuno. citabile: true solo se si sa che si può nominare.
committente:  # facoltativo
  descrizione: "[Chi è, senza nome: una casa degli orrori, uno studio di architettura…]"
  nome: "[Nome del committente]"  # facoltativo
  citabile: false
# Da 1 a quante servono; il portfolio ne mostra al più sei, le prime.
stack:
  - nome: "[Nome ufficiale della tecnologia]"
    ruolo: "[A cosa serve nel progetto]"  # facoltativo
    versione: "[versione]"  # facoltativo
    fonte: "[package.json, wrangler.jsonc…]"
# Chi altro ha lavorato al progetto.
crediti:  # facoltativo
  - nome: "[Nome]"
    ruolo: "[Ruolo]"
    url: "[https://…]"  # facoltativo
# tipo: sito | demo | codice | documentazione | store | articolo | video | altro
link:  # facoltativo
  - titolo: "[Titolo del link]"
    url: "[https://…]"
    tipo: "[sito]"
# Da dove vengono i dati qui sopra che non si leggono nel repository.
fonti:  # facoltativo
  pubblicato: "[Primo deploy di produzione: workflow, tag o commit]"
# Sezioni dedicate, se il progetto ha una parte che merita una sezione sua (un sottosistema, una
# ricerca, un ciclo di sviluppo particolare): i blocchi con `tema: <id>` restano nelle loro
# famiglie e il portfolio li raccoglie sotto il titolo. Togli la voce se non serve.
temi:  # facoltativo
  - id: "[id-del-tema]"
    titolo: "[Titolo della sezione dedicata]"
    testo: "[Cosa raccoglie, in una frase.]"  # facoltativo
---

<!--
Ogni famiglia è un titolo `## Titolo {#id}`, nell'ordine di questo modello; togli quelle vuote.
Dentro una famiglia ci sono solo blocchi recintati (il tipo dopo i tre apici, il contenuto in
YAML) e commenti come questo: un testo fuori dai blocchi è un errore.

Campi che valgono per ogni blocco:
- fonte: dove si legge il dato: un file (con la riga se serve), un URL, un commit, o
  "proprietario" se l'ha detto lui; una stringa o un elenco. Obbligatoria tranne che in immagine,
  video, riferimento e Riservato;
- evidenza: come lo sai: letto (nel codice o nei documenti), misurato, surrogato (misurato su
  qualcosa che somiglia al vero), dichiarato (dal proprietario), stimato. Facoltativa;
- riservato: true se serve a capire il progetto ma non va pubblicato. Facoltativo;
- id: un nome stabile (minuscole e trattini) per citare il blocco da un altro. Facoltativo;
- tema: l'id di uno dei `temi` del frontmatter, se il blocco appartiene a quella sezione
  dedicata. Facoltativo.
-->

## Contesto {#contesto}

<!-- sintesi: una sola. Cos'è e a cosa serve, in una frase da 20 a 300 caratteri. -->

```sintesi
testo: "[Cos'è e a cosa serve, in una frase.]"
fonte: "[README.md]"
```

<!-- problema: il problema da cui è nato il progetto. -->

```problema
testo: "[Il problema, con i fatti che lo rendono concreto.]"
fonte: "[README.md]"
```

<!-- motivazione: perché il proprietario l'ha fatto, se è diverso dal problema. -->

```motivazione
testo: "[Perché proprio questo progetto, perché adesso.]"
fonte: "[proprietario]"
evidenza: dichiarato  # facoltativo
```

<!-- pubblico: per chi è; chi: i gruppi, se sono più d'uno. -->

```pubblico
testo: "[Per chi è e in quale situazione lo usa.]"
chi: ["[gruppo]"]  # facoltativo
fonte: "[README.md]"
```

<!-- obiettivi: uno solo, con gli obiettivi e quello che il progetto sceglie di non fare. -->

```obiettivi
obiettivi: ["[Obiettivo]"]
non-obiettivi: ["[Cosa il progetto sceglie di non fare]"]  # facoltativo
fonte: "[docs/specifica.md]"
```

<!-- requisito: un requisito di partenza e com'è andata. esito: rispettato | cambiato | abbandonato | aperto -->

```requisito
testo: "[Il requisito com'era scritto.]"
esito: "[rispettato | cambiato | abbandonato | aperto]"
motivo: "[Perché è cambiato o è stato abbandonato.]"  # facoltativo
fonte: "[docs/specifica.md §2]"
```

<!-- vincolo: tempo, budget, hardware, leggi… natura: tempo | budget | tecnico | hardware | legale | altro -->

```vincolo
testo: "[Il vincolo e quanto ha pesato sulle scelte.]"
natura: "[tecnico]"  # facoltativo
fonte: "[docs/adr/0001.md]"
```

<!-- alternativa: cosa esisteva già e perché non bastava. -->

```alternativa
nome: "[Nome del prodotto o dell'approccio]"
url: "[https://…]"  # facoltativo
testo: "[Cosa fa.]"
limite: "[Perché non bastava.]"
fonte: "[README.md]"
```

<!-- contributo: cosa porta di nuovo il progetto rispetto alle alternative. -->

```contributo
testo: "[Cosa c'è di nuovo o di diverso.]"
fonte: "[README.md]"
```

## Architettura {#architettura}

<!-- componente: un pezzo del sistema. percorso: la cartella nel repository. -->

```componente
nome: "[Nome del componente]"
responsabilita: "[Cosa fa e cosa non fa.]"
tecnologie: ["[tecnologia]"]  # facoltativo
percorso: "[src/engine/]"  # facoltativo
fonte: "[ARCHITECTURE.md]"
```

<!-- flusso: una sequenza che attraversa i componenti, almeno due passi. -->

```flusso
nome: "[Nome del flusso]"
passi: ["[Primo passo]", "[Secondo passo]"]
testo: "[Cosa succede quando qualcosa va storto.]"  # facoltativo
fonte: "[src/…]"
```

<!-- modello-dati: entità e relazioni; schema: un estratto (SQL, Prisma, tipi), se aiuta. -->

```modello-dati
nome: "[Nome del modello]"
testo: "[Le entità principali e come si legano.]"
schema: "[estratto dello schema]"  # facoltativo
fonte: "[prisma/schema.prisma]"
```

<!-- infrastruttura: dove gira e come arriva online. -->

```infrastruttura
testo: "[Hosting, deploy, ambienti.]"
servizi: ["[servizio]"]  # facoltativo
fonte: "[.github/workflows/deploy.yml]"
```

<!-- dispositivo: hardware che fa parte del progetto. quantita: un numero, o un intervallo a parole. -->

```dispositivo
nome: "[Telefono Android, PC, sensore…]"
ruolo: "[Cosa fa nel sistema.]"
quantita: "[numero]"  # facoltativo
fonte: "[docs/…]"
```

<!-- integrazione: un servizio esterno e a cosa serve. -->

```integrazione
nome: "[Nome del servizio]"
uso: "[A cosa serve e cosa succede se non risponde.]"
url: "[https://…]"  # facoltativo
fonte: "[src/lib/…]"
```

<!-- sicurezza: autenticazione, dati personali, minacce considerate. -->

```sicurezza
testo: "[Come il progetto protegge utenti e dati.]"
fonte: "[src/lib/security.ts]"
```

## Metodo {#metodo}

<!-- algoritmo: il cuore di un calcolo, con pseudocodice e complessità se ci sono. -->

```algoritmo
nome: "[Nome dell'algoritmo]"
testo: "[Cosa calcola e come, in parole.]"
pseudocodice: "[pseudocodice]"  # facoltativo
complessita: "[O(n log n)]"  # facoltativo
fonte: "[src/…]"
```

<!-- meccanica: una regola di gioco, di interazione o di processo. -->

```meccanica
nome: "[Nome della meccanica]"
testo: "[Come funziona e perché è fatta così.]"
fonte: "[docs/…]"
```

<!-- formula: in LaTeX, con il significato dei simboli. -->

```formula
nome: "[Nome della formula]"
latex: "[E = mc^2]"
testo: "[Cosa significa ogni simbolo e dove si usa.]"
fonte: "[src/…]"
```

<!-- codice: un frammento che merita di essere letto, al massimo 60 righe. file: facoltativo se la fonte è già il file. -->

```codice
titolo: "[Cosa mostra il frammento]"
linguaggio: "[typescript]"
file: "[src/…]"  # facoltativo
codice: "[il codice]"
testo: "[Perché è interessante.]"
permalink: "[https://github.com/…/blob/<commit>/src/…#L10-L30]"  # facoltativo
fonte: "[src/…]"
```

<!-- modello-ia: un modello di IA usato dal prodotto (non per scriverlo: quello è sviluppo-ia). -->

```modello-ia
modello: "[Nome del modello]"
fornitore: "[Fornitore]"  # facoltativo
compito: "[Cosa fa nel prodotto.]"
testo: "[Come è usato: input, output, controlli.]"  # facoltativo
prompt: "[Riassunto del prompt o percorso del file]"  # facoltativo
costo:  # facoltativo
  valore: "[numero]"
  valuta: "[EUR | USD]"
  per: "[chiamata, sessione, mese…]"
fonte: "[src/ai/…]"
```

## Decisioni {#decisioni}

<!--
decisione: una scelta che ha dato forma al progetto. Una decisione superata resta, con
stato: sostituita e sostituita-da: l'id della decisione nuova. stato: attiva | sostituita | ritirata
-->

```decisione
id: "[nome-della-decisione]"  # facoltativo
titolo: "[La decisione in poche parole]"
contesto: "[La situazione che chiedeva una scelta.]"  # facoltativo
scelta: "[Cosa si è scelto.]"
alternative: ["[Alternativa scartata]"]  # facoltativo
motivo: "[Perché questa e non le altre.]"
conseguenze: "[Cosa ha reso facile e cosa difficile.]"  # facoltativo
data: "[AAAA-MM-GG]"  # facoltativo
stato: "[attiva | sostituita | ritirata]"  # facoltativo
sostituita-da: "[id-della-decisione-nuova]"  # facoltativo
fonte: "[docs/adr/0003.md]"
```

## Dati {#dati}

<!-- dataset: dati che il progetto usa o produce. origine: da dove vengono. -->

```dataset
nome: "[Nome del dataset]"
testo: "[Cosa contiene e a cosa serve.]"
origine: "[Da dove vengono i dati]"
licenza: "[Licenza]"  # facoltativo
dimensione: "[10.000 righe, 2 GB…]"  # facoltativo
raccolta: "[Come sono stati raccolti o generati.]"  # facoltativo
fonte: "[data/README.md]"
```

## Analisi {#analisi}

<!--
misura: un numero misurato davvero. evidenza: misurato | surrogato | stimato. data: quando è
stata fatta; se il documento non lo dice, la data del commit che ha scritto il numero. ambiente:
dove (per una prestazione serve, per un conteggio no). riproduci: il comando che la rifà, se c'è.
I numeri si scrivono senza virgolette (120, 1.5).
-->

```misura
metrica: "[Tempo di risposta p95]"
valore: "[numero]"
unita: "[ms]"
evidenza: "[misurato | surrogato | stimato]"
metodo: "[Come è stata fatta la misura.]"
ambiente: "[Dove: macchina, rete, versione.]"  # facoltativo
data: "[AAAA-MM-GG]"
campione: "[200 richieste, 5 partite…]"  # facoltativo
riproduci: "[npm run bench]"  # facoltativo
fonte: "[docs/bench/…]"
```

<!-- confronto: una tabella; ogni riga ha un valore per colonna (null se manca). -->

```confronto
titolo: "[Cosa si confronta]"
colonne: ["[Colonna]", "[Colonna]"]
righe:
  - ["[valore]", "[valore]"]
metodo: "[Come sono stati ottenuti i valori.]"  # facoltativo
data: "[AAAA-MM-GG]"  # facoltativo
nota: "[Come leggere la tabella.]"  # facoltativo
fonte: "[Balance/results/…]"
```

<!--
serie: dati per un grafico, in un CSV in dati/ con l'intestazione e il punto per i decimali.
Il portfolio disegna il grafico con i suoi colori. grafico: linee | barre | punti | area
-->

```serie
titolo: "[Titolo del grafico]"
file: "[dati/serie.csv]"
grafico: "[linee | barre | punti | area]"
x:
  colonna: "[colonna]"
  etichetta: "[Etichetta dell'asse]"
  unita: "[unità]"  # facoltativo
y:
  - colonna: "[colonna]"
    etichetta: "[Etichetta della serie]"
    unita: "[unità]"  # facoltativo
metodo: "[Come sono stati raccolti i dati.]"
data: "[AAAA-MM-GG]"
fonte: "[script o file da cui vengono]"
```

<!-- qualita: test, accessibilità, prestazioni, sicurezza, revisioni del codice. aspetto: test | accessibilita | prestazioni | sicurezza | revisione | altro -->

```qualita
aspetto: "[test]"
testo: "[Cosa è controllato e come.]"
strumento: "[Vitest, Playwright, Lighthouse…]"  # facoltativo
valore: "[312 test, copertura 84%…]"  # facoltativo
data: "[AAAA-MM-GG]"  # facoltativo
fonte: "[.github/workflows/ci.yml]"
```

<!-- prova-utenti: playtest, test d'uso, interviste. -->

```prova-utenti
titolo: "[Nome della prova]"
partecipanti: "[numero]"  # facoltativo
metodo: "[Come si è svolta.]"
risultati: "[Cosa è emerso e cosa è cambiato dopo.]"
data: "[AAAA-MM-GG]"
fonte: "[Feedback/…]"
```

<!-- costo: quanto costa tenerlo in piedi. periodo: mese | anno | una-tantum | per-uso -->

```costo
voce: "[Hosting, API, licenze…]"
valore: "[numero]"
valuta: "[EUR | USD]"
periodo: "[mese]"
data: "[AAAA-MM-GG]"
fonte: "[fattura, dashboard…]"
```

<!-- esperimento: una prova con un esito, anche fallita. esito: riuscito | fallito | parziale -->

```esperimento
titolo: "[Nome dell'esperimento]"
ipotesi: "[Cosa ci si aspettava.]"  # facoltativo
testo: "[Cosa è stato provato.]"
esito: "[riuscito | fallito | parziale]"
risultato: "[Cosa è successo e cosa ne è venuto.]"
data: "[AAAA-MM-GG]"  # facoltativo
fonte: "[docs/…]"
```

## Processo {#processo}

<!-- tappa: un momento della storia del progetto. -->

```tappa
data: "[AAAA-MM-GG]"
titolo: "[Prima versione online, primo playtest…]"
testo: "[Cosa è successo.]"  # facoltativo
fonte: "[git log, tag v1.0.0]"
```

<!-- tempo: quanto lavoro è servito. quantita.unita: ore | giorni | settimane | mesi -->

```tempo
testo: "[Quanto tempo e con quale ritmo.]"
quantita:  # facoltativo
  valore: "[numero]"
  unita: "[settimane]"
fonte: "[git log]"
```

<!--
sviluppo-ia: come è stato costruito con l'IA. conversazioni: quelle che hanno deciso qualcosa,
con il link pubblico o il file esportato in conversazioni/.
-->

```sviluppo-ia
strumenti: ["[Claude Code]"]
testo: "[Cosa ha fatto l'IA e cosa il proprietario.]"
quota: "[Quanta parte del codice, se si sa.]"  # facoltativo
conversazioni:  # facoltativo
  - titolo: "[A cosa è servita]"
    url: "[https://…]"  # facoltativo
    file: "[conversazioni/avvio.md]"  # facoltativo
    messaggi: "[numero]"  # facoltativo
fonte: "[CLAUDE.md, storia dei commit]"
```

<!-- lezione: cosa ha insegnato il progetto, cosa si rifarebbe diversamente. -->

```lezione
testo: "[La lezione.]"
fonte: "[proprietario]"
```

## Limiti e sviluppi {#limiti}

<!-- limite: cosa il progetto non fa o fa male, oggi. -->

```limite
testo: "[Il limite.]"
fonte: "[docs/…]"
```

<!-- rischio: cosa potrebbe andare storto. -->

```rischio
testo: "[Il rischio.]"
fonte: "[docs/…]"
```

<!-- sviluppo-futuro: dove andrà. stato: idea | pianificato | in-corso -->

```sviluppo-futuro
testo: "[Lo sviluppo.]"
stato: "[idea | pianificato | in-corso]"  # facoltativo
fonte: "[ROADMAP.md]"
```

## Media e design {#media}

<!--
immagine: un file in media/ (AVIF, WebP, PNG, JPEG o SVG, al più 5 MB). La copertina è 16:9,
almeno 1600×900. ruolo: copertina | screenshot | foto | illustrazione | grafico | altro.
origine: come è stata fatta; diritti: di chi è e con che licenza.
-->

```immagine
file: "[media/copertina.png]"
ruolo: "[copertina]"
alt: "[Cosa si vede, per chi non la vede.]"
didascalia: "[Didascalia]"  # facoltativo
origine: "[Screenshot di https://… del AAAA-MM-GG]"
diritti: "[Del proprietario]"
```

<!-- video: solo come link (niente file video nel repository). -->

```video
titolo: "[Titolo del video]"
url: "[https://…]"
durata: "[1:30]"  # facoltativo
didascalia: "[Didascalia]"  # facoltativo
origine: "[Come è stato fatto]"
diritti: "[Del proprietario]"
```

<!--
diagramma: sempre con il sorgente (Mermaid, D2, Graphviz o PlantUML in diagrammi/, oppure
Mermaid scritto in `mermaid`), e con l'SVG esportato se puoi. Niente script e niente
foreignObject nell'SVG: da Mermaid si esporta con htmlLabels: false.
-->

```diagramma
titolo: "[Titolo del diagramma]"
alt: "[Cosa mostra, in una frase.]"
didascalia: "[Didascalia]"  # facoltativo
sorgente: "[diagrammi/architettura.mmd]"  # facoltativo
mermaid: "[flowchart LR …]"  # facoltativo
svg: "[diagrammi/architettura.svg]"  # facoltativo
fonte: "[ARCHITECTURE.md]"
```

<!-- identita-visiva: stile, palette e caratteri, se il progetto ne ha una propria. -->

```identita-visiva
testo: "[Lo stile e da dove viene.]"
colori: ["[#rrggbb]"]  # facoltativo
font:  # facoltativo
  - nome: "[Nome del carattere]"
    licenza: "[SIL OFL]"  # facoltativo
fonte: "[Branding/…]"
```

## Riferimenti {#riferimenti}

<!-- riferimento: articoli, libri, documentazione, ispirazioni, librerie e asset di terzi. natura: articolo | libro | documentazione | ispirazione | libreria | asset | font | altro -->

```riferimento
titolo: "[Titolo]"
natura: "[ispirazione]"
url: "[https://…]"  # facoltativo
autori: "[Autori]"  # facoltativo
anno: "[anno]"  # facoltativo
licenza: "[Licenza, per librerie e asset]"  # facoltativo
nota: "[Cosa c'entra con il progetto.]"  # facoltativo
```

## Riservato {#riservato}

<!-- Mai in pagina. non-pubblicare: un divieto per chi scrive la pagina. -->

```non-pubblicare
testo: "[Cosa non va detto: un nome, un numero, un dettaglio.]"
motivo: "[Perché.]"  # facoltativo
```

<!-- domanda: quello che non sai e che solo il proprietario può dire. -->

```domanda
testo: "[La domanda.]"
contesto: "[Perché serve saperlo.]"  # facoltativo
```

## Approfondimenti {#approfondimenti}

<!-- approfondimento: quello che non sta in nessun tipo. Il testo è Markdown. -->

```approfondimento
titolo: "[Titolo]"
testo: "[Il contenuto.]"
fonte: "[docs/…]"
tema: "[id-del-tema]"  # facoltativo
```
