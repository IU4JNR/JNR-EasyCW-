# JNR EasyCW

[English](README.en.md)

Programma per Windows 11 per imparare la telegrafia (CW) in ricezione e trasmissione, con paddle, tasto verticale o bug collegati a un Arduino Uno, a un Raspberry Pi Zero o a una scheda RP2040-Zero.

## [⬇ Scarica l'ultima versione](https://github.com/IU4JNR/JNR-EasyCW-/releases/latest)

Scarica **JNR-EasyCW-Setup.exe** e aprilo. Non servono diritti di amministratore né altri programmi. Il file non ha firma digitale, quindi Windows può mostrare "PC protetto da Windows": scegli *Ulteriori informazioni → Esegui comunque*.

L'installazione comprende il programma, il codice per Arduino, Raspberry Pi Zero e RP2040-Zero e le guide in cinque lingue. Le guide e i file per le schede si aprono da *Impostazioni → Adattatore e guide*.

## Funzioni

- **Ricezione**: lezioni con metodo Koch e pause Farnsworth, un carattere alla volta, gruppi, parole, nominativi e ripasso dei caratteri più difficili
- **Hard to identify?**: scegli le coppie di caratteri che confondi, ad esempio S e H oppure 7 e 8. Il programma manda 10, 15, 20 o 25 nominativi reali che li contengono, a velocità variabile fra il minimo e il massimo che imposti. Mostra ogni errore e ripropone più avanti i nominativi sbagliati, finché non li riconosci
- **Trasmissione**: riconosce ciò che batti, segnala gli errori e valuta le pause
- **Progressi**: percentuale per ogni carattere, ultimi esercizi e *Grafico e tendenza*, che dice se stai migliorando o peggiorando e prevede dove arriverai nelle prossime settimane
- **Tasti**: paddle iambic A e B, verticale, bug. Senza adattatore: Ctrl sinistro = punto, Ctrl destro = linea
- **Pannello da ricetrasmettitore**: scala di sintonia per velocità dei caratteri ed effettiva, manopole per velocità, tono e volume, strumento ad ago, levetta per l'interpunzione
- **Cinque lingue**: italiano, inglese, spagnolo, francese e tedesco. Segue Windows, oppure si sceglie nelle Impostazioni
- **Aggiornamenti**: avvisa quando esce una nuova versione, la scarica e la installa quando lo confermi. Il tasto *Verifica aggiornamenti* controlla subito; il controllo all'avvio si può disattivare nelle Impostazioni

Impostazioni e progressi restano sul PC, in `%APPDATA%\JNR EasyCW\dati.json`. Il programma usa Internet per chiedere a GitHub se c'è una nuova versione e, solo quando lo chiedi tu, per scaricare l'elenco dei nominativi Master.dta da [supercheckpartial.com](https://www.supercheckpartial.com). In alternativa si può aprire un file Master.dta o Master.scp che hai già.

## Problemi comuni

| Problema | Rimedio |
|---|---|
| Porta occupata | Chiudi il Monitor seriale dell'Arduino IDE |
| Adattatore non trovato | Scegli la porta COM nelle Impostazioni: la ricerca automatica prova solo Arduino, CH340 e le schede Raspberry e RP2040 preparate con le guide |
| Tono in ritardo | Usa cuffie con il filo, non Bluetooth |
| Un punto diventa due | Guarda *Ultima pressione* nelle Impostazioni: rilascia prima o abbassa la velocità dei caratteri |
