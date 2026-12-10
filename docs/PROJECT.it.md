# Silvio TV 3.0 — Universal App

<p align="center"><img src="../v3/assets/cover-social.webp" alt="Silvio TV — L’archivio video di Silvio Berlusconi" width="100%"></p>

**100 filmati. Uno swipe e cambi canale.**

Una televisione d’archivio tascabile dedicata a Silvio Berlusconi. Apri l'app e guarda: filmati in ordine casuale, a tutto schermo, senza account e senza cataloghi che interrompono la visione.

Progetto editoriale e di net art indipendente, non ufficiale, di [Emanuele BDC](https://emanuelebdc.com).

**[▶ Apri Silvio TV 3.0 — anteprima](https://silvio-tv-3-preview.emagumroad.workers.dev/)** · [Versione originale](https://archivio-berlusconi.emagumroad.workers.dev/) · [Scarica il sorgente ZIP](https://github.com/bdc-netart/Silvio-TV-2.0/archive/refs/heads/main.zip)

> **Stato: release candidate.** Il codice 3.0 è disponibile in questa repository e su un Worker Cloudflare separato. Il servizio originale non è stato sostituito. Il collaudo sui dispositivi reali e dei flussi offline resta necessario.

## L'esperienza

<p align="center"><img src="../v3/assets/splash-mobile.webp" alt="Grafica di avvio mobile" width="200"> <img src="../v3/assets/splash-desktop.webp" alt="Grafica di avvio desktop" width="560"></p>

*Grafiche effettivamente integrate nell'app, generate per il progetto; non sono fotografie documentarie né screenshot di un collaudo.*

| Funzione | Descrizione |
| --- | --- |
| Mobile & touch first | Swipe, controlli a scomparsa e interfaccia a tutto schermo |
| Desktop | Mouse, tastiera, finestra adattiva e fullscreen dove disponibile |
| Player | Riproduzione casuale, precedente/successivo, pausa, audio e inquadratura |
| PWA | Manifest, icone, cache dell'interfaccia e installazione dai browser compatibili |
| Offline | Salvataggio selettivo e importazione di file video locali |
| Privacy | Nessun account; copie video conservate nel browser locale |

## Come si usa

1. Apri l'app e tocca **Guarda ora**, oppure attendi il passaggio al player.
2. Scorri a destra o sinistra per cambiare filmato. Su desktop usa le frecce o i controlli del player.
3. Tocca lo schermo per visualizzare i controlli. L'audio parte disattivato.
4. Apri **Informazioni** per leggere titolo, data, fonte e licenza, modificare la riproduzione automatica, installare l'app o gestire i file offline.

## Installa o scarica

| Modalità | Come iniziare |
| --- | --- |
| iPhone / iPad | In Safari: Condividi → Aggiungi alla schermata Home, se disponibile |
| Android | Dal menu del browser: Installa app / Aggiungi alla schermata Home |
| Computer | Usa l'opzione di installazione del browser compatibile |
| Portable | [Scarica il file HTML autonomo](https://raw.githubusercontent.com/bdc-netart/Silvio-TV-2.0/main/downloads/Silvio-TV-3-Portable.html) e aprilo nel browser |
| Sorgente completo | [Scarica ZIP](https://github.com/bdc-netart/Silvio-TV-2.0/archive/refs/heads/main.zip) ed estrai la cartella |

L'installazione dipende da browser e sistema operativo. Il file Portable non richiede un server per aprire l'interfaccia e importare video locali; non equivale a una PWA installata.

### Offline

L'interfaccia web viene memorizzata dopo il primo caricamento online e l'attivazione del service worker. **Nessun filmato è incluso nei download della repository.** Per guardarli offline, usa **Salva offline** sulle fonti abilitate, quando il server consente il download, oppure **Importa video** per i file che hai diritto di utilizzare. Attiva **Solo offline**.

Limiti implementati: 80 MiB per file e 400 MiB complessivi, soggetti alla quota disponibile e alle regole del browser. I dati locali possono essere eliminati dal sistema; conserva i tuoi file originali. Nel Portable la persistenza locale dipende dal supporto del browser.

## Sorgente e avvio locale

```sh
cd v3
python3 -m http.server 8787 --bind 127.0.0.1
```

Apri [http://127.0.0.1:8787/](http://127.0.0.1:8787/). Il service worker richiede HTTPS o localhost.

| Risorsa | Percorso |
| --- | --- |
| Applicazione 3.0 | [v3/](../v3/) |
| Player, stile e catalogo | [app.js](../v3/app.js) · [app.css](../v3/app.css) · [catalog.js](../v3/catalog.js) |
| Asset originali ottimizzati | [v3/assets/](../v3/assets/) |
| PWA | [manifest](../v3/manifest.webmanifest) · [service worker](../v3/sw.js) |
| Cloudflare preview | [worker-v3.js](../worker-v3.js) · [wrangler.v3.json](../wrangler.v3.json) |
| Portable | [downloads/](../downloads/) |
| Verifiche tecniche | [v3/README.md](../v3/README.md) |

Per pubblicare il Worker di anteprima, dalla radice della repository: `npx wrangler deploy --config wrangler.v3.json`. La configurazione originale `wrangler.json` e il relativo `worker.js` sono mantenuti separati.

## Fonti, diritti e trasparenza

I 100 filmati provengono dai rispettivi archivi. L'app non modifica i file sorgente; sceglie un intervallo di avvio e adatta l'inquadratura.

- [Catalogo completo, fonti e crediti](FONTI.md)
- [Condizioni di riutilizzo del Servizio audiovisivo della Commissione europea](https://audiovisual.ec.europa.eu/en/conditions-of-use)
- [Pagina dei crediti integrata](https://silvio-tv-3-preview.emagumroad.workers.dev/credits.html)

Ogni filmato conserva le condizioni della propria fonte. Le autorizzazioni relative ai filmati non implicano una licenza generale sul codice, sul marchio o sugli asset grafici. Il progetto non è affiliato a Silvio Berlusconi, ai suoi familiari o alle emittenti citate. Le immagini promozionali sono illustrazioni generate, non fotogrammi d'archivio.

## Stato tecnico

Controllati: integrità del catalogo, sintassi JavaScript, riferimenti DOM e asset, manifest, crediti e risposte del Worker in ambiente simulato. Ancora da collaudare: streaming reale, installazione iOS/Android/desktop, comportamento touch e persistenza offline. Nessuna dichiarazione di conformità o disponibilità garantita.

---

**Made with ♥ in Milan by Emanuele BDC** · [emanuelebdc.com](https://emanuelebdc.com)
