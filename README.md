# Demo AppCommand Cassa e Cameriere — README

## Cos'è questa demo

Questa è una **dimostrazione in HTML** dell'app AppCommand: riproduce, nei limiti possibili di una pagina web, la grafica e i flussi principali dell'APK Android AppCommand 1.6.6.

Serve per **vedere e provare** com'è fatta l'app — colori, schermate, pulsanti e passaggi di lavoro tra Cameriere e Cassa — senza installare nulla, dal telefono o dal computer.

> **Importante:** non è l'app vera e non la sostituisce. È una vetrina interattiva: tutto quello che succede avviene dentro questa singola pagina, in modo simulato.

## Cosa si può provare

- **Intro di scelta ruolo:** all'apertura si sceglie «Questa è la CASSA» oppure «Sono un CAMERIERE», come nell'app vera. Si può passare da un ruolo all'altro nella stessa pagina: lo stato è condiviso, quindi una comanda inviata da Cameriere si ritrova in Cassa.
- **Tavoli e coperti:** apertura di un tavolo con il numero di coperti e card dei tavoli con il loro stato.
- **Menu in 8 sezioni:** Fritti, Pizze, Speciali, Panuozzi, Antipasti, Primi, Secondi e Bibite, con aggiunta dei piatti alla comanda.
- **«Da inviare» e invio comanda:** riepilogo dei piatti scelti e pulsante «Invia e stampa», con anteprima della comanda contrassegnata **COMANDA NON FISCALE**.
- **Avvisi in Cassa:** la Cassa riceve l'avviso della nuova comanda, con «Presa visione».
- **Conto in Cassa:** pre-conto, sconto, conto diviso, calcolo del resto e «libera tavolo» a pagamento avvenuto.
- **Rete simulata:** schermata Rete con QR di associazione e stampanti, mostrati a scopo dimostrativo.
- **Limiti demo e sblocco di prova:** banner demo con timer e limiti della versione dimostrativa; con la chiave di prova `ACX1-DEMO` si può provare lo sblocco, come avverrebbe con una licenza.

## Come avviare la prova in 5 passi

1. Apri la demo e, nell'intro, scegli **«Sono un CAMERIERE»**.
2. Apri un tavolo, indica i **coperti** e aggiungi qualche piatto dal menu.
3. Vai su **«Da inviare»** e premi **«Invia e stampa»**: vedrai l'anteprima della comanda non fiscale.
4. Passa al ruolo **Cassa**: troverai l'avviso della comanda e potrai dare «Presa visione».
5. Apri il **pre-conto** del tavolo, prova sconto, conto diviso e resto, poi libera il tavolo.

Se vuoi provare anche lo sblocco, inserisci la chiave di prova `ACX1-DEMO` dove l'app chiede l'attivazione: è una chiave dimostrativa, valida solo in questa pagina.

## Cosa questa demo non è e non può fare

L'HTML ha limiti precisi rispetto all'APK reale. In questa demo, in particolare:

- **Nessun server e nessuna sincronizzazione reale:** Cassa e Cameriere convivono nella stessa pagina. Due telefoni diversi che aprono la demo **non** si vedono tra loro e non si scambiano comande.
- **Nessuna stampa reale:** «Invia e stampa» mostra solo l'anteprima a schermo. Nessuna stampante termica, laser o di rete viene raggiunta.
- **Nessuna associazione QR reale:** il QR in Rete è dimostrativo; nessun dispositivo viene davvero associato alla Cassa.
- **Nessuna licenza o demo reale:** timer, limiti e chiave `ACX1-DEMO` sono simulati nella pagina. Non c'è la verifica vera di demo/licenza dell'app Android.
- **Dati non salvati in modo permanente:** tavoli, comande e conti vivono solo nello stato della pagina. Ricaricando o chiudendo, la prova riparte da capo.
- **Nessuna funzione fiscale:** la comanda è espressamente **non fiscale**; pre-conto e pagamenti sono simulazioni e non emettono scontrini né documenti validi.

In breve: la demo mostra **come si usa** AppCommand, ma non svolge il lavoro reale in sala e in cassa.

## L'app vera

L'app vera è l'**APK Android AppCommand**, che gira in locale sui telefoni del locale: una Cassa e i Camerieri associati nella stessa rete, con stampa reale delle comande, demo e licenze verificate sul dispositivo.

Esiste anche una **Server Edition separata**, con licenze gestite lato server: è un'edizione distinta e coesistente, e questa demo HTML non la rappresenta.

Se la prova in HTML ti convince, il passo successivo è installare l'APK vero e verificarlo nel locale, con i tuoi tavoli, il tuo menu e la tua stampante.
