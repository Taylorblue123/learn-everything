# Self-Study Plan: Generative AI Agents (CMSC848N)
### Personalized for a strong CS background with no prior ML/RL experience
### Pace: 5–8 hours/week | Focus: Theory + Industrial Practice

---

## How to Use This Plan

This plan mirrors UMD's CMSC848N (Fall 2025) taught by Prof. Furong Huang, but adds **3 prerequisite weeks** (Weeks 0A–0C) to build your ML and RL foundations from scratch. Each week includes:

- **Core Topics** — what to learn
- **Theory Resources** — textbooks, lectures, papers
- **Industry/Practice Resources** — blog posts, tools, codebases, tutorials
- **Hands-On Exercises** — concrete things to build or implement
- **Estimated Time** — calibrated for 5–8 hrs/week

For papers: read the abstract, introduction, and method sections first. Skip proofs on your first pass — you can return to them later.

---

## Phase 0: Prerequisites (Weeks 0A–0C)

### Week 0A: Machine Learning Foundations

**Goal:** Understand supervised learning, loss functions, gradient descent, and neural networks.

**Theory Resources:**
- Andrew Ng's Machine Learning Specialization (Coursera) — Course 1, Weeks 1–3
- 3Blue1Brown: "Neural Networks" YouTube series (4 videos, ~1 hr total)
- Chapter 5–6 of Goodfellow et al., *Deep Learning* (freely available at deeplearningbook.org)

**Industry/Practice:**
- Google's Machine Learning Crash Course (developers.google.com/machine-learning/crash-course)
- Train a simple classifier in PyTorch on MNIST — follow the official PyTorch "60-minute blitz" tutorial

**Hands-On:**
1. Implement logistic regression from scratch in NumPy
2. Train a 2-layer neural network on MNIST using PyTorch
3. Plot training loss curves and experiment with learning rates

**Key Concepts to Nail:** gradient descent, backpropagation, overfitting/underfitting, cross-entropy loss, softmax

---

### Week 0B: Reinforcement Learning Basics

**Goal:** Understand the RL framework — MDPs, policies, value functions, Q-learning, policy gradients.

**Theory Resources:**
- Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed.) — **Chapters 1–6** (freely available at incompleteideas.net/book/the-book.html)
- David Silver's RL Course (UCL/DeepMind) — Lectures 1–5 on YouTube (~1 hr each; watch at 1.5x)

**Industry/Practice:**
- OpenAI Spinning Up in Deep RL (spinningup.openai.com) — read "Part 1: Key Concepts in RL"
- Gymnasium (formerly OpenAI Gym) — install and run CartPole-v1

**Hands-On:**
1. Implement tabular Q-learning on FrozenLake from scratch
2. Implement REINFORCE (vanilla policy gradient) on CartPole
3. Compare the two: which converges faster? Why?

**Key Concepts to Nail:** state, action, reward, return, discount factor, Bellman equation, value function, Q-function, policy gradient theorem, exploration vs. exploitation

---

### Week 0C: LLM Foundations & Transformers

**Goal:** Understand transformers, attention, pretraining, fine-tuning, and how LLMs work.

**Theory Resources:**
- Andrej Karpathy: "Let's build GPT from scratch" (YouTube, ~2 hrs)
- Jay Alammar: "The Illustrated Transformer" (blog post)
- Vaswani et al., "Attention Is All You Need" (2017) — the original transformer paper

**Industry/Practice:**
- Hugging Face NLP Course (huggingface.co/learn/nlp-course) — Chapters 1–3
- Try prompting an open-source LLM via Hugging Face Transformers or Ollama locally

**Hands-On:**
1. Fine-tune a small GPT-2 model on a custom text dataset using Hugging Face
2. Implement scaled dot-product attention from scratch in PyTorch
3. Experiment with prompt engineering on different tasks

**Key Concepts to Nail:** self-attention, multi-head attention, positional encoding, autoregressive generation, tokenization, fine-tuning vs. prompting, temperature, top-k/top-p sampling

---

## Phase 1: Core Course (Weeks 1–12)

### Week 1: Introduction to AI Agents & RL

**Course Slides:** W1-L1-P1-Intro.pdf, W1-L1-P2-RL.pdf, W1-L2-RL.pdf
**Course Reading:** Sutton & Barto (revisit Chapters 1–4)

**Supplementary Theory:**
- Lilian Weng: "LLM Powered Autonomous Agents" (blog, 2023) — excellent overview of the entire agent landscape
- Survey: "A Survey on Large Language Model based Autonomous Agents" (Wang et al., 2023)

**Industry/Practice:**
- LangChain documentation — understand what an "agent" means in practice (langchain.com)
- AutoGPT and BabyAGI repos on GitHub — skim the architecture

**Hands-On:**
1. Build a simple ReAct-style agent using an LLM API + a calculator tool
2. Revisit your Week 0B RL implementations — can you solve LunarLander-v2?

**Key Concepts:** What makes something an "agent"? Perception–action loops, tool use, ReAct pattern, RL formulation of agent training

---

### Week 2: Foundations of RLHF — DPO & GRPO

**Course Slides:** W2-L1-RL.pdf, W2-L1-dpo.pdf, W2-L2-grpo.pdf
**Course Reading:** DPO paper, GRPO paper

**Supplementary Theory:**
- Ouyang et al., "Training language models to follow instructions with human feedback" (InstructGPT paper, 2022) — read this FIRST as background for RLHF
- Rafailov et al., "Direct Preference Optimization" (DPO, NeurIPS 2023)
- Shao et al., "DeepSeekMath: Pushing the Limits of Mathematical Reasoning" (GRPO, 2024)
- Ziegler et al., "Fine-Tuning Language Models from Human Preferences" (2019) — the original RLHF paper

**Industry/Practice:**
- Hugging Face TRL library (Transformer Reinforcement Learning) — has DPO trainer built-in
- Blog: "RLHF: Reinforcement Learning from Human Feedback" by Hugging Face
- Blog: "Illustrating RLHF" by Hugging Face

**Hands-On:**
1. Use the TRL library to run DPO training on a small model with a preference dataset
2. Compare outputs of a base model vs. DPO-aligned model on the same prompts
3. Read the DPO paper's derivation: can you go from the RLHF objective to the DPO loss?

**Key Concepts:** reward modeling, Bradley-Terry model, KL-constrained optimization, why DPO removes the need for a separate reward model, group relative policy optimization

---

### Week 3: Bilevel Optimization & Alignment Challenges

**Course Slides:** W3-L1&2.pdf
**Course Reading:** PARL, MaxMin-RLHF, Transfer-Q, GenARM, Collab

**Supplementary Theory:**
- Rame et al., "WARP: On the Benefits of Weight Averaged Rewarded Policies" (2024)
- Blog/tutorial on bilevel optimization (search "bilevel optimization tutorial machine learning")
- Casper et al., "Open Problems and Fundamental Limitations of RLHF" (2023)

**Industry/Practice:**
- Anthropic's Constitutional AI paper — an alternative alignment approach
- OpenAI's blog posts on their alignment research
- Explore the Chatbot Arena leaderboard (lmarena.ai) to see how alignment affects real model rankings

**Hands-On:**
1. Implement a toy bilevel optimization problem in PyTorch (e.g., hyperparameter optimization as bilevel)
2. Write a 1-page summary comparing RLHF, DPO, and Constitutional AI approaches

**Key Concepts:** bilevel optimization, inner/outer loops, alignment tax, distributional robustness, test-time alignment vs. training-time alignment

---

### Week 4: Reasoning Models — Chain-of-Thought, MCTS, ThinkLite-VL

**Course Slides:** W4-L1&2.pdf
**Course Reading:** MCTS paper, ThinkLite-VL paper

**Supplementary Theory:**
- Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (2022)
- Yao et al., "Tree of Thoughts: Deliberate Problem Solving with LLMs" (2023)
- Silver et al., "Mastering the Game of Go with Deep Neural Networks and Tree Search" (AlphaGo, 2016) — for MCTS background

**Industry/Practice:**
- OpenAI's o1/o3 model blog posts — how reasoning models work in production
- DeepSeek-R1 technical report — open-source reasoning model
- Google DeepMind's Gemini Thinking models

**Hands-On:**
1. Implement MCTS for a simple game (Tic-Tac-Toe) from scratch
2. Compare zero-shot vs. chain-of-thought vs. tree-of-thought prompting on math word problems using an LLM API
3. Measure accuracy differences across the three approaches

**Key Concepts:** chain-of-thought, self-consistency, tree search in language, compute-optimal reasoning, when to think more vs. less

---

### Week 5: Self-Improvement — EnsemW2S, SoTA with Less, MORSE-500

**Course Reading:** EnsemW2S, SoTA with Less, MORSE-500

**Supplementary Theory:**
- Burns et al., "Weak-to-Strong Generalization" (OpenAI, 2023) — the foundational paper for this line
- Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet" (2023) — important counterpoint

**Industry/Practice:**
- Blog: "Self-play and self-improvement in LLMs" (various, search for recent posts)
- Explore synthetic data generation pipelines: Alpaca, Evol-Instruct, LIMA

**Hands-On:**
1. Generate synthetic training data using a strong model, then fine-tune a weaker model on it
2. Evaluate whether the weaker model actually improves — measure on a held-out benchmark
3. Write a reflection: what are the limits of self-improvement?

**Key Concepts:** weak-to-strong generalization, ensemble methods for alignment, scalable oversight, synthetic data quality, reward hacking in self-improvement loops

---

### Week 6: Agentive Workflows — Design Patterns & Role Optimization

**Course Slides:** W5-L1&2.pdf
**Course Reading:** Web-Agent Vulnerability Analysis, AegisLLM, AdvBDGen, RLHFPoisoning

**Supplementary Theory:**
- Andrew Ng's agentic design patterns talks (YouTube/DeepLearning.AI)
- "The Landscape of Emerging AI Agent Architectures" (various surveys, 2024)
- CrewAI and AutoGen documentation for multi-agent frameworks

**Industry/Practice:**
- LangGraph documentation (langchain-ai.github.io/langgraph/) — production multi-agent orchestration
- CrewAI (crewai.com) — role-based multi-agent framework
- Microsoft AutoGen — multi-agent conversation framework
- Blog: "Building effective agents" by Anthropic (2024)

**Hands-On:**
1. Build a multi-agent workflow using LangGraph or CrewAI (e.g., a research assistant with planner + researcher + writer agents)
2. Experiment with different communication topologies (chain vs. star vs. debate)
3. Identify and document a vulnerability in your own agent system

**Key Concepts:** agent roles, communication graphs, tool-use orchestration, adversarial attacks on agents, prompt injection, defense mechanisms

---

### Week 7: Overflow — Memory, Planning & Reasoning in Agents

**Course Slides:** W6-L2.pdf
**Course Reading:** "Language Agents Tutorial: Reasoning, Memory, and Planning," WebDreamer

**Supplementary Theory:**
- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models" (2022)
- Shinn et al., "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023)
- Park et al., "Generative Agents: Interactive Simulacra of Human Behavior" (2023) — the Stanford "AI town" paper

**Industry/Practice:**
- Explore vector databases for agent memory: Pinecone, Chroma, Weaviate
- LangChain memory modules documentation
- mem0 (mem0.ai) — memory layer for AI agents

**Hands-On:**
1. Add persistent memory (via a vector database) to your Week 6 agent
2. Implement a simple Reflexion loop: agent attempts a task, reflects on failure, retries
3. Compare agent performance with and without memory

**Key Concepts:** short-term vs. long-term memory, retrieval-augmented generation (RAG), planning algorithms, world models, verbal reinforcement learning

---

### Week 8: Web Agents — Architectures & Capabilities

**Course Slides:** W7-L1.pdf, W7-L2.pdf
**Course Reading:** WebArena, VisualWebAgent, WorkArena++, WebLINX, AgentOccam, AgentSandbox

**Supplementary Theory:**
- Zhou et al., "WebArena: A Realistic Web Environment for Building Autonomous Agents" (2023)
- He et al., "WebVoyager: Building an End-to-End Web Agent with LMMs" (2024)
- Zheng et al., "GPT-4V(ision) is a Generalist Web Agent" (2024)

**Industry/Practice:**
- Playwright / Puppeteer — browser automation frameworks that underlie many web agents
- Anthropic's Computer Use capability documentation
- Browser Use (browser-use.com) — open-source web agent framework
- Skyvern — AI web agent for workflow automation

**Hands-On:**
1. Build a simple web agent using Playwright + an LLM that can navigate a website and extract information
2. Try WebArena or a similar benchmark (or a simplified version of it)
3. Analyze failure modes: where does your web agent break down?

**Key Concepts:** DOM understanding, visual grounding, action spaces for web, observation spaces (HTML vs. screenshot vs. accessibility tree), evaluation benchmarks

---

### Week 9: Code Agents — Generation & Debugging

**Course Slides:** W8-CodeAgents_Lecture1.pdf
**Course Reading:** SWE-bench, SWE-agent, OpenHands, AutoCodeRover, Self-Debug, Reflexion, DebugBench

**Supplementary Theory:**
- Jimenez et al., "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (2024)
- Yang et al., "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering" (2024)
- Wang et al., "OpenHands: An Open Platform for AI Software Developers" (2024)

**Industry/Practice:**
- GitHub Copilot, Cursor, Windsurf — commercial code agents
- Claude Code by Anthropic — agentic coding CLI
- Devin by Cognition — the first "AI software engineer"
- OpenHands (github.com/All-Hands-AI/OpenHands) — open-source code agent platform
- Aider (aider.chat) — open-source terminal-based code agent

**Hands-On:**
1. Set up SWE-agent or OpenHands locally and run it on a few SWE-bench instances
2. Build a minimal code agent: LLM + file read/write + test execution in a loop
3. Compare its performance to your own debugging on the same issues

**Key Concepts:** agent-computer interface, file navigation, test-driven debugging, repo-level understanding, trajectory-based evaluation

---

### Week 10: Code Agents — Security

**Course Slides:** W9-CodeAgents_Lecture2.pdf
**Course Reading:** OWASP Top 10, CSET 2024, "Do Users Write More Insecure Code with AI Assistants?", Veracode 2025, Apiiro 2025

**Supplementary Theory:**
- Perry et al., "Do Users Write More Insecure Code with AI Assistants?" (2023)
- OWASP Top 10 for LLM Applications (owasp.org)
- He et al., "Large Language Models for Code: Security Hardening and Adversarial Testing" (2023)

**Industry/Practice:**
- OWASP Top 10 (owasp.org/www-project-top-ten/) — essential security knowledge
- Snyk, Semgrep, CodeQL — static analysis security tools
- GitHub Advanced Security — automated vulnerability scanning
- Explore prompt injection attacks on code agents

**Hands-On:**
1. Use a code agent to generate code, then run a static analysis tool (Semgrep/CodeQL) on the output
2. Categorize vulnerabilities found by OWASP category
3. Try to craft inputs that cause a code agent to produce insecure code — document your findings

**Key Concepts:** secure code generation, vulnerability detection, supply chain attacks, prompt injection in code contexts, OWASP Top 10

---

### Week 11: World Models — Web, Robotics & Simulation

**Course Slides:** W10-FoundationModel4Robotics.pdf
**Course Reading:** TACO, Premium-TACO, FLARE, TraceVLA, IVE

**Supplementary Theory:**
- Brohan et al., "RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control" (2023)
- Ha & Schmidhuber, "World Models" (2018) — foundational work
- "A Survey on Vision-Language-Action Models for Embodied AI" (2024)

**Industry/Practice:**
- NVIDIA Isaac Sim / Omniverse — simulation for robotics
- Google DeepMind's robotics research blog posts
- Figure AI, 1X Technologies — companies building LLM-powered robots

**Hands-On:**
1. Explore a robotics simulation environment (e.g., MuJoCo, PyBullet, or Isaac Gym)
2. Train a simple policy in simulation and evaluate transfer gaps
3. Read one VLA paper closely and write a summary of how language connects to actions

**Key Concepts:** vision-language-action models, sim-to-real transfer, world models for planning, foundation models for robotics, embodied AI

---

### Week 12: AI-Generated Content Detection & Watermarking

**Course Reading:** WAVES

**Supplementary Theory:**
- Kirchenbauer et al., "A Watermark for Large Language Models" (2023)
- Mitchell et al., "DetectGPT: Zero-Shot Machine-Generated Text Detection" (2023)
- Zhao et al., "Provable Robust Watermarking for AI-Generated Text" (2023)

**Industry/Practice:**
- GPTZero, Originality.ai — commercial AI text detectors
- OpenAI's text classifier (discontinued, but learn why)
- C2PA (Coalition for Content Provenance and Authenticity) — industry standard for content authentication

**Hands-On:**
1. Implement a simple watermarking scheme (green/red list approach from Kirchenbauer et al.)
2. Test AI text detectors on human-written vs. AI-generated text — measure false positive rates
3. Try to evade detection through paraphrasing and measure robustness

**Key Concepts:** statistical watermarking, detectability vs. quality tradeoff, robustness to paraphrasing, provable guarantees, content provenance

---

## Suggested Weekly Schedule (5–8 hours)

| Day | Activity | Time |
|-----|----------|------|
| **Mon** | Watch lectures / read textbook sections | 1.5 hrs |
| **Wed** | Read the week's paper(s) — focus on abstract, intro, method | 1.5 hrs |
| **Fri** | Hands-on exercise / coding | 2 hrs |
| **Sun** | Industry reading (blogs, tools) + write a short reflection | 1–2 hrs |

---

## Key Resources (Bookmarks)

### Textbooks (Free)
- Sutton & Barto, *Reinforcement Learning* — incompleteideas.net/book/the-book.html
- Goodfellow et al., *Deep Learning* — deeplearningbook.org
- Jurafsky & Martin, *Speech and Language Processing* — web.stanford.edu/~jurafsky/slp3/

### Video Lecture Series
- David Silver's RL Course (YouTube)
- Andrej Karpathy's "Neural Networks: Zero to Hero" (YouTube)
- Stanford CS224N (NLP with Deep Learning)
- Hugging Face NLP Course (huggingface.co/learn)

### Industry Blogs & Newsletters
- Lilian Weng's Blog (lilianweng.github.io) — exceptional ML/agent explainers
- The Batch by Andrew Ng (deeplearning.ai)
- Anthropic Research Blog
- OpenAI Research Blog
- Hugging Face Blog

### Tools & Frameworks
- LangChain / LangGraph — agent orchestration
- Hugging Face TRL — RLHF/DPO training
- CrewAI / AutoGen — multi-agent frameworks
- OpenHands — code agents
- Browser Use — web agents
- Gymnasium — RL environments

---

## Tips for Self-Study Success

1. **Read papers actively.** Write a 3-sentence summary after each paper: (a) What problem? (b) What method? (c) What result?

2. **Build, don't just read.** Even a buggy implementation teaches more than a perfect understanding of the math.

3. **Use spaced repetition.** Revisit key concepts from previous weeks — especially RL fundamentals, which underpin almost everything.

4. **Join communities.** r/MachineLearning, r/LocalLLaMA, Hugging Face Discord, LangChain Discord — ask questions and learn from others.

5. **Keep a learning journal.** Track what you learned, what confused you, and what you want to revisit. This compounds over time.

6. **Theory ↔ Practice loop.** After reading a paper, ask: "Where is this used in production?" After using a tool, ask: "What's the theory behind this?"

---

*Plan generated for Watson — March 2026*
*Based on CMSC848N (Fall 2025) by Prof. Furong Huang, UMD*
