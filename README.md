<h1 align="center">🦘 Threatened AUS</h1>

<p align="center">
  <b>An Android app for exploring Australia's threatened plants and animals, with a custom query language for searching 2,600+ species.</b><br/>
  ANU COMP2100/6442 Software Design Methodologies · Semester 1, 2024 · 5-person team · <b>my role: Team Leader & Search Engine Developer</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white" />
  <img src="https://img.shields.io/badge/JUnit-25A162?logo=junit5&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" />
</p>

> **Note:** This was a university group assignment, so the source code is in a private repository in line with ANU's academic integrity policy. This page documents the app, its design and my contributions. I'm happy to walk through the code in an interview.

---

## 📱 Screenshots

<p align="center">
  <img src="assets/home.png" width="160" alt="Home screen" />
  <img src="assets/search-options.png" width="160" alt="Flora or fauna search" />
  <img src="assets/grammar-search.png" width="160" alt="Search with the query grammar" />
  <img src="assets/sort.png" width="160" alt="Sort by common or scientific name" />
  <img src="assets/detail.png" width="160" alt="Species detail page" />
</p>
<p align="center"><i>Home · Search options · Grammar-based search · Sort · Species detail</i></p>

<p align="center">
  <img src="assets/search-demo.gif" width="240" alt="Search demo" /><br/>
  <i>Typing structured queries such as <code>species = fauna; location = nsw</code></i>
</p>

## 📌 Overview

Threatened AUS supports **UN Sustainable Development Goal 15 (Life on Land)**. It helps users learn about extinct, critically endangered, endangered and vulnerable species across Australia.

- **2,600+ species** (1,952 flora, 654 fauna), scraped from the Australian Government's threatened-species database (environment.gov.au) and stored in **Firebase Firestore**
- **Browse** by flora, fauna or Australian state, and open detail pages with location, threat level and description
- **Search** with a purpose-built query language, for example `species = flora; threat = critically endangered`
- **User accounts** with Firebase Authentication, user profiles and a shared community photo gallery (Firebase Storage)
- **Live data stream** that adds new species to the app at regular intervals while it's running

## 👨‍💻 My Role: Team Leader & Search Engine

I **led the team of five**: I set up and owned the Git repository, ran team meetings and kept the minutes, coordinated the final submission, and wrote large parts of the project report. On the technical side, **I designed and built the search engine** that turns what a user types into a structured query.

### 🧩 Query language (grammar design)
I designed the grammar so that it is easy for users to type and easy for the team to build on. Semicolons chain extra filters:

```
SearchQuery    ::= SpeciesSearch
                 | SpeciesSearch ; LocationSearch
                 | SpeciesSearch ; ThreatSearch
                 | SpeciesSearch ; LocationSearch ; ThreatSearch
                 | SpeciesSearch ; NameSearch
SpeciesSearch  ::= species = flora | fauna
LocationSearch ::= location = ACT | NSW | VIC | QLD | SA | WA | NT | TAS
ThreatSearch   ::= threat = Extinct | Extinct in the Wild | Critically Endangered
                          | Endangered | Vulnerable | Conservation Dependent
NameSearch     ::= name = <string>
```

### 🔤 Tokenizer
- Built `Token` (23 token types defined as an enum) and the `Tokenizer`, which reads the raw search-bar text, normalises it and emits tokens one at a time through `next()`, `current()` and `hasNext()`
- Handles keywords, states, multi-word threat levels and free-text species names, and distinguishes reserved words from arbitrary input
- Coded against an `ITokenizer` interface so the parser isn't tied to one tokenizer implementation

### 🌳 Recursive-descent parser
- Built the `Parser`, which validates a token stream against the grammar, with a dedicated method for each rule (`parseSpecies`, `parseLocation`, `parseThreat`, `parseName`)
- Added **two custom exception types** for clear error handling:
  - `IllegalProductionException`: the query breaks the grammar (e.g. a name given after a location)
  - `IllegalTokenException`: a value is invalid (e.g. `location = endangered`)
- Those exceptions become friendly in-app messages ("Input does not follow grammar", "Invalid input", "No results found"). This implemented the **Search-Invalid** feature.

### 🏭 Factory design pattern
- Built `SearchQueryFactory`, which uses **method overloading** to create the right `ISearchQuery` implementation from the parsed parts: `SpeciesSearch`, `SpeciesLocation`, `SpeciesThreat`, `SpeciesLocationThreat` or `SpeciesName`
- Also built the supporting `Location` and `Threat` models
- This keeps object creation separate from parsing, so a new kind of search needs a new class and one factory method, with no changes to the parser

### 🔁 Iterator design pattern
- Built `TokenizerCollection` and `ITokenizerCollection` so that a batch of queries can be traversed and parsed without coupling client code to the collection
- Refactored the parser's entry point to follow the single responsibility principle

### 🔎 Search UI & integration
- Added the **SearchView** and search buttons to the flora and fauna screens, and connected the parser's output to the AVL-tree search that returns results
- Built **sort by common name / scientific name** (part of the **Search-Filter** feature) and the parsing of full species names
- Built the **Search Options** screen (choose flora or fauna) and the **navigation-bar intents** that link the home, search and profile pages, plus logout
- Wrote Javadoc for every class I created

> My teammates built the AVL tree, the Firestore data layer and data scraping, the gallery, profiles, the data stream and the JUnit test suite, which covers my tokenizer, parser and query classes.

## 🏗️ How a search works

```mermaid
flowchart LR
    A["User types<br/><code>species = fauna; location = nsw</code>"] --> B[Tokenizer<br/>→ tokens]
    B --> C[Parser<br/>validates grammar]
    C -->|invalid| E[Custom exception<br/>→ Toast message]
    C --> D[SearchQueryFactory<br/>→ ISearchQuery]
    D --> F[AVL tree search<br/>over Firestore data]
    F --> G[RecyclerView results<br/>sortable by name]
```

## 🛠️ Tech Stack

**Language & platform:** Java, Android SDK (Activities, Intents, RecyclerView, SearchView), XML layouts<br/>
**Backend services:** Firebase Authentication, Cloud Firestore, Firebase Storage<br/>
**Data:** XML (SAX parser) and JSON datasets, scraped with Python<br/>
**Concepts:** formal grammars, tokenizing and recursive-descent parsing, AVL trees, Factory / Iterator / Singleton patterns<br/>
**Tooling:** Android Studio, Gradle (Kotlin DSL), JUnit, Git (GitLab)

## 📚 What I learned

- **Language design:** how to write a formal grammar and build a tokenizer and parser that give users helpful errors instead of crashing
- **Design patterns in practice:** using Factory and Iterator to keep the search engine extensible and loosely coupled
- **Leading a team:** splitting the work across five developers, running meetings, merging everyone's work in Git and delivering on a fixed deadline
