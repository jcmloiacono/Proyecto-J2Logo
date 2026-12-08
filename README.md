# Python Keyword Practice

[English](#english) | [Italiano](#italiano)

## English

A historical Python command-line exercise for practicing keyword storage and experimenting with search-result parsing. The project includes an interactive menu, a sample text file and a script that makes a request to Google Search.

### Features explored

- Append a keyword or phrase to `keywords.txt`.
- Read words from the file and display repeated words.
- Attempt to find a domain in the HTML returned for a search query.

### Run locally

Requires Python 3 and the `requests`, `beautifulsoup4` and `lxml` packages. From the repository directory:

```bash
python -m pip install requests beautifulsoup4 lxml
python ejer01.py
```

The script reads and modifies `keywords.txt` in the current working directory. Use a copy to preserve the example data.

### Current limitations

This is a learning exercise, not a reliable SEO ranking tool. The Google search parser depends on an old HTML class and a single response; it may find no results or be blocked. A `+100` output does not establish an actual ranking. Listing splits phrases into individual words and returns only duplicates; the pagination logic also has errors. The search feature requires an internet connection and has not been verified for current Google responses.

## Italiano

Un esercizio storico Python da riga di comando per fare pratica con la memorizzazione di parole chiave e l'analisi dei risultati di ricerca. Il progetto comprende un menu interattivo, un file di esempio e uno script che invia una richiesta a Google Search.

### Funzionalità esplorate

- Aggiunta di una parola chiave o frase a `keywords.txt`.
- Lettura del file e visualizzazione delle parole ripetute.
- Tentativo di individuare un dominio nell'HTML restituito per una ricerca.

### Esecuzione locale

Sono necessari Python 3 e i pacchetti `requests`, `beautifulsoup4` e `lxml`. Dalla cartella del repository:

```bash
python -m pip install requests beautifulsoup4 lxml
python ejer01.py
```

Lo script legge e modifica `keywords.txt` nella directory corrente. Usane una copia per conservare i dati di esempio.

### Limiti attuali

È un esercizio di apprendimento, non uno strumento affidabile per il posizionamento SEO. L'analisi di Google dipende da una vecchia classe HTML e da una sola risposta: potrebbe non trovare risultati o essere bloccata. Un risultato `+100` non conferma la posizione reale. L'elenco separa le frasi in singole parole e mostra solo i duplicati; anche la paginazione contiene errori. La ricerca richiede una connessione internet e non è stata verificata con le risposte attuali di Google.
