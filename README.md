# From POC to Production with AWS Bedrock AgentCore

A customer support AI agent built during the [BeSA Agentic AI on AWS](https://besa.techcreator.io/) program, demonstrating the full journey from a simple prototype to a production-ready multi-agent system using [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/).

## What's In This Repo

This project showcases progressively complex agent capabilities:

| Capability | Description |
|-----------|-------------|
| **Customer Support Agent** | Strands-based agent with product search and return policy tools |
| **Persistent Memory** | Semantic + summarization memory that remembers users across sessions |
| **Secure Gateway** | MCP gateway connecting to Lambda-backed warranty check and refund tools |
| **JWT Authentication** | Cognito-based auth protecting all endpoints |
| **Cedar Authorization** | Fine-grained policies (refund caps, PII blocking via Bedrock Guardrails) |
| **Online Evaluation** | Continuous quality monitoring (goal success, correctness, tool selection) |
| **OrderResearchAgent** | Declarative harness with code interpreter, gateway access, and human-in-the-loop |
| **ContainerAgent** | Node.js container-based agent |
| **PersistentReportAgent** | Agent with durable file storage across sessions |
| **Frontend Chat UI** | Flask app with Cognito auth and streaming responses |

## Architecture

```
                    [Chat Frontend (Flask)]
                           |
                      [Cognito JWT]
                           |
                [AgentCore Runtime - CustomerSupport]
                      /    |    \
                     /     |     \
          [Memory]  [Local Tools]  [MCP Gateway]
                                     /    |    \
                      [Cedar Policies]  [Warranty λ]  [Refund λ]
                           |
                    [Online Evaluation]

      [OrderResearchAgent Harness]
             /    |    \
      [Code Interp] [Gateway] [HITL: approve_exception]

      [ContainerAgent]  [PersistentReportAgent]
```

## Project Structure

```
├── app/
│   ├── CustomerSupport/       # Main agent (Strands + Python)
│   │   ├── main.py            # Entry point with @tool definitions
│   │   ├── model/             # Model loader (Claude Sonnet)
│   │   ├── memory/            # AgentCore Memory session manager
│   │   ├── mcp_client/        # MCP clients (Exa AI + Gateway)
│   │   ├── frontend/          # Flask chat UI
│   │   └── tool/              # Gateway tool schemas (warranty, refund)
│   ├── OrderResearchAgent/    # Harness agent with HITL
│   ├── ContainerAgent/        # Node.js container harness
│   └── PersistentReportAgent/ # Persistent storage harness
├── agentcore/
│   ├── agentcore.json         # All resource definitions (source of truth)
│   ├── aws-targets.json       # Deployment target (account + region)
│   └── cdk/                   # CDK infrastructure
└── AGENTS.md                  # AI assistant context
```

## Quick Start

```bash
# Prerequisites: Node.js 22+, Python 3.10+, uv, AWS credentials, AgentCore CLI

# Run locally
agentcore dev

# Deploy to AWS
agentcore deploy

# Invoke
agentcore invoke "What's the return policy for electronics?" --stream
```

## Blog Series

I wrote a 3-part series documenting my experience building this project:

1. [**From Zero to a Deployed AI Agent in 15 Minutes**](https://builder.aws.com/content/3ILjV4bSUznnqVck18rVUaNe16x/from-zero-to-a-deployed-ai-agent-in-15-minutes-my-first-taste-of-bedrock-agentcore)
2. [**Making Your AI Agent Production-Ready: Memory, Gateways, and Governance**](https://builder.aws.com/content/3ILmIVy3hg13R0vM0GtmEyH1rxb/making-your-ai-agent-production-ready-memory-gateways-and-governance)
3. [**Advanced Patterns: Harnesses, Human-in-the-Loop, and Container Agents**](https://builder.aws.com/content/3ILoXe6a6IipI9E415eGlPtiBn8/advanced-agentcore-patterns-harnesses-human-in-the-loop-and-container-agents)

## Built With

- [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) — Agent platform (runtime, memory, gateway, policies, evaluation)
- [Strands Agents](https://github.com/strands-agents/sdk-python) — Python agent framework
- [Claude Sonnet](https://www.anthropic.com/claude) — Foundation model via Bedrock
- [AWS CDK](https://aws.amazon.com/cdk/) — Infrastructure as code
- [Cedar](https://www.cedarpolicy.com/) — Authorization policy language

## Author

**Pauline Namwakira**

- LinkedIn: [linkedin.com/in/paulinenamwakira](https://www.linkedin.com/in/paulinenamwakira/)
- GitHub: [github.com/kira-PJ](https://github.com/kira-PJ)

---

*Built as part of the BeSA (Become a Solutions Architect) Agentic AI on AWS program — Week 1.*
