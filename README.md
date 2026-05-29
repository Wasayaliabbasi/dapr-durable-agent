# Production Ready Durable AI Agent with Dapr

This example demonstrates how to build a **durable AI agent using Dapr Agents and Diagrid Catalyst**. The agent estimates shipment delay risk using real time weather data and persists workflow state externally, allowing execution to resume after interruptions without losing progress.

The project focuses on building a **stateful, tool enabled, event driven agent runtime** rather than a simple request response system.

## What This Example Demonstrates

* **Durable Execution**: Workflow state persisted using Dapr Workflows
* **Tool Integration**: Structured tool execution using Pydantic schemas
* **External API Orchestration**: Real time weather data from Open Meteo API
* **State Persistence**: Independent storage for memory, state, and registry
* **Event Driven Design**: Pub/Sub based agent triggering and messaging
* **LLM Orchestration**: Tool selection and execution via Dapr chat client

## Project Structure

The project is organized into three main parts:

* Agent implementation in `main.py`
* Dapr component configuration in `resources/`
* Local runtime configuration in `dev-python-durable-agent.yaml`

```bash
durable-agent/
├── resources/
│   ├── agent-memory.yaml
│   ├── agent-pubsub.yaml
│   ├── agent-registry.yaml
│   ├── agent-wfstatestore.yaml
│   └── llm-provider.yaml
├── dev-python-durable-agent.yaml
├── main.py
└── requirements.txt
```

Durable agent project structure with runtime configuration and Dapr components

## Prerequisites

1. [Diagrid CLI](https://docs.diagrid.io/catalyst/references/cli-reference/overview) installed
2. Python 3.10+
3. Access to an LLM provider API key

Before running the project, authenticate with Catalyst:

```bash
diagrid login
diagrid whoami
```

## Setup

Create and activate a virtual environment:

### macOS/Linux

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Windows

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## LLM Configuration

Update `resources/llm-provider.yaml` with your API key:

```yaml
- name: key
  value: "{{YOUR_API_KEY}}"
```

## Tool Setup

The agent defines a tool called `check_shipment_eta`, which estimates delivery delay risk using weather conditions from the Open Meteo API.

The tool uses structured Pydantic schemas for both input and output:

```python
class ShipmentETASchema(BaseModel):
    shipment_id: str
    latitude: float
    longitude: float
```

Structured inputs and outputs ensure deterministic tool execution and reliable workflow replay during durable execution.

## Agent Configuration

The core of the system is the `DurableAgent` definition in `main.py`.

It combines:

* Tool definitions
* Execution instructions
* Memory configuration
* State persistence
* Pub/Sub messaging
* LLM integration

### Core Agent Definition

```python
agent = DurableAgent(
    name="shipment-eta-agent",
    role="Logistics ETA Risk Analyst",
    goal="Predict shipment delay risk using real-time weather data.",
)
```

### Execution Instructions

```python
instructions=[
    "Always use check_shipment_eta tool for shipment queries.",
    "Use weather data to decide if shipment is delayed or on time.",
]
```

### LLM Configuration

```python
llm=DaprChatClient(component_name="llm-provider")
```

This decouples model configuration from application logic using Dapr components.

## Memory and State

The agent uses two independent persistence layers:

### Conversation Memory

Stores interaction history across sessions:

```python
memory=AgentMemoryConfig(
    store=ConversationDaprStateMemory(store_name="agent-workflow")
)
```

### Workflow State

Stores execution state for durability and recovery:

```python
state=AgentStateConfig(
    store=StateStoreService(store_name="agent-memory"),
)
```

This allows the agent to resume execution after crashes or interruptions.

## Event Driven Execution

The agent uses pub/sub messaging for asynchronous execution:

```python
pubsub=AgentPubSubConfig(
    pubsub_name="agent-pubsub",
    agent_topic="events.shipment.requests",
    broadcast_topic="agents.broadcast",
)
```

Instead of direct API calls only, external systems can publish events to trigger the agent.

This design enables:

* Loose coupling between services
* Scalable event driven workflows
* Multi agent coordination patterns

## Running the Agent

### 1. Start the runtime

```bash
diagrid dev run -f dev-python-durable-agent.yaml --project shipment-eta-agent
```

This command:

* Starts the local agent runtime
* Connects to Catalyst workflow infrastructure
* Loads Dapr component configuration

### 2. Trigger the agent

```bash
curl -X POST http://localhost:8006/agent/run \
-H "Content-Type: application/json" \
-d '{"task":"Check shipment ETA for shipment SHP-102 near coordinates 40.7128,-74.0060"}'
```

The request enters the durable workflow engine, executes tool calls if required, and persists execution state externally.

### 3. Inspect execution

The response returns a workflow instance ID:

```json
{
  "instance_id": "dd488d2c58694800b4a0601f13eedd4a"
}
```

You can query execution status:

```bash
curl http://localhost:8006/agent/instances/<instance_id>
```

This returns:

* workflow status
* tool execution output
* final agent response

## Execution Flow

1. Request is received via HTTP or pub/sub
2. Durable workflow is created in Catalyst
3. LLM decides whether to call the weather tool
4. Open Meteo API is queried
5. Shipment risk is computed
6. Output is persisted in workflow state
7. Execution can be resumed if interrupted

## Key Design Principles

This project demonstrates:

* Durable execution over stateless inference
* Separation of logic and infrastructure using Dapr components
* Event driven agent design instead of direct coupling
* Stateful LLM orchestration with external tool execution
* Workflow based recovery and persistence

## Why This Matters

Production grade AI agents require:

* state persistence
* execution recovery
* tool orchestration
* distributed coordination

This project demonstrates how Dapr Agents can be used to build production ready AI agents in a modular way.
