# YSDF

YSDF (YAML Simple Diagram Format) is a minimal YAML-based format for describing diagrams.

It is designed to be:

- simple for humans to read and edit
- easy for AI agents to generate
- deterministic and straightforward to render

YSDF describes diagrams using explicit geometry rather than layout inference.
Shapes have coordinates and sizes, and connections are defined as lines with points.

## Document Structure

A YSDF document is a YAML object with a single top-level field:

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

The `elements` array is ordered. Earlier elements are rendered behind later elements.

## Supported Elements

YSDF supports these element types:

- `rectangle`
- `ellipse`
- `diamond`
- `text`
- `line`

Common fields include:

- `id`
- `type`
- `text`
- `style`

Positioned elements such as `rectangle`, `ellipse`, `diamond`, and `text` may define:

- `x`
- `y`
- `width`
- `height`

Line elements use a `points` field. Each point may be:

- a coordinate pair like `[100, 200]`
- an element reference like `api`
- an anchored reference like `api:right`

Supported anchors:

- `left`
- `right`
- `top`
- `bottom`
- `center`

## Example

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
```

## Specification

The full specification is in [spec.md](./spec.md).
