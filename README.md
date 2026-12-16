# 🎨 Laboratorio Codifica Colori RGB: Dalla Luce allo Schermo

[![GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-indigo?style=for-the-badge&logo=github)](https://andreamineo.github.io/)
[![Licenza](https://img.shields.io/badge/Licenza-Didattica%20Open%20Source-emerald?style=for-the-badge)](#licenza)
[![Tecnologie](https://img.shields.io/badge/HTML5-Canvas%20%7C%20Tailwind%20CSS%20%7C%20JS-slate?style=for-the-badge)](#architettura-tecnica)

Applicazione web interattiva pensata per la didattica laboratoriale sull'**informazione digitale e la rappresentazione delle immagini a colori (modello RGB a 24 bit)**.

Questo progetto costituisce il naturale proseguimento del laboratorio [*La Macchina Fotografica Umana – Campionamento e Quantizzazione*](https://andreamineo.github.io/LaboratorioCodificaDigitaleImmagini/), accompagnando gli studenti dal concetto di intensità luminosa su singolo canale (scala di grigi 0–255) alla **sintesi additiva tricromatica** utilizzata dagli schermi di smartphone, tablet e computer.

---

## 🎯 Obiettivi Didattici

Al termine dell'attività gli studenti saranno in grado di:
* Comprendere la differenza tra **sintesi sottrattiva** (pigmenti/tempere) e **sintesi additiva della luce** (emettitori luminosi R, G, B).
* Visualizzare come un singolo pixel di uno schermo sia composto da **3 sub-pixel** (Rosso, Verde, Blu) regolabili su 256 livelli di intensità ($0 \dots 255$).
* Calcolare l'occupazione in memoria di un pixel a colori (**3 canali × 8 bit = 24 bit = 3 Byte**, pari a $2^{24} = 16.777.216$ colori).
* Sperimentare il processo inverso di **campionamento** (da immagine continua a matrice discreta di triplette `(R, G, B)`).
* Collaborare in coppia simulando la trasmissione e la ricostruzione fedeli di un'informazione cromatica tramite soli valori numerici.

---

## 🧩 Struttura della Web App

L'interfaccia è suddivisa in **3 schede operative**:

### 1. 🖥️ Lo Schermo (Sintesi RGB)
* **Mixer interattivo a 3 canali (`0 – 255`):** cursori sincronizzati, input numerico diretto e pulsanti rapidi (`0`, `128`, `255`).
* **Vista al Microscopio vs Occhio Umano:** affianca i 3 sub-pixel fisici (che variano individualmente la propria luminosità) al colore risultante percepito a distanza.
* **Codifica Binaria ed Esadecimale:** mostra in tempo reale i 3 Byte (24 bit) che rappresentano il pixel in memoria e la notazione HEX (`#RRGGBB`).
* **Mini-Sfida "Colore Target":** propone 9 colori obiettivo (Giallo, Ciano, Magenta, Bianco, Nero, Grigio medio, Arancione, Viola, Marrone) con barra di precisione percentuale e suggerimenti guidati.

### 2. 📷 Il Sensore (Campionamento Pixel)
* **4 Scene integrate senza dipendenze esterne:** *Paesaggio al Tramonto*, *Natura Morta Geometrica*, *Pixel Art - Il Razzo* e *Ruota Cromatica*.
* **Caricamento immagini personali:** possibilità di importare qualsiasi foto dal proprio PC o smartphone (elaborazione **100% locale** nel browser, nessuna immagine viene inviata in rete).
* **Lente d'Ingrandimento `9 × 9`:** ingrandisce l'intorno del pixel selezionato per evidenziare la struttura discreta della griglia.
* **Esposimetro RGB:** estrae le coordinate `(X, Y)` e i tre valori `(R, G, B)`, permettendo di inviarli direttamente alla scheda *Lo Schermo* per analizzarli al microscopio.

### 3. 🤝 Sfida a Coppie (Codifica / Decodifica)
Attività cooperativa senza guardare lo schermo del compagno:
* **Modalità A – Ruolo Sensore:** lo studente estrae un pixel segreto (casuale o cliccando su un punto dell'immagine) e comunica al compagno **solo la tripletta numerica `(R, G, B)`**.
* **Modalità B – Ruolo Schermo:** il compagno inserisce i tre valori ricevuti per accendere i sub-pixel del proprio display, ricostruisce il colore e individua a quale elemento appartiene confrontandolo con 6 campioni.

---

## 🚀 Installazione e Pubblicazione su GitHub Pages

L'intera applicazione è contenuta in un **unico file auto-consistente (`index.html`)** e non richiede alcun server, database o fase di build.

1. Crea un nuovo repository su GitHub (es. `LaboratorioCodificaColoriRGB`).
2. Carica nella root del repository i file:
   * `index.html`
   * `README.md`
3. Vai su **Settings → Pages** del repository.
4. Sotto **Build and deployment → Source**, seleziona `Deploy from a branch`, scegli il branch `main` (cartella `/root`) e clicca su **Save**.
5. Dopo circa un minuto la web app sarà online all'indirizzo `https://<tuo-username>.github.io/LaboratorioCodificaColoriRGB/`.

---

## 🛠️ Architettura Tecnica

* **HTML5 Canvas API (`getImageData`):** lettura istantanea dei valori RGBA dei singoli pixel e rendering procedurale delle scene di esempio (evitando qualsiasi problematica *CORS / Tainted Canvas*).
* **FileReader API:** caricamento sicuro delle immagini locali degli studenti direttamente in memoria RAM del dispositivo.
* **Tailwind CSS (via CDN):** layout responsive ottimizzato per LIM, PC desktop, tablet e smartphone.
* **Zero dipendenze backend:** funziona anche offline una volta caricata la pagina.

---

## 📄 Licenza

Progetto distribuito liberamente per scopi educativi e didattici. Puoi adattarlo, modificarlo e condividerlo con i tuoi studenti e colleghi citando la fonte.
