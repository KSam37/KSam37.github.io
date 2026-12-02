---
title: "AI in the Loop Mechanical Design: Engineering When Intelligence Is Cheap"
summary: "How I use AI agents in mechanical design: a traceable specification sheet at the center, physics models built with AI around it, a second model checking the first, and hardware with the final say."
lede: "AI will change what is possible to engineer as well as how engineering gets done. This is the design workflow I have built for that shift: agents speed up the analysis, and decisions still rest on specifications, physical reasoning and experimental evidence."
date: 2026-11
org: MIT
period: Fall 2026
role: Workflow design
tools: [Excel, Python, Jupyter, AI coding agents]
tags: [Design methods]
cover: nested-loops.png
hide_cover: true
---

<!-- Rewritten November 2026 from Sam's "Engineering in an Age of Abundant Intelligence" draft and the workflow article. Citations are numbered and listed under References. -->

## Engineering when intelligence is cheap

In 2023, frontier language models could not reliably add four-digit numbers. By 2025 they had won gold at the International Mathematical Olympiad, and in September 2026 an OpenAI system of roughly 10,000 parallel agents produced, in 88 hours, a resolution of the Navier–Stokes Millennium Prize problem, which mathematicians are now reviewing [1, 2]. Mathematics, like coding, can be checked exactly, so a model can practice against it thousands of times and learn from every attempt. Most AI research can be checked the same way. As models start to automate that research, each generation helps build the next, a feedback loop called recursive self-improvement. Even if today's systems can't do meaningful scientific and engineering work, the systems they help build plausibly will. Dwarkesh Patel makes this argument at length in his essay "The avalanche that hit math is coming for AI development" [1].

The usual objections to AI in engineering are that it can't reason spatially, it makes up numbers, and it lacks judgment. People said much the same about AI in mathematics a few years ago. The computational core of engineering, meaning CAD, first-order analysis, finite element modeling and code, will likely follow the same path.

Better AI will also change what is possible to engineer. Breakthroughs in materials, energy, electronics and manufacturing spread across disciplines. A practical room-temperature superconductor, for example, would send every product built around motors, power transmission, medical imaging or fusion reactors back to the drawing board. Progress in one field opens problems in many others, so the effects compound.

Cheap intelligence won't remove the hard parts of engineering. It moves them. Work that can only be verified in the physical world will be the slowest to automate, because closing that loop without a person needs capable robots, and robotics is a hardware problem with the same constraints. Once generating solutions is cheap, the hard parts are choosing problems worth solving, managing physical constraints, and checking theoretical solutions against reality.

So the engineer's job may shift from carrying out technical tasks toward directing increasingly powerful computational tools. Engineering fundamentals still matter, because they are how you define constraints, weigh tradeoffs, design the experiments that test a model, and interpret the evidence that comes back.

My AI-in-the-loop design method is how I work out that split between my judgment and the machine's in practice. AI can't yet replace an engineer for computational work, but the tools that exist today are already very powerful when used carefully. The framework will keep changing as they do.

## The workflow

This workflow takes an initial concept to a working prototype. A capable AI agent can write so much code and run so many calculations that checking its output becomes most of the job, so the workflow is built to make verification as easy and traceable as possible. I developed it over the last few years of working with AI tools and refined it in Professor Alex Slocum's precision product design class at MIT [3].

![The workflow as loops around the design specification. The model loop is fast and runs constantly, the cross-review loop runs on request, and the hardware loop is the slowest and the only one that validates anything.](nested-loops.png "wide")

## Requirements

Every project starts as a conversation. Before calculating anything, I have the AI argue with me about what the system has to do and what constrains it. We start broad, and it pushes back on my assumptions. Then we look for prior art in papers, commercial products and patents.

## The specification sheet

At the center of the workflow is a design specification spreadsheet that works as a numerical twin of the design. Geometry, loads and material properties come from the requirements and constraints and feed live calculations in the sheet.

![An excerpt from a design specification sheet.](spec-sheet.png "wide")

Inputs are black and carry a source: a datasheet, a requirement, or the reason I chose the value. Derived values are red, and next to each one Excel's FORMULATEXT function prints the formula behind it, so you can read the calculation without clicking into the cell. Most values also carry an uncertainty from a separate sheet that budgets error from fabrication, assembly, purchased parts and measurement. PASS/FAIL checks run through the sheet, so I can see at a glance whether the key requirements hold.

## Physics models

With the requirements and constraints in the sheet, the AI and I build the physics models together. I pick out the dominant effects and choose the approach, the AI drafts the derivations and calculations, and I check each result against limiting cases and physical intuition before it goes into the sheet. Models that would take hours to derive by hand take minutes, so I can model several concepts against the same constraints and compare them fairly instead of committing to one early. Changing an upstream value updates everything downstream, which makes early iteration fast.

Excel handles most first-order models. When a model outgrows it I move to Python, usually a Jupyter notebook, which keeps the equations, assumptions and code in one place. Once a calculation that generalizes, such as a bolted joint, a shaft fit or a motor sizing, has been checked, it goes into a verified toolkit, so each project starts further along than the last.

## Cross-review

Output from a single AI model is low confidence until it has been checked. Checking 5,000 lines of new code by hand is slow, and the person checking makes mistakes too. So I have a second model review the first model's work with its own independent checks. It speeds up verification and regularly catches errors subtle enough to get past a first read.

## Outlook

![A speculative division of work between an engineer and AI agents around the design specification. Solid boxes are part of my workflow today; dashed boxes are where I expect agents to arrive.](agentic-workflow.png "wide")

I expect an engineer's work to look very different soon. Teams of agents will do most of the computation, and the engineer will frame each problem, set the constraints, and check the results before moving into fabrication and testing. The more work is delegated, the more it matters to audit it efficiently, and that is what this framework is for.

Intelligence is getting cheap, but building in the physical world is still slow and expensive. As progress in verifiable fields compounds, breakthroughs in materials, energy and electronics will arrive faster than anyone can build them into products. That work is limited by experiments, manufacturing and systems integration, and that is where engineering judgment grounded in fundamentals will count most.

## References

1. D. Patel, "The avalanche that hit math is coming for AI development," November 2026. [dwarkesh.com/p/rsi](https://www.dwarkesh.com/p/rsi)
2. A. Azhar, "Unsolved for 90 years, OpenAI says AI cracked Millennium Prize problem in 88 hours," *HPCwire*, September 2026. [hpcwire.com](https://www.hpcwire.com/aiwire/2026/09/16/unsolved-for-90-years-openai-says-ai-cracked-millennium-prize-problem-in-88-hours/)
3. A. Slocum, 2.70 FUNdaMENTALs of Precision Product Design, MIT. [web.mit.edu/2.70](https://web.mit.edu/2.70/)
