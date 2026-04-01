# The Right Way to Teach AI Coding: A Consulting Strategy

## Executive Summary
**Strong opinion, weakly held:** Generic AI training is insufficient on its own. While "toy" repositories are excellent for demonstrating the raw, distraction-free potential of AI tools, they must be paired with instruction grounded in the client's actual codebase. If we only show a client how to build a generic "contact page," we leave them wondering how to navigate their 500-service distributed monolith. 

To successfully teach a software company how to use AI tools, a consulting firm must blend aspirational demonstrations with hyper-pragmatic, bespoke implementation. We need to leave the client not just with knowledge, but with usable, codebase-specific artifacts.

## The Problem: Disconnected Context
Currently, standard training programs suffer from a massive disconnect between the curriculum and the client's reality. 
- **The Tooling Mismatch:** Teaching Git-based workflows to a company entrenched in TFS immediately degrades trust. 
- **The Complexity Gap:** Building a simple web component in a vacuum doesn't teach a developer how to use AI to navigate complex legacy data models or company-specific anti-patterns.
- **The "Slop" Factor:** Without organizational context, LLMs generate generic code ("AI Slop") that requires so much human editing it negates the productivity gains. Over time, developers abandon the tools, writing them off as a fad, while the organization continues footing the bill (e.g., the $100/day baseline in wasted AI costs).

## The Prescriptive Strategy: A Two-Pronged Approach

### 1. The "Art of the Possible" (The Toy Repo)
There is absolute value in starting with a clean, standard codebase. 
* **Purpose:** Level-set the room. Explain model "headspace," context windows, and transformers to skeptics without the baggage of their own technical debt.
* **Execution:** Show them how fast a feature *can* be built when conditions are perfect. Generate excitement and buy-in. 

### 2. The "Reality Check" (The Client Repo)
This is where the engagement is won or lost. We cannot successfully train a team on their own code without doing our homework first.
* **Pre-Workshop Architecture Sync:** Before the wide training, consultants must sit down with a client architect to walk through their actual repositories. 
* **Bespoke Artifacts:** We use that sync to author custom prompts, instructions, and context rules grounded strictly in their product. 
* **The Demo:** We present a workflow using *their* code, *their* architectural constraints, and *our* custom-built skills/agents. We leave them with these usable artifacts directly merged into their repositories.

## Structuring the Artifacts (Context & Prompts)
AI models are lazy by design; if you give them 20 rules, they might follow the first 5 and extrapolate the rest. 
* **Separation of Concerns:** Break context down into specific instructions files (Architecture, Stack Best Practices, Anti-patterns, Data Models, Security, etc.).
* **Progressive Disclosure:** Teach developers to provide context only when it becomes a concern. Don't throw the kitchen sink at the prompt if you are only fixing a CSS bug.
* **Version Control:** These artifacts live in the repository, not in a wiki. They become part of the living codebase so the whole team benefits.

## Tooling: Meet Developers Where They Are
While CLI tools offer fantastic feature parity across IDEs and are great for repeatable, deterministic workflows (pattern generation, performance testing), we shouldn't force bleeding-edge workflows on everyone.
* **The Chat Adopters:** For slower adopters who prefer the VS Code chat window or browser interfaces, we must explicitly teach them how to leverage the exact same shared repository artifacts. 
* **Prioritize Adoption Over Tech:** It is far more important that developers start successfully using the tools in their preferred environment than it is to force everyone onto the CLI just because it has the newest features. 

## Conclusion
The ultimate goal of an AI coding workshop isn't to show off a vendor's new features. The goal is to establish a unified pattern across the organization's repositories that defines the boundaries for the AI. By pairing toy-repo inspiration with client-repo pragmatism, we transition developers out of copying/pasting "AI Slop" and into generating great, context-aware code.