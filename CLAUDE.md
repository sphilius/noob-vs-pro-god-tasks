# CLAUDE.md - AI Assistant Guide

**Repository**: noob-vs-pro-god-tasks
**Purpose**: Multi-agent AI research crew comparison (Noob vs Pro implementations)
**Framework**: crewAI (>=0.86.0)
**Last Updated**: 2025-11-17

---

## Quick Start for AI Assistants

This repository contains **two separate crewAI projects** demonstrating different complexity levels of AI research crews. When working with this codebase, you must understand which implementation you're modifying and follow the appropriate patterns.

### Key Principle
**NEVER mix code between `noob_research_crew/` and `pro_research_crew/`** - they are independent projects with different architectures.

---

## Repository Architecture

### High-Level Structure

```
noob-vs-pro-god-tasks/
├── UPDATES.md                       # Repository status and progress
├── CLAUDE.md                        # This file - AI assistant guide
│
├── noob_research_crew/              # 🟦 Beginner Implementation
│   ├── pyproject.toml               # Project metadata & dependencies
│   ├── uv.lock                      # Locked dependencies (4500+ lines)
│   ├── README.md                    # Setup instructions
│   ├── knowledge/
│   │   └── user_preference.txt      # User context (name, role, interests)
│   └── src/noob_research_crew/
│       ├── __init__.py
│       ├── main.py                  # Entry point - run(), train(), test()
│       ├── crew.py                  # Crew definition with @decorators
│       ├── config/
│       │   ├── agents.yaml          # Agent configurations (2 agents)
│       │   └── tasks.yaml           # Task definitions (2 tasks)
│       └── tools/
│           ├── __init__.py
│           ├── tavily_search_tool.py      # Custom Tavily wrapper
│           └── youtube_search_tool.py     # YouTube search tool
│
└── pro_research_crew/               # 🟩 Professional Implementation
    ├── pyproject.toml               # Project metadata & dependencies
    ├── uv.lock                      # Locked dependencies (4500+ lines)
    ├── README.md                    # Setup instructions
    ├── report.md                    # ✅ Generated output (working example)
    ├── agentops.log                 # Execution metrics and monitoring
    ├── knowledge/
    │   └── user_preference.txt      # User context
    └── src/pro_research_crew/
        ├── __init__.py
        ├── main.py                  # Entry point - run(), train(), test()
        ├── crew.py                  # Crew with AgentOps integration
        ├── crew_bu.py               # ⚠️ Backup file (should be removed)
        ├── config/
        │   ├── agents.yaml          # Agent configurations (2 agents)
        │   └── tasks.yaml           # Task definitions (4 tasks)
        └── tools/
            ├── __init__.py
            ├── tavily_search_tool.py       # Custom Tavily wrapper
            └── reddit_tavily_search.py     # Reddit-specific search
```

---

## Key Differences: Noob vs Pro

| Aspect | Noob Research Crew | Pro Research Crew |
|--------|-------------------|-------------------|
| **Purpose** | Single-topic research | Comparative analysis of 2 items |
| **Agents** | 2 (Researcher, Reporting Analyst) | 2 (Research Specialist, Comparative Analyst) |
| **Tasks** | 2 (research, reporting) | 4 (serper, tavily, reddit, final report) |
| **Tools** | 4 (Serper, Tavily, Firecrawl, YouTube) | 3 (Serper, Tavily, Reddit) |
| **Async** | No | Yes (tasks run in parallel) |
| **Monitoring** | None | AgentOps integration |
| **Input** | `{topic}` | `{item1}`, `{item2}`, `{goal}` |
| **Output** | report.md (10-point summary) | report.md (comparative analysis) |
| **Status** | ⚠️ Untested | ✅ Production-ready |

---

## Codebase Conventions

### 1. crewAI Pattern (Both Projects)

Both crews follow the **crewAI decorator pattern**:

```python
from crewai import Agent, Crew, Process, Task
from crewai.project import CrewBase, agent, crew, task

@CrewBase
class SomeResearchCrew:
    agents_config = "config/agents.yaml"
    tasks_config = "config/tasks.yaml"

    @agent
    def researcher(self) -> Agent:
        return Agent(
            config=self.agents_config["researcher"],
            tools=[...],
            verbose=True
        )

    @task
    def some_task(self) -> Task:
        return Task(config=self.tasks_config["some_task"])

    @crew
    def crew(self) -> Crew:
        return Crew(
            agents=self.agents,
            tasks=self.tasks,
            process=Process.sequential,
            verbose=True
        )
```

**Important**:
- `self.agents` and `self.tasks` are automatically populated by decorators
- Agents reference tasks by name in YAML `context` fields
- Process is `sequential` (tasks run one after another)

### 2. Configuration-Driven Design

**All agent and task definitions live in YAML files**, not Python code:

#### agents.yaml Structure
```yaml
agent_name:
  role: "Short description with {variable} placeholders"
  goal: "What the agent aims to achieve"
  backstory: "Context about the agent's expertise"
```

#### tasks.yaml Structure
```yaml
task_name:
  description: "Detailed instructions with {variable} placeholders"
  expected_output: "Format and content requirements"
  agent: agent_name                    # Which agent executes this
  async_execution: true               # Optional: run in parallel
  context:                            # Optional: depends on these tasks
    - other_task_name
```

**When modifying**: Always update YAML files, not Python code, for agent/task behavior changes.

### 3. Custom Tools Pattern

All custom tools follow this pattern:

```python
from crewai.tools import BaseTool
from pydantic import BaseModel, Field

class ToolNameInput(BaseModel):
    """Input schema for ToolName."""
    query: str = Field(..., description="Description of parameter")

class ToolName(BaseTool):
    name: str = "tool_name"
    description: str = "What this tool does"
    args_schema: type[BaseModel] = ToolNameInput

    def _run(self, query: str) -> str:
        # Tool implementation
        pass
```

**When creating new tools**:
- Define input schema with Pydantic
- Extend `BaseTool`
- Implement `_run()` method
- Return string results (agents expect text)
- Add tool to agent in `crew.py`

### 4. Entry Point Pattern (main.py)

Both projects use identical entry points:

```python
def run():
    """Run the crew with default inputs."""
    inputs = {...}  # Default values
    SomeCrew().crew().kickoff(inputs=inputs)

def train():
    """Train the crew over multiple iterations."""
    # Training logic with feedback

def replay():
    """Replay from a specific task_id."""
    # Resume execution

def test():
    """Test with specific models."""
    # Testing logic
```

**Standard execution**: `crewai run` from project root

---

## Development Workflows

### Adding a New Research Topic (Noob Crew)

1. **Modify main.py** (`noob_research_crew/src/noob_research_crew/main.py`):
   ```python
   inputs = {
       'topic': 'Your New Topic Here'
   }
   ```

2. **No other changes needed** - agents and tasks use `{topic}` placeholder

3. **Run**:
   ```bash
   cd noob_research_crew
   crewai run
   ```

### Adding a New Comparison (Pro Crew)

1. **Modify main.py** (`pro_research_crew/src/pro_research_crew/main.py`):
   ```python
   inputs = {
       'item1': 'First Item',
       'item2': 'Second Item',
       'goal': 'Comparison goal or use case'
   }
   ```

2. **No other changes needed** - agents and tasks use placeholders

3. **Run**:
   ```bash
   cd pro_research_crew
   crewai run
   ```

### Adding a New Tool

1. **Create tool file** in `src/{project}/tools/new_tool.py`:
   ```python
   from crewai.tools import BaseTool
   from pydantic import BaseModel, Field

   class NewToolInput(BaseModel):
       query: str = Field(..., description="Search query")

   class NewTool(BaseTool):
       name: str = "new_tool"
       description: str = "What this tool does"
       args_schema: type[BaseModel] = NewToolInput

       def _run(self, query: str) -> str:
           # Implementation
           return "results"
   ```

2. **Import in crew.py**:
   ```python
   from {project}.tools.new_tool import NewTool
   ```

3. **Add to agent**:
   ```python
   @agent
   def researcher(self) -> Agent:
       return Agent(
           config=self.agents_config["researcher"],
           tools=[
               ExistingTool(),
               NewTool(),  # Add here
           ],
           verbose=True
       )
   ```

### Adding a New Task (Pro Pattern)

1. **Add task definition** in `config/tasks.yaml`:
   ```yaml
   new_task_name:
     description: "What to do with {item1} and {item2}"
     expected_output: "Format requirements"
     agent: researcher
     async_execution: true  # Optional: parallel execution
   ```

2. **Add task method** in `crew.py`:
   ```python
   @task
   def new_task_name(self) -> Task:
       return Task(config=self.tasks_config["new_task_name"])
   ```

3. **Reference in other tasks** (if needed):
   ```yaml
   final_report:
     context:
       - existing_task
       - new_task_name  # Add dependency
   ```

### Modifying Agent Behavior

**IMPORTANT**: Agent behavior is defined in YAML, not Python.

1. **Edit `config/agents.yaml`**:
   ```yaml
   researcher:
     role: "New role description"
     goal: "Updated goal"
     backstory: "More context"
   ```

2. **No code changes needed** - YAML changes are loaded automatically

### Adding Dependencies

1. **Edit `pyproject.toml`**:
   ```toml
   dependencies = [
       "crewai[tools]>=0.86.0,<1.0.0",
       "new-package>=1.0.0",
   ]
   ```

2. **Lock dependencies**:
   ```bash
   crewai install
   ```

3. **This updates `uv.lock`** (may add hundreds of lines)

---

## Environment Setup

### Required API Keys

Both projects require environment variables in `.env` file:

#### Noob Research Crew
```bash
OPENAI_API_KEY=sk-...
SERPER_API_KEY=...
TAVILY_API_KEY=...
FIRECRAWL_API_KEY=...
```

#### Pro Research Crew
```bash
OPENAI_API_KEY=sk-...
SERPER_API_KEY=...
TAVILY_API_KEY=...
AGENTOPS_API_KEY=...
```

**Security Note**: `.env` files are gitignored. Create `.env.example` templates when adding new keys.

### Installation

```bash
# Install UV package manager
pip install uv

# Navigate to project
cd noob_research_crew  # or pro_research_crew

# Install dependencies
crewai install

# Run
crewai run
```

---

## File Modification Guidelines

### ✅ Safe to Modify

- **main.py**: Change default inputs, add custom run logic
- **config/agents.yaml**: Modify agent roles, goals, backstories
- **config/tasks.yaml**: Modify task descriptions, expected outputs
- **tools/*.py**: Add new tools or modify existing ones
- **knowledge/user_preference.txt**: Update user context

### ⚠️ Modify with Caution

- **crew.py**: Only modify to add/remove agents, tasks, or tools
  - Don't change the decorator pattern
  - Don't modify the `@CrewBase` class structure
- **pyproject.toml**: Only add dependencies or update versions
  - Don't change Python version requirements without testing
- **uv.lock**: NEVER manually edit - regenerate with `crewai install`

### ❌ Do Not Modify

- **__init__.py**: Auto-generated, leave empty
- **.gitignore**: Standard Python/crewAI ignores
- **crew_bu.py**: Backup file, should be deleted

---

## Common Tasks

### Running a Research Crew

```bash
# From project root
cd pro_research_crew

# Standard run with defaults
crewai run

# Or use Python directly
python -m pro_research_crew.main
```

### Training the Crew

```python
# In main.py
def train():
    inputs = {"item1": "...", "item2": "...", "goal": "..."}
    ProResearchCrew().crew().train(
        n_iterations=5,
        filename="training_output.pkl",
        inputs=inputs
    )
```

### Testing with Different Models

```python
def test():
    inputs = {...}
    ProResearchCrew().crew().test(
        n_iterations=3,
        openai_model_name="gpt-4",
        inputs=inputs
    )
```

### Viewing AgentOps Metrics (Pro only)

```bash
# Check agentops.log
cat pro_research_crew/agentops.log

# Output includes:
# - Session ID with replay URL
# - Duration, Cost, LLM calls, Tool calls, Errors
```

---

## Code Patterns to Follow

### 1. Tool Results Must Be Strings

```python
# ✅ Correct
def _run(self, query: str) -> str:
    results = api_call(query)
    return str(results)

# ❌ Wrong
def _run(self, query: str) -> dict:
    return api_call(query)  # Agents expect strings
```

### 2. Use Verbose Mode for Debugging

```python
@agent
def researcher(self) -> Agent:
    return Agent(
        config=self.agents_config["researcher"],
        verbose=True,  # Always enable for visibility
    )
```

### 3. Sequential vs Async Tasks

```yaml
# Sequential (default) - runs after previous task
task_name:
  description: "..."
  agent: researcher

# Async - runs in parallel with other async tasks
task_name:
  description: "..."
  agent: researcher
  async_execution: true

# With dependencies - waits for context tasks
final_task:
  description: "..."
  agent: reporting_analyst
  context:  # Must wait for these
    - task1
    - task2
```

### 4. Error Handling in Tools

```python
def _run(self, query: str) -> str:
    try:
        result = api_call(query)
        return str(result)
    except Exception as e:
        return f"Error: {str(e)}"  # Return errors as strings
```

### 5. Placeholder Variables

Always use consistent placeholders:

**Noob Crew**: `{topic}`
**Pro Crew**: `{item1}`, `{item2}`, `{goal}`

These are replaced at runtime from `inputs` dict in `main.py`.

---

## Debugging Guide

### Issue: Task Fails to Execute

1. **Check YAML syntax**: Invalid YAML breaks task loading
2. **Verify agent name**: Task must reference existing agent
3. **Check context**: Dependencies must exist and complete first

### Issue: Tool Not Called

1. **Verify tool in agent's tools list** (`crew.py`)
2. **Check tool description**: Should clearly state what it does
3. **Improve task description**: Be specific about using the tool

### Issue: Import Errors

1. **Check tool imports** in `crew.py`
2. **Verify Python path**: Must be in `src/{project}/tools/`
3. **Install dependencies**: Run `crewai install`

### Issue: API Key Errors

1. **Check `.env` file exists** in project root
2. **Verify key names** match expected format
3. **Test keys independently** before running crew

### Issue: AgentOps Not Logging (Pro)

1. **Check `AGENTOPS_API_KEY` in `.env`**
2. **Verify `agentops.init()` in `crew.py`**
3. **Ensure `skip_auto_end_session=True`** to prevent early termination

---

## Testing Strategy

### Manual Testing

```bash
# Test Noob crew
cd noob_research_crew
crewai run

# Test Pro crew
cd pro_research_crew
crewai run

# Verify outputs
cat report.md
```

### Validation Checklist

- [ ] All tools execute without errors
- [ ] Report file is created
- [ ] Report contains expected sections
- [ ] Sources are properly attributed
- [ ] AgentOps log shows metrics (Pro only)
- [ ] No API key errors in output

---

## Integration Points

### 1. Knowledge Base (Currently Unused)

Both projects have `knowledge/user_preference.txt` but don't reference it in agents. To integrate:

```python
@crew
def crew(self) -> Crew:
    return Crew(
        agents=self.agents,
        tasks=self.tasks,
        process=Process.sequential,
        verbose=True,
        # Add knowledge sources:
        knowledge_sources=[
            "knowledge/user_preference.txt"
        ]
    )
```

### 2. Output Files

Specify output files in task YAML:

```yaml
task_name:
  description: "..."
  expected_output: "..."
  output_file: "custom_output.md"  # Default: report.md
```

### 3. AgentOps Integration

Only in Pro crew. To add to Noob:

```python
# At top of crew.py
import agentops
import os

@CrewBase
class NoobResearchCrew:
    agentops.init(api_key=os.getenv("AGENTOPS_API_KEY"), skip_auto_end_session=True)
    # ... rest of code
```

---

## Performance Optimization

### Cost Optimization

1. **Use async_execution**: Parallel tasks reduce wall-clock time
2. **Limit tool calls**: Be specific in task descriptions
3. **Cache results**: Store repeated searches locally
4. **Monitor with AgentOps**: Track costs per session

### Speed Optimization

1. **Async tasks**: Pro crew runs 3 research tasks in parallel
2. **Reduce LLM calls**: Clear instructions reduce back-and-forth
3. **Optimize prompts**: Shorter, clearer prompts = faster responses

### Quality Optimization

1. **Better tool descriptions**: Help agents choose right tool
2. **Detailed expected_output**: Guides report structure
3. **Context dependencies**: Ensure tasks have all needed info

---

## Common Pitfalls

### 1. ❌ Modifying Decorators

```python
# ❌ DON'T DO THIS
@agent
def researcher(self):  # Missing return type
    agent = Agent(...)
    agent.tools = [...]  # Modifying after creation
```

```python
# ✅ DO THIS
@agent
def researcher(self) -> Agent:
    return Agent(
        config=self.agents_config["researcher"],
        tools=[...],  # Set during creation
        verbose=True
    )
```

### 2. ❌ Hardcoding Values in YAML

```yaml
# ❌ DON'T DO THIS
researcher:
  role: "Apple Watch Ultra 2 Researcher"  # Hardcoded
```

```yaml
# ✅ DO THIS
researcher:
  role: "{item1} and {item2} Research Specialist"  # Dynamic
```

### 3. ❌ Mixing Project Code

```python
# ❌ DON'T DO THIS
from noob_research_crew.tools import SomeTool  # In pro_research_crew

# ✅ DO THIS
# Keep projects separate, duplicate code if needed
```

### 4. ❌ Forgetting Async Context

```yaml
# ❌ DON'T DO THIS - Final task without context
final_report:
  description: "Compile all findings"
  # Missing: context dependencies

# ✅ DO THIS
final_report:
  description: "Compile all findings"
  context:  # Wait for async tasks
    - serper_comparison_task
    - tavily_comparison_task
    - reddit_search_comparison_task
```

---

## Extending the Codebase

### Adding a Third "God" Crew

To add an advanced implementation:

1. **Create new directory**: `god_research_crew/`
2. **Copy Pro structure**: Use as template
3. **Add advanced features**:
   - Hierarchical process
   - More agents (Researcher, Analyst, Editor, QA)
   - More tools (Twitter, GitHub, academic papers)
   - Multi-output formats (PDF, HTML, JSON)
4. **Update UPDATES.md**: Document differences

### Adding a Web Interface

1. **Create new directory**: `web_interface/`
2. **Use FastAPI or Flask**:
   ```python
   @app.post("/research")
   async def research(topic: str):
       crew = NoobResearchCrew().crew()
       result = crew.kickoff(inputs={"topic": topic})
       return {"report": result}
   ```
3. **Deploy**: Containerize with Docker

### Adding More Data Sources

1. **Create tool**: `tools/new_source_tool.py`
2. **Add to agent**: In `crew.py` tools list
3. **Create task**: In `config/tasks.yaml`
4. **Add to context**: In final report task

---

## Version Control Best Practices

### Commit Guidelines

- **Small commits**: One feature/fix per commit
- **Clear messages**: "Add Reddit search tool for Pro crew"
- **Test before commit**: Ensure code runs

### Branch Strategy

- **main**: Stable, working code
- **feature/\***: New features (e.g., `feature/add-twitter-tool`)
- **fix/\***: Bug fixes (e.g., `fix/tavily-timeout`)

### Files to Never Commit

- `.env` files (contain API keys)
- `__pycache__/` directories
- `.pyc` files
- `agentops.log` (contains session data)
- `report.md` (generated output)

---

## Troubleshooting Reference

| Error | Cause | Solution |
|-------|-------|----------|
| `ModuleNotFoundError: No module named 'X'` | Missing dependency | Run `crewai install` |
| `KeyError: 'OPENAI_API_KEY'` | Missing .env file | Create `.env` with API keys |
| `Agent 'X' not found` | Typo in task YAML | Check agent name in `agents.yaml` |
| `Task 'X' not found in context` | Task doesn't exist | Verify task name in `tasks.yaml` |
| `Tool 'X' failed` | API issue | Check API key and rate limits |
| `No output file created` | Task didn't specify output | Add `output_file` in task YAML |
| `AgentOps not logging` | Missing API key | Add `AGENTOPS_API_KEY` to `.env` |

---

## Resources

### Official Documentation
- **crewAI Docs**: https://docs.crewai.com
- **crewAI GitHub**: https://github.com/joaomdmoura/crewai
- **AgentOps Docs**: https://docs.agentops.ai

### Tools Documentation
- **Serper API**: https://serper.dev/docs
- **Tavily API**: https://tavily.com/docs
- **Firecrawl**: https://firecrawl.dev/docs

### Community
- **crewAI Discord**: https://discord.com/invite/X4JWnZnxPb
- **crewAI Chat**: https://chatg.pt/DWjSBZn

---

## AI Assistant Checklist

When working with this codebase, always:

- [ ] Identify which crew (Noob or Pro) you're modifying
- [ ] Check existing patterns before adding new code
- [ ] Update YAML configs, not Python code, for agent/task changes
- [ ] Test changes with `crewai run` before committing
- [ ] Update UPDATES.md when adding significant features
- [ ] Follow the decorator pattern for agents/tasks
- [ ] Return strings from custom tools
- [ ] Use verbose=True for debugging
- [ ] Document new API keys in .env.example
- [ ] Update this CLAUDE.md when architecture changes

---

## Quick Reference Commands

```bash
# Setup
cd {noob_research_crew|pro_research_crew}
crewai install

# Run
crewai run

# Train (5 iterations)
crewai train

# Test with GPT-4
crewai test --model gpt-4

# Check output
cat report.md

# View logs (Pro only)
cat agentops.log

# Clean up
rm report.md agentops.log
```

---

## Contact & Support

For questions about this codebase:
1. Check UPDATES.md for current status
2. Review this CLAUDE.md for patterns
3. Consult crewAI documentation for framework questions
4. Check tool-specific docs for API issues

---

**Last Updated**: 2025-11-17
**Maintainer**: AI-assisted development
**Status**: 🟢 Active Development
