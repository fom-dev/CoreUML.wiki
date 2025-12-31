# Frequently Asked Questions (FAQ)

Common questions and answers about CoreUML.

## General

### What is CoreUML?

CoreUML is a framework-agnostic UML diagram engine for parsing, layout, and SVG export. It allows you to create UML class diagrams using a simple DSL and export them as SVG.

### Is CoreUML free?

Yes! CoreUML is open source under the Apache 2.0 license. It's completely free to use for both personal and commercial projects.

### Which UML diagrams are supported?

Currently, CoreUML supports **UML Class Diagrams**. Support for sequence diagrams and other diagram types is planned for future releases.

### Can I use CoreUML in production?

Yes! CoreUML v1.0.0 is stable and production-ready with 87% test coverage.

## Installation & Setup

### How do I install CoreUML?

```bash
npm install coreuml-core
```

### What are the requirements?

- Node.js >= 18.0.0
- TypeScript >= 4.0.0 (optional, but recommended)

### Does it work with my framework?

Yes! CoreUML is framework-agnostic and works with:
- React
- Vue
- Angular
- Svelte
- Node.js (server-side)
- Vanilla JavaScript

## Usage

### How do I create a simple diagram?

```javascript
import { createDiagramEngine, exportToSVG, layoutDiagram } from 'coreuml-core';

const engine = createDiagramEngine();
const diagram = engine.parse(`
  class User {
    + name: string
  }
`);
const layout = layoutDiagram(diagram);
const svg = exportToSVG(diagram, layout, { autoSize: true });
```

### Can I manually position elements?

Yes! Use the `@position` annotation:

```
class User {
  + name: string
}

@position User (100, 200)
```

### How do I change colors?

Use the `@color` annotation:

```
class User {
  + name: string
}

@color User blue
@color package-domain "#e3f2fd"
```

### Can I export to formats other than SVG?

Currently, CoreUML exports to SVG and JSON. PDF export can be achieved by converting SVG to PDF using third-party libraries.

## Advanced Features

### Does CoreUML support association classes?

Yes! Use the `@associationClass` annotation:

```
Student "0..*" -- "0..*" Course
@associationClass Enrollment student-course
```

### Can I use generic types?

Yes! CoreUML supports generic types:

```
class Box<T> {
  + value: T
}

class Map<K, V> {
  + get(key: K): V
}
```

### How do I create bidirectional relationships?

Use the `<-->` operator:

```
Student <--> Course
```

## Performance

### How many classes can I include in a diagram?

CoreUML performs well with up to 100 classes. For optimal performance, we recommend keeping diagrams under 50 classes.

### Is the layout algorithm fast?

Yes! The Dagre-based layout typically processes diagrams with 20-30 classes in under 50ms.

### Can I optimize for large diagrams?

Yes:
1. Split into multiple diagrams
2. Use packages to organize
3. Consider manual positioning for critical elements

## Troubleshooting

### My layout looks wrong

Try adjusting layout options (see [API Reference](https://github.com/fom-dev/CoreUML/wiki/API-Reference)):

```javascript
const layout = layoutDiagram(diagram, {
  direction: 'LR',  // Try different directions
  nodeSep: 100,     // Increase spacing
  rankSep: 150
});
```

### I'm getting parsing errors

Common issues:
- Missing visibility modifiers (`+`, `-`, `#`, `~`)
- Incorrect syntax (check [DSL Syntax Guide](https://github.com/fom-dev/CoreUML/wiki/DSL-Syntax-Guide))
- Invalid relationship types

### SVG doesn't display

Make sure you're using `dangerouslySetInnerHTML` in React or equivalent in other frameworks:

```jsx
<div dangerouslySetInnerHTML={{ __html: svg }} />
```

### TypeScript errors

Ensure your `tsconfig.json` has:

```json
{
  "compilerOptions": {
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

## Integration

### How do I integrate with React?

See our [React Integration](https://github.com/fom-dev/CoreUML/wiki/React-Integration) guide.

### Can I use it server-side?

Yes! CoreUML works in Node.js for server-side rendering. See [Getting Started](https://github.com/fom-dev/CoreUML/wiki/Getting-Started) for basic usage.

## Contributing

### How can I contribute?

Visit our [GitHub Repository](https://github.com/fom-dev/CoreUML) to:
- Report bugs via [Issues](https://github.com/fom-dev/CoreUML/issues)
- Request features via [Discussions](https://github.com/fom-dev/CoreUML/discussions)
- Submit pull requests

### Where do I report bugs?

Report bugs on our [GitHub Issues](https://github.com/fom-dev/CoreUML/issues) page.

### Can I request features?

Yes! Open a feature request on [GitHub Issues](https://github.com/fom-dev/CoreUML/issues) or start a discussion on [GitHub Discussions](https://github.com/fom-dev/CoreUML/discussions).

## License

### What license does CoreUML use?

CoreUML is licensed under Apache License 2.0.

### Can I use it commercially?

Yes! The Apache 2.0 license allows commercial use.

### Do I need to attribute CoreUML?

While not required, attribution is appreciated! You can mention CoreUML in your documentation or credits.

## Support

### Where can I get help?

- 📝 [FAQ](https://github.com/fom-dev/CoreUML/wiki/FAQ) - This page
- 💬 [GitHub Discussions](https://github.com/fom-dev/CoreUML/discussions)
- 🐛 [GitHub Issues](https://github.com/fom-dev/CoreUML/issues)
- 📖 [Wiki Home](https://github.com/fom-dev/CoreUML/wiki)

### Is there commercial support?

Not currently, but we're considering it for future releases.

## Roadmap

### What features are planned?

See our [roadmap](https://github.com/fom-dev/CoreUML/issues) for upcoming features:
- Sequence diagrams
- Interactive editor
- OCL constraints
- Template classes
- N-ary associations

### When will feature X be available?

Check our [GitHub Issues](https://github.com/fom-dev/CoreUML/issues) for feature status and timelines.

---

**Didn't find your answer?**

Ask on [GitHub Discussions](https://github.com/fom-dev/CoreUML/discussions) or open an [issue](https://github.com/fom-dev/CoreUML/issues).
