# Copilot Dev Team

This repository explores the use of VS Code's isolated subagents feature in GitHub Copilot Chat, which enables delegation of tasks to autonomous agents with their own context windows for improved context management and task handling.

## Key Features of Isolated Subagents

- **Autonomous Task Delegation**: Subagents operate independently within chat sessions, handling tasks like research, analysis, and context gathering without user interaction.
- **Context Isolation**: Each subagent maintains its own context window, optimizing context management and preventing pollution of the main chat session.
- **Seamless Integration**: Subagents return results directly to the main chat session after completing their tasks.
- **Tool Invocation**: Use the `#runSubagent` tool in prompts or custom chat modes to invoke subagents for specific tasks.

## Agents in this Repo

This repository contains a team of custom subagents designed to collaborate on software development projects using VS Code's isolated subagents feature. Each agent has a specific role in the development workflow:

- **Tech Lead** (`.github/agents/tech-lead.md`): Entry point that coordinates the entire development process from planning to completion, deciding when to iterate or finalize changes.
- **Project Manager** (`.github/agents/project-manager.md`): Produces concise, implementation-ready plans with clear task breakdowns for engineers.
- **Backend Engineer** (`.github/agents/backend-engineer.md`): Implements backend (Python) features with minimal diffs and initial tests.
- **Frontend Engineer** (`.github/agents/frontend-engineer.md`): Implements frontend (TypeScript/React) features with minimal diffs and initial component tests.
- **Infrastructure Engineer** (`.github/agents/infrastructure-engineer.md`): Implements infrastructure changes (Kubernetes, Docker, Docker-Compose, Helm) with minimal diffs and validation.
- **QA Engineer** (`.github/agents/qa-engineer.md`): Reviews engineers' work, runs tests, and verifies against the plan's acceptance criteria.
- **Documentation Agent** (`.github/agents/documentation-agent.md`): Keeps documentation synchronized with implementation. Called by tech-lead after QA approval.

Each agent is defined with specific prompts, tools, and context configurations optimized for their designated tasks in the collaborative workflow.

## Prerequisites

`#runSubagent` is not available on stable vs code yet so you must use vscode insiders for this.

This setup expects the following directory structure in your repository:

- `backend/` - Directory for backend (Python) code
- `frontend/` - Directory for frontend (TypeScript/React) code  
- `helm/` - Directory for Helm charts and Kubernetes manifests

These can be tailored or adjusted in the individual agent files as needed for your project structure.

## Usage

To use the Copilot Dev Team for collaborative software development:

1. **Generate a Tech Spec**: Use VS Code's built-in agent mode to create a technical specification document. Save it in the `PLANS/` directory (create the directory if it doesn't exist).

2. **Initiate the Team Workflow**: 
   - Open a new chat window in VS Code (⌃⌘I)
   - Switch to the tech-lead agent
   - Provide the tech spec along with a prompt like: "ok team, here's the spec, let's get to work"

3. **Monitor Autonomous Execution**: The agent team will coordinate autonomously through the workflow:
   - Tech Lead coordinates the process
   - Project Manager creates detailed implementation plans
   - Engineers (Backend, Frontend, Infrastructure) implement features
   - QA Engineer reviews and tests the work
   - Documentation Agent updates docs when complete

4. **Provide Input When Needed**: The agents will ask for clarification or additional input at key points in the process.

5. **Review Final Results**: Once complete, review the implemented changes, tests, and documentation in your repository.

The agents work collaboratively using isolated subagent contexts to maintain focus and efficiency throughout the development process.

For detailed documentation, refer to the [VS Code Isolated Subagents Overview](https://code.visualstudio.com/updates/v1_105#_isolated-subagents).

## Other Notes & Comments

I tried this out with a couple models so far and found:
1. gpt-5-mini really likes to use todos regardless of what you tell it. Engineers results were eh. Maybe it could work but I haven't seen great results yet
2. (RECOMMEND) grok code fast was actually really good in each agent from what I can find. It was able to handle multiple moderately complex pieces of work without having to crunch the context window. Plans were broken down into small enough chunks that each new subagent was able to implement. 
3. big boy models like haiku and sonnet did well, however **EACH SUBAGENT CALL WAS PROCESSED AS A PREMIUM REQUEST** meaning that for 1 prompt it could use 8 premium credits if each agent needs to do work.
