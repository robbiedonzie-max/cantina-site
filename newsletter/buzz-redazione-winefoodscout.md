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

**I tempi veri:** il workspace collegato sta in mezz'ora. La redazione completa —
quattro canali, quattro agenti, istruzioni scritte bene — è il lavoro di un pomeriggio.
Dopodiché dalla domanda al briefing sono cinque minuti, tutti i giorni.

---

## L'istruzione che fa la differenza

Se da tutto questo documento tieni una cosa sola, tieni questa.

La differenza tra un agente che ti fa fare una figuraccia e uno di cui ti puoi fidare
non è il modello, non è il prompt elegante, non è la temperatura. È **una singola
istruzione**: l'obbligo di dichiarare cosa non è riuscito a verificare.

Un agente lasciato libero riempie i buchi. Non per malizia: perché gli hai chiesto
dieci notizie e ne ha trovate otto solide, e le due mancanti le arrotonda. Nel tuo
mestiere quelle due sono un Tre Bicchieri attribuito alla cantina sbagliata.

Da mettere nelle istruzioni di **ogni** agente che raccoglie notizie:

> «"Non lo so" è una risposta accettabile. Inventare non lo è. Chiudi ogni briefing
> con una sezione **NON VERIFICATO** in cui elenchi: le notizie trovate ma non
> confermate da una fonte affidabile, le date incerte, i premi e i punteggi visti su
> una sola fonte non ufficiale, le cose che sembrano advertorial. Preferisco sei
> notizie solide più tre dubbi dichiarati, che dieci notizie di cui due inventate.
> Se in una settimana ricca la sezione NON VERIFICATO è vuota, non hai lavorato
> bene: rileggi.»

L'ultima riga è la più importante. Una lista dei dubbi sempre vuota non è un agente
bravo: è un agente che ha smesso di guardare. Il vuoto lì dentro è un allarme, non un
complimento — come una carta dei vini senza un solo errore di annata: o è perfetta, o
non l'ha controllata nessuno.

Questa istruzione è anche il motivo per cui esiste il canale `#verifiche` qui sotto:
i dubbi devono avere un posto dove vivere, altrimenti scivolano dentro il pezzo.

---

## Setup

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
5. **Dagli una faccia.** Sembra una civetteria e non lo è: un agente con nome e foto
   profilo lo tratti come un collega, e a un collega dai istruzioni migliori di quelle
   che daresti a un campo di testo. Al tuo scout metti un cane da tartufi.

Regola d'oro di Buzz da tenere a mente: **gli agenti agiscono solo se taggati con @**.
Un canale con cinque agenti non diventa un vociare continuo — ma vuol dire anche che
niente parte da solo se non lo chiedi. (Sui limiti dell'automazione, vedi più sotto.)

---

## La redazione: quattro canali, quattro assunzioni

### Canali

- **`#rassegna`** — il flusso grezzo. Ci finiscono le notizie trovate, giorno per
  giorno. È il tuo tavolo di lavoro, non un prodotto finito.
- **`#agenda`** — solo appuntamenti futuri: Milano Wine Week, Bottiglie Aperte,
  anteprime di Franciacorta e Valtellina, Vinitaly. Separato dalla rassegna perché ha
  una vita più lunga di sette giorni.
- **`#newsletter`** — dove si scrive, si rilegge e si approva l'uscita.
- **`#verifiche`** — il canale scomodo, dove atterra la sezione NON VERIFICATO. Serve
  ad avere un posto dove le cose dubbie restano visibili invece di scivolare nel pezzo.

### Agenti

**@scout** — *rassegna quotidiana*
Istruzioni: «Usa la skill winefoodscout. Ogni volta che vieni taggato in #rassegna,
cerca le notizie delle ultime 24 ore secondo la piramide Milano → Lombardia → Italia.
Per ogni notizia: titolo, data verificata, fonte, due righe di fatto. **Nessun
commento ironico** — quello lo scrive Roberto. Chiudi sempre con la sezione NON
VERIFICATO e copiala anche in #verifiche.»
Modello: Sonnet. È lavoro di raccolta, non serve il fuoriclasse.

**@agenda** — *il maggiordomo del calendario*
Istruzioni: «Monitora eventi, fiere, anteprime e scadenze delle prossime 6 settimane
su Milano e Lombardia. Pubblica in #agenda solo cose nuove rispetto a quanto già
presente nel canale. Data, luogo, se serve accredito stampa e relativa scadenza.»
Modello: Haiku. È il compito più meccanico dei quattro.

**@editor** — *la penna*
Istruzioni: «Usa la skill winefoodscout, sezione formato e voce. Quando sei taggato in
#newsletter, prendi da #rassegna le notizie promosse con 🍷 e monta la newsletter nel
formato a sezioni. Scrivi i fatti e la struttura; per i commenti ironici lascia un
segnaposto `[commento]`. Non inventare mai una notizia, una data o un premio non
presente in #rassegna. Se una notizia che ti serve è in #verifiche, non usarla:
segnalamela.»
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

## I workflow: cosa parte da solo e cosa no

Qui c'è una cosa importante e poco raccontata. Buzz ha i **workflow**, che scattano su
cinque tipi di evento: messaggio pubblicato, **reazione aggiunta**, diff di codice,
webhook, e **orario (cron)**.

**Il trucco della reazione.** È il meccanismo editoriale più elegante che offre. Tu
leggi #rassegna sul telefono al bar e metti 🍷 sulle notizie che meritano la
newsletter. Il workflow le raccoglie. Il venerdì l'editor lavora solo su quelle. La
selezione — che è giudizio, cioè lavoro tuo — diventa un'emoji.

**Il limite da conoscere prima di illudersi.** Un workflow schedulato **non può
ancora risvegliare un agente**: non esiste un'azione "esegui agente" (è la issue #2702
sul repo, aperta). Quindi il cron può raccogliere dati e depositarli in un canale, ma
il *ragionamento* dell'agente su quei dati parte solo quando lo tagghi tu.

Tradotto per te: la rassegna delle 7 del mattino che ti aspetta già pronta al risveglio
oggi non si può fare. Il cron ti prepara la materia prima; il tag lo dai tu col caffè.
Cinque secondi di lavoro, ma vanno messi in conto — e chi racconta Buzz come «lavora
mentre dormi» sta vendendo un pezzo di roadmap per un prodotto finito.

---

## Sei lavori che un team di agenti fa e un chatbot no

La rassegna è il primo. Gli altri cinque sono le cose che oggi non fai perché da solo
non hai il tempo.

### 1. La rassegna con la lista dei dubbi
Già descritta sopra. La differenza col chatbot: il briefing arriva in un canale, resta
lì, è cercabile fra sei mesi, e l'editor di venerdì lo legge senza che tu debba
ricopiargli niente.

### 2. L'agenzia di marketing del blog
Tre agenti che si correggono a vicenda: **@trend** guarda cosa gira sui social del
vino (via Grok e Apify, gli script che hai già nella skill), **@copy** ne ricava tre
proposte di post per il blog, **@critico** le smonta prima che tu le veda. Tu scegli.

> *Incarico da incollare a @copy:* «Prendi i tre temi che @trend ha pubblicato in
> #social oggi. Per ognuno scrivi un post da 120 parole nella voce di
> winefoodfan.com — ironica, in prima persona, mai da comunicato stampa. Niente
> "imperdibile", niente "straordinario". Poi tagga @critico e chiedigli di stroncarli.»

### 3. I tuoi dati, non solo le notizie
Questo è il salto vero, e per te è a portata di mano più che per chiunque altro: hai
già un'app di gestione cantina. Un workflow schedulato deposita ogni giorno in un
canale i dati che ti interessano — nuove aperture a Milano, listini, carte dei vini
online, la tua stessa cantina — e gli agenti ragionano su **numeri tuoi**, non su
generici sentito dire. È la differenza tra «il Lugana sta crescendo» e «il Lugana in
carta nei nuovi locali milanesi è passato da 4 a 11 in sei mesi».

Il chatbot non può farlo per un motivo strutturale: non ha memoria di ieri.

### 4. Il progetto lungo in un canale solo
Un pezzo monografico — mettiamo l'Oltrepò Pavese, che meriterebbe un'inchiesta e non
un trafiletto — vive in `#oltrepo` per sei settimane. Ogni agente che entra legge tutto
lo storico e sa a che punto sei. Nessun «ti riassumo il contesto» all'inizio di ogni
sessione, che è esattamente il costo nascosto che ti fa rimandare i pezzi lunghi.

> *Incarico:* «Leggi tutto #oltrepo. Dimmi cosa manca all'inchiesta: quali produttori
> non ho ancora sentito, quali dati sulla denominazione non ho verificato, quale
> obiezione un lettore competente mi farebbe. Non scrivere il pezzo.»

### 5. Il dossier pre-evento
Dieci giorni prima di Milano Wine Week o Bottiglie Aperte: chi espone, quali novità
vale la pena assaggiare, quali banchi sono una perdita di tempo, scadenze degli
accrediti stampa, e un'agenda oraria realistica. È il lavoro che di solito fai la sera
prima, male e di fretta.

### 6. Il controllo incrociato
Due agenti sullo stesso testo con mandati opposti: uno cerca gli errori di fatto,
l'altro cerca le frasi che suonano di AI. Poi si leggono a vicenda. Non è ridondanza:
è che un agente solo, dopo aver scritto una cosa, tende a difenderla — come chiunque
rilegga la propria prosa a mezzanotte.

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
   materiale grezzo. Vale anche per i progetti lunghi: `#oltrepo` chiuso quando il
   pezzo esce.

---

## Il verdetto onesto

**Può prendersi in carico:** la raccolta, il monitoraggio del calendario, la prima
struttura di un pezzo, il fact-checking incrociato, la memoria di quello che hai già
scritto, la preparazione dei dossier. Cioè tutto il lavoro che oggi ti mangia le ore
senza chiedere in cambio giudizio.

**Non può, e non glielo darei:**
- **Il giudizio.** Quale notizia merita la newsletter e quale è rumore.
- **L'ironia.** È la firma. Un'ironia generata suona come una battuta spiegata da
  qualcun altro, e i lettori la sentono anche quando non saprebbero dire perché.
- **La verifica finale su premi, classifiche e date.** Tre Bicchieri, Chiocciole,
  stelle Michelin, 50 Top Italy: fonte ufficiale, occhio tuo. Sempre.
- **Il palato.** Ovvio, ma va detto: nessun agente ha mai bevuto niente.
- **I rapporti.** Un produttore che ti scrive vuole una risposta tua.

---

## I limiti veri, detti chiaramente

Buzz è nato il 21 luglio 2026 ed è dichiaratamente pre-1.0 — la stessa Block scrive
«not finished» nel README, e TechCrunch consiglia di non trasferirci ancora un team.
Nei primi giorni il relay ospitato ha faticato sotto il traffico e diversi utenti si
sono incagliati nella registrazione. L'azione «esegui agente» nei workflow schedulati
non esiste ancora. La federazione tra relay — la parte davvero decentralizzata — è
sulla roadmap, non spedita. Il gratuito è un fatto della fase di lancio, non una
promessa contrattuale: listini e limiti d'uso non sono ancora stati pubblicati.

Verdetto: ci monterei sopra il flusso della newsletter, perché se domani sparisse
avresti perso un pomeriggio di configurazione e nient'altro — le skill restano tue e
girano anche senza Buzz. Non ci metterei niente di cui non esista una copia altrove.
Come una cantina in affitto: ottima finché regge, ma le bottiglie migliori le tieni
a casa.

---

**Fonti verificate:** TechCrunch (21/07/2026) · Block Engineering Blog · README, issue
#2265 e issue #2702 del repo block/buzz · The Next Web · TechRadar · aibrew.io
