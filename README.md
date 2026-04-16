# Information Retrieval Systems & Web Search

## Descrizione del Progetto
Questo repository contiene un'implementazione completa e modulare dei componenti fondamentali che costituiscono l'architettura di un motore di ricerca moderno. Il progetto esplora l'intero ciclo di vita del dato testuale: dall'acquisizione automatizzata sul web, all'indicizzazione efficiente, fino all'applicazione di algoritmi avanzati per il ranking e l'analisi dei collegamenti ipertestuali.


## Struttura e Moduli Architetturali

Il codice è organizzato in quattro macro-aree, sviluppate in ambiente Jupyter Notebook:

### 1. Data Ingestion (Scraping & Crawling)
Moduli per l'estrazione automatizzata di documenti web e l'esplorazione ricorsiva dei link.
- `Practica4a-WebScrapping.ipynb`: Implementazione di parser HTML tramite `BeautifulSoup` e `requests` per l'estrazione strutturata di dati da pagine web statiche.
- `Practica4b-WebCrawling.ipynb`: Architettura di un web crawler progettato per l'estrazione di URL, la risoluzione di percorsi relativi/assoluti e la navigazione automatizzata per categorie.

### 2. Indicizzazione (Inverted Index)
Sistemi per la memorizzazione e il recupero efficiente delle informazioni testuali.
- `practica1a-indice_invertido`: Sviluppo del modello booleano di recupero informazioni, transizione dalla matrice Termine-Documento alla costruzione di un Indice Invertito in memoria. Valutazione delle performance su query congiuntive e disgiuntive.
- `practica1b-indice_invertido_disco`: Ottimizzazione dell'Indice Invertito introducendo restrizioni hardware, con implementazione della persistenza su disco (serializzazione) per la gestione di corpus documentali scalabili.

### 3. Ranking e Scoring
Funzioni per il calcolo della rilevanza dei documenti rispetto a una query utente, analizzando i conteggi dei termini su campi multipli (es. title, body, anchor).
- `P2b_clase_abstracta_scoring`: Definizione dell'infrastruttura di base e dei vettori di conteggio dei termini.
- `P2c_cosine_scoring`: Implementazione della Similarità Coseno basata su prodotto scalare e rappresentazione vettoriale di query e documenti.
- `P2d_BM25F_window`: Implementazione di modelli probabilistici avanzati (BM25F) basati sulla frequenza dei termini normalizzata per campi documentali e tecniche di Window Scoring per penalizzare/premiare la distanza tra i termini.

### 4. Link Analysis (Web Graph)
Algoritmi per la valutazione dell'autorità e della centralità delle pagine web basati sulla struttura del grafo dei collegamenti.
- `P3a_pagerank`: Implementazione dell'algoritmo PageRank. Analisi comparativa delle prestazioni computazionali tra metodi di Algebra Lineare densa (Dense Method) e ottimizzazioni per matrici sparse.
- `P3b_pagerank_hits`: Sviluppo dell'algoritmo HITS (Hyperlink-Induced Topic Search) per la classificazione dei nodi in *Hubs* e *Authorities*.

## Tecnologie Utilizzate
- **Linguaggio**: Python 3
- **Librerie Principali**: NumPy, SciPy (per operazioni su matrici sparse e algebra lineare), Pandas, BeautifulSoup4, Requests.
- **Ambiente**: Jupyter Notebook

## Esecuzione e Test
I moduli sono stati progettati per essere eseguiti in sequenza logica, procedendo dall'acquisizione dei dati (Fase 1) fino all'analisi dei collegamenti (Fase 4). Ogni notebook contiene celle di asserzione e test per validare la correttezza matematica delle metriche implementate rispetto a output di riferimento prestabiliti.
