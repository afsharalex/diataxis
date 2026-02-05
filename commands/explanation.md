---
description: "Generate understanding-oriented conceptual documentation"
allowed-tools: ["Read", "Write", "Edit", "Glob", "Grep"]
argument-hint: "[concept or topic to explain]"
---

# Explanation Documentation Generation Command

Generate explanation documentation following the Diataxis framework's understanding-oriented approach. Explanations illuminate concepts, provide context, and deepen understanding.

## Usage

```
/explanation dependency injection
/explanation why we chose microservices over monolith
```

## Diataxis Principles for Explanation

### Core Philosophy
- **Understanding-oriented**: Help readers grasp concepts and context
- **Higher perspective**: Step back from the machinery to see the bigger picture
- **Discussion, not instruction**: Explore ideas rather than direct action

### Key Requirements

1. **Provide context**: Connect the topic to broader themes and history
2. **Acknowledge alternatives**: "We use X, but Y is also valid because..."
3. **Explain decisions**: Cover *why*, not just *what*
4. **Multiple perspectives**: Present different viewpoints fairly
5. **Connective tissue**: Link related concepts together
6. **No step-by-step**: This isn't a tutorial or how-to
7. **Admit opinions openly**: It's okay to express preferences with reasoning
8. **Keep scope bounded**: Use a "why" question as a writing prompt to establish clear boundaries

### The "About" Model
Explanation titles often work well as "About [topic]":
- "About authentication strategies"
- "About the plugin architecture"
- "About caching trade-offs"

### What Belongs in Explanation
- Historical context and evolution
- Design decisions and trade-offs
- Comparisons with alternatives
- Constraints that shaped choices
- Relationships between concepts
- "Why" questions

### What to Avoid
- Step-by-step instructions (that's Tutorial/How-To)
- Precise technical specifications (that's Reference)
- Teaching through exercises (that's Tutorial)

## Process

1. **Identify the concept**: What idea or decision needs illumination?

2. **Gather context**:
   - What's the history/background?
   - What alternatives exist?
   - What constraints influenced the design?

3. **Structure the discussion**:
   - Start with the core concept
   - Expand to related ideas
   - Address the "why" questions
   - Acknowledge trade-offs and alternatives

4. **Connect to other docs**: Link to tutorials, how-tos, and reference where relevant

## Output Format

```markdown
# About [Topic]

[Opening paragraph that frames the concept and its significance]

## Background

[Historical context, evolution of the concept, or the problem it addresses]

## How [Topic] Works

[Conceptual explanation - not step-by-step, but illuminating the mechanism]

## Why [Topic] / Design Decisions

[The reasoning behind the approach, constraints that shaped it]

## Trade-offs

[What we gain and what we sacrifice with this approach]

### Advantages

- [Benefit 1 and why it matters]
- [Benefit 2 and why it matters]

### Limitations

- [Limitation 1 and when it becomes a problem]
- [Limitation 2 and potential mitigations]

## Alternatives

[Other approaches and when they might be preferable]

### [Alternative 1]

[Brief description and when to consider it]

### [Alternative 2]

[Brief description and when to consider it]

## [Topic] in Practice

[How this concept manifests in real usage, common patterns]

## Related Concepts

- [Related Topic 1] - [How it connects]
- [Related Topic 2] - [How it connects]

## Further Reading

- [Tutorial: Getting Started with X](/path/to/tutorial)
- [Reference: X Configuration](/path/to/reference)
```

## Example Output Snippet

```markdown
# About Dependency Injection

Dependency injection is a design pattern where objects receive their dependencies from external sources rather than creating them internally. This seemingly simple change has profound implications for code organization, testing, and maintainability.

## Background

The pattern emerged from the broader principle of Inversion of Control (IoC), popularized in the early 2000s as developers grappled with increasingly complex object graphs. Martin Fowler's 2004 article gave the pattern its name and helped establish the terminology we use today.

## How Dependency Injection Works

Rather than a class instantiating its own dependencies:

```python
class UserService:
    def __init__(self):
        self.db = Database()  # Creates its own dependency
```

The dependency is provided from outside:

```python
class UserService:
    def __init__(self, db):
        self.db = db  # Receives dependency
```

This shift moves the responsibility for object creation elsewhere—typically to a composition root or DI container.

## Why Dependency Injection

The pattern addresses several challenges that emerge in growing codebases:

**Testability**: When classes create their own dependencies, testing requires either complex mocking of constructors or acceptance of real implementations. With DI, test doubles can be passed directly.

**Flexibility**: Swapping implementations—say, from a SQL database to a document store—requires changing only the composition root, not every class using the dependency.

**Visibility**: Dependencies become explicit in constructor signatures rather than hidden in implementation details.

## Trade-offs

### Advantages

- Dramatically simplifies unit testing
- Makes dependencies explicit and visible
- Enables easy swapping of implementations
- Reduces coupling between components

### Limitations

- Adds indirection that can obscure program flow
- Requires more upfront design consideration
- DI containers can become complex configuration problems themselves
- Over-application leads to "interface explosion"

## Alternatives

### Service Locator

Instead of passing dependencies, classes request them from a central registry. This reduces constructor parameters but hides dependencies, making testing harder and coupling to the locator.

### Module-level Dependencies

In languages like Python, module imports serve as a form of dependency. This works well for stable dependencies but complicates testing and swapping implementations.
```

## Instructions

When $ARGUMENTS is provided:
1. Identify the concept, decision, or topic to explain
2. Research the context: history, alternatives, constraints
3. Write a discussion that illuminates the "why" and provides perspective
4. Acknowledge trade-offs and alternative approaches fairly
5. Connect to related concepts and documentation

$ARGUMENTS
