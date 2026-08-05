# Assets — Il Bosco di Mamma

Il gioco **funziona già così com'è**: se un file manca, viene disegnato un
segnaposto vettoriale. Aggiungi i PNG uno alla volta e ricarica la pagina —
non serve toccare il codice, basta che il nome del file corrisponda.

Tutti i file vanno in questa cartella (`projects/boscodimamma/assets/`).
Formato: **PNG con sfondo trasparente**. Le altezze indicate sono quelle a cui
il gioco scala l'immagine: falle almeno 2× per gli schermi retina.

## Personaggi

| File | Dimensione consigliata | Note |
|---|---|---|
| `mamma_run.png` | ✅ **fatto** — 484×374, 2 frame da 242×374 | Ciclo di camminata di profilo verso destra. I due frame sono allineati sul busto (si muovono solo le gambe) e appoggiano sulla stessa linea di terra. Se un giorno ne aggiungi altri, cambia `MAMMA_RUN_FRAMES` in `index.html`. |
| `mamma_jump.png` | ~150×220 (opzionale) | In salto, gambe raccolte. **Se manca**, il gioco usa il primo frame della camminata inclinato all'indietro: si vede bene lo stesso. |
| `mamma_duck.png` | ~200×130 (opzionale) | Accucciata / chinata a raccogliere. **Se manca**, il gioco schiaccia il frame della camminata. Uno sprite vero qui è la cosa che si nota di più: se vuoi fare un solo disegno in più, fai questo. |
| `turi.png` | ✅ **fatto** — 264×912 | Papà in piedi, tre quarti verso destra. La posizione dell'occhio è misurata e scritta in `index.html` nella costante `TURI_EYE` (`xf: 0.0985` dal centro, `yf: 0.9287` dai piedi): è da lì che partono i laser. **Se un giorno sostituisci questo file, rimisura quei due numeri**, altrimenti i laser partono dal mento. |

## Raccolta

| File | Dimensione | Note |
|---|---|---|
| `porcino.png` | ~110×110 | Fungo porcino. |
| `finferlo.png` | ~100×100 | Gallinaccio/finferlo, arancione. |
| `ovolo.png` | ~110×110 | Ovolo rosso: sta in alto, si prende saltando. |
| `erba.png` | ~100×100 | Erbette / erbe aromatiche. |
| `gomitolo.png` | ~110×110 | Gomitolo di lana. |
| `libro.png` | ~115×95 | Libro aperto o chiuso. |
| `sciarpa.png` | ~130×100 | Sciarpa ai ferri. |

## Pericoli

| File | Dimensione | Note |
|---|---|---|
| `orso.png` | ✅ **fatto** — 999×754 | Orso rivolto verso sinistra. Sfondo bianco e riga di terra rimossi. Viene disegnato 90×68 (`ds:1.03` in `KINDS`), cioè zampe esattamente sul terreno e ~5px di sporgenza per lato rispetto alla collisione: sembra grosso ma non ruba colpi. |
| `rovo.png` | ~150×110 | Cespuglio di rovi con more. |
| `ramo.png` | ~280×110 | Ramo basso che pende: si passa **abbassandosi**. |
| `vespe.png` | ~140×100 | Sciame di vespe/api. |

## Sfondo (opzionale — i segnaposto sono già carini)

| File | Dimensione | Note |
|---|---|---|
| `bg_far.png` | 1920×540, **affiancabile senza cuciture** | Alberi lontani, nebbiosi. Sfondo trasparente (il cielo lo disegna il gioco, con ciclo alba→giorno→tramonto→notte). |
| `bg_mid.png` | 1920×540, affiancabile | Alberi di mezzo. |
| `bg_near.png` | 1920×540, affiancabile | Cespugli in primo piano, in basso. |
| `terreno.png` | 512×120, affiancabile in orizzontale | Sentiero + erba. |

## Anteprima WhatsApp

✅ **fatta**: `../og-preview.jpg` (1200×630), generata dai tre disegni veri
(mamma, Turi, orso) con i laser che partono dall'occhio di Turi. I meta tag
puntano già a `https://zanellastefano.com/projects/boscodimamma/`.

WhatsApp **tiene in cache** le anteprime: se rigeneri l'immagine e vuoi
rivederla subito, condividi il link con qualcosa in fondo, es.
`...boscodimamma/?v=2`.

## Come vengono disegnati gli oggetti

Ogni oggetto viene disegnato alto `h × ds` dove `h` è l'altezza della sua
collisione e `ds` vale 1.25 se non specificato (vedi `KINDS` in `index.html`),
centrato sul punto dell'oggetto. Se un disegno nuovo ti sembra troppo grande,
troppo piccolo o affonda nel terreno, si aggiusta cambiando solo `ds`.

## Volendo cambiare i nomi dei file

In cima allo `<script>` di `index.html` c'è l'oggetto `ASSETS`: sono solo
percorsi, cambiali come vuoi.
