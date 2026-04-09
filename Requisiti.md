Il programma deve restare in esecuzione fino a quando l’utente non inserisce un comando esplicito di uscita. Il programma deve prevedere due soli stati di navigazione:
- menu generale
- dettaglio di un Pokémon

---

All’avvio il programma deve trovarsi nel menu generale.

Nel menu generale l’utente deve poter visualizzare l’elenco di tutti i Pokémon già scoperti (inizialmente nessuno). Nel menu generale l’utente deve poter selezionare un Pokémon tramite il suo identificativo numerico, compreso tra 1 e 155, per entrare nella schermata di dettaglio corrispondente.

Se l’utente entra nel dettaglio di un Pokémon non ancora scoperto, quel Pokémon deve essere segnato come scoperto nel momento in cui viene aperta la sua schermata di dettaglio.

---

Nella schermata di dettaglio devono essere mostrate le informazioni del Pokémon selezionato. Dalla schermata di dettaglio l’utente deve poter tornare al menu generale tramite un comando dedicato. Dalla schermata di dettaglio l’utente deve poter passare al Pokémon scoperto successivo o precedente.

La navigazione tra Pokémon scoperti deve essere circolare:

se l’utente si trova sull’ultimo Pokémon scoperto e richiede il successivo, il programma deve mostrare il primo Pokémon scoperto (e il contrario).

---

Nel menu generale l’utente deve poter cercare un Pokémon per nome.

La ricerca per nome deve essere limitata ai soli Pokémon già scoperti.

> [!WARNING]
> Se la ricerca non produce risultati, il programma deve comunicarlo in modo esplicito.

Il programma deve gestire in modo chiaro gli input non validi:
- Un identificativo esterno all’intervallo 1-155 non deve essere accettato.
- Un comando non riconosciuto non deve interrompere il programma, ma deve produrre un messaggio di errore e consentire all’utente di continuare.

[Torna indietro](Home)
