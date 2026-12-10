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
