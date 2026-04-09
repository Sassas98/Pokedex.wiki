Il progetto è sviluppato in tre packages volti a mantenere alta l'indipendenza delle stesse classi. 

Il primo, model, rappresenta le classi del dominio reale. Contiene i Pokémon, insieme a tutte le classi volte a mantenere l'informazione. Attualmente non è strutturato per garantire persistenza o una struttura mutevole.

Il secondo, service, contiene un'astrazione utile a generici comandi console. Si è scelto di generalizzare i comandi tramite un sistema a stati finiti ispirato alla macchina di Turing, dove da uno stato attuale, un input e un modello variabile, si ottiene un nuovo stato e un output.

L'ultimo è quello della console, la View che si è scelto di adottare. Contiene le classi atte a usare i comandi mantenendo alto il livello di customizzazione futura del codice.

[Torna indietro](Home)