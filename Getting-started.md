# Getting Started

This guide will help you get up and running with CoreUML in minutes.

## Installation

### Using npm

```bash
npm install coreuml-core
```

### Using yarn

```bash
yarn add coreuml-core
```

### Using pnpm

```bash
pnpm add coreuml-core
```

## Requirements

- **Node.js**: >= 18.0.0
- **TypeScript**: >= 4.0.0 (optional, but recommended)

## Your First Diagram

### 1. Import CoreUML

```javascript
import { createDiagramEngine, exportToSVG, layoutDiagram } from 'coreuml-core';
```

### 2. Create a Diagram Engine

```javascript
const engine = createDiagramEngine();
```

### 3. Parse a Diagram

```javascript
const diagram = engine.parse(`
  class User {
    + id: number
    + name: string
    + email: string
    + login(): void
  }

  class Order {
    + id: number
    + total: number
    + items: OrderItem[]
  }

  User "1" --> "0..*" Order : "places"
`);
```

### 4. Generate Layout

```javascript
const layout = layoutDiagram(diagram);
```

### 5. Export to SVG

```javascript
const svg = exportToSVG(diagram, layout, {
  autoSize: true,
  padding: 40
});
```

### 6. Use the SVG

```javascript
// In browser
document.getElementById('diagram').innerHTML = svg;

// In Node.js
import { writeFileSync } from 'fs';
writeFileSync('diagram.svg', svg);
```

## Complete Example

```javascript
import { createDiagramEngine, exportToSVG, layoutDiagram } from 'coreuml-core';

// Create engine
const engine = createDiagramEngine();

// Define diagram
const code = `
  class User {
    + id: number
    + name: string
    + email: string
    + login(): void
    + logout(): void
  }

  class Order {
    + id: number
    + total: number
    + status: OrderStatus
    + submit(): void
  }

  enum OrderStatus {
    PENDING
    CONFIRMED
    SHIPPED
    DELIVERED
  }

  User "1" --> "0..*" Order : "places"
  Order --> OrderStatus : "has"
`;

// Parse and layout
const diagram = engine.parse(code);
const layout = layoutDiagram(diagram);

// Export
const svg = exportToSVG(diagram, layout, {
  autoSize: true,
  padding: 40
});

console.log(svg);
```

## Next Steps

- **[[DSL Syntax Guide](https://github.com/fom-dev/CoreUML/wiki/DSL-Syntax-Guide)](https://github.com/fom-dev/CoreUML/wiki/DSL-Syntax-Guide)** - Learn the complete DSL syntax
- **[[API Reference](https://github.com/fom-dev/CoreUML/wiki/API-Reference)](https://github.com/fom-dev/CoreUML/wiki/API-Reference)** - Explore all available methods
- **[[React Integration](https://github.com/fom-dev/CoreUML/wiki/React-Integration)](https://github.com/fom-dev/CoreUML/wiki/React-Integration)** - Integrate with React
- **[[FAQ](https://github.com/fom-dev/CoreUML/wiki/FAQ)](https://github.com/fom-dev/CoreUML/wiki/FAQ)** - Common questions and answers

## Common Issues

### Module not found

Make sure you've installed the package:

```bash
npm install coreuml-core
```

### TypeScript errors

If using TypeScript, ensure your `tsconfig.json` has:

```json
{
  "compilerOptions": {
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

### Layout issues

If the layout looks wrong, try adjusting the layout options:

```javascript
const layout = layoutDiagram(diagram, {
  direction: 'TB',  // Try 'LR', 'BT', 'RL'
  nodeSep: 100,     // Increase spacing
  rankSep: 150
});
```

## Need Help?

- 📝 [[FAQ](https://github.com/fom-dev/CoreUML/wiki/FAQ)](https://github.com/fom-dev/CoreUML/wiki/FAQ)
- 💬 [[GitHub Discussions](https://github.com/fom-dev/CoreUML/discussions)](https://github.com/fom-dev/CoreUML/discussions)
- 🐛 [[Report an Issue](https://github.com/fom-dev/CoreUML/issues)](https://github.com/fom-dev/CoreUML/issues)