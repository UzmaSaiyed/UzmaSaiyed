# Hi, I’m Uzma Saiyed 👋

[Portfolio](https://uzmasaiyed-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/uzma-saiyed-903434262) · [All repositories](https://github.com/UzmaSaiyed?tab=repositories)

I’m pursuing an M.Sc. in Artificial Intelligence at St. Xavier’s College in Ahmedabad, India. I build AI assistants and write tests for the moments when they should ask for help, check a source or say “I don’t know.”

**My toolkit**  
`Python` `SQL` `PyTorch` `LangGraph` `FastAPI` `PostgreSQL` `Docker` `AWS`

## Featured projects

| Project | What I built and tested |
| --- | --- |
| [Customer Support Agent](https://github.com/UzmaSaiyed/support-agent) | I built a LangGraph chatbot for a demo store. Three Gemini agents use MCP tools to handle support requests, with staff approval for refunds. It passed [**49 of 50 scripted chats**](https://github.com/UzmaSaiyed/support-agent/blob/main/evals/report.md). |
| [RAG Knowledge Assistant](https://github.com/UzmaSaiyed/rag-knowledge-assistant) | I built a search assistant that cites pages from 21 research papers. It correctly answered **15 of 16** questions with supporting evidence and declined all 4 without it. |
| [Support Ticket Extraction](https://github.com/UzmaSaiyed/llm-ticket-extraction) | I fine-tuned Qwen2.5-1.5B with LoRA to extract category and intent. On 54 messages in a different writing style, it got both fields right **51 times**. My TF-IDF baseline got 38. |
| [Study Planner MCP Server](https://github.com/UzmaSaiyed/study-planner-mcp) | I built **5 tools** with Python and SQLite so Claude Desktop can find and update study tasks. I used pytest to check that edits require a single-use confirmation code. |

## When the right page wasn’t enough

My RAG assistant once answered “I don’t know” to a question about BERT. My search metric counted it as a success because it found the right page. The passage with the answer ranked **eighth**.

I changed the test to check whether the top five passages contained the evidence. Vector search found it for **10 of 16** held-out questions. Adding BM25 keyword search and a MiniLM reranker brought that to **15 of 16**.

## Research

I co-developed a [Q-learning agent for prompt selection](https://github.com/UzmaSaiyed/Reinforcement-Learning-Based-Prompt-Template-Selection-for-Large-Language-Models) to study whether choosing a prompt based on the type of question improves an LLM’s answers.

At LJ University’s 2nd ICRAECA, I presented a paper on machine learning in education and a poster on AI in healthcare.
