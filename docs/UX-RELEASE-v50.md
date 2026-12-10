# UX release v50

Branch di revisione, nessun merge o deploy. Catalogo e fonti invariati; nessuna nuova dipendenza. Auto-advance attivo per default, disattivabile. Pull-down ricarica il filmato corrente. Screenshot README precedenti alla release.

## Test eseguiti in ambiente JS isolato
- PASS: Player syntax
- PASS: 100 unchanged, unique video sources
- PASS: GET /
- PASS: HEAD /
- PASS: POST rejected
- PASS: 404
- PASS: About
- PASS: README parity
- PASS: Manifest
- PASS: Service worker syntax
- PASS: Cache v50
- PASS: Rendered script syntax
- PASS: Unique HTML IDs
- PASS: All DOM references present

## Limiti
Wrangler, media reali, iOS/Android, accessibilità con tecnologie assistive e PWA installata non testati. Il provider principale contiene 95 video; nessun mirror aggiunto.

## Verifica successiva con DOM, eventi media e timer simulati

- PASS: conferma branch e main invariato.
- PASS: copertina primo accesso, player dopo timeout, salto copertina per utenti di ritorno.
- PASS: audio inizialmente disattivato, pausa, ripresa, cambio volume, modalità contain.
- PASS: pannello informazioni, disattivazione auto-advance, stop a fine video, prossimo filmato distinto, auto-advance predefinito.
- PASS: recupero dopo tre errori, Riprova, modalità offline, riconnessione.
- Rifiniture successive: i controlli restano visibili con focus da tastiera; la riproduzione non viene avviata quando la scheda è nascosta o l'utente ha scelto Pausa. Da collaudare nel browser reale.

Questi test esercitano eventi simulati e non verificano il rendering, le policy di autoplay, lo streaming effettivo o il comportamento nativo iOS/Android.
