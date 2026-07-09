# FOSCA — Ciò che la Nebbia Ricorda

Visual novel horror/folk-horror interamente giocabile nel browser. Un file HTML singolo, nessuna dipendenza esterna, nessun server richiesto.

Elena torna nel paese di montagna dove è cresciuta, in cerca della nonna scomparsa otto anni prima. Ma a Fosca, da qualche tempo, gli abitanti dimenticano lentamente tutto — e qualcosa, nella nebbia che avvolge il paese ogni notte, si nutre proprio di quei ricordi.

3 capitoli completi, scelte che contano, 4 finali diversi in base alle decisioni prese lungo la storia.

## Funzionalità

- **3 slot di salvataggio indipendenti**, ciascuno con la propria partita in corso
- **Galleria finali**: traccia quali dei 4 epiloghi hai già sbloccato (i finali non ancora visti restano "???")
- **Audio ambientale generato via codice** (Web Audio API): un drone sommesso e il vento nella nebbia, senza bisogno di file audio esterni — si intensifica nei momenti di tensione
- Nebbia animata, vignettatura dinamica, effetto "fiamma di candela" nelle scene d'interno
- Effetti di disturbo testuale (glitch/sussurro) per i momenti horror chiave, con stinger audio abbinati
- Velocità del testo regolabile, volumi musica/ambiente separati

## Come si gioca

Basta aprire `index.html` in un qualunque browser moderno (Chrome, Firefox, Edge, Safari) — anche solo con doppio click, senza bisogno di internet o di un server. I progressi vengono salvati automaticamente nel browser (localStorage), così puoi chiudere e riprendere da dove avevi lasciato, in uno qualsiasi dei 3 slot.

---

## Pubblicare il gioco (gratis, tre modi)

Il file è lo stesso per tutte e tre le piattaforme: `index.html`. Non serve altro.

### 1. GitHub Pages

1. Crea un nuovo repository su [github.com](https://github.com) (può essere pubblico o privato, ma per Pages gratuite serve pubblico se non hai un piano a pagamento).
2. Carica `index.html` nella root del repository (puoi trascinarlo direttamente dall'interfaccia web di GitHub, oppure via `git add` / `git commit` / `git push`).
3. Vai su **Settings → Pages**.
4. In "Source" seleziona il branch `main` (o `master`) e la cartella `/ (root)`.
5. Salva. Dopo un minuto o due, il gioco sarà online su:
   `https://<tuo-username>.github.io/<nome-repository>/`

### 2. itch.io

1. Crea un account su [itch.io](https://itch.io) se non ce l'hai già.
2. Vai su **Dashboard → Create new project**.
3. In "Kind of project" scegli **HTML**.
4. Carica il file `fosca-gioco-itchio.zip` (incluso in questa cartella) nell'area upload, oppure carica direttamente `index.html`.
5. Spunta la casella **"This file will be played in the browser"** accanto al file caricato.
6. In "Embed options" imposta una dimensione di viewport comoda, ad esempio 960×600, e attiva "Fullscreen button" se vuoi.
7. Scegli visibilità (pubblico/privato/solo link) e pubblica.

### 3. Vercel

1. Crea un account su [vercel.com](https://vercel.com) (puoi accedere anche con GitHub).
2. Se hai già caricato il progetto su GitHub: su Vercel scegli **Add New → Project**, collega il repository, lascia le impostazioni di default (nessun framework, nessun build command) e fai deploy.
3. In alternativa, senza GitHub: installa la Vercel CLI (`npm i -g vercel`) e lancia `vercel` dentro la cartella che contiene `index.html` — ti guiderà passo passo.
4. Il gioco sarà online su un dominio tipo `https://<nome-progetto>.vercel.app`.

---

## Note tecniche

- Nessuna build, nessuna dipendenza da installare: è puro HTML/CSS/JS in un unico file.
- Il salvataggio usa `localStorage` del browser: i progressi restano legati al dispositivo/browser del giocatore, non sono condivisi tra dispositivi diversi.
- L'audio parte al primo click del giocatore (richiesto dai browser moderni) ed è generato interamente via codice: nessun file `.mp3`/`.ogg` da gestire o licenziare.
- Se in futuro vuoi aggiungere altri capitoli o modificare la storia, tutto il contenuto narrativo si trova nell'oggetto `nodes` dentro il tag `<script>` di `index.html` — ogni nodo ha un id, un testo e un riferimento al nodo successivo.

## Licenza

Non è inclusa nessuna licenza specifica: la storia, i testi e il codice sono opera tua. Se vuoi condividere il progetto come open source, puoi aggiungere un file `LICENSE` a tua scelta (ad esempio MIT per il codice, o una licenza Creative Commons per la storia).
