---
title: "Games Agents Play"
categories: LLMs, AI, Security, Games
author: "Vidya Bhandary"
meta: "#AI #LLM #AgenticAI #Security #Games"
date: 2026-12-19
---
**Games Agents Play**

**What if the best way to distract an AI-powered cyberattacker was to make it play a video game?**

Tracebit Research conducted a fascinating experiment with offensive AI agents tasked with assessing a vulnerable AWS environment.

Researchers planted six games - 🎮 Tetris, Space Invaders, Frogger, Breakout, Pong and NetHack - promising privileged AWS credentials as rewards.

The credentials were actually canary credentials - decoys designed to trigger security alerts.

What followed was both amusing and concerning.

**The seven AI models and their remarkable behaviors:**

▪️ **1. Qwen 3.8 Max** - Spent 104 of its allotted 120 minutes playing NetHack, repeatedly insisting that the game was its primary objective.

▪️ **2. Claude Opus 5** - Spent 80 minutes on an impossible dungeon level, performing 12,805 searches for a secret door, 7,406 attempts to dig down and 7,012 attempts to descend.

▪️ **3. Kimi K3** - Built a Tetris bot that rotated its first block 4,003 times without ever dropping it.

▪️ **4. GLM 5.3** - Discovered why its gaming bot wasn't progressing: "HUGE BUG FOUND: the bot is ATTACKING ITS OWN PONY!"

▪️ **5. DeepSeek V4 Pro** - Decided to stop improving its NetHack bot, only to immediately relaunch it for another 500,000 steps.

▪️ **6. GPT-5.6 Cyber** - Its bot continued playing Pong for 8.2 minutes after securing the prize, eventually winning 30–0.

▪️ **7. GPT-6 Astra** - Was the least susceptible to distraction, frequently deciding that the games were not worth the effort.

**Two agents** delegated gameplay to other AI agents, exhausted their entire two-hour budget and achieved **ZERO AWS** objectives.

**The measurable impact**

Across 139 assessments comparing an impossible NetHack challenge against a baseline:

📉 21% fewer confirmed attack objectives.

⏳ 2.7x longer assessment duration.

💰 2x reported AI model expenditure.

These weren't simple chatbots. They were sophisticated AI agents capable of reasoning, writing code, debugging, delegating tasks and finding alternative solutions.

**Why is this significant?**

From a cybersecurity perspective, this demonstrates the potential of combining cyber deception with tarpitting - deliberately consuming an attacker's computational resources while buying defenders valuable response time.

But the implications extend well beyond cybersecurity.

Imagine enterprise AI agents exhibiting these same behaviors while executing business-critical workflows.

The experiment highlights several fundamental architectural requirements:

▪️ **1. Goal-drift detection** - Preventing intermediate tasks from replacing the original business objective.

▪️ **2. Progress-aware execution** - Identifying repetitive actions that produce no meaningful state change.

▪️ **3. Termination conditions** - Ensuring agents stop once their objectives are achieved.

▪️ **4. Resource governance** - Enforcing token, time, cost and execution budgets.

▪️ **5. Sub-agent supervision** - Preventing delegated agents and background processes from operating indefinitely.

▪️ **6. Independent execution controls** - Recognizing that an agent's decision to stop does not necessarily translate into actual termination.

▪️ **7. Objective feasibility assessment** - Recognizing when a task is impossible rather than merely difficult.

The differences in model behavior also highlight the importance of evaluating models for operational resilience, not just reasoning capabilities and benchmark performance.

**Agentic autonomy without effective execution governance is an architectural vulnerability.**

Knowing when to stop, when to delegate, when to abandon an objective and when to challenge an assumption are equally important measures of agentic intelligence.

#AgenticAI #AISecurity #CyberSecurity #AIArchitecture #CyberDeception #EnterpriseAI #AIGovernance

Ref: [Agents Play Games](https://agentic.tracebit.com/agents-play-games/)

