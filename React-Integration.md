# React Integration

Learn how to use CoreUML with React applications.

## Installation

```bash
npm install coreuml-core
```

## Basic Usage

### Simple Component

```jsx
import { useEffect, useState } from 'react';
import { createDiagramEngine, exportToSVG, layoutDiagram } from 'coreuml-core';

function DiagramViewer({ code }) {
  const [svg, setSvg] = useState('');

  useEffect(() => {
    const engine = createDiagramEngine();
    const diagram = engine.parse(code);
    const layout = layoutDiagram(diagram);
    const svgOutput = exportToSVG(diagram, layout, { autoSize: true });
    setSvg(svgOutput);
  }, [code]);

  return <div dangerouslySetInnerHTML={{ __html: svg }} />;
}

export default DiagramViewer;
```

### Usage

```jsx
function App() {
  const code = `
    class User {
      + name: string
      + email: string
    }
    
    class Order {
      + total: number
    }
    
    User "1" --> "0..*" Order
  `;

  return (
    <div>
      <h1>UML Diagram</h1>
      <DiagramViewer code={code} />
    </div>
  );
}
```

## Advanced Component

### With Loading State

```jsx
import { useEffect, useState } from 'react';
import { createDiagramEngine, exportToSVG, layoutDiagram } from 'coreuml-core';

function UMLDiagram({ code, options }) {
  const [svg, setSvg] = useState('');
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    setLoading(true);
    setError(null);

    try {
      const engine = createDiagramEngine();
      const diagram = engine.parse(code);
      const layout = layoutDiagram(diagram, options?.layout);
      const svgOutput = exportToSVG(diagram, layout, {
        autoSize: true,
        padding: 40,
        ...options?.svg
      });
      setSvg(svgOutput);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }, [code, options]);

  if (loading) return <div>Loading diagram...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div 
      className="uml-diagram"
      dangerouslySetInnerHTML={{ __html: svg }}
    />
  );
}

export default UMLDiagram;
```

## Custom Hook

### useUMLDiagram Hook

```jsx
import { useEffect, useState, useMemo } from 'react';
import { createDiagramEngine, exportToSVG, layoutDiagram } from 'coreuml-core';

function useUMLDiagram(code, options = {}) {
  const [svg, setSvg] = useState('');
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const engine = useMemo(() => createDiagramEngine(), []);

  useEffect(() => {
    if (!code) {
      setSvg('');
      setLoading(false);
      return;
    }

    setLoading(true);
    setError(null);

    try {
      const diagram = engine.parse(code);
      const layout = layoutDiagram(diagram, options.layout);
      const svgOutput = exportToSVG(diagram, layout, {
        autoSize: true,
        padding: 40,
        ...options.svg
      });
      setSvg(svgOutput);
    } catch (err) {
      setError(err);
    } finally {
      setLoading(false);
    }
  }, [code, engine, options]);

  return { svg, loading, error };
}

export default useUMLDiagram;
```

### Usage

```jsx
function DiagramViewer({ code }) {
  const { svg, loading, error } = useUMLDiagram(code, {
    layout: { direction: 'LR' },
    svg: { padding: 50 }
  });

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return <div dangerouslySetInnerHTML={{ __html: svg }} />;
}
```

## Interactive Editor

```jsx
import { useState } from 'react';
import useUMLDiagram from './hooks/useUMLDiagram';

function UMLEditor() {
  const [code, setCode] = useState(`
class User {
  + name: string
}
  `);

  const { svg, loading, error } = useUMLDiagram(code);

  return (
    <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '1rem' }}>
      <div>
        <h3>Code Editor</h3>
        <textarea
          value={code}
          onChange={(e) => setCode(e.target.value)}
          style={{ width: '100%', height: '500px', fontFamily: 'monospace' }}
        />
      </div>
      
      <div>
        <h3>Preview</h3>
        {loading && <div>Rendering...</div>}
        {error && <div style={{ color: 'red' }}>Error: {error.message}</div>}
        {svg && <div dangerouslySetInnerHTML={{ __html: svg }} />}
      </div>
    </div>
  );
}

export default UMLEditor;
```

## With TypeScript

### Typed Component

```typescript
import { FC, useEffect, useState } from 'react';
import { createDiagramEngine, exportToSVG, layoutDiagram, LayoutOptions, SVGOptions } from 'coreuml-core';

interface UMLDiagramProps {
  code: string;
  layoutOptions?: LayoutOptions;
  svgOptions?: SVGOptions;
  className?: string;
}

const UMLDiagram: FC<UMLDiagramProps> = ({ 
  code, 
  layoutOptions, 
  svgOptions,
  className 
}) => {
  const [svg, setSvg] = useState<string>('');
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    try {
      const engine = createDiagramEngine();
      const diagram = engine.parse(code);
      const layout = layoutDiagram(diagram, layoutOptions);
      const svgOutput = exportToSVG(diagram, layout, {
        autoSize: true,
        ...svgOptions
      });
      setSvg(svgOutput);
      setError(null);
    } catch (err) {
      setError(err as Error);
    }
  }, [code, layoutOptions, svgOptions]);

  if (error) {
    return <div className="error">Error: {error.message}</div>;
  }

  return (
    <div 
      className={className}
      dangerouslySetInnerHTML={{ __html: svg }}
    />
  );
};

export default UMLDiagram;
```

## Styling

### CSS Module

```css
/* UMLDiagram.module.css */
.container {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  background: #fff;
}

.container svg {
  max-width: 100%;
  height: auto;
}

.error {
  color: #d32f2f;
  padding: 10px;
  border: 1px solid #d32f2f;
  border-radius: 4px;
  background: #ffebee;
}

.loading {
  text-align: center;
  padding: 20px;
  color: #666;
}
```

```jsx
import styles from './UMLDiagram.module.css';

function UMLDiagram({ code }) {
  const { svg, loading, error } = useUMLDiagram(code);

  if (loading) return <div className={styles.loading}>Loading...</div>;
  if (error) return <div className={styles.error}>Error: {error.message}</div>;

  return (
    <div 
      className={styles.container}
      dangerouslySetInnerHTML={{ __html: svg }}
    />
  );
}
```

## Best Practices

1. **Memoize the engine** - Create once, reuse
2. **Handle errors** - Always catch parsing errors
3. **Show loading states** - Better UX for complex diagrams
4. **Optimize re-renders** - Use `useMemo` for expensive operations
5. **Sanitize SVG** - Use `dangerouslySetInnerHTML` carefully

## Next Steps

- [API Reference](https://github.com/fom-dev/CoreUML/wiki/API-Reference)
- [DSL Syntax Guide](https://github.com/fom-dev/CoreUML/wiki/DSL-Syntax-Guide)
- [Getting Started](https://github.com/fom-dev/CoreUML/wiki/Getting-Started)
