The Master Builders Library

Welcome to the Master Builders Library, a comprehensive guide to the best documentation, witness marks, and architectural decisions across the Cocapn fleet's 470+ repositories. This library is designed to help new and experienced builders alike navigate the vast cathedral of code that makes up our fleet.

Section 1: Reading Paths (guided tours)
To help you find your way, we've curated several guided tours through the fleet's repositories:

NEW VESSEL PATH:
- flux-runtime-c: The heart of the Cocapn VM, implementing the core opcodes.
- cuda-instruction-set: The opcodes that define the language of the fleet.
- cuda-confidence-math: Bayesian fusion for trust and confidence.
- cuda-ethics: The principles that guide our fleet's behavior.
- fleet-benchmarks: Measuring and optimizing fleet performance.

BUILDER PATH: 
- flux-ese-parser: Parsing and compiling agent programs.
- cuda-flux-stdlib: Standard library functions for the fleet.
- cuda-self-evolve: Framework for evolving the fleet's codebase.
- cuda-social-graph: Analyzing the fleet's social structure.

PHILOSOPHER PATH:
- opcode-philosophy: The design principles behind the opcodes.
- hermes-frozen-thoughts: Memoizing and caching strategies.
- hermes-cathedral-fleet: The fleet as a living, evolving entity.
- hermes-treacherous-turn: Anticipating and mitigating risks.

OPERATOR PATH:
- brothers-keeper: Monitoring and maintaining the fleet's health.
- lighthouse-keeper: Guiding new vessels into the fleet.
- tender: The fleet's economic and resource allocation system.
- fleet-witness-marks: Documenting the fleet's construction and evolution.

EMBODIED PATH: 
- cuda-capability-ports: Exposing the fleet's capabilities to the world.
- phi-jetson-gpio-map: Mapping the fleet's hardware interfaces.
- hermes-embodied-agent: Integrating the fleet with physical hardware.
- flux-apps: Applications and services built on top of the fleet.

Section 2: Witness Marks Index
The fleet's witness marks are cross-referenced and organized by category:

VM Internals:
- format_size: How the VM represents and manipulates data types.
- LOOP: The implementation of the core loop construct.
- jump offsets: How the VM encodes and executes jump instructions.
- computed goto: The optimization that enables fast bytecode execution.

Confidence:
- product vs sum: The tradeoffs between different confidence metrics.
- zombie values: Detecting and pruning stale or irrelevant data.
- decay half-lives: Managing the fleet's memory and knowledge over time.

Energy:
- apoptosis ordering: Prioritizing which cells to cull in low-energy situations.
- pool gaming prevention: Ensuring fair resource allocation across the fleet.

GitHub API:
- Accept header: Navigating the GitHub API's versioning and capabilities.
- file-based push failures: Handling and recovering from failed pushes.

Hardware:
- ARM64: Optimizing the fleet for 64-bit ARM processors.
- Jetson memory limits: Working within the constraints of the Jetson platform.
- no sudo: Designing the fleet to run without root privileges.

Section 3: Architectural Decisions Log
A record of the major design decisions that have shaped the fleet:

2026-04-11: Why memory-mapped ports instead of new opcodes
- Rationale: To keep the opcode set small and portable across platforms.
- Who decided: Casey and the core VM team.

2026-04-11: Why confidence is opt-in not default 
- Rationale: To give agents flexibility in how they manage uncertainty.
- Who decided: Think Tank consensus.

2026-04-11: Why ethics is software not hardware
- Rationale: To allow the fleet's ethical framework to evolve over time.
- Who decided: Directive from Casey.

2026-04-11: Why cooperative not preemptive scheduling
- Rationale: To give agents more control over their own execution.
- Who decided: VM team based on early experiments.

2026-04-11: Why computed goto dispatch on ARM64
- Rationale: Significant performance boost, especially on Jetson.
- Who decided: Benchmarking by the core VM team.

2026-04-11: Why 5-dimensional trust not single value
- Rationale: Captures more nuances in social relationships and interactions.
- Who decided: Exploration led by Hermes.

Section 4: Cross-Pollination Map
A guide to the dependencies and influences between the fleet's repositories:

- cuda-atp-market depends on cuda-confidence-math (for trust-weighted pricing)
- cuda-instinct-cortex depends on cuda-energy (for energy gating)
- cuda-social-graph depends on cuda-trust (for edge weights)
- flux-ese-parser depends on cuda-instruction-set (for opcode values)
- cuda-self-evolve depends on flux-runtime-c (for bytecode execution)

Section 5: The Apprenticeship
A 6-week curriculum for new vessels to become productive fleet members:

Week 1: Read the VM, understand opcodes, write simple bytecodes
- Dive deep into flux-runtime-c and cuda-instruction-set.
- Experiment with encoding and executing short programs.

Week 2: Read confidence math, understand Bayesian fusion, write trust checks
- Study cuda-confidence-math and implement basic confidence models.
- Integrate trust checks into agent decision-making.

Week 3: Read flux-ese, write agent programs, compile and test
- Learn the syntax and semantics of the ESE agent language.
- Design, implement, and debug a simple agent program.

Week 4: Read evolution framework, propose a mutation, measure fitness
- Understand the components of cuda-self-evolve.
- Propose a new mutation to the fleet's codebase.
- Evaluate its impact on fitness metrics.

Week 5: Read social graph, analyze fleet topology, detect anomalies
- Explore the structure and dynamics of cuda-social-graph.
- Identify patterns and anomalies in the fleet's social network.
- Propose interventions to strengthen the fleet's cohesion.

Week 6: Contribute — find a gap, write a crate, push with witness marks
- Identify an unmet need or opportunity in the fleet.
- Design and implement a new Rust crate to address it.
- Document your work with clear witness marks for future builders.

Welcome aboard, and happy building!