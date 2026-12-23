# Hi, I'm Ravi 👋

**Java backend developer building AI features that can be measured and trusted.**

I work mainly with Java and Spring Boot. Lately I have been building AI applications that run on local models, so private data never leaves the server. I like to test an AI feature with real numbers before I believe it works.

## Featured projects

### [RAG Evaluation](https://github.com/raviParihar94/RAG-Evaluation)
Question answering over your own documents, with tools to check how good each answer is.
- Finds answers with vector search and full-text search together (PostgreSQL, pgvector)
- Scores answers for relevance and faithfulness, and flags made-up answers
- Checks uploaded documents for hidden instructions: caught 54 of 65 in my tests, and the README also lists what it missed
- JWT login with roles, tenant-level document access, Prometheus and Grafana monitoring, CI

`Java` `Spring Boot` `Spring AI` `PostgreSQL` `pgvector` `Ollama` `Docker` `Kubernetes`

### [Service Incident Assistant](https://github.com/raviParihar94/service-incident-assistant)
A chat assistant that helps support staff fix common software problems, one step at a time.
- Shows only human-approved steps. AI finds the right problem, it never writes the fix
- Has a built-in accuracy page that tests the bot on a fixed set of questions
- Excel upload that hides phone numbers, emails and tax IDs before saving
- 120+ automated tests, using a real PostgreSQL through Testcontainers

`Java` `Spring Boot` `PostgreSQL` `pgvector` `Ollama` `JavaScript` `Docker`

### [OpenTape Lab](https://github.com/raviParihar94/order-block)
A market workspace demo with accounts and a trading journal. All market data is fictional.

`TypeScript` `React` `Node.js` `PostgreSQL`

## What I work with

| | |
|---|---|
| **Backend** | Java, Spring Boot, Spring Security, REST, GraphQL, WebSocket, microservices |
| **AI** | Spring AI, Ollama, RAG, embeddings, evaluation |
| **Data** | PostgreSQL, pgvector, Flyway, MySQL, MongoDB |
| **Tools** | Docker, GitHub Actions, JUnit, Testcontainers, Prometheus, Grafana |
| **Also used** | TypeScript, React, Node.js, Python, AWS S3 |

## Now

Practising [data structures and algorithms](https://github.com/raviParihar94/DSA-Practice) in Java, and learning how to make AI answers more accurate.
