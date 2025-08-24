# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a CrewAI project that implements a multi-agent AI system for researching and reporting on AI/LLM developments. The project uses Python with CrewAI framework to orchestrate two AI agents: a researcher and a reporting analyst.

## Commands

### Running the Crew
```bash
# Run the main crew execution
crewai run
# Alternative using the script entry point
python -m latest_ai_development.main

# Using pip-installed entry points (defined in pyproject.toml)
latest_ai_development  # Main execution
run_crew              # Same as above
```

### Development Commands
```bash
# Install dependencies using CrewAI CLI
crewai install

# Manual UV installation (if needed)
pip install uv
uv install
```

### Training and Testing
```bash
# Train the crew (requires iteration count and filename)
python -m latest_ai_development.main train <n_iterations> <filename>
# Or using entry point
train <n_iterations> <filename>

# Test the crew (requires iteration count and eval_llm)
python -m latest_ai_development.main test <n_iterations> <eval_llm>
# Or using entry point  
test <n_iterations> <eval_llm>

# Replay crew execution from specific task
python -m latest_ai_development.main replay <task_id>
# Or using entry point
replay <task_id>
```

## Architecture

### Core Structure
- **Entry Point**: `src/latest_ai_development/main.py` - Contains run(), train(), test(), and replay() functions
- **Crew Definition**: `src/latest_ai_development/crew.py` - Main CrewAI crew class using decorators (@CrewBase, @agent, @task, @crew)
- **Configuration**: YAML-based configuration in `config/` directory

### Agents (defined in `config/agents.yaml`)
- **researcher**: Senior Data Researcher focused on uncovering cutting-edge developments in specified topics
- **reporting_analyst**: Reporting Analyst that creates detailed reports from research findings

### Tasks (defined in `config/tasks.yaml`)
- **research_task**: Conducts thorough research and outputs 10 bullet points of relevant information
- **reporting_task**: Expands research into full report sections, outputs to `report.md` file

### Key Components
- **Process**: Sequential execution (Process.sequential)
- **Template Variables**: Uses `{topic}` and `{current_year}` for dynamic content
- **Default Topic**: "AI LLMs" (configurable in main.py inputs)
- **Output**: Generates `report.md` in project root

### Custom Tools
- Template custom tool available in `src/latest_ai_development/tools/custom_tool.py`
- Uses CrewAI's BaseTool with Pydantic schema validation

## Configuration Requirements

### Environment Setup
- Requires `OPENAI_API_KEY` in `.env` file for LLM operations
- Python >=3.10 and <3.14 required
- Uses UV for dependency management

### Knowledge Base
- User preferences stored in `knowledge/user_preference.txt`
- Can be used to customize crew behavior based on user context

## Dependencies

- **crewai[tools]**: Main framework (>=0.159.0,<1.0.0)  
- **Python**: >=3.10,<3.14
- Build system uses hatchling

## Development Notes

- The crew runs in verbose mode by default
- Sequential process execution ensures tasks run in order
- All configuration is externalized to YAML files for easy modification
- Template supports hierarchical process mode (commented out in crew.py)
- Warning suppression for pysbd SyntaxWarning in main.py