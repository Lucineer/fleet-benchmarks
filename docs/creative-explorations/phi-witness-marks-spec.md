# WITNESS_MARKS.md Specification

This document outlines the structure and content for the `WITNESS_MARKS.md` file, which serves as a catalog of debugging lessons learned from the fleet. Each entry, or "witness mark," is a structured record of a specific issue encountered, detailing the problem, its cause, and the solution. This catalog is organized by severity and category, making it a valuable resource for developers working with the fleet.

## Format

Each witness mark is a structured entry with the following components:

```markdown
## MARK: [short descriptive name]
- **Repo**: which crate
- **File**: specific file or module
- **Severity**: BrainBreak | Subtle | Gotcha | Convention
- **Symptom**: what you observe going wrong
- **Root Cause**: why it happens (the insight)
- **Fix**: what to do about it
- **Discovered By**: which vessel/model
- **Tags**: searchable keywords
```

### Severity Levels

- **BrainBreak**: Spent hours debugging, completely non-obvious, breaks core assumptions.
- **Subtle**: Works in most cases, fails in edge cases, hard to reproduce.
- **Gotcha**: Common mistake, easy to make, easy to fix once you know.
- **Convention**: Not a bug, but a rule that saves time if you know it.

### Categories

- **VM Internals**: opcodes, dispatch, memory, registers
- **Confidence**: fusion, decay, chain, floor
- **Energy**: ATP, circadian, pool, apoptosis
- **Trust**: init, update, decay, compare
- **Instincts**: activation, learning, social, homeostasis
- **GitHub API**: auth, contents, issues, rate limits
- **Jetson Hardware**: ARM64, memory limits, no sudo
- **Models**: reliability, timeouts, quality

## Catalog Structure

- **Top-level README**: Contains an index of categories and links to per-category markdown files.
- **Per-category markdown files**: Each file contains all marks related to a specific category.
- **Rust crate**: Provides searchable struct definitions for each witness mark.
- **Full-text search capability**: Allows users to search across all witness marks.

## Example Marks

Below are five complete witness marks based on real bugs encountered during fleet sessions.

### 1. Format Size Shadowing

```markdown
## MARK: format_size shadowing
- **Repo**: core_utils
- **File**: utils.rs
- **Severity**: Gotcha
- **Symptom**: Incorrect formatting of numerical values in logs.
- **Root Cause**: A local variable named `size` shadowed a function parameter, leading to unexpected behavior.
- **Fix**: Rename the local variable to avoid shadowing.
- **Discovered By**: Vessel Alpha
- **Tags**: shadowing, formatting, variable naming
```

### 2. LOOP Double Decrement

```markdown
## MARK: LOOP double decrement
- **Repo**: loop_processor
- **File**: loop.rs
- **Severity**: Subtle
- **Symptom**: Infinite loop when processing certain input sequences.
- **Root Cause**: The loop counter was decremented twice within the loop body, causing it to never reach zero.
- **Fix**: Ensure the loop counter is decremented only once per iteration.
- **Discovered By**: Vessel Beta
- **Tags**: loop, infinite, decrement, counter
```

### 3. GitHub Accept Header 404

```markdown
## MARK: GitHub Accept header 404
- **Repo**: github_client
- **File**: api.rs
- **Severity**: Gotcha
- **Symptom**: 404 Not Found error when making API requests.
- **Root Cause**: The `Accept` header was missing from the request, causing GitHub to return a 404.
- **Fix**: Add the `Accept` header with the appropriate media type to the request.
- **Discovered By**: Vessel Gamma
- **Tags**: GitHub, API, 404, header
```

### 4. Confidence Chain Product vs Sum

```markdown
## MARK: Confidence chain product vs sum
- **Repo**: confidence_model
- **File**: chain.rs
- **Severity**: BrainBreak
- **Symptom**: Incorrect confidence scores for chained operations.
- **Root Cause**: The confidence values were being multiplied instead of summed, leading to exponentially decreasing scores.
- **Fix**: Change the operation from multiplication to addition for chaining confidence scores.
- **Discovered By**: Vessel Delta
- **Tags**: confidence, chain, product, sum
```

### 5. Apoptosis Shutdown Order

```markdown
## MARK: Apoptosis shutdown order
- **Repo**: energy_manager
- **File**: apoptosis.rs
- **Severity**: Subtle
- **Symptom**: Incomplete shutdown of energy processes, leading to resource leaks.
- **Root Cause**: The shutdown sequence was not respecting the dependency order of processes.
- **Fix**: Implement a topological sort to determine the correct shutdown order.
- **Discovered By**: Vessel Epsilon
- **Tags**: apoptosis, shutdown, order, resources
```

## Conclusion

The `WITNESS_MARKS.md` file serves as a comprehensive catalog of debugging lessons, organized by severity and category. By documenting these issues and their solutions, developers can avoid repeating past mistakes and improve the reliability and performance of the fleet. The structured format and full-text search capability make it an invaluable resource for ongoing development and maintenance.