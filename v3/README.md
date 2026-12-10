# Silvio TV 3.0 — Universal App

100 filmati del catalogo originale, grafica approvata, interfaccia mobile/touch first, player adattivo, manifest installabile, cache shell, importazione locale IndexedDB, download diretto condizionato alle licenze e a CORS per tre fonti Wikimedia CC BY. Nessun video è distribuito nel pacchetto. Il limite è 80 MiB per file, 400 MiB totali, soggetto alla quota del browser.

Il file HTML Portable è disponibile in [downloads](../downloads/).

## Avvio
`cd v3 && python3 -m http.server 8787 --bind 127.0.0.1` e apri http://127.0.0.1:8787/. Il service worker richiede HTTPS o localhost. Per deploy, `npx wrangler deploy --config wrangler.v3.json` crea/aggiorna soltanto il Worker di anteprima; non tocca archivio-berlusconi. Il bundle `worker-v3.js` contiene le stesse risorse web. Le immagini sono illustrazioni generate, non fotogrammi d’archivio. L'accesso a fonti e crediti è nel player.

## Verifiche
- PASS: 100 original records
- PASS: Portable catalog identical
- PASS: Player syntax
- PASS: Service worker syntax
- PASS: Assets in markup
- PASS: PWA icons
- PASS: All DOM references
- PASS: Original credits count
- PASS: Worker syntax
- PASS: GET root
- PASS: Manifest route
- PASS: Offline assets routes
- PASS: HEAD
- PASS: Unknown route 404
- PASS: POST 405

Browser end-to-end non verificato: accesso locale bloccato dalla policy del browser nel container. Riproduzione di fonti esterne, installazione reale iOS/Android e download effettivo non collaudati. Il sorgente 3.0 è integrato in main come release candidate; nessun deploy in produzione.
