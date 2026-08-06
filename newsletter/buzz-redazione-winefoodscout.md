# Buzz come redazione di WineFoodScout — playbook operativo

Documento di lavoro (non da pubblicare). Come usare Buzz per produrre la newsletter
settimanale, partendo da quello che hai già installato.

---

## Il principio: la skill è già il mansionario

Questo è il punto che cambia tutto, e non è ovvio leggendo gli articoli su Buzz.

Gli agenti di Buzz non sono modelli generici. Girano attraverso un **harness** — nel
tuo caso **Claude Code**, collegato via ACP al tuo abbonamento esistente. Il che
significa che un agente Buzz che gira sulla tua macchina **vede le skill che hai già
in `~/.claude/skills/`**:

| Skill che hai già | Diventa il mansionario di |
|---|---|
| `winefoodscout` | l'agente che fa la rassegna e scrive la newsletter |
| `critico` | l'agente che rilegge prima della pubblicazione |
| `nova` / `horizon` | l'agente per i pezzi di approfondimento |

Non devi riscrivere la piramide Milano → Lombardia → Italia, né le regole d'oro
sull'affidabilità, né lo stile di `references/stile.md`. Sono già scritti. In Buzz
scrivi solo **chi è** l'agente e **quando** deve attivarsi; il *come* lo prende dalla
skill.

Questo è il vero guadagno rispetto alla chat singola: oggi ogni run riparte da zero e
lo scouting è un'unica sessione monolitica. In Buzz diventa una catena di montaggio
con passaggi separati e tracciabili, e ogni passaggio ha un responsabile con un nome.

---

## Setup — realisticamente 30 minuti, non 5

1. **Scarica l'app** da buzz.xyz (macOS/Linux/Windows) e crea il workspace sul relay
   ospitato da Block. Gratuito, in beta.
2. **Collega Claude Code.** Buzz rileva da solo gli harness già installati sulla
   macchina e li propone. Nessuna riga di codice: usa l'abbonamento e la fatturazione
   che hai già.
3. **Scegli il modello di default — e qui attenzione.** C'è un bug noto (issue #2265
   sul repo di Block): se il modello di default richiede crediti a consumo, gli agenti
   risultano *online*, ricevono le menzioni e **non rispondono mai**, senza errore.
   Silenzio totale. Imposta come default un modello incluso nel piano (Sonnet o
   Haiku); tieni il modello grosso per il singolo agente che ne ha bisogno.
4. **Conosci la squadra in omaggio.** Il workspace nasce con tre agenti starter:
   **Bumble** (ricerca), **Honey** (scrittura), **Fizz** (costruzione). Usali per
   capire il meccanismo, poi sostituiscili con i tuoi: sono generalisti, non sanno
   nulla di Franciacorta.

Regola d'oro di Buzz da tenere a mente: **gli agenti agiscono solo se taggati con @**.
Un canale con cinque agenti non diventa un vociare continuo — ma vuol dire anche che
niente parte da solo se non lo chiedi.

---

## La redazione: quattro canali, quattro assunzioni

### Canali

- **`#rassegna`** — il flusso grezzo. Ci finiscono le notizie trovate, giorno per
  giorno. È il tuo tavolo di lavoro, non un prodotto finito.
- **`#agenda`** — solo appuntamenti futuri: Milano Wine Week, Bottiglie Aperte,
  anteprime di Franciacorta e Valtellina, Vinitaly. Separato dalla rassegna perché ha
  una vita più lunga di sette giorni.
- **`#newsletter`** — dove si scrive, si rilegge e si approva l'uscita.
- **`#verifiche`** — il canale scomodo: date non confermate, notizie viste su un solo
  canale, sospetti di advertorial. Serve ad avere un posto dove le cose *non sicure*
  restano visibili invece di scivolare dentro il pezzo.

### Agenti

**@scout** — *rassegna quotidiana*
Istruzioni: «Usa la skill winefoodscout. Ogni volta che vieni taggato in #rassegna,
cerca le notizie delle ultime 24 ore secondo la piramide Milano → Lombardia → Italia.
Per ogni notizia: titolo, data verificata, fonte, due righe di fatto. **Nessun
commento ironico** — quello lo scrive Roberto. Le notizie con data non confermata o
con una sola fonte vanno segnalate in #verifiche, non in #rassegna.»
Modello: Sonnet. È lavoro di raccolta, non serve il fuoriclasse.

**@agenda** — *il maggiordomo del calendario*
Istruzioni: «Monitora eventi, fiere, anteprime e scadenze delle prossime 6 settimane
su Milano e Lombardia. Pubblica in #agenda solo cose nuove rispetto a quanto già
presente nel canale. Data, luogo, se serve accredito stampa.»
Modello: Haiku. È il compito più meccanico dei quattro.

**@editor** — *la penna*
Istruzioni: «Usa la skill winefoodscout, sezione formato e voce. Quando sei taggato in
#newsletter, prendi il contenuto di #rassegna della settimana e monta la newsletter nel
formato a sezioni. Scrivi i fatti e la struttura; per i commenti ironici lascia un
segnaposto `[commento]`. Non inventare mai una notizia, una data o un premio non
presente in #rassegna.»
Modello: il migliore che hai. È l'unico punto dove la qualità del modello si vede
davvero.

**@critico** — *il cane da guardia*
Istruzioni: «Usa la skill critico. Rileggi la bozza in #newsletter cercando: date non
verificate, notizie con una sola fonte, aggettivi ornamentali vuoti, toni da AI
generica, e qualunque frase che faccia sembrare che Roberto sia stato di persona da
qualche parte dove non è stato. Elenca i problemi, non riscrivere il pezzo.»
Modello: Sonnet.

Quest'ultimo merita una nota: è l'agente che ti protegge dall'errore più costoso di
tutta la catena. Un premio attribuito alla cantina sbagliata o una data inventata, e
la credibilità che hai costruito se ne va — molto più in fretta di quanto la macchina
te l'abbia fatta risparmiare.

---

## Il ciclo settimanale

**Lun–ven, cinque minuti al giorno.** Tagghi `@scout` in #rassegna. Lui deposita.
Tu leggi passando e scarti quello che non vale — lo scarto resta lavoro tuo, perché è
giudizio, non ricerca.

**Mercoledì.** `@agenda` fa il giro degli appuntamenti. Una volta a settimana basta.

**Venerdì mattina, il montaggio.** `@editor` in #newsletter costruisce l'impianto sulla
rassegna della settimana. Ti restituisce una newsletter completa di fatti e struttura,
con i buchi `[commento]` da riempire.

**Venerdì, la parte che resta tua.** Riempi i commenti. È l'unico pezzo che non
delegherei mai: l'ironia è la firma, e un'ironia generata è riconoscibile a un
chilometro — suona come una battuta spiegata da qualcun altro.

**Venerdì pomeriggio.** `@critico` rilegge. Correggi. Esce.

Il risparmio non è "la newsletter si scrive da sola". È che le tre ore di rassegna
sparse in cinque giorni diventano venti minuti, e la scrittura parte da un tavolo già
apparecchiato invece che da un foglio bianco.

---

## Tenere a bada i consumi

Il consumo di token è il punto dove Buzz è ancora acerbo — Block stessa lo dichiara
apertamente. Quattro accorgimenti che fanno la differenza:

1. **Modelli asimmetrici.** Haiku per l'agenda, Sonnet per scout e critico, il modello
   grosso solo per l'editor. Non tutti i colleghi hanno bisogno dello stesso stipendio.
2. **Finestre strette.** «Ultime 24 ore» per lo scout quotidiano, non «ultima
   settimana» ripetuto ogni giorno: cinque run che rifanno lo stesso lavoro sono
   cinque volte il conto.
3. **Menzioni mirate.** Gli agenti partono solo se taggati: è una tutela, usala. Tagga
   uno alla volta, non tutto il canale.
4. **Canali separati.** Un agente legge la storia del canale in cui vive. Tenere
   #rassegna e #newsletter distinti evita che l'editor si rilegga ogni volta mesi di
   materiale grezzo.

---

## Cosa non delegare

- **Il giudizio.** Quale notizia merita di stare in newsletter e quale no.
- **L'ironia.** È la firma. Vedi sopra.
- **La verifica finale su premi, classifiche e date.** Tre Bicchieri, Chiocciole,
  stelle Michelin, 50 Top Italy: fonte ufficiale, occhio umano. Sempre.
- **I rapporti.** Un produttore che ti scrive vuole una risposta tua.

---

## I limiti veri, detti chiaramente

Buzz è nato il 21 luglio 2026 ed è dichiaratamente pre-1.0 — la stessa Block scrive
«not finished» nel README, e TechCrunch consiglia di non trasferirci ancora un team.
Nei primi giorni il relay ospitato ha faticato sotto il traffico e diversi utenti si
sono incagliati nella registrazione. La federazione tra relay — cioè la parte
davvero decentralizzata — è sulla roadmap, non spedita. Il gratuito è un fatto della
fase di lancio, non una promessa contrattuale: listini e limiti d'uso non sono ancora
stati pubblicati.

Verdetto: ci monterei sopra il flusso della newsletter, perché se domani sparisse
avresti perso qualche ora di configurazione e nient'altro — le skill restano tue e
girano anche senza Buzz. Non ci metterei niente di cui non esista una copia altrove.
Come una cantina in affitto: ottima finché regge, ma le bottiglie migliori le tieni
a casa.

---

**Fonti verificate:** TechCrunch (21/07/2026) · Block Engineering Blog · README e
issue #2265 del repo block/buzz · The Next Web · TechRadar · aibrew.io
