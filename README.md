<div align="center">

<img src="assets/header.svg" alt="Sujal Maheshwari, AI Engineer at GIVA" width="100%" />

[![Portfolio](https://img.shields.io/badge/sujalmaheshwari.com-0f766e?style=flat-square&logo=vercel&logoColor=white)](https://sujalmaheshwari.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sujal-maheshwari/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-ffd21e?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/MaheshwariSujal)
[![Priompt](https://img.shields.io/badge/Priompt-111318?style=flat-square)](https://priompt.com)
[![Resume](https://img.shields.io/badge/Resume-111318?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1cdZmFz-Dk1aosrFyebiA_M7PCXfzJRX5/view?usp=sharing)
[![Email](https://img.shields.io/badge/Email-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:sujalmaheshwari07@gmail.com)

</div>

I build AI systems that run in production: agents that do real work, models that are served and monitored, and the data layers underneath them. I also train language models from scratch and maintain open-source infrastructure for agents.

```text
now        AI Engineer @ GIVA, Bengaluru
before     BeastLife · STARTHACK.IO · Basal AI
building   Priompt, a Git for AI prompts (maintainer)
shipped    125M-param LM from scratch · 4 PyPI packages
stack      Python · Go · PyTorch · LangGraph · MCP · Azure · Docker
```

## By the numbers

| | | |
|:--|--:|:--|
| Agent latency | **7 min → 30 s** | Parallel LangGraph code evaluation, 14× faster |
| RAG accuracy | **62% → 86%** | Repo indexing with AST-aware chunking |
| Content turnaround | **3 days → 15 min** | Fine-tuned GPT-4.1 at 96% accuracy |
| Pipeline time | **5+ hrs → 45 min** | Parallelised Shopify pipeline, 130K+ records |
| Language model | **125M params** | Trained from scratch, 6.19 perplexity |
| Prompt fetch | **~1,240× faster** | Priompt client cache, under 1 ms vs 173 ms |

## Experience

**AI Engineer, GIVA** · Oct 2026 – now · Bengaluru
Production AI agents for trend scouting, analytics and competitor monitoring, with ownership of agent deployment and cloud AI cost. Price-to-unit forecasting models hosted through an MLOps pipeline, and a dense SKU-level knowledge graph with an agent-ready data layer that agents and humans share.

**AI Intern, BeastLife** · Apr – Sep 2026 · Gurugram
LangGraph and Claude recruiting platform (inbox to scored candidate cards). WhatsApp agent negotiating influencer barter deals over Twilio. Competitive-intelligence platform over news, arXiv and PubMed with a source-cited research agent (190 backend tests). News-to-reel pipeline publishing to Instagram.

**AI Architect (Freelance), STARTHACK.IO** · Sept 2025 – Feb 2026
Parallel LangGraph evaluation agents (7 min → 30 s), a real-time voice-to-voice interview system on GPT Real-Time APIs, and a RAG pipeline that lifted retrieval accuracy from 62% to 86%.

**AI Data Scientist Intern, Basal AI** · May – Aug 2025 · Remote
Fine-tuned GPT-4.1 on Azure AI Foundry (3 days → 15 min), parallelised a 130K+ record pipeline (5+ hrs → 45 min), and shipped Teams agents replacing manual reporting in 3 workflows.

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### [Priompt](https://github.com/priompt)
**Git for AI prompts.** Versioned prompts served by address and pushed live to every agent using them. A semantic diff scores how far an edit's meaning ripples, so agents hot-reload safe changes and hold risky ones for a human.

Seven-repo Go platform: gRPC server, Python and JS SDKs, OIDC SSO auth, AES-256-GCM storage. 22/22 end-to-end suites pass.

[Site](https://priompt.com) · [Docs](https://docs.priompt.com) · [Org](https://github.com/priompt)

</td>
<td width="50%" valign="top">

### [Librarian](https://huggingface.co/MaheshwariSujal/librarian-base-130m)
**A language model, from scratch.** 125M-parameter GPT with a custom BPE tokenizer, RoPE, RMSNorm and SwiGLU, trained on WikiText-103 and TinyStories to 6.19 perplexity, then LoRA-tuned for dialogue.

Training stack released as `librarian-press`: config-driven, multi-GPU DDP.

[Model](https://huggingface.co/MaheshwariSujal/librarian-base-130m) · [Docs](https://librarian-press-docs.vercel.app/) · [PyPI](https://pypi.org/project/librarian-press/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [DriftGuard](https://github.com/sujal-maheshwari2004/DriftGuard)
**Mistake memory for agents.** Stores failures as causal action → feedback → outcome graphs and warns before a similar risky step repeats. Ships an MCP server, a LangGraph adapter and a benchmark harness.

[GitHub](https://github.com/sujal-maheshwari2004/DriftGuard) · [Docs](https://drift-guard-ai-docs.vercel.app/) · [PyPI](https://pypi.org/project/driftguard-ai/)

</td>
<td width="50%" valign="top">

### [ToolStore](https://github.com/sujal-maheshwari2004/ToolStore)
**MCP servers from plain English.** Semantic search, cross-encoder reranking and an AST security scan turn a tool description into a runnable server. 100% build accuracy across 32,767 evaluated subsets.

[GitHub](https://github.com/sujal-maheshwari2004/ToolStore) · [Docs](https://tool-store-py-docs.vercel.app/) · [PyPI](https://pypi.org/project/toolstorepy/)

</td>
</tr>
</table>

## Stack

`Python` `Go` `C++` `JavaScript` `SQL` · `PyTorch` `LangGraph` `LangChain` `RAG` `LoRA` `MCP` · `FastAPI` `gRPC` `Kafka` `React` · `Azure` `Docker` `GitHub Actions` `Prometheus` `Grafana` · `PostgreSQL` `MongoDB` `Redis` `ChromaDB`

<div align="center">

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=sujal-maheshwari2004&show_icons=true&hide_border=true&theme=transparent&title_color=0f766e&icon_color=2dd4bf&text_color=8b93a1&count_private=true&hide_title=true" height="150" />

<br/>

**[sujalmaheshwari.com](https://sujalmaheshwari.com)** · [sujalmaheshwari07@gmail.com](mailto:sujalmaheshwari07@gmail.com)

</div>
