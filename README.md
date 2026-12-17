# Yanye Tang

Applied ML and AI engineer in Halifax, NS. Building enterprise AI agents with evaluation built in.

## Projects

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/yanyetang/enterprise-agent-marketing-budget"><img src="assets/enterprise-agent-marketing-budget.png" alt="Marketing budget agent: request, agent and tools, rule checks, LLM judge; 478 pass, 22 weak, 0 fail"></a>
<h3><a href="https://github.com/yanyetang/enterprise-agent-marketing-budget">Enterprise Agent #1: Marketing budget agent</a></h3>
An AI agent that decides where a marketing agency should spend each client's remaining campaign budget, using only evidence available at the decision date. Every plan passes a rule checker, and an LLM judge calibrated on worked answers rates 478 of 500 pass, 22 weak, 0 fail.
<br><br>
<img src="https://img.shields.io/badge/Python-30303a?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Claude_API-30303a?style=flat-square" alt="Claude API"> <img src="https://img.shields.io/badge/SQLite-30303a?style=flat-square" alt="SQLite">
</td>
<td width="33%" valign="top">
<a href="https://github.com/yanyetang/acousticwise"><img src="assets/acousticwise.png" alt="AcousticWise: log-mel spectrograms of a tanker, a passenger ship and a sailing boat"></a>
<h3><a href="https://github.com/yanyetang/acousticwise">AcousticWise</a></h3>
Classifies vessel type from underwater sound. A log-mel CNN beats an MFCC baseline on vessels never seen in training, and runs in a local Streamlit app.
<br><br>
<img src="https://img.shields.io/badge/Python-30303a?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/PyTorch-30303a?style=flat-square" alt="PyTorch"> <img src="https://img.shields.io/badge/Streamlit-30303a?style=flat-square" alt="Streamlit">
</td>
<td width="33%" valign="top">
<a href="https://github.com/yanyetang/nexus-chat-api"><img src="assets/nexus-chat-api.png" alt="nexus-chat-api: retrieve, rerank and answer, then an LLM judge scores answers and DSPy tunes the prompt"></a>
<h3><a href="https://github.com/yanyetang/nexus-chat-api">nexus-chat-api</a></h3>
Evaluates and tunes a RAG chatbot. DeepEval scores its answers with an LLM judge in CI, and DSPy (MIPROv2) uses those scores to find a better system prompt offline. The chatbot is a FastAPI backend that searches a supplier catalog (pgvector, Cohere reranking).
<br><br>
<img src="https://img.shields.io/badge/DeepEval-30303a?style=flat-square" alt="DeepEval"> <img src="https://img.shields.io/badge/DSPy-30303a?style=flat-square" alt="DSPy"> <img src="https://img.shields.io/badge/FastAPI-30303a?style=flat-square" alt="FastAPI">
</td>
</tr>
</table>

## Contact

[LinkedIn](https://www.linkedin.com/in/yanyetang/)
