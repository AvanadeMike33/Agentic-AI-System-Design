# Autonomous Task Planning and Prioritization 

**Author:** Michele Giammarini

## Project Overview

This project implements a single-agent task planning system using Python.

The agent analyzes tasks containing priorities, deadlines, estimated durations, dependencies, and completion statuses.

Its objective is to generate a prioritized, dependency-aware execution plan while maintaining internal planning state and recording decisions.

The system demonstrates:

- Explicit decision-making logic
- Tool-based operations
- Internal memory and state management
- Dependency-aware scheduling
- Input validation and safeguards
- Explainable planning decisions
- Safe handling of invalid scenarios

The implementation uses deterministic Python functions rather than a Large Language Model (LLM).

The agent does not execute real-world tasks or modify external systems.

## Research Question

Can a tool-based autonomous agent prioritize and schedule tasks while respecting deadlines, dependencies, and predefined safety constraints?

## Agent Architecture

The system follows a single-agent architecture.

A single-agent approach was selected because the planning task is limited in scope and does not require coordination between multiple autonomous agents.

### Agent Components

| Component | Responsibility |
|---|---|
| Agent Persona | Task Planning Assistant |
| Reasoning Engine | Evaluates priorities, deadlines, and dependencies |
| Memory / State | Tracks scheduled and completed tasks |
| Python Tools | Performs validation, scoring, and scheduling |
| Safeguards | Detects invalid inputs and dependency conflicts |
| Decision Log | Records scheduling decisions |
| Output | Generates a recommended execution order |

### Reasoning Workflow

The agent follows an Observe-Decide-Act workflow:

1. Observe the current task dataset.
2. Validate task attributes.
3. Check dependencies.
4. Calculate priority scores.
5. Identify eligible tasks.
6. Select the highest-scoring eligible task.
7. Update the internal planning state.
8. Record the decision.
9. Repeat until all pending tasks are scheduled.

The final plan requires human review before implementation.

## Dataset

The project uses a small synthetic dataset containing six example tasks.

Each task includes:

- Task ID
- Description
- Priority (1–5)
- Deadline
- Estimated duration in hours
- Dependencies
- Status (pending or completed)

The dataset is created directly in the notebook and does not contain personal or sensitive information.

### Task Configuration

| Task ID | Description | Priority | Duration | Dependencies |
|---|---|---:|---:|---|
| T1 | Prepare project requirements | 5 | 3 hours | None |
| T2 | Design system architecture | 4 | 5 hours | T1 |
| T3 | Implement agent tools | 5 | 8 hours | T2 |
| T4 | Write project documentation | 3 | 4 hours | T1 |
| T5 | Run system tests | 5 | 6 hours | T3 |
| T6 | Review project results | 4 | 3 hours | T4, T5 |

A fixed reference date of January 15, 2026, is used to ensure reproducibility.

## Python Tools

The agent uses four implemented Python functions.

### 1. validate_tasks()

Validates task attributes before scheduling.

Checks include:

- Required columns
- Duplicate task IDs
- Missing values
- Priority range (1–5)
- Positive task durations
- Datetime deadlines
- Valid completion statuses
- Dependency list format

### 2. check_dependencies()

Analyzes task dependencies.

Detects:

- Missing dependencies
- Self-dependencies
- Circular dependencies

A Depth-First Search (DFS) algorithm is used for cycle detection.

### 3. calculate_priority()

Calculates a numerical priority score.

The score combines:

**Importance + Urgency + Duration Bonus**

Importance is calculated as:

Priority × 10

Urgency scores:

| Deadline condition | Score |
|---|---:|
| Overdue | 30 |
| Due within 2 days | 25 |
| Due within 5 days | 15 |
| More than 5 days remaining | 5 |

Duration bonuses:

| Estimated duration | Bonus |
|---|---:|
| 3 hours or less | 5 |
| 6 hours or less | 3 |
| More than 6 hours | 1 |

These values are heuristic design choices rather than learned parameters.

### 4. schedule_tasks()

Generates a dependency-aware execution plan.

The function:

1. Validates the dataset.
2. Checks dependencies.
3. Identifies eligible tasks.
4. Selects the highest-scoring eligible task.
5. Updates the scheduled-task set.
6. Records the scheduling decision.
7. Repeats until planning is complete.

Decision logging is implemented directly within this function.

## Experimental Results

### Valid Planning Scenario

The agent successfully scheduled all six tasks.

| Execution Order | Task ID | Priority Score |
|---|---|---:|
| 1 | T1 | 80 |
| 2 | T2 | 58 |
| 3 | T3 | 56 |
| 4 | T5 | 58 |
| 5 | T4 | 48 |
| 6 | T6 | 50 |

### Dependency-Aware Decision

Task T5 received a priority score of 58, higher than Task T3's score of 56.

However, T5 depends on T3.

The agent correctly scheduled T3 before T5.

This demonstrates that dependency constraints take precedence over numerical priority scores.

## Safeguard Testing

Three invalid scenarios were evaluated.

| Scenario | Detected Problem | Scheduled Tasks |
|---|---|---:|
| Missing dependency | T1 references T99 | 0 |
| Circular dependency | T1 and T2 form a cycle | 0 |
| Invalid priority | Priority value 10 | 0 |

The agent rejected all three invalid scenarios and returned explanatory error messages.

These tests demonstrate safe handling of the specific invalid inputs evaluated.

They do not establish robustness against every possible malformed input.

## Memory and State Management

The agent maintains an in-memory planning state containing:

- Scheduled task IDs
- Completed task IDs
- Pending tasks
- Execution plan
- Decision history

Scheduled tasks are tracked separately from completed tasks.

Scheduling a task means placing it in the recommended execution order, not executing or completing it.

The current implementation does not persist memory between sessions.

## Safety and Reliability

The system incorporates several safeguards:

- Input validation
- Dependency validation
- Circular dependency detection
- Duplicate task prevention
- Priority range checks
- Decision logging
- Explanatory error messages
- Human review before real-world execution

The agent does not:

- Access external calendars
- Send messages
- Execute tasks
- Modify external systems
- Make consequential decisions without human review

All operations are local Python computations.

## Limitations

The current implementation has several limitations:

1. It generates an execution order rather than a time-based schedule.
2. It does not calculate actual start or completion times.
3. It cannot guarantee that deadlines will be met.
4. It does not consider working hours or resource availability.
5. Memory is not persistent across sessions.
6. Priority weights are manually defined.
7. Some malformed nested inputs may cause exceptions.
8. Testing is limited to a small synthetic dataset.
9. The system does not integrate with external task management platforms.

The results should not be generalized to operational workloads without further evaluation.

## Ethical and Responsible Use

Automated task prioritization may introduce unintended bias.

For example, the scoring function gives shorter tasks a small bonus, which could favor quick activities over strategically important work.

If applied to employee workloads, task information and decision logs could reveal sensitive performance-related information.

Responsible use requires:

- Transparent scoring rules
- Appropriate access controls
- Human oversight
- Evaluation of unintended prioritization effects
- Clear accountability for scheduling decisions

The system is intended for academic demonstration rather than autonomous workplace management.

## Future Improvements

Potential improvements include:

- Time-based scheduling
- Working-hour constraints
- Resource-capacity management
- Deadline feasibility checks
- Persistent memory
- Stronger input validation
- Additional edge-case testing
- Comparison of alternative scoring weights
- Integration with external task management tools
- Explicit human approval before external actions

## Project Structure

```text
Agentic-AI-Task-Planning/
├── agentic_system.ipynb
├── module_summary.pdf
├── requirements.txt
└── README.md
```

The example task dataset is created directly in the notebook.

No external API keys or configuration files are required.

## Installation and Reproducibility

### 1. Clone the repository

```bash
git clone <repository-url>
```

Replace `<repository-url>` with the actual GitHub repository URL.

### 2. Navigate to the project directory

```bash
cd Agentic-AI-Task-Planning
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook agentic_system.ipynb
```

### 5. Execute the notebook

Select:

**Kernel → Restart & Run All**

The notebook will:

1. Initialize the task dataset.
2. Validate task attributes.
3. Analyze dependencies.
4. Calculate priority scores.
5. Generate the execution plan.
6. Display decision logs.
7. Execute three safeguard tests.
8. Display the architecture diagram, if included in the notebook.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## References

Wooldridge, M. (2009). *An introduction to multiagent systems* (2nd ed.). Wiley.

Tabassi, E. (2023). *Artificial intelligence risk management framework (AI RMF 1.0)* (NIST AI 100-1). National Institute of Standards and Technology.

https://doi.org/10.6028/NIST.AI.100-1

## Author

**Michele Giammarini**

