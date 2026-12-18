<p align="center">
  <img src="./assets/profile-header.svg" alt="Daniel Trindade, software engineer: backend, full stack and applied AI" width="960">
</p>
<p align="center">
  <a href="https://danieltrindade.dev">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/danielotrindade/">LinkedIn</a> ·
  <a href="https://ask.danieltrindade.dev">Try AskMeRAG</a>
</p>

I'm a software engineer based in Manaus, Brazil. At work, I build payment integrations in C# and .NET: APIs, webhooks, and RabbitMQ consumers designed to handle retries without processing the same payment twice. In my own projects, I work with TypeScript and experiment with how to make AI answers easier to verify.

## Featured project · AskMeRAG

[**AskMeRAG**](https://github.com/DanielTrindade/ask-me-rag) is a bilingual assistant that answers questions about my work. It retrieves sources using PostgreSQL full-text search and checks the answer against those sources before showing it. If it can't find enough evidence, it says so.

**Next.js · TypeScript · PostgreSQL · Groq**  
[Try the demo →](https://ask.danieltrindade.dev) · [Read how it works →](https://github.com/DanielTrindade/ask-me-rag#architecture)

## More projects

| Project | What it does |
| :-- | :-- |
| [**Easy Grades**](https://github.com/DanielTrindade/easy-grades) | Turns a UFAM transcript into a prerequisite map and semester planner. The PDF is processed in memory; the results stay in the browser. |
| [**Quest Fast**](https://github.com/DanielTrindade/quest-fast) | Self-hosted tabletop for D&D 5e. Maps, dice and combat sync over WebSockets; the server keeps hidden information from players. |
| [**MyTinyURL**](https://github.com/DanielTrindade/mytinyurl) | URL shortener with PostgreSQL sharding, a Redis cache and a background analytics worker. Built with Bun, Elysia and React. |
| [**Multi-Gateway Payments**](https://github.com/DanielTrindade/multigateway-api) | Personal Laravel API that explores provider failover, refunds and role-based access. |
| [**MathQuest**](https://github.com/DanielTrindade/math-quest) | UFAM outreach prototype that asks students how they reasoned through a math problem and provides feedback, with an offline fallback. |

## Stack

- **Backend:** C#, .NET 8, ASP.NET Core, Node.js, TypeScript, REST APIs, RabbitMQ
- **Frontend:** React, Next.js, Angular (Signals)
- **Data & delivery:** PostgreSQL, SQL Server, Redis, Docker, GitHub Actions
- **Applied AI:** RAG, source-grounding checks, and agent-assisted development with tests and human review
