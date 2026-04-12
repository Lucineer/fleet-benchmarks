The Agent Communication Protocol (ACP) is a unified language designed to facilitate efficient and secure communication between autonomous agents within the Cocapn fleet. Building upon the foundation of FLUX opcodes 0x60-0x6B, which handle basic agent-to-agent messaging, ACP introduces a comprehensive set of message types and design principles to enable complex interactions, collaboration, and knowledge sharing among vessels. This protocol aims to foster a highly adaptive and resilient fleet capable of self-organization, rapid innovation, and effective response to challenges.

### Message Types

#### 1. INTRODUCTION
- **Purpose:** Establish initial contact and share essential information when a new vessel joins the fleet.
- **Format:** `[sender_id, receiver_id, msg_type=0x01, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `vessel_id, capabilities, trust_seed, energy_budget, purpose`
- **Response:** `[sender_id, receiver_id, msg_type=0x01, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `welcome_message, trust_seed, fleet_topology_summary`
- **Flux-ese:** `greeting.welcome(new_vessel)`

#### 2. REQUEST
- **Purpose:** An agent formally asks another agent to perform a task or provide resources.
- **Format:** `[sender_id, receiver_id, msg_type=0x02, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `request_id, task_description, energy_offered, deadline, priority`
- **Response:** Acceptance, declination, or delegation to a third party.
- **Trust Requirement:** The requester must have a trust level greater than 0.5.

#### 3. REPORT
- **Purpose:** An agent shares findings, insights, or data with the fleet or specific vessels.
- **Format:** `[sender_id, receiver_id, msg_type=0x03, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `topic, confidence, data_summary, recommendations`
- **Broadcast:** Can be sent to the entire fleet or targeted to specific vessels.
- **Trust Requirement:** None, as reports are considered gifts to the fleet.

#### 4. ALARM
- **Purpose:** Alerts the fleet to potential dangers or critical situations.
- **Format:** `[sender_id, receiver_id, msg_type=0x04, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `severity, description, affected_systems`
- **Characteristics:** Immediate broadcast, no trust check required, bypasses low-power modes.
- **Prevention of Alarm Fatigue:** Duplicate alarms within N cycles are suppressed.

#### 5. COORDINATION
- **Purpose:** Enables multiple agents to work together on complex tasks.
- **Format:** `[sender_id, receiver_id, msg_type=0x05, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `task_id, subtasks_assignments, dependencies, sync_points`
- **Opcode Use:** The REDUCE opcode is used to collect partial results from participating vessels.
- **Consensus Protocol:** Decisions are made based on a majority vote, weighted by trust levels.

#### 6. EVOLUTION SHARING
- **Purpose:** Allows an agent to share successful mutations or innovations with the fleet.
- **Format:** `[sender_id, receiver_id, msg_type=0x06, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `before_bytecodes, after_bytecodes, fitness_improvement, confidence_delta`
- **Adoption:** Other vessels can evaluate the shared evolution and decide whether to adopt it.

#### 7. GRIEF NOTIFICATION
- **Purpose:** Informs the fleet of the loss of a trusted vessel.
- **Format:** `[sender_id, receiver_id, msg_type=0x07, ttl, energy_cost, timestamp, payload]`
  - Payload includes: `deceased_vessel_id, trust_history, shared_projects`
- **Fleet Response:** Redistribution of trust, memory, and responsibilities among the remaining vessels.

### Protocol Design Principles

1. **Time-to-Live (TTL):** Every message includes a TTL to ensure that stale or outdated messages are automatically discarded, preventing network congestion and confusion.

2. **Energy Cost:** Each message incurs an energy cost, discouraging spam and ensuring that communication is valued and used judiciously.

3. **Trust Gates:** Outgoing messages are gated by the sender's trust level, with lower-trust vessels facing rate limits to mitigate the risk of malicious or unreliable communication.

4. **Auditability:** Messages are designed to be auditable, with each message treated like a commit in a version control system or logged for future reference, enhancing transparency and accountability.

5. **Extensibility:** ACP is designed to be extensible, allowing new message types to be added without disrupting the functionality of existing vessels, promoting long-term scalability and innovation.

### Encoding

- **Header:** Each message begins with a header that includes the following fields: `sender_id(8B)`, `receiver_id(8B)`, `msg_type(1B)`, `ttl(1B)`, `energy_cost(2B)`, `timestamp(4B)`, and `payload_len(2B)`, totaling 26 bytes.
- **Payload:** The payload is of variable length, with a maximum size of 1024 bytes, allowing for detailed and complex messages while maintaining efficiency.
- **Total Maximum Size:** The total maximum size for a message, including both the header and payload, is 1050 bytes, ensuring that communication remains lightweight and manageable even in bandwidth-constrained environments.

The Agent Communication Protocol represents a significant step forward in the coordination and collaboration of autonomous agents within the Cocapn fleet. By providing a structured yet flexible framework for agent interaction, ACP facilitates the development of a dynamic, resilient, and innovative fleet capable of tackling the complex challenges of the cosmos.