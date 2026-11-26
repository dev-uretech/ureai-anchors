# ureai-anchors

Le ancore giornaliere del registro degli accessi di UreAI.

- `anchors/` ha un file per registro (il primo è `db-access.txt`), con una riga per giorno, `AAAA-MM-GG <sha256>`, ed è a sola aggiunta. L'impronta è quella del file del giorno, calcolata col suo sale: non rivela niente del contenuto.
- Il ramo `anchors` è protetto: niente force push, niente cancellazione, e nessuna deroga, nemmeno per il proprietario.
- Il workflow giornaliero aggiunge la riga del giorno. La sorgente del workflow e le sue prove stanno nella repo della piattaforma, e qui ce n'è una copia.

Qui non ci sono dati personali, solo date e impronte.
