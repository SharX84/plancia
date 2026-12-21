<img src="icon.png" width="96" alt="">

# Bridgewing

[English](README.en.md)

Strumenti di bordo per Star Citizen su tablet, telefono o secondo schermo del PC. Fino alla versione 0.1.29 si chiamava Plancia.

- **Cockpit:** velocità, prua, carburante, scudi, scafo, quantum. I riquadri li disponi tu.
- **Comandi:** una pulsantiera che cambia con quello che fai, e una tastiera che preme i tasti del gioco.
- **Contratti, blueprint e navi**, con le loro schede.
- **Party e flotta:** vedi come stanno gli amici e chiedi aiuto con un tocco.
- **Tactical Map:** Stanton, Pyro e Nyx in 3D, con party, navi e beacon, chi è in Arena Commander, e per qualche secondo le navi distrutte e i piloti morti.

## Scarica

Prendi lo zip dell'ultima [versione](https://github.com/SharX84/plancia/releases/latest) ed estrailo in una cartella. Serve un PC Windows con Star Citizen.

## Come si usa

1. Fai doppio clic su `Bridgewing.exe`. Se Windows avvisa, scegli **Ulteriori informazioni**, poi **Esegui comunque**.
2. Scegli come aprirla: **Finestra di Windows**, consigliata per la massima compatibilità, o **Browser**. Lo cambi in **Impostazioni**, **Questo PC**.
3. Con il tablet o il telefono, sulla stessa rete Wi‑Fi, inquadra il QR code. Lo trovi sempre in alto e in **Impostazioni**, **Collega**, per ogni telefono o tablet.
4. Su Android tocca **Scarica l'app Android**, installala, poi tocca **Apri nell'app**.
5. Avvia Star Citizen.

Per riaprire Bridgewing fai doppio clic sull'icona vicino all'orologio.

Se usi un firewall, autorizza `Bridgewing.exe` in entrata e in uscita.

## Telemetria del gioco

Una volta sola.

1. Nel Prompt dei comandi scrivi questa riga e premi Invio:

```
setx GRPC_CLIENT_SERVER_ENABLED true
```

2. Chiudi del tutto il launcher, anche dall'icona vicino all'orologio, riaprilo e avvia il gioco.
3. Nel gioco apri **Opzioni**, **Game Telemetry**: copia la passphrase e attiva **Trigger Actions**.
4. Nella pagina sul PC apri **Impostazioni**, **Gioco**, incolla la passphrase e premi **Salva**.

## Secondo schermo del PC

Metti il gioco in finestra senza bordi, poi apri **Impostazioni**, **Questo PC**, **Apri sul secondo schermo**. Il gioco resta attivo mentre usi la finestra.

## Overlay sul gioco (in prova)

Metti il gioco in finestra senza bordi, poi accendilo in **Impostazioni**, **Overlay**. Vedi la Tactical Map sopra il gioco, e con un party aperto anche i compagni. Lì aggiungi i riquadri (mappe, compagni, avvisi, prestazioni del gioco), fino a 8, e scegli per ognuno cosa mostra, limiti e colori; anche dal pad, mentre giochi. Premi **Ins** per cliccare sui riquadri, ripremilo per tornare al gioco. Nei compagni in alto c'è chi è più vicino a 0, in fondo chi è morto. L'interruttore **Overlay** sulla Tactical Map del telefono fa muovere insieme le due mappe.

## Cockpit e Pilota

Premi la matita in alto: sposti, ridimensioni, togli e aggiungi i riquadri. Il tasto accanto apre i preset, fino a 4 per pagina; il Cockpit ne ha di suoi in nave e a piedi. In nave si apre il Cockpit, a piedi Pilota; il lucchetto in alto tiene ferma la pagina. Lingua, colori, grandezza delle scritte, nave nel Cockpit, stile dei tasti e automatismi sono in **Impostazioni**, **Personalizza**.

In Pilota il personaggio si muove con la tua salute. Per tenerlo fermo: **Personalizza**, **Animazione del pilota**.

## Tastiera

In **Comandi**, **Tastiera**, ogni pulsante preme un tasto del gioco, solo mentre il gioco è in primo piano. Si accende sul PC con **Accendi i tasti simulati**. Con **Modifica** scegli tasto, icona e nome, oppure leghi il pulsante a una funzione del gioco; **Aggiungi** crea un pulsante tuo. Quando scegli un tasto ti dice se nel gioco fa già qualcosa o se lo usa un altro pulsante. I pulsanti si mettono anche nelle barre del Cockpit e di Pilota. Espulsione, autodistruzione e sgancio del carico non ci sono.

## Party e flotta

1. In **Social** premi **Crea party** e dai il codice agli amici, oppure scrivi il loro.
2. **Permanente** resta aperto anche vuoto. La prima volta si chiede con codice e password, ed entra chi accetti. Poi lo si ritrova nella lista.
3. Per unire più party premi **Crea flotta**, poi **Invita un party**.
4. Per chiedere aiuto apri **Beacon** nella Tactical Map.

Party e flotte permanenti: serve a tutti almeno la 0.1.38.

## Aggiornamenti

Tasto destro sull'icona vicino all'orologio, **Aggiorna Bridgewing**. Oppure sul PC: **Impostazioni**, **Aggiornamenti**.

## Sicurezza e riservatezza

- Tablet e telefoni entrano solo con il codice. **Cambia codice** li scollega tutti.
- I tuoi dati restano sul PC, nella cartella `.data`. La passphrase è cifrata.
- Bridgewing non legge la memoria del gioco e non lo modifica.
- I tasti simulati restano spenti finché non li accendi sul PC.
- Nel party gli altri vedono nome, nave e dati di volo, posto, salute, scudi, scafo, luogo o modalità di Arena Commander, server, equipaggiamento e, per un minuto e mezzo, le navi che distruggi o perdi, attraverso un servizio su internet. In una flotta, gli altri party vedono nome, nave, stato, luogo e server; le flotte collegate solo i party, i beacon e il ritrovo. Chi vede il tuo beacon di munizioni vede anche le tue armi. Se vai ad aiutare, si vedono anche meta e distanza. Nessuno del party può mandare comandi al tuo gioco. Fuori dal party non parte niente.
- Resti nel party finché non esci, anche se riavvii il PC. Di un party permanente il servizio conserva nome, ruolo e ultimo accesso di chi ne fa parte, i nomi di chi chiede o è stato allontanato, e un'impronta della password.
- Sul Wi‑Fi i dati non sono cifrati: usala sulla rete di casa.

## Fonti dei dati

- Navi, blueprint e missioni: [Star Citizen Wiki](https://api.star-citizen.wiki), dati della community estratti dai file di gioco.
- Elenco delle navi, ruoli e foto: [UEX](https://uexcorp.space).
- Sagome delle navi: «Sagome wireframe» di Bridgewing, disegnate da zero, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Misure da UEX, Star Citizen Wiki e [FleetYards](https://fleetyards.net).
- Tasti predefiniti del gioco: [Star Citizen Wiki](https://starcitizen.tools/Guide:Controls), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Contratti, se l'hai installato nel gioco: [StarStrings di MrKraken](https://github.com/MrKraken/StarStrings). Bridgewing legge il file, non lo contiene e non lo invia.

Grazie a chi li mantiene.

## Note

Progetto amatoriale e gratuito, non affiliato a Cloud Imperium Games o Roberts Space Industries. Star Citizen è un marchio dei rispettivi proprietari.

Copyright (c) 2026 SharX84. Tutti i diritti riservati. Vedi [LICENSE](LICENSE).
