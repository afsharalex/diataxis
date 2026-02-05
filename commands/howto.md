---
description: "Generate goal-oriented how-to guides for accomplishing specific tasks"
allowed-tools: ["Read", "Write", "Edit", "Glob", "Grep"]
argument-hint: "[task or problem to solve]"
---

# How-To Guide Generation Command

Generate how-to guides following the Diataxis framework's task-oriented approach. How-to guides help users accomplish specific tasks they've already decided to do.

## Usage

```
/howto <task to accomplish>
/howto configure nginx for SSL termination
```

## Diataxis Principles for How-To Guides

### Core Philosophy
- **Problem-oriented**: Defined by what the user needs to accomplish
- **Assume competence**: The user knows what they want; just show them how
- **Practical, not educational**: Focus on getting the job done

### Key Requirements

1. **Clear goal statement**: State what the guide accomplishes upfront
2. **Conditional language**: "If you want X, do Y" - acknowledge different paths
3. **Recipe model**: Specific, executable steps like a cooking recipe
4. **Flexible, not rigid**: Offer alternatives where appropriate
5. **No teaching**: Link to explanations and tutorials; don't embed them
6. **Concise steps**: Each step should be actionable and clear
7. **Practical usability over completeness**: Omit the unnecessary; you don't need to cover everything

### What to Avoid
- Long introductions or background
- Explaining *why* something works (link to Explanation instead)
- Teaching concepts (link to Tutorials instead)
- Excessive hand-holding or verification steps

### The Recipe Analogy
Think of a how-to guide like a recipe:
- Assumes you know how to cook
- Lists ingredients and steps
- Focuses on the dish, not cooking lessons
- Offers substitutions where relevant

## Process

1. **Identify the task**: What specific goal does this guide accomplish?

2. **Define prerequisites**: What must be in place before starting?

3. **Outline the steps**:
   - Focus on actions, not explanations
   - Use conditional branching for variations
   - Keep steps atomic and clear

4. **Add links, not content**: Reference tutorials/explanations rather than embedding

## Output Format

```markdown
# How to [Accomplish Specific Task]

This guide shows you how to [task].

## Prerequisites

- [Requirement 1]
- [Requirement 2]

## Steps

### 1. [Action verb + object]

```bash
command or code
```

If you need [variation], use [alternative] instead.

### 2. [Next action]

[Concise instruction]

### 3. [Continue as needed]

## Variations

### [Alternative scenario]

If you're using [X instead of Y], [modified steps].

## Troubleshooting

**Problem**: [Common issue]
**Solution**: [Quick fix]

## Related

- [Tutorial: Learning X](/path/to/tutorial) - If you're new to this topic
- [Reference: X API](/path/to/reference) - Complete options and parameters
- [Explanation: Why X works this way](/path/to/explanation) - Background context
```

## Example Output Snippet

```markdown
# How to Configure SSL Certificates with Let's Encrypt

This guide shows you how to obtain and install SSL certificates using Let's Encrypt and Certbot.

## Prerequisites

- A server with a public IP address
- A domain name pointing to that IP
- Root or sudo access
- Nginx or Apache installed

## Steps

### 1. Install Certbot

On Ubuntu/Debian:

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
```

On CentOS/RHEL:

```bash
sudo dnf install certbot python3-certbot-nginx
```

### 2. Obtain the certificate

For Nginx:

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

If you prefer Apache, use `--apache` instead of `--nginx`.

### 3. Verify auto-renewal

```bash
sudo certbot renew --dry-run
```

## Variations

### Using standalone mode

If you don't have a web server running, use standalone mode:

```bash
sudo certbot certonly --standalone -d yourdomain.com
```

Note: This requires port 80 to be available.
```

## Instructions

When $ARGUMENTS is provided:
1. Identify the specific task or problem the user wants to solve
2. Assume the user is competent and knows their goal
3. Write concise, actionable steps following the recipe model
4. Include variations for common alternative scenarios
5. Link to related documentation rather than explaining concepts inline

$ARGUMENTS
