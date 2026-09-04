# Blaine Hiers

I build LLM systems that run in production, and the tooling that keeps them honest.

I run AI engineering at a furniture retailer in Georgia. Over about six months I
took it from nothing to systems people use every day, self-hosted on hardware we
already owned, so it costs nothing per token or per seat.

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

## What I don't do

I work on LLM systems, not machine learning. I don't train models and I'm not a
cloud architect. If a role needs Kubernetes and a training pipeline, I'm the
wrong person, and I'd rather say that up front than find out later.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/blaine-h-b3172221b)
