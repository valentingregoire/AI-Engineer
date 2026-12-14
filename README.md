# AI-Engineer

My notes for my AI Engineer journey

## Journey

First, let's take a look at what is out there and what people are looking for.
A great [course](https://basf.udemy.com/course/ai-engineer-career-roadmap/)
explains what companies are looking for and what to focus on.
[Link to slide deck](AI-Engineer-Career-Roadmap-Course.pdf)

### What Companies look for

1. LLMs: 63%
2. Python: 59%
3. Evals: 56%
4. Agents: 50%
5. PyTorch: 33%
6. RAG: 26%
7. Fine-tuning: 26%
8. TensorFlow: 18%
9. LangChain, LangGraph, LlamaIndex: 10%

### Four skills employers are paying for (skills map)

1. Build and deploy AI apps
   LLMs, context engineering, RAG and agents, plus evals and error analysis
   Skill: a live app with a short repot on how well it performs
2. Software engineering fundamentals
   Architecture, data stores, testing, security, ...
   Skill: Tests, CI, cost analysis, speed/reliability tradeoff
3. Using coding agents
   Manage context, writing clear specs, give the agent a way to check its work
   Skill: Specs and agent instructions in repo, plus a self-check step
4. Shape the build
   Understanding what the customer wants, deciding what belongs in the spec
   Skill: a write-up with what was left out and why, with real user feedback

### Work division

Finding out what the user wants is now the majority of the work. Sitting
together with the users is now way more important as the technical work is
done faster.

### Spec and context engineering

#### one-page spec

A one-page spec needs these parts:

- Goal
- Who's it for
- Constraints
- Examples
- Acceptance checks
- Out of scope

The spec should be part of the repository.

#### Context

- Standing rules
  Coding standards and architecture decisions, in a repo file
- Task spec
  One-page spec
- Relevant material
  The specific code, documents or data for this task
- Tools
  What may it call? Usually through MCP
- Check
  Tests or evals, the agent can run itself
