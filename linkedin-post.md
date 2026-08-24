# LinkedIn Post — BESA Week 1: Bedrock AgentCore

---

## Post Text (copy below):

---

Week 1 of BeSA Agentic AI on AWS: done.

I just completed the Amazon Bedrock AgentCore Getting Started Workshop, and I need to share what I learned — because it changed how I think about deploying AI agents.

Here's the thing nobody tells you about building AI agents: the agent itself is maybe 20% of the work. The other 80%? Infrastructure. Auth. Memory. Monitoring. Governance. The boring stuff that separates a demo from a product.

AgentCore collapses that 80% into CLI commands.

In one sitting, I went from zero to:

→ A deployed customer support agent (Strands framework + Claude Sonnet)
→ Persistent memory that remembers users across sessions
→ A secure gateway connecting to Lambda-backed tools (warranty checks, refund processing)
→ JWT authentication via Cognito
→ Cedar authorization policies (refund caps, PII blocking)
→ Online quality evaluation (goal success rate, correctness, tool selection accuracy)
→ A harness agent with code interpreter, human-in-the-loop approvals, and external skills
→ A container-based agent running Node.js
→ A production chat frontend

The part that hit me hardest: Cedar policies. Instead of hoping an LLM "remembers" not to process a $10,000 refund, you declare it in policy and the platform enforces it. The agent literally cannot bypass it. That's how enterprise security should work.

My biggest takeaway: the gap between POC and production isn't a technical gap anymore. It's a knowledge gap. The tools exist. You just need to know they're there.

Writing a 3-part blog series on the full journey:
Part 1: From Zero to Deployed Agent in 15 Minutes
Part 2: Making It Production-Ready (Memory, Gateways, Governance)
Part 3: Advanced Patterns (Harnesses, HITL, Container Agents)

Link to Part 1: [add your blog link here]

Badge: https://besa.techexpert.io/badge/jpauline25478855/780

GitHub repo with all the code: https://github.com/kira-PJ/bedrock-agentcore-workshop

#AWS #BedrockAgentCore #AgenticAI #BeSA #SolutionsArchitect #AI #CloudComputing #MachineLearning #GenerativeAI

---

## Suggested Image/Screenshot Carousel Order:

1. **Badge image** — Your BESA Week 1 completion badge (screenshot from the badge URL)
2. **Terminal screenshot** — The `agentcore create` and `agentcore deploy` commands showing how fast scaffolding works
3. **Agent invocation** — A terminal showing a successful `agentcore invoke` with a streaming response
4. **Memory demo** — Two sessions showing the agent remembering "Sarah" across sessions
5. **Cedar policy** — The refund limit policy code (short, visual, impressive)
6. **Architecture diagram** — The full system diagram from Part 3 (the ASCII art, recreated as a clean visual if possible)
7. **Frontend chat UI** — A screenshot of the Flask chat interface in action
8. **Evaluation results** — The `agentcore evals history` or `agentcore run eval` output

---

## Tips for the Post:

- **Lead with the badge image** as the first carousel slide or as the post's featured image — it's social proof and catches the eye
- Keep the carousel to 5-7 slides max for engagement (pick your best screenshots)
- The post is ~280 words which is in the sweet spot for LinkedIn (long enough to show depth, short enough to not get cut off badly)
- Tag relevant people/organizations: @AWS, @BeSA if they have LinkedIn pages
- Post on a Tuesday or Wednesday morning for best reach
- Reply to your own post with the link to Part 1 of the blog (LinkedIn algorithm deprioritizes posts with links in the body, so put it in the first comment instead)

---

## Alternative: Shorter Version (if you prefer punchy)

---

Completed Week 1 of BeSA Agentic AI on AWS.

One workshop. One day. Built a production AI agent system from scratch.

What surprised me most: deploying to production is literally one command (`agentcore deploy`). The hard parts — memory, auth, authorization, monitoring — are all managed services now.

The gap between "works on my laptop" and "runs in production" just got very, very small.

Writing up the full experience as a 3-part series. Stay tuned.

🏅 Badge: https://besa.techexpert.io/badge/jpauline25478855/780

#AWS #BedrockAgentCore #AgenticAI #BeSA

---
