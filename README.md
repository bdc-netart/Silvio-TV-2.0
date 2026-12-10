# Silvio TV 2.0

<p align="center"><img src="docs/images/social-cover.jpg" alt="Silvio TV 2.0: 100 filmati. Uno swipe e cambi canale." width="960"></p>

Silvio TV 2.0 è una TV d’archivio tascabile: 100 filmati su Silvio Berlusconi, a tutto schermo e in ordine casuale. Ogni clip parte da un punto diverso. **Uno swipe e cambi canale.**

Progetto editoriale non ufficiale di [EmaF205](https://linktr.ee/emaf205).

[Apri l’app](https://archivio-berlusconi.emagumroad.workers.dev/) · [Informazioni e fonti](https://archivio-berlusconi.emagumroad.workers.dev/about/)

## L’app in due schermate

<p align="center">
  <img src="docs/images/01-schermata-iniziale.jpg" alt="Schermata iniziale di Silvio TV 2.0 su mobile" width="220">
  <img src="docs/images/02-player.jpg" alt="Filmato di Villa Certosa a tutto schermo, con il pulsante volume in basso" width="220">
</p>

Screenshot del sito live a larghezza mobile. Il fotogramma del player è tratto da [Villa Certosa](https://commons.wikimedia.org/wiki/File:Berlusconi_and_Putin_in_Certosa.webm), Kremlin.ru, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); inquadratura ritagliata dal player.

[Scarica la cover social (JPG, 1280 × 640)](docs/images/social-cover.jpg)

## Come si usa

- All’apertura compare la copertina di Silvio TV 2.0. Passa automaticamente al primo filmato entro 7 secondi; scorri o toccala per saltarla.
- Il primo filmato è scelto a caso. Ogni volta che apri un filmato, la riproduzione parte da un punto casuale di un intervallo selezionato.
- Scorri a sinistra o a destra per andare avanti o indietro. Su desktop puoi anche usare le frecce della tastiera.
- L’audio è spento all’avvio. Tocca **Volume** in basso a destra per attivarlo. Le fonti e le licenze sono nella [pagina di progetto](https://archivio-berlusconi.emagumroad.workers.dev/about/).
- I filmati riempiono lo schermo: l’inquadratura può risultare ritagliata. Non passano automaticamente al successivo quando finiscono.
- Nel browser usa «Installa Silvio TV». Se non appare la conferma nativa, l’invito indica come aggiungere l’app alla schermata Home. L’interfaccia può aprirsi offline dopo il primo caricamento, ma i filmati richiedono internet.

## Sorgente ed esecuzione locale

Il [Worker](worker.js) contiene l’app, il manifest PWA, il service worker e il catalogo. Con Node.js disponibile, dalla cartella del repository:

```sh
npx wrangler dev --local
```

Apri l’indirizzo indicato da Wrangler (di norma `http://localhost:8787`). I video restano negli archivi di provenienza e la riproduzione richiede internet. La configurazione è per sviluppo locale: non è collegata al rilascio del sito live.

## Filmati e diritti

| Data | Fonte e filmato | Crediti e riutilizzo |
| --- | --- | --- |
| 29 agosto 2003 | [Villa Certosa](https://commons.wikimedia.org/wiki/File:Berlusconi_and_Putin_in_Certosa.webm) | Kremlin.ru · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 15 giugno 2009 | [Incontro con Barack Obama alla Casa Bianca](https://obamawhitehouse.archives.gov/video/President-Obama-Meets-with-Italian-Prime-Minister-Berlusconi/index__q_page%3D448.html) | The White House · Pubblico dominio, come indicato nella fonte |
| 3 febbraio 2003 | [Incontro a Zavidovo](https://commons.wikimedia.org/wiki/File:Berlusconi-Putin_talk_in_Zavidovo.webm) | Kremlin.ru · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 12 giugno 2023 | [Il ricordo di Giorgia Meloni](https://commons.wikimedia.org/wiki/File:Videomessaggio_del_Presidente_Meloni_per_la_scomparsa_di_Silvio_Berlusconi.webm) | Governo italiano / Palazzo Chigi · [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| 21 ottobre 2022 | [Consultazioni al Quirinale](https://commons.wikimedia.org/wiki/File:Consultazioni_Centrodestra_2022.webm) | [Presidenza della Repubblica](https://www.quirinale.it/elementi/72587) · Riutilizzo con attribuzione, secondo le condizioni indicate nella scheda della fonte |
| 13 settembre 2011 | [Visita a José Manuel Barroso a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-070765) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 14 marzo 2011 | [Conferenza con Barroso a Palazzo Chigi](https://audiovisual.ec.europa.eu/en/media/video/I-069289) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 21 maggio 2010 | [Visita di Barroso a Roma con Napolitano e Berlusconi](https://audiovisual.ec.europa.eu/en/media/video/I-066074) | © European Union, 2010 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 10 luglio 2009 | [Conferenza stampa al G8 dell’Aquila](https://audiovisual.ec.europa.eu/en/media/video/I-062333) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 ottobre 2008 | [Punto stampa italiano al Consiglio europeo](https://audiovisual.ec.europa.eu/en/media/video/I-059477) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 15 luglio 2008 | [Incontro con Barroso a Palazzo Chigi](https://audiovisual.ec.europa.eu/en/media/video/I-058263) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 17 giugno 2005 | [Dichiarazioni a Bruxelles sul bilancio europeo](https://audiovisual.ec.europa.eu/en/media/video/I-048531) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 13 dicembre 2003 | [Conferenza finale del Consiglio europeo di Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-044644) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 11 dicembre 2003 | [Dichiarazioni al vertice su crescita e occupazione](https://audiovisual.ec.europa.eu/en/media/video/I-044669) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 14 novembre 2003 | [Intervento alla Giornata della competitività](https://audiovisual.ec.europa.eu/en/media/video/I-044393) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 18 luglio 2003 | [Con Giscard d’Estaing per il progetto di Costituzione europea](https://audiovisual.ec.europa.eu/en/media/video/I-043653) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 23 aprile 2002 | [Conferenza euromediterranea di Valencia](https://audiovisual.ec.europa.eu/en/media/video/I-039592) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 10 ottobre 2001 | [Conferenza stampa con Romano Prodi](https://audiovisual.ec.europa.eu/en/media/video/I-037680) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 10 ottobre 2001 | [Visita a Romano Prodi e Mario Monti](https://audiovisual.ec.europa.eu/en/media/video/I-037678) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 13 giugno 2001 | [Visita a Romano Prodi a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-036400) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 4 ottobre 2008 | [Arrivo al vertice di Parigi sulla crisi finanziaria](https://audiovisual.ec.europa.eu/en/media/video/I-059089) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 4 ottobre 2008 | [Dichiarazioni a Parigi sulla crisi finanziaria](https://audiovisual.ec.europa.eu/en/media/video/I-059090) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 27 ottobre 2005 | [Arrivo a Hampton Court e incontro con Tony Blair](https://audiovisual.ec.europa.eu/en/media/video/I-049583) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 29 ottobre 2004 | [Cerimonia per il Trattato costituzionale a Roma](https://audiovisual.ec.europa.eu/en/media/video/I-047185) | © European Communities, 2004 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 7 ottobre 2003 | [Intervento al vertice UE–Ucraina](https://audiovisual.ec.europa.eu/en/media/video/I-044125) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 7 luglio 2003 | [Conferenza sull’e-government](https://audiovisual.ec.europa.eu/en/media/video/I-043533) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 30 ottobre 2003 | [Dichiarazione al vertice UE–Cina](https://audiovisual.ec.europa.eu/en/media/video/I-044282) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 4 luglio 2003 | [Incontro con Prodi all’inizio della presidenza italiana](https://audiovisual.ec.europa.eu/en/media/video/I-043527) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 27 ottobre 2005 | [A Hampton Court con Kostas Karamanlis](https://audiovisual.ec.europa.eu/en/media/video/I-049588) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 13 luglio 2008 | [Incontro con Nicolas Sarkozy al vertice per il Mediterraneo](https://audiovisual.ec.europa.eu/en/media/video/I-058222) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 dicembre 2005 | [Consiglio europeo con Janez Janša](https://audiovisual.ec.europa.eu/en/media/video/I-050094) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 7 luglio 2005 | [Incontro con Junichiro Koizumi a Gleneagles](https://audiovisual.ec.europa.eu/en/media/video/I-048678) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 11 dicembre 2003 | [Strette di mano al vertice europeo sul lavoro](https://audiovisual.ec.europa.eu/en/media/video/I-044668) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 2 giugno 2003 | [Sessione di lavoro al G8 di Évian](https://audiovisual.ec.europa.eu/en/media/video/I-043299) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 20 luglio 2001 | [Accoglienza dei leader al G8 di Genova](https://audiovisual.ec.europa.eu/en/media/video/I-036870) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 28 gennaio 2002 | [Consiglio Affari generali, gennaio 2002](https://audiovisual.ec.europa.eu/en/media/video/I-038733) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 1 giugno 2003 | [Arrivo in elicottero al G8 di Évian](https://audiovisual.ec.europa.eu/en/media/video/I-043270) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 11 marzo 2002 | [Consiglio Affari generali, marzo 2002](https://audiovisual.ec.europa.eu/en/media/video/I-039079) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 20 ottobre 2001 | [Cena di lavoro del Consiglio europeo di Gent](https://audiovisual.ec.europa.eu/en/media/video/I-037818) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 18 ottobre 2001 | [Tavola rotonda del Consiglio europeo di Gent](https://audiovisual.ec.europa.eu/en/media/video/I-037805) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 10 ottobre 2001 | [Incontro con i membri della Commissione europea](https://audiovisual.ec.europa.eu/en/media/video/I-037679) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 21 luglio 2001 | [Seconda giornata del G8 di Genova](https://audiovisual.ec.europa.eu/en/media/video/I-036884) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 21 settembre 2001 | [Consiglio europeo straordinario di settembre](https://audiovisual.ec.europa.eu/en/media/video/I-037328) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 21 luglio 2001 | [Firma del libro d’onore di Genova](https://audiovisual.ec.europa.eu/en/media/video/I-036885) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 giugno 2001 | [Tavola rotonda di Göteborg con Renato Ruggiero](https://audiovisual.ec.europa.eu/en/media/video/I-036439) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 13 giugno 2001 | [Incontro con José María Aznar al Consiglio atlantico](https://audiovisual.ec.europa.eu/en/media/video/I-036402) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 15 giugno 2001 | [Prima sessione del Consiglio europeo di Göteborg](https://audiovisual.ec.europa.eu/en/media/video/I-036416) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 8 luglio 1994 | [Con Bill Clinton al G7 di Napoli](https://audiovisual.ec.europa.eu/en/media/video/I-003107) | © European Communities, 1994 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 9 dicembre 1994 | [Con Antonio Martino al Consiglio europeo di Essen](https://audiovisual.ec.europa.eu/en/media/video/I-003179) | © European Communities, 1994 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 24 giugno 1994 | [Consiglio europeo di Corfù con Antonio Martino](https://audiovisual.ec.europa.eu/en/media/video/I-003010) | © European Communities, 1994 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 23 giugno 2011 | [Con Herman Van Rompuy al Consiglio europeo](https://audiovisual.ec.europa.eu/en/media/video/I-070372) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 24 marzo 2011 | [Al tavolo del Consiglio europeo di marzo 2011](https://audiovisual.ec.europa.eu/en/media/video/I-069434) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 26 maggio 2011 | [Arrivo al G8 di Deauville](https://audiovisual.ec.europa.eu/en/media/video/I-070092) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 25 giugno 2010 | [Berlusconi al tavolo del G8 in Canada](https://audiovisual.ec.europa.eu/en/media/video/I-066482) | © European Union, 2010 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 4 febbraio 2011 | [Berlusconi al Consiglio europeo di febbraio 2011](https://audiovisual.ec.europa.eu/en/media/video/I-068841) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 17 settembre 2009 | [Dichiarazioni a Bruxelles sull’Afghanistan](https://audiovisual.ec.europa.eu/en/media/video/I-062921) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 7 novembre 2008 | [Arrivo al Consiglio europeo straordinario del 2008](https://audiovisual.ec.europa.eu/en/media/video/I-059529) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 18 giugno 2009 | [Berlusconi al Consiglio europeo di giugno 2009](https://audiovisual.ec.europa.eu/en/media/video/I-062090) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 15 ottobre 2008 | [Con Gordon Brown a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-059235) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 1 settembre 2008 | [Incontro con Kostas Karamanlis al Consiglio sulla Georgia](https://audiovisual.ec.europa.eu/en/media/video/I-058805) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 13 luglio 2008 | [Tavola rotonda del vertice per il Mediterraneo](https://audiovisual.ec.europa.eu/en/media/video/I-058223) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 22 marzo 2005 | [Dichiarazioni sul Patto di stabilità](https://audiovisual.ec.europa.eu/en/media/video/I-047614) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 22 febbraio 2005 | [Dichiarazioni al vertice UE–Stati Uniti](https://audiovisual.ec.europa.eu/en/media/video/I-047388) | © European Communities,      · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 12 dicembre 2003 | [Dichiarazioni sulla Convenzione europea](https://audiovisual.ec.europa.eu/en/media/video/I-044659) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 12 dicembre 2003 | [Intervento sull’Iniziativa europea per la crescita](https://audiovisual.ec.europa.eu/en/media/video/I-044598) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 ottobre 2003 | [Intervento sulla difesa europea](https://audiovisual.ec.europa.eu/en/media/video/I-044195) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 19 giugno 2003 | [Punto stampa italiano al Consiglio di Salonicco](https://audiovisual.ec.europa.eu/en/media/video/I-043353) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 4 novembre 2004 | [Incontro con Mikuláš Dzurinda a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-046598) | © European Communities, 2004 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 17 giugno 2004 | [Fuori dalla sala del Consiglio europeo di giugno 2004](https://audiovisual.ec.europa.eu/en/media/video/I-045858) | © European Communities, 2004 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 25 marzo 2004 | [Berlusconi al Consiglio europeo di marzo 2004](https://audiovisual.ec.europa.eu/en/media/video/I-045274) | © European Communities, 2004 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 aprile 2003 | [Con Franco Frattini al Consiglio europeo di Atene](https://audiovisual.ec.europa.eu/en/media/video/I-042718) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 17 febbraio 2003 | [Arrivo al Consiglio europeo del febbraio 2003](https://audiovisual.ec.europa.eu/en/media/video/I-041834) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 20 marzo 2003 | [Berlusconi al Consiglio europeo di marzo 2003](https://audiovisual.ec.europa.eu/en/media/video/I-042360) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 21 giugno 2002 | [Al Consiglio europeo di Siviglia](https://audiovisual.ec.europa.eu/en/media/video/I-040102) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 24 ottobre 2002 | [Con José María Aznar al Consiglio europeo](https://audiovisual.ec.europa.eu/en/media/video/I-040855) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 14 marzo 2002 | [Al tavolo del Consiglio europeo di Barcellona](https://audiovisual.ec.europa.eu/en/media/video/I-039010) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 15 giugno 2001 | [Berlusconi al Consiglio europeo di Göteborg](https://audiovisual.ec.europa.eu/en/media/video/I-036312) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 29 ottobre 2004 | [Firma del Trattato costituzionale europeo](https://audiovisual.ec.europa.eu/en/media/video/I-046804) | © European Communities, 2004 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 1 luglio 2017 | [Firma del libro di condoglianze per Helmut Kohl](https://audiovisual.ec.europa.eu/en/media/video/I-141220) | © European Union, 2017 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 21 luglio 2011 | [Arrivo al vertice dell’eurozona di luglio 2011](https://audiovisual.ec.europa.eu/en/media/video/I-070564) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 26 novembre 2010 | [Al tavolo del vertice UE–Africa di Tripoli](https://audiovisual.ec.europa.eu/en/media/video/I-067981) | © European Union, 2010 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 11 marzo 2011 | [Con Mark Rutte al vertice straordinario di Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-069220) | © European Union, 2011 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 17 giugno 2010 | [Incontro con Valdis Dombrovskis a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-066314) | © European Union, 2010 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 10 dicembre 2009 | [Arrivi al Consiglio europeo di dicembre 2009](https://audiovisual.ec.europa.eu/en/media/video/I-063939) | © European Union, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 novembre 2009 | [Arrivo al vertice FAO sulla sicurezza alimentare](https://audiovisual.ec.europa.eu/en/media/video/I-063900) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 10 luglio 2009 | [Arrivo alla sessione del G8 con i Paesi africani](https://audiovisual.ec.europa.eu/en/media/video/I-062331) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 5 aprile 2009 | [Arrivo al vertice UE–Stati Uniti a Praga](https://audiovisual.ec.europa.eu/en/media/video/I-061185) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 8 luglio 2005 | [Firma dell’accordo sugli aiuti al G8 di Gleneagles](https://audiovisual.ec.europa.eu/en/media/video/I-048682) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 19 giugno 2008 | [Arrivo al Consiglio europeo di giugno 2008](https://audiovisual.ec.europa.eu/en/media/video/I-058029) | © European Communities, 2008 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 15 dicembre 2005 | [Con Wolfgang Schüssel e Lawrence Gonzi a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-050024) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 giugno 2005 | [Al tavolo del Consiglio europeo di giugno 2005](https://audiovisual.ec.europa.eu/en/media/video/I-048276) | © European Communities, 2005 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 dicembre 2004 | [Con Pedro Santana Lopes a Bruxelles](https://audiovisual.ec.europa.eu/en/media/video/I-046927) | © European Communities, 2004 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 17 aprile 2003 | [Con Kwaśniewski e Solana ad Atene](https://audiovisual.ec.europa.eu/en/media/video/I-042720) | © European Communities, 2003 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 12 dicembre 2002 | [Arrivo al Consiglio europeo di Copenaghen](https://audiovisual.ec.europa.eu/en/media/video/I-041341) | © European Communities, 2002 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 18 ottobre 2001 | [Arrivo al Consiglio europeo di Gent](https://audiovisual.ec.europa.eu/en/media/video/I-037803) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 19 luglio 2001 | [Arrivo all’aeroporto di Genova](https://audiovisual.ec.europa.eu/en/media/video/I-036867) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 16 giugno 2001 | [Arrivo alla seconda giornata di Göteborg](https://audiovisual.ec.europa.eu/en/media/video/I-036434) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 20 luglio 2001 | [Intervento al G8 di Genova sul fondo per la salute](https://audiovisual.ec.europa.eu/en/media/video/I-036827) | © European Communities, 2001 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 1 giugno 2010 | [Foto di gruppo al Consiglio europeo di ottobre 2010](https://audiovisual.ec.europa.eu/en/media/video/I-067597) | © European Union, 2010 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 9 luglio 2009 | [Arrivo alla sessione allargata del G8 dell’Aquila](https://audiovisual.ec.europa.eu/en/media/video/I-062305) | © European Communities, 2009 · Servizio audiovisivo della Commissione europea · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

[Condizioni di riutilizzo del Servizio audiovisivo della Commissione europea](https://audiovisual.ec.europa.eu/en/conditions-of-use).

Solo nell’archivio originale: [Incontro con Giorgio Napolitano, 11 agosto 2011](https://archivio.quirinale.it/aspr/audiovideo/AV-001-000652/presidente/giorgio-napolitano/intervento-del-presidente-della-repubblica-giorgio-napolitano-al-meeting-l-amicizia-i-popoli).

I video sono riprodotti dai rispettivi archivi. L’app adatta l’inquadratura e sceglie il punto d’avvio; non modifica i file sorgente. Ogni video conserva le proprie condizioni di riutilizzo.
