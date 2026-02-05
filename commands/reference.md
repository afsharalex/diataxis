---
description: "Generate authoritative technical reference documentation"
allowed-tools: ["Read", "Write", "Edit", "Glob", "Grep"]
argument-hint: "[code, API, or system to document]"
---

# Reference Documentation Generation Command

Generate reference documentation following the Diataxis framework's information-oriented approach. Reference docs are authoritative, precise technical descriptions.

## Usage

```
/reference @api.py  # Document from code
/reference the Widget class configuration options
```

## Diataxis Principles for Reference

### Core Philosophy
- **Information-oriented**: Describes the machinery and its operation
- **Authoritative**: The single source of truth; no ambiguity
- **Consultative**: Users look things up, not read end-to-end

### Key Requirements

1. **Austere and to the point**: No unnecessary words or friendliness
2. **Structure mirrors the product**: Organize like the code/system itself
3. **Neutral description**: Accurate, precise, complete, clear - no opinions
4. **Consistent patterns**: Same structure for same types of things
5. **Standard terminology**: Use exact technical terms consistently
6. **Concise examples**: Show usage, don't teach
7. **Include warnings**: Document limitations, edge cases, and potential pitfalls

### The Dictionary/Encyclopedia Model
Reference docs are like a dictionary:
- You look up specific entries
- Each entry is self-contained
- Consistent format throughout
- No narrative or journey

### What to Avoid
- Teaching or tutorials within reference
- Explaining *why* things work (that's Explanation)
- Friendly or casual tone
- Inconsistent formatting between similar items
- Opinions or recommendations

## Process

1. **Identify what to document**: Class, function, API, configuration, etc.

2. **Mirror the structure**: Organize documentation to match the code/system structure

3. **Document systematically**:
   - Use consistent templates for each type (function, class, parameter)
   - Include all parameters, options, return values
   - Add concise usage examples

4. **Verify completeness**: Every public interface should be documented

## Output Format

### For Functions/Methods

```markdown
## `function_name(param1, param2, **kwargs)`

Brief one-line description of what this function does.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `param1` | `str` | Yes | Description of param1 |
| `param2` | `int` | No | Description of param2. Default: `0` |

### Returns

`ReturnType` - Description of return value

### Raises

- `ValueError` - When param1 is empty
- `TypeError` - When param2 is not an integer

### Example

```python
result = function_name("input", param2=5)
```
```

### For Classes

```markdown
## `ClassName`

Brief description of the class purpose.

### Constructor

```python
ClassName(param1, param2=None)
```

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `param1` | `str` | Yes | Description |

### Attributes

| Name | Type | Description |
|------|------|-------------|
| `attr1` | `str` | Description |

### Methods

#### `method_name(arg)`

Description.

**Parameters**: `arg` (`type`) - Description

**Returns**: `type` - Description
```

### For Configuration Options

```markdown
## Configuration Reference

### `option_name`

- **Type**: `string`
- **Default**: `"default_value"`
- **Required**: No
- **Environment variable**: `OPTION_NAME`

Description of what this option controls.

**Valid values**:
- `"value1"` - Description
- `"value2"` - Description

**Example**:

```yaml
option_name: "value1"
```
```

## Example Output Snippet

```markdown
# Widget API Reference

## `Widget`

A configurable UI component for displaying interactive content.

### Constructor

```python
Widget(id, content, style=None)
```

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | `str` | Yes | Unique identifier for the widget |
| `content` | `str` | Yes | HTML content to display |
| `style` | `dict` | No | CSS properties. Default: `None` |

### Attributes

| Name | Type | Description |
|------|------|-------------|
| `visible` | `bool` | Whether the widget is currently displayed |
| `bounds` | `Rect` | The widget's position and dimensions |

### Methods

#### `render(container)`

Renders the widget into the specified container element.

**Parameters**: `container` (`Element`) - Target DOM element

**Returns**: `None`

**Raises**: `RenderError` - If container is not a valid element

#### `update(content)`

Updates the widget content without full re-render.

**Parameters**: `content` (`str`) - New HTML content

**Returns**: `None`
```

## Instructions

When $ARGUMENTS is provided:
1. If it references files with `@`, read those files to extract the API/code structure
2. Identify all public interfaces that need documentation
3. Use consistent templates matching the type of thing being documented
4. Be precise, complete, and authoritative
5. Include concise examples that clarify usage, not teach concepts

$ARGUMENTS
