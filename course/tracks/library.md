---
title: Library: every companion course and how to search it
---
# Library: every companion course and how to search it

Learn AI is the spine: 32 modules with ecology analogies. Every outside course or book you add becomes a **companion track** with a map to the modules, a pace, and honest limits. Its free text goes into one local search library, the **course RAG**. New sources keep landing here.

| Track | Level | What it adds | Search with |
|---|---|---|---|
| [Primer: Harvard generative AI](#/track/harvard-genai) | beginner | non-technical GenAI, prompting, RAG, society | `-s hks,cs50` |
| [Hands-on: UMich AASE](#/track/aase) | intermediate | build and evaluate your own coding agent | (course site) |
| [Math: Mathematics for Machine Learning](#/track/mml) | foundations | linear algebra, calculus, probability, optimization | `-s mml` |
| [Build from zero: Karpathy, Neural Networks: Zero to Hero](#/track/nn-zero-to-hero) | beginner to intermediate | 8 code-along video lectures: micrograd/backprop, makemore 1–5 (bigrams, MLP, BatchNorm, manual backprop, WaveNet), GPT from scratch, GPT tokenizer. MIT licence (README and notebooks). Captions and notebooks are searchable. Also linked from 3 CS231N modules in the [robotics course](https://rgoldman73-dev.github.io/robotics-learning/) | `-s nnz` |
| [Build: Stanford CS336](#/track/cs336) | advanced | build an LLM from scratch, GPUs, scaling, post-training | `-s cs336` |
| [Production and safety (AI Engineering from Scratch)](#/track/production-safety) | intermediate | serving, cost, observability, release; red-teaming, alignment failures, governance. Its "Build it" lessons are also linked from m08, m10, m11, m13–m16, m18, m19 and m22–m26 | `-s aiefs` |
| [Robotics: Principles of Robot Autonomy (Stanford)](https://porabook.com/) | intermediate | open robotics textbook: dynamics, control, planning, perception, filtering/SLAM, RL. Its AA174A lectures and 40 Colab labs are wired into the [robotics course](https://rgoldman73-dev.github.io/robotics-learning/) | `-s pora` |
| [Robotics: ETH Zurich Robot Learning, fundamentals to foundation models (Mees, Spring 2026)](https://cvg.ethz.ch/lectures/Robot-Learning/) | advanced | 11 lectures (imitation learning, RL, generative models, transformers, world models, VLAs, embodied reasoning) + 10 guest talks (Physical Intelligence, NVIDIA, Google DeepMind, Meta) + 4 coding assignments. Taught as Month 9 of the [robotics course](https://rgoldman73-dev.github.io/robotics-learning/) and linked from its earlier RL/imitation modules. The Aviral Kumar (LLM recipe in robotics) and Archit Sharma (test-time compute) talks pair well with Units 6–9 | `-s eth-robotlearning` |
| [Textbooks: Cambridge free ML shelf (@bkdgiffug's list)](https://x.com/bkdgiffug/status/2094004198467899575) | foundations to advanced | 8 free textbook PDFs, page-searchable: Zhang *Mathematical Analysis of ML Algorithms* (learning theory, bandits, RL), Roberts–Yaida–Hanin *Principles of Deep Learning Theory*, Mehlig *ML with Neural Networks*, Ma–Tang *Deep Learning on Graphs*, Moitra *Algorithmic Aspects of ML*, Durrett *Probability: Theory and Examples* and *Elementary Probability for Applications*, Shalizi *Advanced Data Analysis*. #2 on the list is MML (Math track). Linked from m01, m03, m23 and m28. Reference shelf, not a course: dip in by chapter | `-s book-` |
| [Stack: The LLM Stack, from silicon to agents (Kagitha)](#/track/llm-stack) | intermediate to advanced | Free CC BY 4.0 textbook of the full LLM lifecycle: silicon and numerics, training, inference serving, agents, RAG, evals and production, plus a Stack-100M capstone. Read it on [ChapterPal](https://www.chapterpal.com/book/81e2c303-fda2-43a8-8c0f-02caeba3666e/the-llm-stack-from-silicon-to-agents) (AI tutor) or the [official site](https://prakashkagitha.github.io/llm-stack-book/). Linked from m01, m02, m04, m06–m08, m10, m14, m16, m17, m19–m28 and m31–m32 | `-s llm-stack` |
| [Frontier: MIT How2AI, Self-Evolving AI (Fall 2026)](#/track/how2ai) | advanced | AI that improves itself: prompt/context optimization, memory and skills, multi-agent evolution, RL and self-distillation, LLM-driven discovery. Its slides and readings are linked from m04, m06, m08, m11, m14–m16, m18, m22, m23 and m28–m30 | `-s how2ai` |
| [Hands-on fabrication: MIT How To Make (almost) Anything, MAS.863 (Fall 2026)](#/track/htmaa) | intermediate | Weekly making skills (CAD, cutting, electronics, machining, sensors, motors, machines). In Learn AI, start with the 2026 **AI agents** and **Edge AI** recitations (linked from m07, m08, m10, m17, m19, m26, m29 and m31); the full hardware map and shop/cost notes live in the [robotics course](https://rgoldman73-dev.github.io/robotics-learning/) | `-s htmaa` |

**Suggested order:** Primer, then Learn AI Units 1–3 with the Math track alongside, then AASE alongside Units 3–5, then Zero to Hero (code along, one lecture a week) before CS336 alongside Units 6–7. Dip into the Stack track (Kagitha) for the systems view: silicon and inference with Units 1 and 9, training with Unit 9, agents with Units 3–6. Take the Frontier track (How2AI) last, once Units 3–9 feel familiar. Dip into Production and safety whenever you ship something. The MAS.863 fabrication track can run alongside Units 8–10: do the AI agents and Edge AI recitations here, and the shop weeks in the robotics course.

## The course RAG

It lives on the Grok Bot box at `/workspace/course-rag`. It uses keyword plus embedding search, and every hit cites a page, section or video timestamp with a deep link.

```sh
/workspace/course-rag/search.py "how does attention scale with context length"   # everything
/workspace/course-rag/search.py "Kalman filter Gaussian" -s mml                   # one source
/workspace/course-rag/search.py --list                                            # sources and licences
```

Or ask Grok Bot "search the course library for …". The library stays on that computer, because some sources are licensed for personal use only.
