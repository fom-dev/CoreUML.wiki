# API Reference

Complete API documentation for CoreUML.

## Table of Contents

- [createDiagramEngine](#creatediagramengine)
- [DiagramEngine](#diagramengine)
- [layoutDiagram](#layoutdiagram)
- [applyLayout](#applylayout)
- [exportToSVG](#exporttosvg)
- [exportDiagram](#exportdiagram)
- [importDiagram](#importdiagram)
- [Types](#types)

## createDiagramEngine

Creates a new diagram engine instance.

```typescript
function createDiagramEngine(): DiagramEngine
```

**Returns**: `DiagramEngine` instance

**Example**:
```javascript
import { createDiagramEngine } from 'coreuml-core';

const engine = createDiagramEngine();
```

## DiagramEngine

The main engine for parsing and serializing diagrams.

### parse()

Parses UML code and returns a diagram object.

```typescript
parse(code: string): Diagram
```

**Parameters**:
- `code` (string): UML DSL code to parse

**Returns**: `Diagram` object

**Throws**: `Error` if parsing fails

**Example**:
```javascript
const diagram = engine.parse(`
  class User {
    + name: string
  }
`);
```

### serialize()

Serializes a diagram back to UML code.

```typescript
serialize(diagram: Diagram): string
```

**Parameters**:
- `diagram` (Diagram): Diagram object to serialize

**Returns**: UML DSL code as string

**Example**:
```javascript
const code = engine.serialize(diagram);
console.log(code);
```

## layoutDiagram

Computes automatic layout for a diagram using the Dagre algorithm.

```typescript
function layoutDiagram(
  diagram: Diagram,
  options?: LayoutOptions
): LayoutResult
```

**Parameters**:
- `diagram` (Diagram): The diagram to layout
- `options` (LayoutOptions, optional): Layout configuration

**LayoutOptions**:
```typescript
interface LayoutOptions {
  direction?: 'TB' | 'LR' | 'BT' | 'RL';  // Default: 'TB'
  nodeSep?: number;                        // Default: 80
  rankSep?: number;                        // Default: 100
}
```

- `direction`: Layout direction
  - `'TB'`: Top to Bottom (default)
  - `'LR'`: Left to Right
  - `'BT'`: Bottom to Top
  - `'RL'`: Right to Left
- `nodeSep`: Horizontal spacing between nodes (pixels)
- `rankSep`: Vertical spacing between ranks (pixels)

**Returns**: `LayoutResult` object

**Example**:
```javascript
const layout = layoutDiagram(diagram, {
  direction: 'LR',
  nodeSep: 100,
  rankSep: 150
});
```

## applyLayout

Applies computed layout to a diagram.

```typescript
function applyLayout(
  diagram: Diagram,
  layout: LayoutResult
): Diagram
```

**Parameters**:
- `diagram` (Diagram): Original diagram
- `layout` (LayoutResult): Layout result from `layoutDiagram()`

**Returns**: New `Diagram` with positions applied

**Example**:
```javascript
const layout = layoutDiagram(diagram);
const positionedDiagram = applyLayout(diagram, layout);
```

## exportToSVG

Exports diagram to SVG format.

```typescript
function exportToSVG(
  diagram: Diagram,
  layout: LayoutResult,
  options?: SVGOptions
): string
```

**Parameters**:
- `diagram` (Diagram): The diagram to export
- `layout` (LayoutResult): Layout result
- `options` (SVGOptions, optional): SVG export options

**SVGOptions**:
```typescript
interface SVGOptions {
  autoSize?: boolean;      // Default: true
  padding?: number;        // Default: 20
  nodeWidth?: number;      // Default: 200 (overridden by dynamic sizing)
  nodeHeight?: number;     // Default: 150 (overridden by dynamic sizing)
  backgroundColor?: string;// Default: transparent
}
```

- `autoSize`: Automatically calculate viewBox from content
- `padding`: Padding around diagram (pixels)
- `nodeWidth`: Default node width (overridden by dynamic sizing)
- `nodeHeight`: Default node height (overridden by dynamic sizing)
- `backgroundColor`: SVG background color

**Returns**: SVG markup as string

**Example**:
```javascript
const svg = exportToSVG(diagram, layout, {
  autoSize: true,
  padding: 40,
  backgroundColor: '#f5f5f5'
});
```

## exportDiagram

Exports diagram to JSON format.

```typescript
function exportDiagram(
  diagram: Diagram,
  metadata?: Metadata
): string
```

**Parameters**:
- `diagram` (Diagram): Diagram to export
- `metadata` (Metadata, optional): Additional metadata

**Metadata**:
```typescript
interface Metadata {
  author?: string;
  description?: string;
  version?: string;
  createdAt?: string;
  [key: string]: any;
}
```

**Returns**: JSON string

**Example**:
```javascript
const json = exportDiagram(diagram, {
  author: 'John Doe',
  description: 'E-commerce domain model',
  version: '1.0.0'
});
```

## importDiagram

Imports diagram from JSON format.

```typescript
function importDiagram(json: string): Diagram
```

**Parameters**:
- `json` (string): JSON string from `exportDiagram()`

**Returns**: `Diagram` object

**Throws**: `Error` if JSON is invalid

**Example**:
```javascript
const diagram = importDiagram(json);
```

## Types

### Diagram

```typescript
interface Diagram {
  classes: ClassNode[];
  interfaces: InterfaceNode[];
  enums: EnumNode[];
  relationships: Relationship[];
  packages: Package[];
  notes: Note[];
  annotations: Annotation[];
}
```

### ClassNode

```typescript
interface ClassNode {
  id: string;
  name: string;
  isAbstract?: boolean;
  stereotype?: string;
  typeParameters?: string[];
  attributes: Attribute[];
  methods: Method[];
  position?: Position;
  color?: string;
}
```

### Attribute

```typescript
interface Attribute {
  name: string;
  type: string;
  visibility: 'public' | 'private' | 'protected' | 'package';
  isStatic?: boolean;
  defaultValue?: string;
}
```

### Method

```typescript
interface Method {
  name: string;
  returnType?: string;
  parameters?: Parameter[];
  visibility: 'public' | 'private' | 'protected' | 'package';
  isStatic?: boolean;
  isAbstract?: boolean;
}
```

### Relationship

```typescript
interface Relationship {
  id: string;
  type: 'association' | 'inheritance' | 'composition' | 'aggregation' | 
        'dependency' | 'realization';
  source: string;
  target: string;
  sourceMultiplicity?: string;
  targetMultiplicity?: string;
  label?: string;
  labelPosition?: 'start' | 'middle' | 'end';
  isBidirectional?: boolean;
  sourceConnectionPoint?: ConnectionPoint;
  targetConnectionPoint?: ConnectionPoint;
}
```

### Position

```typescript
interface Position {
  x: number;
  y: number;
}
```

### LayoutResult

```typescript
interface LayoutResult {
  nodes: Map<string, LayoutNode>;
  edges: LayoutEdge[];
  graph: {
    width: number;
    height: number;
  };
}
```

## Error Handling

All functions may throw errors. Always use try-catch:

```javascript
try {
  const diagram = engine.parse(code);
  const layout = layoutDiagram(diagram);
  const svg = exportToSVG(diagram, layout);
} catch (error) {
  console.error('CoreUML error:', error.message);
}
```

## Next Steps

- [DSL Syntax Guide](https://github.com/fom-dev/CoreUML/wiki/DSL-Syntax-Guide)
- [Getting Started](https://github.com/fom-dev/CoreUML/wiki/Getting-Started)
- [React Integration](https://github.com/fom-dev/CoreUML/wiki/React-Integration)
