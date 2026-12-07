<h1 align="center">Threatened AUS</h1>

<p align="center">
  An Android app for exploring Australia's threatened plants and animals,<br/>with a custom query language for searching 2,600+ species.
</p>

<p align="center">
  <code>Java</code> · <code>Android SDK</code> · <code>Firebase</code> · <code>Gradle</code> · <code>JUnit</code><br/>
  <sub>ANU COMP2100/6442 · Semester 1, 2024 · team of 5 · my role: team lead & search engine</sub>
</p>

---

<p align="center">
  <img src="assets/home.png" width="150" alt="Home screen" />
  <img src="assets/search-options.png" width="150" alt="Flora or fauna search" />
  <img src="assets/grammar-search.png" width="150" alt="Search with the query grammar" />
  <img src="assets/sort.png" width="150" alt="Sort by common or scientific name" />
  <img src="assets/detail.png" width="150" alt="Species detail page" />
</p>
<p align="center"><sub>Home · search options · grammar-based search · sort · species detail</sub></p>

<p align="center">
  <img src="assets/search-demo.gif" width="230" alt="Search demo" /><br/>
  <sub>Typing a structured query like <code>species = fauna; location = nsw</code></sub>
</p>

> This was a university group assignment, so the source stays in a private repo in line with ANU's academic integrity policy. This page covers the app, its design and what I built. Happy to walk through the code in an interview.

## About the app

Threatened AUS was built around UN Sustainable Development Goal 15 (Life on Land). It lets people explore extinct, critically endangered, endangered and vulnerable species across Australia. The data is 2,600+ species (1,952 flora and 654 fauna) scraped from the Australian Government's threatened-species database and stored in Firebase Firestore.

Users can browse by flora, fauna or Australian state and open a detail page for any species, search using a purpose-built query language (for example `species = flora; threat = critically endangered`), sign in with Firebase Authentication, and share photos in a community gallery. A background data stream also feeds new species into the app at intervals while it's running.

## What I built

I led the team of five — I set up and owned the repository, ran the meetings and kept the minutes, pulled together the final submission and wrote a good chunk of the report. On the code side, I designed and built the **search engine**: the part that turns whatever a user types into a structured, validated query.

**The query language.** I designed the grammar to be easy to type and easy for the team to build on. Semicolons chain extra filters:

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

**Tokenizer.** I built the `Token` type (23 token types as an enum) and the `Tokenizer`, which reads the raw search text, normalises it and emits tokens one at a time. It handles keywords, states, multi-word threat levels and free-text species names, and tells reserved words apart from arbitrary input. It's coded against an `ITokenizer` interface so the parser isn't tied to one implementation.

**Parser.** I wrote the recursive-descent `Parser`, which checks a token stream against the grammar with a method per rule (`parseSpecies`, `parseLocation`, `parseThreat`, `parseName`). It raises two custom exceptions — `IllegalProductionException` when the query breaks the grammar (a name after a location, say) and `IllegalTokenException` when a value is invalid (`location = endangered`) — which become the friendly in-app messages like "Input does not follow grammar" and "No results found".

**Design patterns.** A `SearchQueryFactory` uses method overloading to build the right query object from the parsed parts, which keeps object creation out of the parser and means a new kind of search is just a new class plus one factory method. A `TokenizerCollection` implements the Iterator pattern so a batch of queries can be traversed and parsed without the client code being coupled to the collection.

**Search UI.** I added the search bar and buttons to the flora and fauna screens, connected the parser's output to the AVL-tree search that returns results, built sort-by-name, and wired up the Search Options screen and the navigation between pages.

My teammates built the AVL tree, the Firestore data layer and scraping, the gallery, profiles, the data stream and the JUnit test suite (which covers my tokenizer, parser and query classes).

## How a search works

```mermaid
flowchart LR
    A["User types<br/>species = fauna; location = nsw"] --> B[Tokenizer<br/>→ tokens]
    B --> C[Parser<br/>validates grammar]
    C -->|invalid| E[Custom exception<br/>→ Toast message]
    C --> D[SearchQueryFactory<br/>→ ISearchQuery]
    D --> F[AVL tree search<br/>over Firestore data]
    F --> G[RecyclerView results<br/>sortable by name]
```

## Tech stack

**Language & platform** — Java, Android SDK (Activities, Intents, RecyclerView, SearchView), XML layouts
**Backend** — Firebase Authentication, Cloud Firestore, Firebase Storage
**Data** — XML (SAX parser) and JSON datasets scraped with Python
**Tooling** — Android Studio, Gradle (Kotlin DSL), JUnit, Git

This was where I first wrote a tokenizer and parser from a formal grammar, and it's stuck with me — getting a language to give people a helpful error instead of a crash is a surprising amount of the work. Leading five people to a fixed deadline, and merging everyone's branches in Git, taught me as much as the code did.
