# YSDF — YAML Simple Diagram Format

## 1. Overview

YSDF (YAML Simple Diagram Format) is a minimal YAML-based format for describing diagrams.

YSDF is designed to be:

- simple for humans to read and edit
- easy for AI agents to generate
- deterministic and straightforward to render

Unlike graph DSLs such as Mermaid or Graphviz, YSDF represents diagrams using explicit geometric placement.

Elements have coordinates and sizes, and connections are described as lines defined by points.

This allows:

- precise control over diagram layout
- predictable rendering
- straightforward conversion to drawing systems

YSDF intentionally avoids mirroring the full schema of any specific drawing tool.

## 2. Document Structure

A YSDF document is a YAML object containing one top-level field.

```yaml
elements:
  - id: user
    type: text
    x: 80
    y: 120
    width: 80
    height: 30
    text: User
```

### Top-level fields

| field | type | required | description |
|---|---|---|---|
| elements | array | yes | ordered list of diagram elements |

## 3. Coordinate System

YSDF uses a two-dimensional Cartesian coordinate system.

- The origin `(0,0)` is the top-left corner of the diagram space
- The x-axis increases to the right
- The y-axis increases downward

Coordinates are unitless numeric values.

Renderers may interpret these units according to their own coordinate scale.

Positioned elements use `(x, y)` as the top-left corner of their bounding box.

Example:

```text
(0,0) ─────────→ x
  │
  │
  │
  ↓
  y
```

## 4. Rendering Order

Elements are rendered in the order they appear in the `elements` array.

```text
earlier elements → behind
later elements → in front
```

This defines the stacking order.

Example:

```yaml
elements:
  - id: background
    type: rectangle
    width: 600
    height: 300

  - id: title
    type: text
    x: 60
    y: 60
    width: 200
    height: 40
    text: System Overview
```

`title` renders above `background`.

## 5. Element Model

Each object in `elements` represents a diagram element.

### Common fields

| field | type | required |
|---|---|---|
| id | string | yes |
| type | string | yes |
| text | string | no |
| style | object | no |

### Element ID

Element identifiers must be unique within a document.

IDs should match the pattern:

```text
[a-zA-Z0-9_-]+
```

Examples:

```text
api
db
user-service
line1
```

### type

Supported element types:

```text
rectangle
ellipse
diamond
text
line
```

### text

Optional textual content.

Meaning depends on element type:

| type | meaning |
|---|---|
| text | displayed text |
| rectangle / ellipse / diamond | label inside element |
| line | line label |

### style

Optional styling information.

Possible fields may include:

```text
stroke
fill
strokeWidth
strokeStyle
fontSize
textAlign
roughness
```

Unsupported style fields may be ignored by implementations.

## 6. Positioned Elements

The following elements represent positioned shapes:

```text
rectangle
ellipse
diamond
text
```

These elements may define the following geometry fields.

| field | type | default |
|---|---|---|
| x | number | 0 |
| y | number | 0 |
| width | number | implementation-defined |
| height | number | implementation-defined |

If `x` or `y` is omitted:

```text
x = 0
y = 0
```

Example:

```yaml
- id: api
  type: rectangle
  x: 220
  y: 90
  width: 180
  height: 90
  text: API Server
```

## 7. Line Element

A `line` element represents:

- connections between elements
- arrows
- polylines
- free-standing lines

A line element must define `points`.

### Required fields

| field | type |
|---|---|
| id | string |
| type | `line` |
| points | array |

### Optional fields

| field | type |
|---|---|
| text | string |
| start | string |
| end | string |
| style | object |

## 8. Points

`points` defines the geometry of a line.

```text
points: [point, point, ...]
```

At least two points are required.

Each point may be one of:

1. coordinate pair
2. element reference
3. anchored element reference

### Coordinate point

```yaml
- [100, 200]
```

Represents absolute coordinates.

### Element reference

```yaml
- api
```

Refers to the default anchor of the element.

The renderer determines the default anchor.

### Anchored element reference

```yaml
- api:right
- db:left
```

Format:

```text
elementId:anchor
```

Supported anchors:

```text
left
right
top
bottom
center
```

Example:

```yaml
points:
  - user:right
  - api:left
```

## 9. Line Markers

Optional markers may appear at the start or end of a line.

Fields:

```text
start
end
```

Example:

```yaml
start: none
end: triangle
```

Supported values:

```text
none
triangle
arrow
```

Default:

```text
none
```

## 10. Polyline Example

```yaml
- id: l1
  type: line
  points:
    - api:right
    - [430, 140]
    - [470, 140]
    - db:left
  text: query
  end: triangle
```

## 11. Free Line Example

```yaml
- id: divider
  type: line
  points:
    - [80, 260]
    - [700, 260]
```

## 12. Complete Example

```yaml
elements:

  - id: user
    type: text
    x: 80
    y: 120
    width: 80
    height: 30
    text: User

  - id: api
    type: rectangle
    x: 220
    y: 90
    width: 180
    height: 90
    text: API Server

  - id: db
    type: ellipse
    x: 500
    y: 90
    width: 160
    height: 90
    text: Postgres

  - id: l1
    type: line
    points:
      - user:right
      - api:left
    text: request
    end: triangle

  - id: l2
    type: line
    points:
      - api:right
      - [430, 135]
      - [470, 135]
      - db:left
    text: query
    end: triangle

  - id: note
    type: text
    x: 220
    y: 230
    width: 320
    height: 40
    text: API handles authentication and data access
```
