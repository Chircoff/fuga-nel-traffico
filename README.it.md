# Fuga nel traffico

[English](README.md) | **Italiano**

Gioco di guida 3D nel browser: otto auto, nove strade ispirate a nove regioni italiane, cinque chilometri di traffico da schivare.

**[Gioca ora](https://chircoff.github.io/fuga-nel-traffico/?lang=it)**, da computer o da telefono, senza installare nulla.

![Una Delta gialla in corsa lungo la costa ligure](immagini/corsa-liguria.jpg)

## Indice

- [Come si gioca](#come-si-gioca)
- [Il flusso del gioco](#il-flusso-del-gioco)
- [Dentro una corsa](#dentro-una-corsa)
- [Le auto](#le-auto)
- [Le regioni](#le-regioni)
- [Come è fatto](#come-è-fatto)
- [Schermi e telefoni](#schermi-e-telefoni)
- [Prestazioni](#prestazioni)
- [Provarlo in locale](#provarlo-in-locale)

## Come si gioca

Si vince arrivando al traguardo, a 5.000 metri, prima di perdere le cinque vite. Più auto sfiori, salti e superi, più punti fai.

| Azione | Tastiera | Telefono |
| --- | --- | --- |
| Sterzare | `←` `→` oppure `A` `D` | Trascina il volante, o inclina il telefono |
| Accelerare | `↑` oppure `W` | Pedale Gas |
| Frenare | `↓` oppure `S` | Pedale Freno |
| Nitro | `Spazio` | Pulsante NOS |
| Clacson | `H` | Pulsante clacson, o centro del volante |
| Pausa | `P` oppure `Esc` | Pulsante in alto |
| Musica | `M` | Pulsante in alto |

Il clacson serve davvero: se c'è spazio, l'auto davanti si sposta.

## Il flusso del gioco

```mermaid
flowchart TD
    H[Home] -->|Gioca| A[Concessionario]
    H -->|Riparti| G[Corsa]
    A -->|Scegli la pista| M[Cartina d'Italia]
    M -->|Parti| G
    G --> F[Fine corsa]
    F -->|Prossima regione| G
```

La barra in alto permette di passare tra Home, Auto e Pista mentre scegli. Da pausa e fine corsa si può ricominciare, cambiare auto, cambiare pista o tornare alla home.

**Home.** "Riparti" compare dopo la prima corsa e rilancia subito l'ultima auto sull'ultima pista. L'ultimo pulsante in basso passa dall'italiano all'inglese.

![La home con il titolo e l'auto scelta](immagini/home.jpg)

**Concessionario.** L'auto è esposta su una pedana: si può girare trascinandola, cambiarle colore e leggere la scheda tecnica. Le auto sono in ordine di difficoltà.

![La spider rossa nel concessionario con la scheda tecnica](immagini/concessionario.jpg)

**Cartina.** Un plastico dell'Italia su un tavolo di legno, con un monumento per ogni regione. Il pannello mostra cosa si vedrà lungo la strada e il record su quella pista.

![Il plastico dell'Italia con le nove regioni](immagini/cartina.jpg)

## Dentro una corsa

La corsa è una piccola macchina a stati. Lo stato decide cosa si aggiorna a ogni fotogramma.

```mermaid
stateDiagram-v2
    [*] --> Conto
    Conto --> Guida: Via!
    Guida --> Pausa: tasto, rotazione del telefono o cambio scheda
    Pausa --> Guida: Riprendi
    Guida --> Vittoria: 5.000 m
    Guida --> Sconfitta: vite finite
    Vittoria --> [*]
    Sconfitta --> [*]
```

Durante la guida ogni fotogramma segue sempre lo stesso ordine:

1. **Comandi:** legge tasti, volante o inclinazione del telefono.
2. **Fisica:** calcola velocità, sterzo, pendenza e salto.
3. **Traffico:** aggiorna distanze, frecce e cambi di corsia.
4. **Contatti:** controlla urti, sfioramenti e bonus raccolti.
5. **Scena:** muove telecamera, luci e capelli al vento.
6. **Strada:** crea ciò che sta per arrivare ed elimina ciò che è passato.
7. **Uscita:** aggiorna cruscotto e suoni, poi disegna.

### Cosa si incontra

| Elemento | Effetto |
| --- | --- |
| Gallerie | Cambiano luce, eco e rumore. In Veneto non ci sono |
| Lavori stradali | Chiudono una o due corsie. I coni volano via, barili ed escavatori costano una vita |
| Rampe gialle | Si salta sopra il traffico |
| Bombola azzurra | Ricarica il nitro di 35 |
| Scudo | 8 secondi di protezione |
| Clessidra | Rallenta il tempo per 4,5 secondi |
| Punti doppi | Per 10 secondi |
| Cuore | Una vita in più, se ne manca qualcuna |
| Piazzole di sosta | Ogni circa mille metri, con qualche sorpresa |

Il traffico cresce con la distanza: si parte da 6 veicoli attorno a te e si arriva a 15, tra auto, camion e pullman.

### Come si fanno i punti

`punti = (metri percorsi + bonus) × moltiplicatore dell'auto`

- **Sfiorare un'auto:** 100 punti, moltiplicati per la combo se ne sfiori altre entro 3 secondi.
- **Saltare sopra un veicolo:** 250 punti.
- **Restare in aria:** circa 300 punti al secondo.
- **Trovare un segreto:** 500 punti.

Un urto toglie una vita e quasi metà della velocità, poi lascia 3 secondi di invulnerabilità.

<details>
<summary>I cinque segreti (attenzione, spoiler)</summary>

1. Suona il clacson al signore che fa la pipì in una piazzola.
2. Suona il clacson quando passa la slitta di Babbo Natale.
3. Trova l'UFO che rapisce una mucca.
4. Salta sopra un pullman.
5. Attiva l'auto d'oro: sette tocchi rapidi sul cruscotto, oppure ↑ ↑ ↓ ↓ ← → ← → B A.

</details>

## Le auto

La difficoltà dipende dall'auto: quelle più veloci lasciano meno tempo per reagire, ma valgono più punti. Le velocità sono quelle raggiunte nel gioco, in piano.

| Auto | Difficoltà | Velocità | Con il nitro | Punti |
| --- | --- | --- | --- | --- |
| Fiat Panda 45 (1980) | Facile | 144 km/h | 202 km/h | ×1 |
| Fiat 500 Abarth 695 SS (1964) | Facile | 140 km/h | 209 km/h | ×1,05 |
| Alfa Romeo Junior Ibrida (2024) | Impegnativa | 205 km/h | 266 km/h | ×1,3 |
| Mini Cooper (2018) | Impegnativa | 209 km/h | 274 km/h | ×1,35 |
| Lancia Delta HF Integrale (1991) | Difficile | 220 km/h | 288 km/h | ×1,5 |
| BMW 135i Coupé (2008) | Difficile | 248 km/h | 317 km/h | ×1,65 |
| Porsche 911 Carrera S (2019) | Da esperti | 266 km/h | 335 km/h | ×1,85 |
| Spider V8 (2019) | Da esperti | 281 km/h | 346 km/h | ×2 |

## Le regioni

| Regione | Cosa si vede |
| --- | --- |
| Toscana | Torre di Pisa, Duomo di Firenze, San Gimignano |
| Lazio | Colosseo, San Pietro, acquedotti romani |
| Veneto | San Marco, Rialto, Burano e la laguna |
| Campania | Vesuvio, Positano, i Faraglioni |
| Puglia | Trulli, Castel del Monte, Ostuni |
| Sicilia | Etna, Tempio della Concordia, Noto |
| Trentino-Alto Adige | Dolomiti, baite, funivia |
| Piemonte | Mole Antonelliana, Langhe, Monviso |
| Liguria | Cinque Terre, Portofino, la Lanterna di Genova |

Ogni regione ha le sue curve, i suoi dislivelli, la sua vegetazione e la sua luce. In Piemonte si guida di sera.

![Una 911 tra le vigne del Piemonte al tramonto](immagini/corsa-piemonte.jpg)

## Come è fatto

Tutto il gioco sta in un solo file, `index.html`: pagina, stile e codice. Non ci sono modelli 3D, foto o file audio da scaricare, perché forme, superfici e suoni vengono generati dal codice all'avvio. Da fuori arrivano solo [three.js](https://threejs.org/) 0.160 e i caratteri Saira.

| File | A cosa serve |
| --- | --- |
| `index.html` | Il gioco completo |
| `manifest.webmanifest` | Permette di installarlo sulla schermata Home |
| `icon.png` | L'icona |
| `README.md`, `README.it.md` | Questa pagina, in inglese e in italiano |
| `images/`, `immagini/` | Le schermate in inglese e in italiano |

### La strada

La strada è una funzione matematica. Data la distanza percorsa, somme di seni e coseni danno posizione, curva e pendenza di quel punto. Auto, traffico, guardrail e monumenti usano solo due coordinate: quanto sono avanti e quanto sono di lato.

L'asfalto viene costruito a tratti di 80 metri poco prima che servano ed eliminato dopo il passaggio. Gallerie, cantieri e rampe nascono circa 800 metri più avanti.

### Le auto

Ogni auto è descritta da una scheda di proporzioni e profili. Una funzione comune, `makeHard`, la trasforma in carrozzeria continua, vetri, abitacolo, ruote e fari, poi ogni modello aggiunge i propri dettagli. La vernice ha uno strato trasparente lucido che riflette l'ambiente.

### Il traffico

Ogni veicolo tiene la distanza da chi ha davanti, mette la freccia prima di cambiare corsia, controlla che ci sia posto e lascia libere le corsie chiuse dai lavori. I veicoli usciti di scena vengono riutilizzati.

### I suoni

Motore, effetti e musica sono sintetizzati con la Web Audio API. Il suono del motore segue i giri e le marce e cambia tono da un'auto all'altra. La musica è un piccolo sequencer a 112 battute al minuto.

### Le lingue

Il gioco è in italiano e in inglese. La prima volta sceglie in base alla lingua del browser, poi ricorda la tua scelta. Per aprirlo direttamente in una lingua si aggiunge `?lang=it` oppure `?lang=en` all'indirizzo.

Nel codice i testi sono scritti in italiano e il dizionario `EN`, all'inizio di `index.html`, contiene le traduzioni. Il cambio avviene al volo, senza ricaricare la pagina: cambiano anche i numeri, le schede delle auto e i nomi dei mari sulla cartina. I cartelli lungo la strada restano in italiano, perché si guida in Italia.

### I dati salvati

Auto scelta, ultima pista, lingua e record restano nella memoria del browser, sul dispositivo. Il gioco non ha un server e non invia i punteggi a nessuno. Per scaricare three.js e i caratteri il browser contatta jsDelivr e Google Fonts.

## Schermi e telefoni

In orizzontale la strada riempie lo schermo e i comandi stanno ai lati. In verticale il cruscotto occupa la parte bassa.

![La corsa su un telefono in orizzontale](immagini/telefono-orizzontale.jpg)

<img src="immagini/telefono-verticale.jpg" alt="La corsa su un telefono in verticale" width="300">

Quando giri il telefono il gioco ricalcola le misure e va in pausa, così riparti con calma.

**Schermo intero**

- **Android e iPad:** pulsante "Schermo intero" nella home e in pausa, se il browser lo consente.
- **iPhone:** Safari non offre lo schermo intero alle pagine come questa. La via consigliata è Condividi, poi "Aggiungi alla schermata Home", e aprire il gioco dall'icona. In orizzontale c'è anche "Nascondi la barra", non ancora verificato su un iPhone reale.

## Prestazioni

- **Meno oggetti da disegnare:** i pezzi fermi con lo stesso materiale vengono uniti, e alberi e arredi ripetuti si disegnano in gruppo.
- **Telefono più leggero:** niente effetto bagliore, ombre aggiornate un fotogramma sì e uno no, cartina preparata solo quando la apri.
- **Risoluzione automatica:** se i fotogrammi rallentano per due controlli di fila la risoluzione scende di un gradino. Se non è servito, torna subito alta.

```mermaid
flowchart TD
    M[Misura i fotogrammi] --> L{Lenti due volte di fila?}
    L -->|No| M
    L -->|Sì| B[Abbassa la risoluzione]
    B --> Q{È migliorato?}
    Q -->|Sì| M
    Q -->|No| R[Torna alta e aspetta 90 s]
    R --> M
```

## Provarlo in locale

Serve solo un piccolo server web e la connessione a internet per three.js:

```bash
git clone https://github.com/Chircoff/fuga-nel-traffico.git
cd fuga-nel-traffico
python3 -m http.server 8000
```

Poi apri `http://localhost:8000`.

Il sito è servito da GitHub Pages: ogni modifica al ramo `main` va online da sola dopo poco.

---

Progetto amatoriale, senza legami con le case automobilistiche. Nomi e marchi appartengono ai rispettivi proprietari.
