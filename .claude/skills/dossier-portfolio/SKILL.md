---
name: dossier-portfolio
description: Scrive o aggiorna portfolio/dossier.md, il dossier di questo progetto per il portfolio ultimoconfine.com, cioè i fatti, le scelte, le misure e le immagini da cui il portfolio scrive la pagina del progetto. Da usare quando il proprietario chiede il dossier (o la "scheda per il portfolio"), e dopo un cambiamento che il portfolio deve sapere: una pubblicazione, uno stack nuovo, un cambio di stato, una misura o una decisione nuova.
---

# Dossier per il portfolio

Il portfolio del proprietario (ultimoconfine.com) ha una pagina per ogni progetto, scritta come un
piccolo paper tecnico: problema, architettura, scelte, analisi. La pagina non la scrivi tu. Tu
scrivi il **dossier**: tutto quello che questo progetto ha da raccontare, con le fonti. Dal dossier
il portfolio scrive la pagina con il suo modello e il suo tono, e sceglie cosa mostrare.

Il formato è `modello.md`, in questa cartella: è il catalogo completo dei tipi di dato (formato 1).
Questa skill e il modello arrivano dal repository del portfolio (`apps/site/modelli/dossier-portfolio/`):
non cambiarli qui, chiedi al proprietario di aggiornarli da lì.

## Cosa produrre

```text
portfolio/
  dossier.md          il dossier, dal modello
  media/              copertina, screenshot, foto (AVIF, WebP, PNG, JPEG, SVG; al più 5 MB)
  diagrammi/          sorgenti (Mermaid, D2, Graphviz, PlantUML) ed SVG esportati
  dati/               CSV per i grafici
  conversazioni/      conversazioni con l'IA esportate, se il proprietario le dà
```

## 1. Raccogli

Fonti, nell'ordine:

1. quello che dice il proprietario;
2. i documenti del repository: README, CLAUDE.md o AGENTS.md, specifiche, ADR e decisioni,
   changelog, note di revisione e di playtest;
3. il codice e la configurazione: manifest dei pacchetti, deploy, CI, test, benchmark, script;
4. la storia di git: il primo commit (`inizio`), i tag e i deploy (`pubblicato`), le tappe;
5. il prodotto: il sito o l'app, se puoi aprirli (per gli screenshot e per come si presenta).

Leggi davvero: lo stack si legge nei manifest, non si deduce; una data si prende da un commit, da
un tag o da un deploy, non si stima.

## 2. Scrivi

- Parti da una copia di `modello.md` in `portfolio/dossier.md`. Tieni solo i campi e i blocchi per
  cui hai materiale vero; togli le famiglie vuote, ma non cambiarne l'ordine.
- **Più materiale è meglio**: il portfolio sceglie. Una `decisione` per ogni scelta che ha dato
  forma al progetto, una `misura` per ogni numero, un `componente` per ogni pezzo. Le peculiarità
  del progetto contano: meccaniche di gioco, hardware, committenti, requisiti cambiati,
  esperimenti falliti. Quello che non sta in nessun tipo va in un `approfondimento`.
- **Ogni dato ha una fonte** (`fonte`): un file con la riga se serve, un URL, un commit, o
  `proprietario` se l'ha detto lui. **Mai un dato inventato**: quello che non sai diventa una
  `domanda` nella famiglia Riservato.
- **`evidenza`** dice come lo sai: `letto` nel codice o nei documenti, `misurato`, `surrogato`
  (misurato su qualcosa che somiglia al vero), `dichiarato` dal proprietario, `stimato`. In una
  `misura` è obbligatoria.
- **Sezioni dedicate**: se il progetto ha una parte che merita una sezione sua (un sottosistema, un
  ciclo di sviluppo particolare, una ricerca), dichiarala in `temi` nel frontmatter e segna i suoi
  blocchi con `tema: <id>`. I blocchi restano nelle loro famiglie (componenti in Architettura,
  misure in Analisi, diagrammi in Media e design…): il portfolio li raccoglie sotto il titolo del
  tema. Una sezione dedicata vuole materiale completo: descrizione, diagrammi, decisioni, analisi.
- Le **decisioni superate restano**: `stato: sostituita` e `sostituita-da` con l'`id` di quella
  nuova. La storia delle scelte è parte del racconto. Ogni decisione ha un `motivo`: se le fonti non
  dicono perché fu presa, scrivi proprio questo nel `motivo` e aggiungi una `domanda`.
- Ogni **misura** ha una `data`: se il documento non la dice, quella del commit che ha scritto il
  numero (`git log -S <numero> -- <file>`). L'`ambiente` (dove è stata misurata) serve per una
  prestazione, non per un conteggio.
- **Riassumi e cita**: il dossier deve bastare a sé stesso (il portfolio legge solo `portfolio/`),
  ma un ADR o una specifica si riassumono, con il percorso nella `fonte`, non si copiano.
- In italiano, preciso e neutro: frasi complete, fatti concreti, niente toni da pubblicità. Il tono
  della pagina lo decide il portfolio.
- YAML: i testi con l'apostrofo tra virgolette doppie; i testi lunghi con `|` e il testo sotto,
  rientrato; i numeri senza virgolette (`valore: 120`). Dentro i testi va bene il Markdown
  (corsivo, `codice`, link).

## 3. Immagini, diagrammi e dati

- **Copertina** (`immagine` con `ruolo: copertina`): 16:9, almeno 1600×900. Uno screenshot del
  prodotto nel suo momento migliore, o un'immagine del progetto. `alt` descrive cosa si vede.
- **Screenshot**: se puoi aprire il prodotto con un browser (Playwright), scattali tu, a
  `deviceScaleFactor: 2`; scrivi in `origine` l'URL e la data.
- **Diagrammi**: sempre il sorgente (in `diagrammi/` o nel campo `mermaid`); l'SVG esportato se
  nell'ambiente c'è un modo di farlo. Mai script né `foreignObject` dentro un SVG: da Mermaid si
  esporta con `htmlLabels: false`, altrimenti le etichette diventano HTML e il portfolio lo rifiuta.
- **Grafici**: i dati, non le immagini. Un CSV in `dati/` con l'intestazione e il punto per i
  decimali, e un blocco `serie` che dice quali colonne disegnare. Il portfolio disegna il grafico
  con i suoi colori. Le tabelle sono blocchi `confronto`.
- **Video**: solo come link.
- **Diritti**: solo immagini del proprietario o con una licenza che ne permette l'uso; scrivila in
  `diritti`.
- **Le regole del repository valgono anche qui**: se le immagini vanno in Git LFS, committale così
  (il portfolio scarica il contenuto, e rifiuta un puntatore LFS rimasto senza file). Se
  nell'ambiente il push LFS non passa, usa un formato che il `.gitattributes` non manda in LFS
  (spesso WebP o AVIF), senza cambiare il `.gitattributes`.

## 4. Riservatezza

Il dossier può finire in un repository pubblico.

- **Mai segreti**: token, chiavi, password, URL con credenziali, indirizzi interni. Il portfolio
  rifiuta un dossier che ne contiene.
- **Mai dati personali di terzi** senza che il proprietario lo dica.
- **Committente**: `citabile: true` solo se sai che si può nominare. Nel dubbio `false`, e una
  `domanda`.
- `riservato: true` su un blocco che serve a capire il progetto ma non va pubblicato; un blocco
  `non-pubblicare` per un divieto esplicito ("non dire quante stanze ha la casa").

## 5. Controlla

Il portfolio rifiuta il dossier se uno di questi punti non torna:

- frontmatter con `formato: 1`, `slug`, `nome`, `stato`, `tipo` e `stack` (con la fonte di ogni voce);
- una `sintesi` (20–300 caratteri), almeno un `problema` e un `pubblico`, non riservati;
- nessun segnaposto tra parentesi quadre rimasto;
- famiglie nell'ordine del modello, ogni blocco nella sua famiglia, niente testo fuori dai blocchi
  (i commenti `<!-- -->` vanno bene);
- campi solo tra quelli del modello per quel tipo, con i valori ammessi, e tutti quelli
  obbligatori (nel modello, quelli senza `# facoltativo`): per esempio `motivo` nelle decisioni,
  `data` ed `evidenza` nelle misure;
- ogni file citato esiste in `portfolio/`, con il percorso relativo a `portfolio/`
  (`media/copertina.png`), e ogni file in `portfolio/` è citato da un blocco;
- `id` unici, `sostituita-da` che punta a una decisione che c'è, ogni `tema` dichiarato in `temi`.

Se nell'ambiente c'è anche il repository del portfolio, lo stesso controllo si lancia da lì:
`pnpm dossier <percorso di questo repository>`.

## 6. Consegna

Commit sul branch di lavoro, messaggio `Dossier per il portfolio` (o `Aggiorna il dossier per il
portfolio`). Nel resoconto per il proprietario: cosa c'è nel dossier (quante decisioni, misure,
immagini), le `domanda` rimaste, cosa manca (la copertina, una data) e che il portfolio lo importa
con `pnpm nuovo-progetto --da <owner>/<repo>`.

## Aggiornare un dossier che c'è già

Modificalo invece di riscriverlo: tieni gli `id` dei blocchi, aggiungi i blocchi nuovi, segna le
decisioni superate invece di cancellarle, aggiorna `aggiornato` nel frontmatter. Il portfolio
confronta il dossier nuovo con la copia che ha e mostra cosa è cambiato.
