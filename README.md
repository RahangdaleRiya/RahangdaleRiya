# Riya Rahangdale

**Senior AI Engineer: multi-agent systems, RAG and LLM evaluation**

I build AI agents that people use at work, and I spend as much time on proving they are right as on
making them run. 5+ years in AI and machine learning, on AWS and Azure.

[Website](https://rahangdaleriya.github.io) · [LinkedIn](https://www.linkedin.com/in/riya-rahangdale) · Bangalore, India

## Production work

This code belongs to my employers, so here is what it does. Longer case studies are on
[my website](https://rahangdaleriya.github.io).

- **SalesBot, Enphase Energy.** I designed and shipped a multi-agent copilot in Microsoft Teams that
  turns questions into checked SQL. 200+ sales users, 90%+ query accuracy in production. I compared
  8+ models to choose the one it runs on, and led the threat model through VP sign-off.
- **Agent platform, ATOSS Software.** I built the Azure foundation in Terraform and Terragrunt with a
  gated pipeline and no stored secrets, and defined the reference architecture for agents,
  retrieval, observability and cost per task.
- **RAG support agent, ATOSS Software.** I am leading its takeover from an external vendor. My
  production-readiness audit found 8 risks, each with a fix.
- **GenAI and ML for banking and healthcare clients, Accenture.** RAG assistants, document
  pipelines, risk models and a Llama-2 7B fine-tuned with QLoRA, as technical lead on several projects.

## Code you can read

| Project | What it does | Built with |
|---|---|---|
| [agent-eval-harness](https://github.com/RahangdaleRiya/agent-eval-harness) | Regression tests for LLM agents: scores answers, retrieval and tool use, and fails the build when quality drops | LangGraph, LangChain, LangSmith |
| [telecom-graphrag](https://github.com/RahangdaleRiya/telecom-graphrag) | Troubleshoots network outages by following a knowledge graph from customer to failure, with a source for every step | LangGraph, Neo4j, FastAPI, Redis |
| [Customer support agent](https://github.com/RahangdaleRiya/chatbot/tree/main/customer_support_agent) | Separate services for chat, knowledge base, Jira tickets and feedback | FastAPI, LangChain, PostgreSQL, Docker |
| [RAG API](https://github.com/RahangdaleRiya/Taza_Bot) | Retrieval service on local models that filters weak matches and returns a confidence score | FastAPI, FAISS, Ollama |

## What I work with

- **Agents:** LangGraph, LangChain, Strands Agents, MCP, tool calling, guardrails, human approval
- **Retrieval:** hybrid search, reranking, Azure AI Search, OpenSearch, pgvector, FAISS
- **Evaluation:** LLM-as-a-judge, golden sets, RAGAS, LangSmith, model benchmarking
- **Cloud:** AWS (Bedrock, Lambda, DynamoDB), Azure (OpenAI, Container Apps), Terraform, Docker, CI/CD
- **Languages:** Python, SQL, JavaScript / Node.js
