# Search Engine – C++ / PostgreSQL

A full-stack search engine built primarily in C++, featuring a custom web crawler, indexing system, and web interface. Developed on Linux, the project combines backend systems, database management, and web technologies to crawl, index, and retrieve information from the web.

Beyond traditional keyword search, the project includes experiments in semantic search and graph traversal through a Contexto-inspired word association game and a Wikipedia navigation solver.

## Features

### Web Crawler
- Recursively crawls websites starting from user-defined seed URLs, discovering and following links across pages.
- Respects `robots.txt` rules to determine which pages can be crawled.
- Uses PostgreSQL to maintain a persistent crawl queue, track previously visited URLs, and cache crawl state to avoid duplicate requests.
- Uses multithreading to parallelize crawling and improve throughput.

### Indexing & Search
- Extracts text content from crawled webpages and processes it into searchable terms.
- Normalizes extracted text and removes common stop words to reduce unnecessary index entries.
- Implements an inverted index to efficiently map terms to the documents containing them.
- Stores indexed documents and associated metadata in PostgreSQL for retrieval.

### Semantic Search – Contexto
A word association game inspired by Contexto, where the objective is to discover a hidden target word using semantic similarity rather than traditional clues.

- Uses text embeddings to represent words based on their semantic meaning.
- Compares the semantic similarity of guesses against the target word.
- Uses a language model to generate embeddings, allowing words with related meanings to be identified even when they do not share the same spelling.

### WikiRace Solver
An implementation of WikiRace, a game where the objective is to navigate from one Wikipedia article to another by following links between pages.

- Downloaded and processed a large Wikipedia dataset containing millions of articles.
- Models Wikipedia articles and their links as a graph.
- Implemented optimized bidirectional search to find paths between two articles.
- Reduced the number of explored pages from approximately 5 million to around 500 compared to a unidirectional search.

## Architecture

The project is divided into a C++ backend, web frontend, and PostgreSQL database.

| Component | Technologies |
|---|---|
| Backend | C++ |
| Frontend | HTML, CSS, JavaScript |
| Web Server | Apache |
| Database | PostgreSQL |
| Database Interface | libpqxx |

The backend handles crawling, indexing, search operations, and application logic. PostgreSQL provides persistent storage for crawl state, queues, indexed documents, and associated data. The frontend provides the interface for interacting with the search engine and its additional features.

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| C++ | Core application and backend development |
| PostgreSQL | Persistent storage and database management |
| libpqxx | C++ PostgreSQL interface |
| HTML / CSS / JavaScript | Web frontend |
| Apache | Web server |
| libcurl | HTTP requests and webpage retrieval |
| uWebSockets | WebSocket networking |
| Lexbor | HTML parsing and document extraction |
| nlohmann/json | JSON parsing and serialization |
| Boost.URL | URL parsing and manipulation |
| CTemplate | Backend HTML templating |
| llama.cpp | Language model inference and text embeddings |
| CMake | Build system |
| Neovim | Development environment |
| Linux | Development and server environment |

## Performance & Optimization

- **Parallelized Crawling:** Implemented a multithreaded crawler using a thread pool, reducing the time required to crawl 100 websites from 3 minutes 27 seconds to 27 seconds (approximately 7.7× faster).
- **Optimized Graph Search:** Implemented bidirectional search for WikiRace, reducing explored pages from approximately 5 million to around 500.
- **Database-Backed Crawling:** Used PostgreSQL to persist crawl queues and visited URL data, avoiding redundant requests and maintaining crawl state.

## Development & Deployment

- Developed using C++ on Linux with CMake as the build system.
- Deployed the web application on a Linux server using Apache.
- Uses PostgreSQL for persistent application data.
- The frontend is built with HTML, CSS, and JavaScript, communicating with the C++ backend.

## Project Goals

The project was developed to explore search engine architecture, backend engineering, and efficient information retrieval. Additional features such as semantic word search and Wikipedia graph traversal were built to experiment with natural language processing, embeddings, and graph algorithms.
