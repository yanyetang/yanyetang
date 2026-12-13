# Yanye Tang

Applied Machine learning developer in Halifax, NS.

## Projects

- **[AcousticWise](https://github.com/yanyetang/acousticwise)**: classifies vessel type from underwater sound. A log-mel CNN beats an MFCC baseline on vessels never seen in training, and runs in a local Streamlit app. *Python, PyTorch, Streamlit.*
- **[nexus-chat-api](https://github.com/yanyetang/nexus-chat-api)**: evaluates and tunes a RAG chatbot. DeepEval scores its answers with an LLM judge in CI, and DSPy (MIPROv2) uses those scores to find a better system prompt offline. The chatbot is a FastAPI backend that searches a supplier catalog (pgvector, Cohere reranking). *Python, DeepEval, DSPy, FastAPI.*
- **[hackerrank-orchestrate-campaign-agent](https://github.com/yanyetang/hackerrank-orchestrate-campaign-agent)**: a tool-using Claude agent that decides where to spend marketing budgets. For 500 client requests it picks which ads to fund, where and how much, using only evidence available at each decision date, and cites the record behind every number. A rule checker and a calibrated LLM judge grade every plan (500/500 pass the checks; 0 judged fail) at about half a cent per request. *Python, Claude API, SQLite.*

## Contact

[LinkedIn](https://www.linkedin.com/in/yanyetang/)
