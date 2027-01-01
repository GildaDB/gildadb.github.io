# Gilda dei Bibliogiocatori

Sito della Gilda dei Bibliogiocatori, il gruppo di gioco di ruolo e wargame di Liberamente ODV (Firenze).

**Sito:** https://gildadb.github.io

Mostra giornate, luoghi e tavoli. Prenotazioni e date restano nella community WhatsApp.

## Aggiornare i tavoli

Non serve toccare questo repository. I tavoli arrivano dal foglio Google "GildaDB - Tavoli".

1. Un organizzatore manda al master il link del modulo. Il link non è sul sito, per evitare spam.
2. Un curatore verifica che il master sia iscritto a Liberamente ODV, controlla la riga nella scheda **Risposte** e scrive `sì` nella colonna **Approvato**.
3. Dopo qualche minuto il tavolo compare sul sito.

| Cosa vuoi fare | Come |
| --- | --- |
| Cambiare il colore di un tavolo | Modifica "Tipo di gioco" nella sua riga approvata più recente, copiando il testo esatto di una delle opzioni del modulo |
| Modificare un tavolo | Correggi la riga, oppure fai ricompilare il modulo con lo stesso nome e approva la nuova riga |
| Togliere un tavolo | Cancella `sì` da tutte le righe con quel nome |

Il nome del tavolo deve essere identico a quello del gruppo WhatsApp. Se non può esserlo, indica il nome del gruppo in `GRUPPI` (vedi sotto). La scheda **Pubblico** si compila da sola: non modificarla.

**Attenzione:** nella scheda **Risposte** non eliminare, spostare o aggiungere colonne, nemmeno quelle vuote come "Nome e cognome". Il sito le legge in base alla posizione: se cambia, i tavoli spariscono o mostrano dati sbagliati. Per lo stesso motivo non aggiungere domande al modulo. Se succede, annulla la modifica dalla cronologia delle versioni del foglio.

## Programma delle partite

Il sito mostra le partite da oggi in avanti, leggendo la scheda **Programma** dello stesso foglio. Uno script Google la compila ogni domenica sera dal planning su OneDrive.

1. Ogni mese, nella scheda **Link planning**, aggiungi una riga con mese e anno (per esempio `Febbraio 2027`) e il link del nuovo planning.
2. Nella scheda **Nomi tavoli** completa nome e colore dei giochi nuovi, che lo script aggiunge in fondo.
3. Per aggiornare subito, senza aspettare domenica, esegui la funzione `sincronizza` dello script.

Pubblicate sul web devono restare **solo** le schede Pubblico e Programma.

## Cambiare giornate, luoghi e collegamenti

Apri `index.html`, premi la matita e cerca `CONFIGURAZIONE`. Si modifica solo quel blocco:

- `GIORNATE`: giorno, orario, luogo
- `LUOGHI`: nome e indirizzo
- `PROGRAMMA_URL`: scheda "Programma" del foglio, pubblicata sul web in formato CSV
- `SEDI`: abbreviazioni dei luoghi usate nel planning
- `GRUPPI`: tavoli il cui gruppo WhatsApp ha un nome diverso dal titolo, per esempio due tavoli che usano la stessa chat
- `COMMUNITY_URL`: invito alla Taverna
- `CSV_URL`: scheda "Pubblico" del foglio, pubblicata sul web in formato CSV

Mantieni virgolette e virgole. Il sito si aggiorna qualche minuto dopo il salvataggio. Se qualcosa si rompe, la versione precedente è nella cronologia del file (**History**).

## File

- `index.html`: tutto il sito
- `fonts/`: caratteri Figtree e Marcellus, con licenza SIL Open Font License 1.1

## Diritti

© Gilda dei Bibliogiocatori. Logo, testi e codice del sito: tutti i diritti riservati. I testi dei tavoli appartengono ai rispettivi autori.

Sito senza scopo di lucro, non affiliato agli editori dei giochi citati né sponsorizzato da loro. Nomi e marchi dei giochi appartengono ai rispettivi proprietari.
