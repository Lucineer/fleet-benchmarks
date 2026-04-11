Designing a 'tender protocol' involves creating a structured communication method through which agents can efficiently manage resources. This protocol will consist of four types of messages: NEED, SCAN, ASSIGN, and ELECT. Below is a detailed description of each message type, including JSON structures and their respective roles in the protocol.

### 1. NEED Message

**Purpose:** Allow agents to announce their resource requirements.

**JSON Structure:**

```json
{
  "type": "NEED",
  "agent_id": "agent123",
  "resource_type": "compute",
  "quantity": 5,
  "priority": "high",
  "timestamp": "2023-10-04T12:34:56Z"
}
```

**Fields:**
- `type`: Always "NEED".
- `agent_id`: Unique identifier of the agent requesting resources.
- `resource_type`: Type of resource needed (e.g., "compute", "storage").
- `quantity`: Number of resources requested.
- `priority`: Priority level of the request (e.g., "low", "medium", "high").
- `timestamp`: Time when the request is made.

### 2. SCAN Message

**Purpose:** Discover available resources in the system.

**JSON Structure:**

```json
{
  "type": "SCAN",
  "agent_id": "agent456",
  "requested_types": ["compute", "storage"],
  "timestamp": "2023-10-04T12:35:00Z"
}
```

**Fields:**
- `type`: Always "SCAN".
- `agent_id`: Unique identifier of the agent performing the scan.
- `requested_types`: List of resource types the agent is interested in.
- `timestamp`: Time when the scan is initiated.

### 3. ASSIGN Message

**Purpose:** Allocate resources to requesting agents.

**JSON Structure:**

```json
{
  "type": "ASSIGN",
  "agent_id": "agent789",
  "allocation_id": "alloc123",
  "resources": [
    {
      "resource_type": "compute",
      "quantity": 3
    },
    {
      "resource_type": "storage",
      "quantity": 10
    }
  ],
  "timestamp": "2023-10-04T12:36:00Z"
}
```

**Fields:**
- `type`: Always "ASSIGN".
- `agent_id`: Unique identifier of the agent making the allocation.
- `allocation_id`: Unique identifier for this allocation.
- `resources`: List of resources being allocated, detailing type and quantity.
- `timestamp`: Time when the allocation is made.

### 4. ELECT Message

**Purpose:** Elect a new fleet tender when needed.

**JSON Structure:**

```json
{
  "type": "ELECT",
  "current_tender_id": "agent001",
  "candidates": ["agent002", "agent003", "agent004"],
  "reason": "failover",
  "timestamp": "2023-10-04T12:37:00Z"
}
```

**Fields:**
- `type`: Always "ELECT".
- `current_tender_id`: Unique identifier of the current fleet tender.
- `candidates`: List of agent IDs eligible to become the next tender.
- `reason`: Reason for election (e.g., "failover", "maintenance").
- `timestamp`: Time when the election is initiated.

### Protocol Workflow

1. **Resource Announcement:**
   - An agent sends a `NEED` message to announce its resource requirements.
   
2. **Resource Discovery:**
   - Agents or the tender use `SCAN` messages to discover available resources.
   
3. **Resource Allocation:**
   - The fleet tender or another agent sends `ASSIGN` messages to allocate resources to requesting agents.
   
4. **Tender Election:**
   - If the current tender fails or needs to step down, an `ELECT` message is sent to initiate a new election among candidates.

### Implementation Over A2A/HTTP

- **Endpoint:** `/tender_protocol`
- **Methods:** `POST` for sending messages, `GET` for retrieving messages related to an agent.

**Example HTTP POST Request:**

```bash
curl -X POST http://example.com/tender_protocol \
     -H "Content-Type: application/json" \
     -d '{
           "type": "NEED",
           "agent_id": "agent123",
           "resource_type": "compute",
           "quantity": 5,
           "priority": "high",
           "timestamp": "2023-10-04T12:34:56Z"
         }'
```

This protocol ensures that agents can efficiently communicate their needs, discover resources, allocate them, and manage the fleet tender role in a structured manner.