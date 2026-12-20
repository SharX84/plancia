<img src="icon.png" width="96" alt="">

# Bridgewing

[English](README.en.md)

**Fino alla versione 0.1.29 si chiamava Plancia.** Chi ce l'ha già la aggiorna come sempre: dati e impostazioni restano.

Strumenti di bordo per Star Citizen su telefono o tablet Android.

Un piccolo programma sul PC da gioco legge la telemetria e la mostra sul tablet, sulla rete di casa: tachimetro con i riferimenti della nave, prua, carburante, scudi e scafo, viaggio quantum, posizione, parametri vitali, contratti e reputazione, schede tecniche delle navi, blueprint e set di armature. Dalla sezione Comandi il tablet fa anche da pulsantiera: tasti grandi che cambiano da soli secondo quello che fai, a piedi, in volo, in combattimento, in estrazione, in recupero o in scansione, con i valori dal vivo e i comandi a portata di dito. Alcuni comandi si possono tenere premuti, come il ping e il limitatore di velocità. La sezione Impostazioni mostra anche come sta girando il gioco: fotogrammi, ping, memoria video, server. Ogni contratto ha la sua scheda: la descrizione che dà il gioco e i blueprint che può dare, con quelli che hai già e quelli che ti mancano. C'è anche l'elenco di tutti i contratti del gioco, da ordinare per blueprint che ti mancano. Cockpit e Pilota mostrano sei tasti adatti a quello che stai facendo, e l'icona vicino all'orologio avvisa quando esce una versione nuova.

Nella sezione Navi ti fai il tuo hangar: scegli i componenti montati e i valori si ricalcolano. Con un party vedi come stanno gli amici mentre giocate. Su uno schermo largo e basso, per esempio 2560 x 720, Bridgewing usa da sola una disposizione fatta apposta.

## Scarica

Prendi lo zip dell'ultima versione dalla pagina delle [versioni](https://github.com/SharX84/plancia/releases/latest) ed estrailo in una cartella a tua scelta.

Serve un PC Windows con Star Citizen installato. Non c'è altro da installare.

## Come si usa

1. Fai doppio clic su `Bridgewing.exe`. Windows può avvisare che il programma non è riconosciuto, perché non è firmato: scegli **Ulteriori informazioni**, poi **Esegui comunque**.
2. Si apre la pagina di Bridgewing con un QR code. Bridgewing resta attiva come icona vicino all'orologio: un clic riapre la pagina, il tasto destro la chiude.
3. Sul tablet o telefono Android, collegato alla stessa rete Wi‑Fi, inquadra il QR code.
4. Nella pagina che si apre tocca **Scarica l'app Android**, installala, poi tocca **Apri nell'app**.
5. Avvia Star Citizen. Quando entri in gioco la telemetria si collega da sola.

Per collegare un altro dispositivo premi il tasto con il QR code in alto. Per non cercare più la cartella, sul PC apri **Impostazioni**, sezione **Questo PC**, e premi **Crea icone sul Desktop**: crea le icone di Bridgewing, della finestra per il secondo schermo e della pagina in Edge e in Chrome. Lì trovi anche **Apri la cartella di Bridgewing** e **Avvia con Windows**, che la fa partire da sola quando accendi il PC.

Senza il gioco puoi premere **Prova con dati simulati** per vedere gli strumenti in funzione.

## Attivare la telemetria del gioco

Va fatto una volta sola.

1. Apri il Prompt dei comandi, scrivi questa riga e premi Invio. Poi chiudi del tutto il launcher, anche dall'icona vicino all'orologio, riaprilo e avvia Star Citizen:

```
setx GRPC_CLIENT_SERVER_ENABLED true
```

2. Dalla versione 5.0 il gioco chiede anche una passphrase. Nel gioco apri le **Opzioni**, cerca le impostazioni **Game Telemetry** e copia la passphrase.
3. Nella pagina di Bridgewing sul PC apri **Impostazioni**, sezione **Gioco**, riquadro **Telemetria del gioco**: incollala e premi **Salva**.

La passphrase resta sul tuo PC e non viene mandata a tablet o telefono. Se nel gioco la rigeneri, va incollata di nuovo.

4. Per usare i pulsanti della sezione **Comandi**, nelle stesse opzioni del gioco attiva anche **Trigger Actions**. Senza quella voce il gioco dà i dati ma non esegue i comandi.

Se Bridgewing dice **Gioco non trovato**, avvia il gioco una volta: lo riconosce mentre è in esecuzione, anche se è installato in una cartella particolare.

## Sul secondo schermo del PC, con il mouse o touch

Nella pagina di Bridgewing sul PC apri **Impostazioni**, sezione **Questo PC**, riquadro **Secondo schermo**, e premi **Apri sul secondo schermo**. Bridgewing si apre in una finestra sua: quando la tocchi o ci clicchi, il gioco resta attivo e tiene tastiera, mouse e joystick. Metti il gioco in finestra senza bordi (Borderless). Sul PC non serve il codice.

- Per spostarla, trascinala dal titolo. **Schermo intero**, **Sposta sull'altro schermo** e **Chiudi la finestra** sono in **Impostazioni**, sezione **Questo PC**, della finestra stessa.
- Bridgewing ricorda schermo e posizione. Se la chiudi con la finestra aperta, la volta dopo la riapre da sola.
- La tastiera passa a Bridgewing solo mentre scrivi in un campo. Invio, Esc o un tocco altrove la ridanno al gioco.

La finestra usa WebView2, un componente che Windows 11 ha già. Se sul tuo PC non si apre, usa `Apri in Edge.cmd` o `Apri in Chrome.cmd`: aprono Bridgewing nel browser senza barre, ma lì ogni tocco toglie il controllo al gioco.

## Il Cockpit, in nave e a piedi

Il Cockpit cambia con te: in nave gli strumenti, a piedi luogo, ambiente, armi e accessori. In alto una barra dice sempre come sta il personaggio: salute, ossigeno, battito, temperature, fame e sete. **Pilota** ha equipaggiamento e statistiche.

Se preferisci che non cambi mai, in **Impostazioni**, sezione **Personalizza**, spegni **Il Cockpit cambia con te**: diventa uno solo, fisso, e ci metti insieme i riquadri della nave e quelli a piedi.

## I riquadri del Cockpit, dove vuoi tu

Nella pagina **Cockpit** premi la matita in alto.

- **Sposta:** trascina un riquadro. Al centro di un altro si scambiano il posto, vicino a un bordo si mette di fianco.
- **Ridimensiona:** tira l'angolo. I vicini fanno posto da soli e lo schermo resta sempre pieno.
- **Togli e aggiungi:** la X toglie un riquadro, **Aggiungi** lo rimette. Ci sono anche salute, party, prestazioni del gioco e il contratto seguito, con tutti i dettagli: il testo scorre dentro il riquadro.
- **Riquadro tuo:** lo riempi tu, con fino a 12 voci anche di categorie diverse. Titolo e icona ci sono solo se li vuoi.
- **Tasti e Altri tasti:** due barre di comandi scelti da te, fino a 12 ciascuna.
- **Colori:** la tavolozza dà a un riquadro una palette sua, diversa dal resto.
- **Originale** rimette il Cockpit com'era, **Fine** salva.

Sul telefono scegli l'ordine dei riquadri e quali vedere. Ogni dispositivo ha la sua disposizione, il PC le ricorda e si possono copiare dall'uno all'altro.

## Colori e automatismi

In **Impostazioni**, sezione **Personalizza**, ogni dispositivo sceglie per sé:

- **Colori:** cinque palette pronte oppure una tinta tua. Verde, giallo e rosso degli avvisi non cambiano mai.
- **Automatismi:** Cockpit che cambia quando ti siedi o ti alzi, altitudine che lascia il posto nello spazio, tasti che seguono la situazione. Ognuno ha il suo interruttore, e i tasti puoi sceglierli tu o toglierli.
- **Menu:** scegli quali voci tenere.
- **Lingua:** italiano o inglese. Automatica segue quella del dispositivo.

**Torna all'originale** rimette tutto com'era.

## Party con gli amici

1. Nella sezione **Social** premi **Crea party**: Bridgewing ti dà un codice di sei lettere.
2. Dai il codice agli amici. Lo scrivono nella loro Bridgewing, sempre in **Social**.
3. Chi ha aperto il party decide chi far entrare, può nominare un delegato, allontanare qualcuno o metterlo tra gli osservatori.

Si può stare in più party insieme, fino a 4. Tutti devono avere almeno la versione 0.1.22; per richieste di aiuto e flotta serve la 0.1.29.

## Richieste di aiuto, flotta e Tactical Map

Nel party chiedi aiuto con un tocco: medico, riparazione, munizioni, rinforzi, scorta carico, carburante, passaggio. Bridgewing aggiunge da sola chi sei, il luogo e il server del gioco.

- Chi aiuta e chi ha chiesto possono annullare in ogni momento: l'altro riceve subito un avviso.
- **Flotta:** unisce più party con un codice suo e si collega ad altre flotte, se entrambe accettano. Le richieste arrivano a proprietari e delegati.
- **Tactical Map:** in **Social**, oppure sopra il Cockpit. È un ologramma 3D che giri, sposti e ingrandisci: ogni party è una sfera, e una linea mostra chi sta andando ad aiutare chi, con distanza e arrivo.
- **Campanella:** in alto, raccoglie richieste e avvisi.

## Aggiornamenti

Nella pagina sul PC apri **Impostazioni**, sezione **Aggiornamenti**: premi **Controlla aggiornamenti**, poi **Installa**. I tuoi dati restano dove sono.

Bridgewing scarica da sola le versioni nuove, quando il gioco è chiuso, e le installi tu con un tocco. Se preferisci solo l'avviso, spegni **Scarica da sola le versioni nuove**.

I dati del gioco, come navi, missioni e blueprint, si aggiornano da soli quando esce una nuova versione di Star Citizen.

## Fonti dei dati

- Schede tecniche delle navi, blueprint e missioni: [Star Citizen Wiki](https://api.star-citizen.wiki), dati della community estratti dai file di gioco.
- Elenco delle navi, ruoli e foto: [UEX](https://uexcorp.space).
- Contratti, solo se l'hai installato tu nel gioco: [StarStrings di MrKraken](https://github.com/MrKraken/StarStrings). Bridgewing legge il file dalla cartella del gioco, non lo contiene e non lo invia.

Grazie a chi li mantiene. Bridgewing è gratuita e non ha scopo commerciale.

## Riservatezza

Bridgewing funziona sulla rete di casa. I tuoi dati restano sul tuo PC, nella cartella `.data` accanto a `Bridgewing.exe`. Bridgewing non legge la memoria del gioco e non lo modifica.

L'unica eccezione è il party, e solo finché ne hai uno aperto. In quel caso Bridgewing manda a chi è nel party, attraverso un servizio su internet: nome, nave e i suoi dati di volo, posto a bordo, salute, scudi, scafo, dove ti trovi e su che server del gioco, e armatura, armi e accessori che hai addosso. Se il party è in una flotta, anche gli altri suoi party vedono nome, nave, stato, luogo e server; le flotte collegate vedono solo i party, quante persone sono e dove, e le richieste. Se parti per aiutare qualcuno, si vede anche dove vai e quanto manca. Nessuno può mandare comandi al tuo gioco. Uscito dal party, non parte più niente.

## Note

Progetto amatoriale, non affiliato a Cloud Imperium Games o Roberts Space Industries. Star Citizen è un marchio dei rispettivi proprietari.

Copyright (c) 2026 SharX84. Tutti i diritti riservati. Vedi [LICENSE](LICENSE).
