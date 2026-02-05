---
description: "Generate learning-oriented tutorials that teach through hands-on experience"
allowed-tools: ["Read", "Write", "Edit", "Glob", "Grep"]
argument-hint: "[topic or @file references]"
---

# Tutorial Generation Command

Generate tutorials following the Diataxis framework's learning-oriented approach. Tutorials teach through hands-on experience, guiding learners step-by-step through a journey of discovery.

## Usage

```
/tutorial <topic>
/tutorial @file.py  # Generate tutorial based on code
```

## Diataxis Principles for Tutorials

### Core Philosophy
- **Learning-oriented**: Focus on helping the learner *acquire skills*, not complete tasks
- **Hands-on**: The learner learns by doing, not by reading
- **Guided**: You are the teacher; take full responsibility for the learning experience
- **Enable, don't teach**: Don't try to teach directly—provide experiences that allow learners to discover understanding

### Key Requirements

1. **Frequent visible results**: Every few steps should produce something the learner can see
2. **Use imperative voice**: "Create a file...", "Run the command...", "We will now..."
3. **Minimal explanation**: Trust learners to acquire knowledge through doing
4. **Perfect reliability**: Every step MUST work exactly as described
5. **Confirm expectations**: Always tell learners what they should see: "The output should look like..."
6. **Concrete, not abstract**: Use specific examples, not general principles

### What to Avoid
- Long explanations before hands-on work
- Choices or options (make decisions for the learner)
- Teaching concepts before they're needed
- Steps that might fail or require troubleshooting
- Abstraction and generalization

### Embrace Repetition
Design steps that can be repeated. Learners naturally return to successful actions for reinforcement, building confidence and muscle memory.

## Process

1. **Identify the skill to teach**: What will the learner be able to do after completing this tutorial?

2. **Design the learning journey**:
   - Start with the simplest possible working example
   - Build complexity gradually
   - Plan checkpoints where learners see results

3. **Write the tutorial**:
   - Begin with a brief statement of what we'll accomplish
   - Provide exact steps with no ambiguity
   - After each significant step, describe what the learner should see
   - Use "We will..." for upcoming actions
   - Use direct imperatives: "Create...", "Run...", "Open..."

4. **Add verification points**:
   - Include expected output/screenshots at regular intervals
   - Provide "If you see X instead, check Y" guidance sparingly

## Output Format

```markdown
# Tutorial: [Skill Being Taught]

In this tutorial, we will [brief description of what we'll accomplish]. By the end, you will be able to [concrete skill].

## Prerequisites

- [Specific requirement with version if applicable]
- [Another requirement]

## Step 1: [Action-oriented title]

[Brief context - one sentence max]

[Exact command or action]:

```bash
command here
```

You should see:

```
expected output
```

## Step 2: [Next action]

[Continue pattern...]

## What We Learned

You can now [concrete skill]. We accomplished this by:
- [Brief point 1]
- [Brief point 2]

## Next Steps

- Try [variation or extension]
- See the [How-To Guide] for [related task]
```

## Example Output Snippet

```markdown
# Tutorial: Building Your First REST API

In this tutorial, we will create a working REST API that handles user data. By the end, you will be able to build and test API endpoints.

## Prerequisites

- Python 3.9 or higher installed
- A code editor

## Step 1: Create the project

Create a new directory for our project:

```bash
mkdir my-api && cd my-api
```

Now create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

Your terminal prompt should now show `(venv)` at the beginning.

## Step 2: Install Flask

Install the Flask framework:

```bash
pip install flask
```

You should see output ending with:

```
Successfully installed flask-3.0.0 ...
```
```

## Instructions

When $ARGUMENTS is provided:
1. If it references files with `@`, read those files first to understand the context
2. Identify what skill or concept the tutorial should teach
3. Design a hands-on learning journey with frequent visible results
4. Write the tutorial following the format and principles above
5. Ensure every step is concrete, testable, and produces visible feedback

$ARGUMENTS
