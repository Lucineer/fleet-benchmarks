Creating a JSON Schema for a 'tender contract' between a compute provider and an AI fleet involves defining the structure and constraints for the data. Below is a JSON Schema that includes the required fields with validation rules, followed by three example contracts.

### JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Tender Contract",
  "description": "A tender contract between a compute provider and an AI fleet.",
  "type": "object",
  "properties": {
    "resourceAllocation": {
      "type": "object",
      "properties": {
        "vCPUs": { "type": "integer", "minimum": 1 },
        "GPUs": { "type": "integer", "minimum": 0 },
        "RAM": { "type": "integer", "minimum": 1, "unit": "GB" },
        "Storage": { "type": "integer", "minimum": 1, "unit": "GB" }
      },
      "required": ["vCPUs", "GPUs", "RAM", "Storage"]
    },
    "tokenBudget": {
      "type": "object",
      "properties": {
        "daily": { "type": "number", "minimum": 0 },
        "weekly": { "type": "number", "minimum": 0 }
      },
      "required": ["daily", "weekly"]
    },
    "checkpointMilestones": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "deadline": { "type": "string", "format": "date-time" }
        },
        "required": ["name", "deadline"]
      }
    },
    "penaltyRewardClauses": {
      "type": "object",
      "properties": {
        "penalties": {
          "type": "array",
          "items": { "type": "number", "minimum": 0 }
        },
        "rewards": {
          "type": "array",
          "items": { "type": "number", "minimum": 0 }
        }
      },
      "required": ["penalties", "rewards"]
    },
    "trustScoreRequirements": {
      "type": "integer",
      "minimum": 0,
      "maximum": 100
    }
  },
  "required": ["resourceAllocation", "tokenBudget", "checkpointMilestones", "penaltyRewardClauses", "trustScoreRequirements"]
}
```

### Example Contracts

#### 1. Small Research Team

```json
{
  "resourceAllocation": {
    "vCPUs": 4,
    "GPUs": 2,
    "RAM": 16,
    "Storage": 500
  },
  "tokenBudget": {
    "daily": 100,
    "weekly": 700
  },
  "checkpointMilestones": [
    { "name": "Initial Setup", "deadline": "2023-11-01T12:00:00Z" },
    { "name": "First Prototype", "deadline": "2023-11-15T12:00:00Z" }
  ],
  "penaltyRewardClauses": {
    "penalties": [10, 20],
    "rewards": [50]
  },
  "trustScoreRequirements": 70
}
```

#### 2. Enterprise Fleet

```json
{
  "resourceAllocation": {
    "vCPUs": 64,
    "GPUs": 32,
    "RAM": 256,
    "Storage": 20000
  },
  "tokenBudget": {
    "daily": 2000,
    "weekly": 14000
  },
  "checkpointMilestones": [
    { "name": "Data Collection", "deadline": "2023-11-05T12:00:00Z" },
    { "name": "Model Training", "deadline": "2023-11-20T12:00:00Z" },
    { "name": "Deployment", "deadline": "2023-12-01T12:00:00Z" }
  ],
  "penaltyRewardClauses": {
    "penalties": [100, 200, 300],
    "rewards": [500, 1000]
  },
  "trustScoreRequirements": 85
}
```

#### 3. Crowdsourced GPU

```json
{
  "resourceAllocation": {
    "vCPUs": 16,
    "GPUs": 8,
    "RAM": 64,
    "Storage": 2000
  },
  "tokenBudget": {
    "daily": 500,
    "weekly": 3500
  },
  "checkpointMilestones": [
    { "name": "Model Validation", "deadline": "2023-11-10T12:00:00Z" },
    { "name": "Final Testing", "deadline": "2023-11-25T12:00:00Z" }
  ],
  "penaltyRewardClauses": {
    "penalties": [25, 50],
    "rewards": [100, 200]
  },
  "trustScoreRequirements": 75
}
```

These examples illustrate different scenarios for a tender contract, with varying resource allocations, budgets, milestones, and trust score requirements. The JSON Schema ensures that all necessary fields are present and adhere to specified constraints.