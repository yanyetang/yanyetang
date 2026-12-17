# Yanye Tang

Applied ML and AI engineer in Halifax, NS. Building enterprise AI agents with evaluation built in.

## Projects

- **[Enterprise Agent #1: Marketing budget agent](https://github.com/yanyetang/enterprise-agent-marketing-budget)**: an AI agent that decides where a marketing agency should spend each client's remaining campaign budget, using only evidence available at the decision date. Every plan passes a rule checker, and an LLM judge calibrated on worked answers rates 478 of 500 pass, 22 weak, 0 fail. *Python, Claude API, SQLite.*
- **[AcousticWise](https://github.com/yanyetang/acousticwise)**: classifies vessel type from underwater sound. A log-mel CNN beats an MFCC baseline on vessels never seen in training, and runs in a local Streamlit app. *Python, PyTorch, Streamlit.*
- **[nexus-chat-api](https://github.com/yanyetang/nexus-chat-api)**: evaluates and tunes a RAG chatbot. DeepEval scores its answers with an LLM judge in CI, and DSPy (MIPROv2) uses those scores to find a better system prompt offline. The chatbot is a FastAPI backend that searches a supplier catalog (pgvector, Cohere reranking). *Python, DeepEval, DSPy, FastAPI.*

## Contact

[LinkedIn](https://www.linkedin.com/in/yanyetang/)
