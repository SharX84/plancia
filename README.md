# Plancia

Strumenti di bordo per Star Citizen su telefono o tablet Android.

Un piccolo programma sul PC da gioco legge la telemetria e la mostra sul tablet, sulla rete di casa: tachimetro con i riferimenti della nave, prua, carburante, scudi e scafo, viaggio quantum, posizione, parametri vitali, contratti e reputazione, schede tecniche delle navi, blueprint e set di armature. Dalla sezione Comandi il tablet fa anche da pulsantiera: tasti grandi che cambiano da soli secondo quello che fai, a piedi, in volo, in combattimento, in estrazione, in recupero o in scansione, con i valori dal vivo e i comandi a portata di dito. Alcuni comandi si possono tenere premuti, come il ping e il limitatore di velocità. La sezione Collega mostra anche come sta girando il gioco: fotogrammi, ping, memoria video, server. Ogni contratto ha la sua scheda: la descrizione che dà il gioco e i blueprint che può dare, con quelli che hai già e quelli che ti mancano. C'è anche l'elenco di tutti i contratti del gioco, da ordinare per blueprint che ti mancano. Cockpit e Pilota mostrano sei tasti adatti a quello che stai facendo, e l'icona vicino all'orologio avvisa quando esce una versione nuova.

Nella sezione Navi ti fai la tua flotta: scegli i componenti montati e i valori si ricalcolano. Con un party vedi come stanno gli amici mentre giocate. Su uno schermo largo e basso, per esempio 2560 x 720, Plancia usa da sola una disposizione fatta apposta.

## Scarica

Prendi lo zip dell'ultima versione dalla pagina delle [versioni](https://github.com/SharX84/plancia/releases/latest) ed estrailo in una cartella a tua scelta.

Serve un PC Windows con Star Citizen installato. Non c'è altro da installare.

## Come si usa

1. Fai doppio clic su `Plancia.exe`. Windows può avvisare che il programma non è riconosciuto, perché non è firmato: scegli **Ulteriori informazioni**, poi **Esegui comunque**.
2. Si apre la pagina di Plancia con un QR code. Plancia resta attiva come icona vicino all'orologio: un clic riapre la pagina, il tasto destro la chiude.
3. Sul tablet o telefono Android, collegato alla stessa rete Wi‑Fi, inquadra il QR code.
4. Nella sezione **Collega** tocca **Scarica l'app Android**, installala, poi tocca **Apri nell'app**.
5. Avvia Star Citizen. Quando entri in gioco la telemetria si collega da sola.

Per non cercare più la cartella, nella sezione **Collega** sul PC premi **Crea icone sul Desktop**: crea le icone di Plancia e della pagina in Edge e in Chrome. Lì trovi anche **Apri la cartella di Plancia**.

Senza il gioco puoi premere **Prova con dati simulati** per vedere gli strumenti in funzione.

## Attivare la telemetria del gioco

Va fatto una volta sola.

1. Apri il Prompt dei comandi, scrivi questa riga e premi Invio. Poi chiudi del tutto il launcher, anche dall'icona vicino all'orologio, riaprilo e avvia Star Citizen:

```
setx GRPC_CLIENT_SERVER_ENABLED true
```

2. Dalla versione 5.0 il gioco chiede anche una passphrase. Nel gioco apri le **Opzioni**, cerca le impostazioni **Game Telemetry** e copia la passphrase.
3. Nella pagina di Plancia sul PC, sezione **Collega**, riquadro **Telemetria del gioco**: incollala e premi **Salva**.

La passphrase resta sul tuo PC e non viene mandata a tablet o telefono. Se nel gioco la rigeneri, va incollata di nuovo.

4. Per usare i pulsanti della sezione **Comandi**, nelle stesse opzioni del gioco attiva anche **Trigger Actions**. Senza quella voce il gioco dà i dati ma non esegue i comandi.

Se Plancia dice **Gioco non trovato**, avvia il gioco una volta: lo riconosce mentre è in esecuzione, anche se è installato in una cartella particolare.

## Sul secondo schermo del PC

Fai doppio clic su `Apri in Chrome.cmd` oppure `Apri in Edge.cmd`: aprono Plancia in una finestra del browser senza barre. Spostala sullo schermo che vuoi e premi F11. Sul PC non serve il codice.

### Se il secondo schermo è touch

Normalmente, toccando Plancia il gioco perde il controllo finché non ci clicchi di nuovo sopra. Per evitarlo, apri Plancia con `Apri in Chrome.cmd` o `Apri in Edge.cmd` e nella sezione **Collega** premi **Attiva modalità schermo touch**: i tocchi premono i pulsanti e il gioco resta attivo. Metti il gioco in finestra senza bordi (Borderless). In questa modalità la tastiera non scrive nella finestra di Plancia: per scrivere in un campo, disattivala. Vale solo per la finestra aperta con quei due file, non per una normale scheda del browser.

## Party con gli amici

1. Nella sezione **Social** premi **Crea party**: Plancia ti dà un codice di sei lettere.
2. Dai il codice agli amici. Lo scrivono nella loro Plancia, sempre in **Social**.
3. Chi ha aperto il party decide chi far entrare, può nominare un delegato, allontanare qualcuno o metterlo tra gli osservatori.

Si può stare in più party insieme, fino a 4. Tutti devono avere almeno la versione 0.1.22.

## Aggiornamenti

Nella pagina sul PC, sezione **Collega**, pannello **Aggiornamenti**: premi **Controlla aggiornamenti**, poi **Installa**. I tuoi dati restano dove sono.

I dati del gioco, come navi, missioni e blueprint, si aggiornano da soli quando esce una nuova versione di Star Citizen.

## Fonti dei dati

- Schede tecniche delle navi, blueprint e missioni: [Star Citizen Wiki](https://api.star-citizen.wiki), dati della community estratti dai file di gioco.
- Elenco delle navi, ruoli e foto: [UEX](https://uexcorp.space).
- Contratti, solo se l'hai installato tu nel gioco: [StarStrings di MrKraken](https://github.com/MrKraken/StarStrings). Plancia legge il file dalla cartella del gioco, non lo contiene e non lo invia.

Grazie a chi li mantiene. Plancia è gratuita e non ha scopo commerciale.

## Riservatezza

Plancia funziona sulla rete di casa. I tuoi dati restano sul tuo PC, nella cartella `.data` accanto a `Plancia.exe`. Plancia non legge la memoria del gioco e non lo modifica.

L'unica eccezione è il party, e solo finché ne hai uno aperto. In quel caso Plancia manda a chi è nel party, attraverso un servizio su internet: nome, nave e i suoi dati di volo, posto a bordo, salute, scudi, scafo, dove ti trovi, e armatura, armi e accessori che hai addosso. Nessuno può mandare comandi al tuo gioco. Uscito dal party, non parte più niente.

## Note

Progetto amatoriale, non affiliato a Cloud Imperium Games o Roberts Space Industries. Star Citizen è un marchio dei rispettivi proprietari.

Copyright (c) 2026 SharX84. Tutti i diritti riservati. Vedi [LICENSE](LICENSE).
