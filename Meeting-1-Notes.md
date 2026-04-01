## Env Setup Day (small group)

Starts with a powerpoint

* AI Slop Busters

* Engagement Overview
1. Assessment
2. Environment Setup
3. Foundational Training
4. Deep Dive Training
5. Directed Effort

* AI Coding = Using AI coding tools in the right way to augment a developer's capability

* Two Types of AI Code
1. AI Slop
2. Great AI Code- "just great code"

* How to generate Great Code?

* Instructions + Prompts
* 1. Instructions
- Context files that are systematically / situationally included in each prompt you send.
* 2. Prompts
- Reusable prompts that help you get reliable results from LLMs.
* These live in your repos.
- Spread benefits to entire team. Allow models to choose from a larger pool.

* Today we are helping you take a first pass at context & prompts at scale.
- The Environment Setup piece of the engagement has to do with creating prompt and instruction files that establish the codebase.
- Define assumptions so AI makes the right ones. Patterns and anti-patterns. Example, AI will choose the anti-pattern.

* Three Phases
1. Use AI to take a first pass.
2. You refine.
3. Iterate.

* Goal for today:
1. Create context rules for any repo
2. Teach other team members

* In training, the team learns to use context rules & reusable prompts to improve AI coding output.

** At this point in the presentation, there's a question about tooling. Different people use different IDEs. How do we manage that, both for training and as an org?
- A: Use CLI tools where possible. CLI tools are the most "portable" or "feature-leveled." As new features come out, CLI tools have a similar level of support and features even between systems or IDEs.

* Workshop Steps - Inside Your Repo:
1. Create a new branch: git switch -c context-rules
2. Copy/paste the instructions and prompts directories
3. Run /init-context
4. Improve context in key areas
5. Cleanup the file for human readability
6. Customize a slash command
7. Push this to the repo

(At this time I wonder if these steps create a meaningul difference in productivity. From experience, even once you know how these things work and when to use them, there is no magical moment where you become a 10x dev, and most environments don't give you time to experiment- it's a necessity competing with your explicit accountabilities.)

- "There are some built-in functionalities with Copilot that will help you with some of these files. We've just found them to be relatively inconsistent."
- "One of the things we try to do is bring an opinion about how these things are structured and it is what we have found to work best." A similar structure across repos establishes a pattern (protocol, expectation) lets people work fast, even with very different information.
- "AIs...can get a little lazy sometimes when it comes to taking in a lot of information...It might just do the first 5 and make assumptions about the other 15. So we have to be very intentional about breaking down those problems..."

(CST VP calls out that this is not optional within the org, including Engineering)

- It basically follows Day 1 with different examples and more Q&A, like team leads asking how to setup their teams or pointing out concerns.

- Good questions about responsible model use, pricing, and differences between IDEs. CST _was_ averaging $100/day in AI costs before the widespread training.

!!!!!!!!!!!!!!!!!!

---


## Jump ahead to DAY 2


// Case Studies

- Some looking into the response people have had so far to these tools like survey results
   - For people to feel empowered by these tools, instead of have a poor opinion of them, requires understanding them.
- Some explanation of how the transformer works
   - Concepts like "model 'headspace'" to explain concept of narrowing the focus of a broadly "intelligent" tool into a narrower and narrower scope- ultimately by using instructions / prompts / skills
- Some explanation of the context window
- Case studies of successful projects implemented dramatically faster with AI tools

$-->$ **Section Takeaway**

- Introduce the models as tools, with some background and constraints, as if to somebody who still has never engaged with these tools, as if they're specifically emotionally opposed.
- Prove that it works. Justify your existence a little bit.
- Ack that you're level-setting.

// Training

* 10m Breakout Session *

Go try to follow the "homework" prompt in your own company's repo.
1. Create a branch
   - **AP: THEY USED GIT INSTRUCTIONS FOR A TFS COMPANY!**

   !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
   
   - **AP: If we do this, we should ask to please see the repo first with a walkthrough from an architect or someone familiar at a high level so we can do a similar demo with that person. This allows us to go to the large group with a longwinded explanation of why to use it, then a bespoke homework assignment, then a demo that uses _our_ prompts/skills/agents in the demo portion. We leave them with better, usable artifacts and instructions that are grounded in their product.**
   
   !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

2. Go to the appropriate directory for your tool (many supported!).
3. Use a skill to add context to an instructions file.




* DEMO *
- goto devlarityai.environment-setup/
- select tool- GH Copilot
- 7 topics, including
   - Architecture & patterns
   - Stack best Practices
   - Anti-patterns
   - Data Models
   - Security & Configuration
   - Commands & Scripts
(mostly self-explained)

- CLI because it has best feature parity across IDEs and projects- uniformity is good
- Module-specific sets of instructions
- Starts with prompts, then agents with Plan mode as an example
   - Recommends starting with Plan mode always until the tool eventually asks if it can make edits.
   - BE VERY MINDFUL OF GIVING THE TOOL ACCESS TO FILES OUTSIDE THE DIRECTORY! AND ALL TOOL ACCESS!
- Demo: /code-explainer from the devclarity suite.
- Slash commands to change agents and models, walking through CLI stuff, getting comft.
- _Some confusion around why you'd use the CLI instead of the chat._
   - **AP: These are the parts of the tools that are going to change the most, I think. More important to start using them, even in a chat, than to keep up with bleeding edge features, right?**

- **AP: Then they walk through adding a contact page. It's a demo of why ai is good to use how you might do it. It's not so much about how to actually do it at their actual company with their codebase...**

- Then some high level about the skills and how to setup reusable scripts, references, and other assets with instructions and specific context about how to execute a more deterministic, repeatable workflow.
   - Some explanation about Progressive Disclosure- how to give the context only at the time it becomes of concern. Avoid throwing the whole kitchen but the kitchen sink at the problem.

- In questions, there's eventually some discussion about sharing the skills, instructions, and other context.

- Peek at Day 2 demo of a skill: Analyzing Database Performance
   - Thorough procedure gives access to queries to allow agent to execute performance tests against data sets to find issues through dynamic analysis rather than static analysis of simply reading all the code.

- 15m Team breakout session to discuss the Context Rules and Reusable Prompts that each project / team might need.

- **AP: Honestly, this is a decent way to break it down. Separation of concerns. Instructions files for each (CLI tools let you conveniently exclude/include instructions files mid-session)**
- **AP: Missed opportunity to talk about sharing artifacts with slow adopters who only use the chat in VS or browser, etc.**



## Other Notes