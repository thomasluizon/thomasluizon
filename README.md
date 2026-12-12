<div align="center">

# Thomas Luizon

**Senior Full-Stack Product Engineer**

I build products end to end with .NET, TypeScript, Python and LLM agents.<br>
São Paulo, Brazil (UTC-3).

[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=vercel&logoColor=white)](https://thomas-luizon-portfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/thomas-luizon/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:thomaslrgregorio@gmail.com)

</div>

---

## <img src="https://raw.githubusercontent.com/orbit-habits/.github/main/profile/orbit.png" width="28" alt=""> Orbit

**An AI that keeps your routine going.** A habit coach I built solo, for web and Android.

[Website](https://useorbit.org) · [Web app](https://app.useorbit.org) · [Frontend code](https://github.com/orbit-habits/orbit-ui-mobile) · [API code](https://github.com/orbit-habits/orbit-api)

| Part | Built with |
|---|---|
| **Apps** | Next.js and React on the web. Expo and React Native on Android, with a home-screen widget |
| **API** | .NET 10, Clean Architecture, CQRS, PostgreSQL |
| **AI** | 71 in-app tools, plus an OAuth 2.1 MCP server with 94 tools |
| **Integrations** | Google Calendar, Notion, Stripe, Google Play Billing |

The rule behind the AI: every AI and MCP action goes through the same command pipeline as the app, never straight to the database. Risky changes ask for confirmation first.

## How I ship with AI agents

Agents write most of the code. I own the spec, the checks, the review and the decision. That is how I merged more than 3,000 pull requests on Orbit.

```mermaid
flowchart TD
    A[Ticket with a pass or fail check] --> B[Agent in its own git worktree]
    B --> C[Pull request and CI]
    C --> D[Fresh AI review]
    D --> E[Merge]
    C -. fails .-> B
    D -. findings .-> B
```

## Selected work

| Domain | What I did |
|---|---|
| **Wealth management** | Moved trade generation to an async flow: 25% more peak throughput (C#, Python, AWS) |
| **AI outreach** | Turned an AI texting and calling agent into a HIPAA-aware .NET product, load-tested at 10,000 members with no duplicate sends |
| **Accounting SaaS** | Built LLM insights where code computes every number and a verifier drops ungrounded ones (Django, OpenAI, Nuxt) |
| **Investment platform, XP Inc.** | Cut financial batch time by 60% by removing PostgreSQL lock contention, and card approval from days to minutes (.NET, Kafka) |

## Toolbox

| Area | Tools |
|---|---|
| **Languages** | C#, TypeScript, Python, Go, Ruby |
| **Backend** | .NET, Django, Rails, Node.js |
| **Frontend** | React, Next.js, React Native, Expo |
| **Data and messaging** | PostgreSQL, SQL Server, DynamoDB, Redis, Kafka, RabbitMQ, SQS |
| **Cloud** | AWS, Azure, Google Cloud |
| **AI** | Claude API, OpenAI API, MCP, agent workflows |
