---
layout: post
tags: ai_agents LLM software
---

# AI agent concepts for everyday users

You do not need a technical background to use AI agents, but knowing a few concepts helps you get better results and understand why they sometimes fail. You do not need to learn the technical details: the general idea is enough.

Each point has three parts:

- *Concept:* what it is, in plain language.
- *Practice:* how to use it in your daily work.
- *Video:* a short video that explains it well. Watching the videos is the most important part.

The videos are from the IBM Technology channel on YouTube and take 1 h 39 min in total. They are in English, but you can turn on subtitles automatically translated into other languages.

## How the pieces fit together

This diagram shows the main parts of an AI assistant or agent and how they are connected. The numbers in brackets are the points where each one is explained.

![image](/blog/files/concepts-for-agent-users-1.png){: width="560"}

Everything goes through the context window: the house rules, your prompt, the recipes, the notes and the results of the tools. The model reads what is on the desk and decides the next step: use a tool or give you an answer.

## What an agent is

1. **Agent**
   - *Concept:* An AI system that plans, uses tools such as search engines or calculators, and keeps track of what it has done.
   - *Practice:* You can give it a whole task with several steps, not just a question.
   - *Video:* [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI) (12:29)
2. **Assistant or agent**
   - *Concept:* An assistant waits for you to ask for each thing; an agent works on its own towards a goal.
   - *Practice:* Tell an agent what result you want and what it must not do, and ask it to check with you before sending, buying or deleting anything.
   - *Video:* [AI Agents and AI Assistants: A Contrast in Function](https://www.youtube.com/watch?v=IivxYYkJ2DI) (6:49)
3. **Language model (LLM)**
   - *Concept:* An AI model that has learned from huge amounts of text and writes answers based on it. It is the "brain" inside applications such as ChatGPT or Claude, not the application itself.
   - *Practice:* It can sound confident and still be wrong, so check important facts, figures and dates.
   - *Video:* [How Large Language Models Work](https://www.youtube.com/watch?v=5sLYAQS9sWQ) (5:33)
4. **Harness**
   - *Concept:* The part of the application that surrounds the model and turns it into an assistant or agent. The model is only the brain; the harness gives it hands (tools), a memory, and a way of working: plan, act and review.
   - *Practice:* The same model can do more in one application than in another, so look at what the application lets it do, not only at the model's name.
   - *Video:* [AI Model vs Agentic Harness: What Actually Drives AI](https://www.youtube.com/watch?v=ZELPNFXJ4_o) (8:30)

## Sharing the right information

{: start="5"}
5. **Context window**
   - *Concept:* Everything the model can see at once, such as your messages, its answers and the documents you share. It is like a desk with limited space: whatever does not fit on it, the model cannot see.
   - *Practice:* If a long conversation starts to go wrong, open a new one with a short summary of what matters.
   - *Video:* [What is a Context Window?](https://www.youtube.com/watch?v=-QVoIxEpFkM) (11:30)
6. **Prompt, system prompt and context**
   - *Concept:* The prompt is what you ask. The system prompt is a set of fixed instructions, like house rules, that the application gives the model before your prompt; you usually do not see it. The context is all the information the agent has when it answers, including both. Writing a good prompt is not enough if the information is missing.
   - *Practice:* Attach the document, give an example of the result you want, and say who it is for. If the application lets you save your own instructions, use them for what you always want, such as the language or the tone. Do not share passwords or confidential information unless you are sure it is allowed.
   - *Video:* [Context Engineering vs. Prompt Engineering](https://www.youtube.com/watch?v=vD0E3EUb8-8) (7:52)
7. **Too much context**
   - *Concept:* More is not always better. An agent can fail when it accumulates wrong data, an overly long history, too many tools, or contradictory information.
   - *Practice:* Use one conversation per task, share only what is relevant, and correct mistakes as soon as you see them.
   - *Video:* [Context Engineering for AI Agents: 4 Failure Modes to Avoid](https://www.youtube.com/watch?v=BwXremQ-i6I) (10:21)

## Giving it new abilities

{: start="8"}
8. **Five terms you will come across**
   - *Concept:* They are `agents.md` (a file with instructions the agent always follows), skills and MCP (explained below), agents that talk to each other, and subagents (helpers to which an agent hands part of the work).
   - *Practice:* You do not need to memorise them; it is enough to recognise them when you see them in an application.
   - *Video:* [5 AI Agent Terms You Need to Know](https://www.youtube.com/watch?v=k5jYwyhDMxA) (11:07)
9. **Skills**
   - *Concept:* Saved instructions, like a recipe, that teach the agent to do a specific task the same way every time.
   - *Practice:* If you keep repeating the same explanation, such as how to prepare your weekly report, save it as a skill. Review skills made by others before installing them.
   - *Video:* [What AI Agent Skills Are and How They Work](https://www.youtube.com/watch?v=Lg-meK5IU8Q) (12:25)
10. **MCP**
    - *Concept:* A common way to connect agents to other applications and services, like a universal plug.
    - *Practice:* It lets the agent work with, for example, your calendar or your files. Connect only services you trust and check what permissions you give.
    - *Video:* [What is MCP?](https://www.youtube.com/watch?v=eur8dUO9mvE) (3:46)
11. **Memory and RAG**
    - *Concept:* Memory is the notes the agent saves about you and your work to use in later conversations. It is not the same as the context window: the notes are kept in a drawer, and the agent puts them on the desk when it needs them. RAG means that the agent looks things up in a set of documents before answering, instead of relying only on what it learned in training.
    - *Practice:* Think of what you need: a task you repeat (skill), up-to-date data from another application (MCP), answers based on your documents (RAG), or not having to repeat your preferences (memory).
    - *Video:* [Skills vs MCP vs RAG vs Memory](https://www.youtube.com/watch?v=X4FVEEegCbk) (9:11)
