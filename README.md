# Blaine Hiers

**I build LLM systems that run in production, and the tooling that keeps them honest.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![Entra](https://img.shields.io/badge/Entra_ID-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

I run AI engineering at a furniture retailer in Georgia. Over about six months I
took it from nothing to systems people use every day, self-hosted on hardware we
already owned, so it costs nothing per token or per seat.


## How work actually moves

Tickets go in one end, reviewed pull requests come out the other. The two things
that make it safe to leave running are the batched plan gate and a reviewer that
has never seen the code before.

```mermaid
flowchart LR
    A[Ticket queue] --> B[Triage<br/>type · repo · model tier]
    B --> C{Plan gate<br/>whole batch at once}
    C -->|not ready| H[Needs input]
    C -->|approved| D[Fan out<br/>capped at 5]
    D --> E[Fresh reviewer<br/>never the agent that wrote it]
    E --> F[Pull request<br/>opened ready for review]
    F --> G[Merged and verified]
```

A model that just talked itself into a fix is the worst possible reviewer of that
fix. So the one who checks the work is never the one who did it.

## What I work on

**Agents that do real work.** An agent sitting on a live support queue, reading
tickets and drafting replies a technician checks before they go out. I rebuilt
the second version after reading through 2,812 real tickets instead of guessing
at what actually comes in.

**Proving things work.** Nothing ships here on a demo. A release has to clear a
set of golden tasks first, scored on whether it got the right answer rather than
whether it followed orders. The harness has proved me wrong twice, which is the
whole reason to have one.

**Retrieval built from parts.** BM25 over chunks that carry their own context,
then a rerank against embeddings served locally. No framework, because I wanted
to own how the ranking behaves rather than inherit someone else's.

**MCP servers.** Teams and Slack assistants backed by a shared knowledge base
and a model running on our own hardware, so nothing leaves the network.

**Locking it down.** Single sign-on for our AI tools through Entra ID, mail
access scoped at the Graph API layer instead of by asking the model nicely, and
secrets moved out of .env files.

## Cheapest model that can do the job

Every ticket gets a tier at triage, and the rule is to default down, not up.
Spend is a design decision, not something you find out about at the end of the
month.

| Tier | Gets |
|---|---|
| Small | Renames, doc drift, a missing guard, one-line fixes |
| Mid | Ordinary bugs: reproduce, trace, patch, run the tests |
| Large | Unclear root cause, security or concurrency reasoning, or after a cheaper tier visibly failed |

## What I don't do

I work on LLM systems, not machine learning. I'm not an ML engineer and I'm not a
cloud architect. If a role needs Kubernetes and a production training pipeline,
I'm the wrong person, and I'd rather say that up front than find out later.

One caveat, so this reads straight: I have done a single fine-tune. A Nemotron
Nano trained on 200 support tickets, to find out whether the domain knowledge
could sit in the weights instead of in retrieval. At that scope it could, and it
dropped the need for a RAG reference entirely, because the answers were already
in the training set. That was an experiment and never went to production. I
count it as knowing where knowledge should live, not as ML experience.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/blaine-h-b3172221b)
