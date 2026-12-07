<picture>
  <source media="(prefers-color-scheme: dark)" srcset="header-dark.svg">
  <img width="900" alt="Syed Zain Afaq · Software &amp; AI Engineering · Karachi, Pakistan" src="header-light.svg">
</picture>

**[Portfolio ↗](https://syed-zain-afaq-portfolio.vercel.app/)** &nbsp;·&nbsp; **[LinkedIn ↗](https://www.linkedin.com/in/syed-zain-afaq-85026b271/)** &nbsp;·&nbsp; **[Explore projects ↓](#selected-projects)**

I build software and AI tools, from checking whether a source supports a claim to making sure a webhook can be retried after a failed delivery. I am pursuing an MS in Data Science at IBA Karachi, with full-stack experience at TechStack Digital and frontend experience at Systems Limited.

## Selected projects

_Open a project below for an engineering note and a starting point in the code._

<details>
<summary><strong>VeriResearch</strong> · AI verification · Checks AI-generated research claims against the source material instead of treating fluent prose as evidence.</summary>

**Stack:** Python · FastAPI · LangGraph · React

**How it works:** Generation and verification are separate steps. The verifier checks whether a supporting quote appears in the source before treating it as evidence.

**Where to start:** The repository documents a local heuristic demo that does not require an API key.

[Open the repository](https://github.com/ZaynCodeHub/VeriResearch)

</details>

<details>
<summary><strong>HookRelay</strong> · Backend infrastructure · Delivers webhooks with a retry pipeline built for receivers that go offline or time out.</summary>

**Stack:** C# · ASP.NET Core · PostgreSQL · React

**How it works:** The API records an event before acknowledging it. Workers claim pending deliveries and retry failed requests without holding a database lock during the HTTP call.

**Where to start:** Start with the README’s architecture and delivery flow.

[Open the repository](https://github.com/ZaynCodeHub/HookRelay)

</details>

<details>
<summary><strong>BlastRadius</strong> · ML infrastructure · Traces which downstream datasets and models may be affected when an upstream asset changes.</summary>

**Stack:** Python · ML lineage

**How it works:** The lineage graph gives the analysis a concrete dependency path to follow, rather than asking the LLM to guess what might break.

**Where to start:** Start with the repository overview and example workflow.

[Open the repository](https://github.com/ZaynCodeHub/BlastRadius)

</details>

<details>
<summary><strong>Website RAG Assistant</strong> · Retrieval · Answers questions about a website using passages retrieved from its indexed pages.</summary>

**Stack:** Python · LangChain · Chroma · Gemini

**How it works:** The application embeds page content, retrieves relevant chunks, and asks the model to refrain from answering when the retrieved context is insufficient.

**Where to start:** Open the repo to see ingestion and retrieval in one small application.

[Open the repository](https://github.com/ZaynCodeHub/Chat-with-Website-RAG-Application)

</details>

## Tools I build with

- **Application engineering:** Python, FastAPI, Django, C#, ASP.NET Core, PostgreSQL
- **Frontend:** React, TypeScript
- **AI and data:** LangGraph, LangChain, retrieval-augmented generation, scikit-learn

**[Browse all repositories ↗](https://github.com/ZaynCodeHub?tab=repositories)**
