# Hi, I'm Blaine

**I build AI tools people can use at work, plus the tests and access rules that keep them safe.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Entra ID](https://img.shields.io/badge/Entra_ID-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

I'm the Manager of AI Engineering at a furniture retailer in Georgia. Before
that, I spent about five years in IT support and administration. That's why I
think about sign-in, support and what breaks as much as I think about the model.

## Projects

| Project | What it does |
|---|---|
| [Gauntlet](https://github.com/blaine-hiers/Gauntlet) | Tests whether a `CLAUDE.md` file is actually helping, using fixed tasks, hard checks and a scored judge |
| [Onramp](https://github.com/blaine-hiers/Onramp) | A starter for MCP servers with input checks, dry runs, an audit log and two-step confirmation for risky actions |
| [Nightshift](https://github.com/blaine-hiers/Nightshift) | Turns a queue of GitHub issues into reviewed pull requests, with a person approving the plans and the merges |
| [Headroom](https://github.com/blaine-hiers/Headroom) | Shows whether a local AI model fits your GPU, for how many users and how fast. [Try it live](https://blaine-hiers.github.io/Headroom/) |

## How I work

I build with AI coding agents. I design the work, approve the plans and decide
what ships.

```mermaid
flowchart LR
    A[Issue] --> B[Plan]
    B --> C{I approve?}
    C -->|not yet| B
    C -->|yes| D[Agent builds]
    D --> E[A different agent reviews]
    E --> F[Pull request]
    F --> G[I decide on the merge]
```

- **Test before trust.** If every model passes, the test is too easy.
- **Limit access.** A tool should get only the permissions it needs.
- **Keep a person in charge.** Risky steps need a human yes.
- **Start small.** I use the cheapest model that can do the job and move up only
  when the work needs it.

## What I work with

- **AI:** Claude Code, OpenAI's coding tools, MCP, agent testing, local models
- **Access and IT:** Entra ID, Microsoft 365, Active Directory, PowerShell
- **Building and shipping:** GitHub, CI checks, Vercel, AWS
- **Code:** Python, JavaScript and TypeScript, mostly written with AI agents and
  reviewed by me

My focus is applied AI: agents, internal tools, testing and rollout. I don't do
machine learning research.

## Say hello

[Connect with me on LinkedIn](https://www.linkedin.com/in/blaine-h-b3172221b)

*Views and projects here are my own and don't represent my employer.*
