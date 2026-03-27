# Agentic AI Course Assignments Overview

This repository collects hands-on notebooks, assignments, and helper code from Andrew Ng's Agentic AI course. The materials currently included here cover Modules 2 through 5, and together they show how agentic systems evolve from simple self-improvement loops into tool-using, evaluation-aware, plan-driven, and multi-agent workflows.

Rather than treating an LLM as a single prompt-response engine, this course treats it as part of a workflow: it can draft, critique, call tools, validate intermediate outputs, hand work to specialized roles, and iteratively improve results.

## Course Arc

The repository follows a clear progression:

| Module | Core Theme | Guiding Question | Typical Outcome |
| --- | --- | --- | --- |
| `M2` | Reflection | How can an agent improve its own output? | Better drafts, charts, and SQL through critique and revision |
| `M3` | Tool Use | How can an agent interact with external systems? | Agents that search, query databases, and manage email-like tasks |
| `M4` | Evaluation and Validation | How do we measure whether a workflow component is reliable? | Objective checks for source quality and component-level behavior |
| `M5` | Planning and Multi-Agent Workflows | How do we coordinate more autonomous systems? | Research/report pipelines, customer-service flows, and role-based teams |

In short, the course moves from:

1. improving a single model output,
2. giving the model tools,
3. evaluating whether the workflow is trustworthy, and
4. scaling the workflow into planned or multi-role systems.

## What You Learn in Each Module

### Module 2: Reflection Design Pattern

Module 2 introduces the reflection pattern: one model generates an output, then a second pass critiques and improves it. The key lesson is that many tasks become stronger when the workflow explicitly separates drafting from reviewing.

Main ideas covered in this repo:

- Iterative refinement instead of one-shot prompting
- Self-critique and feedback-guided revision
- Reflection for both quality improvement and error recovery
- Using reflection in practical tasks such as writing, chart generation, and SQL generation

Representative work in this module:

- `M2/ungraded_labs/M2_UGL_1`: chart generation with reflection
- `M2/ungraded_labs/M2_UGL_2`: improving SQL generation with reflection
- `M2/examples/sql_agent` and `M2/examples/visualization_agent`: compact reflection demos
- `M2/assignment` and `M2/graded_labs/research-agent`: a reflective research-agent writing workflow

By the end of this module, the learner understands that agentic behavior does not always require many tools or many agents; even a simple draft-review-revise loop can produce significantly better outputs.

### Module 3: Tool Use Design Pattern

Module 3 extends the workflow by giving the model access to tools. Instead of only reasoning over text already in the prompt, the agent can call functions, retrieve outside information, query APIs, and act on structured systems.

Main ideas covered in this repo:

- Turning Python functions into tools
- Tool schemas and function-calling interfaces
- Using `aisuite` to orchestrate model calls and tool execution
- Building research workflows that combine search, reflection, and formatting
- Connecting LLMs to application backends such as an email service

Representative work in this module:

- `M3/ungraded_labs/M3_UGL_1`: turning functions into tools
- `M3/ungraded_labs/M3_UGL_2`: an email assistant workflow with callable tools and backend services
- `M3/assignment` and `M3/graded_labs/research_agent`: research agents that use web and paper-search tools, reflect on the results, and convert outputs into shareable HTML

By the end of this module, the learner sees how an agent becomes useful in the real world: it can look things up, interact with databases or services, and use retrieved information to make better decisions.

### Module 4: Evaluation and Validation in Agentic Workflows

Module 4 focuses on reliability. Once a workflow contains multiple steps, we need a way to judge whether an individual component is doing the right thing. This repo emphasizes component-level evaluation rather than only end-to-end inspection.

Main ideas covered in this repo:

- Evaluating one workflow component at a time
- Defining objective, reproducible metrics
- Using preferred-domain checks as a proxy for source quality
- Validating search outputs before trusting downstream generation
- Thinking about evaluation as a practical engineering loop, not just a benchmark

Representative work in this module:

- `M4/ungraded_labs/M4_UGL_1`: adding a component-level eval to the research workflow
- `M4/assignment/autograder`: grading materials centered on validation in multi-agent pipelines

This module is especially important because it shifts the mindset from "Can the agent produce an answer?" to "Can we measure whether the answer is being produced in a trustworthy way?"

### Module 5: Planning Workflows and Multi-Agent Systems

Module 5 moves from single-loop workflows to more autonomous systems. Here, the LLM is asked to break work into steps, delegate subtasks, use tools when needed, and combine outputs from specialized roles.

Main ideas covered in this repo:

- Planning before execution
- Planning through code generation and execution
- Separating responsibilities across planner, researcher, writer, editor, or packaging roles
- Combining tool use with planning
- Building pipelines that behave more like teams than single prompts

Representative work in this module:

- `M5/ungraded_labs/M5_UGL_1`: customer-service pipeline and planning-with-code-execution examples
- `M5/ungraded_labs/M5_UGL_2`: a market research team with multiple specialized agent roles
- `M5/assignment` and `M5/graded_labs/research-agent`: a planning-driven research report workflow with planner, research, writing, editing, and execution stages

By the end of this module, the learner understands how to structure larger agentic systems that can coordinate multiple steps, reuse tools, and produce more complete deliverables than a single model call can typically achieve.

## Repository Structure

The project is organized by module:

- `M2/`: reflection-focused notebooks, examples, and assignments
- `M3/`: tool-use labs, including research and email-agent workflows
- `M4/`: evaluation and validation exercises for agentic pipelines
- `M5/`: planning workflows and multi-agent collaboration labs

Inside most module folders, you will see some combination of:

- `assignment/`: graded assignment notebooks, tests, and grading helpers
- `graded_labs/`: polished lab versions of the main module exercise
- `ungraded_labs/`: guided exploratory notebooks for learning the pattern
- `examples/`: smaller focused demos
- `autograder/`: grading scaffolding shipped with course assignments

## Common Technical Themes Across the Repo

Although each module emphasizes a different design pattern, the technical stack is fairly consistent:

- Jupyter notebooks for the main learning flow
- Python helper modules for tools and utilities
- `aisuite` for model access and tool orchestration
- External information sources such as Tavily, arXiv, and Wikipedia
- Structured data systems such as SQLite or DuckDB in selected labs
- Supporting app components such as FastAPI services in the email-agent workflow

Conceptually, the same building blocks keep reappearing:

- prompts,
- tools,
- intermediate representations,
- validation,
- iteration,
- and workflow design.

## How to Read or Reuse This Repository

A good way to work through the material is:

1. Start with each module's `ungraded_labs` to understand the design pattern in isolation.
2. Move to `assignment` or `graded_labs` to see how the pattern is implemented in a more complete workflow.
3. Look at helper files such as `research_tools.py`, `utils.py`, or service backends to understand how tools are exposed to the model.
4. Compare the learner notebooks with any included solution notebooks only after attempting the exercises yourself.

In practice, this repo is useful for at least three purposes:

- reviewing the main ideas from the course,
- re-running the labs as a personal study path,
- and reusing individual patterns as templates for your own agentic applications.

## Prerequisites and Setup Notes

There is no single top-level environment file for the whole repository, so setup is module-dependent. In general, running the notebooks will require:

- a Python environment with Jupyter,
- the libraries referenced by the notebooks and helper scripts,
- API keys in a local `.env` file for the models and search tools you plan to use.

Depending on the lab, that may include keys such as:

- `OPENAI_API_KEY`
- `TAVILY_API_KEY`
- provider-specific keys supported through `aisuite`

Some labs also expect network access or local service startup.

## Final Takeaway

The most valuable lesson across this repository is that agentic AI is not a single trick. It is a sequence of design choices:

- when to reflect,
- when to call a tool,
- when to validate,
- when to plan,
- and when to split work across roles.

Taken together, these modules provide a practical overview of how modern LLM applications move from simple prompting toward structured, testable, and increasingly autonomous systems.
