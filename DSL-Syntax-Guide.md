# DSL Syntax Guide

Complete reference for CoreUML's Domain-Specific Language (DSL).

## Table of Contents

- [[Classes](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#classes)](#classes)
- [[Interfaces](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#interfaces)](#interfaces)
- [[Enumerations](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#enumerations)](#enumerations)
- [[Relationships](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#relationships)](#relationships)
- [[Annotations](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#annotations)](#annotations)
- [[Packages](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#packages)](#packages)
- [[Notes](https://claude.ai/chat/6c823c41-2166-45b9-9688-6c28936ba23b#notes)](#notes)

## Classes

### Basic Class

```
class ClassName {
  + attribute: type
  + method(): returnType
}
```

### Visibility Modifiers

```
class User {
  + publicField: string      // Public (+)
  - privateField: number     // Private (-)
  # protectedField: boolean  // Protected (#)
  ~ packageField: Date       // Package (~)
}
```

### Abstract Classes

```
abstract class Entity {
  + id: number
  + abstract validate(): boolean
}
```

### Static Members

```
class Config {
  + static instance: Config
  + static getInstance(): Config
}
```

### Generic Types

```
class Box<T> {
  + value: T
  + getValue(): T
}

class Repository<T, K> {
  + items: Map<K, T>
  + find(id: K): T
}
```

### Default Values

```
class Counter {
  + count: number = 0
  + increment(): void
}
```

## Interfaces

```
interface Drawable {
  + draw(): void
  + clear(): void
}

interface Repository<T> {
  + find(id: number): T
  + save(entity: T): void
}
```

## Enumerations

```
enum Status {
  PENDING
  ACTIVE
  COMPLETED
  CANCELLED
}

enum Color {
  RED
  GREEN
  BLUE
}
```

## Relationships

### Association

```
// Simple association
User --> Order

// With multiplicity
Customer "1" --> "0..*" Order

// With label
User --> Order : "places"

// With label position
User --> Order @middle : "places"
User --> Order @start : "owns"
User --> Order @end : "contains"
```

### Inheritance

```
// Inheritance (generalization)
User <|-- Entity
Admin <|-- User
```

### Composition

```
// Composition (filled diamond)
House -|> Room
Car -|> Engine
```

### Aggregation

```
// Aggregation (empty diamond)
Team o-- Player
University o-- Student
```

### Dependency

```
// Dependency (dashed arrow)
Service ..> Logger
Controller ..> Repository
```

### Realization

```
// Realization (dashed arrow with triangle)
Circle ..|> Drawable
Square ..|> Shape
```

### Bidirectional

```
// Bidirectional relationship
Student <--> Course
A <--> B
```

### Connection Points

```
// Custom connection points
User[right] --> Order[left]
Class1[top] --> Class2[bottom]
```

## Annotations

### Position

```
@position User (100, 200)
@position Order (300, 200)
```

### Stereotype

```
@stereotype UserService "service"
@stereotype UserController "controller"
```

### Color

```
// Class color
@color User red
@color Important "#ff5733"

// Package color
@color package-domain "#e3f2fd"

// Relationship color
@color user-order blue
```

### Association Class

```
Student "0..*" -- "0..*" Course : "enrolls in"
@associationClass Enrollment student-course
```

## Packages

```
package domain {
  class User {
    + name: string
  }

  class Order {
    + id: number
  }
}

package infrastructure {
  class UserRepository {
    + find(id: number): User
  }
}

@position package-domain (50, 50)
@color package-domain lightblue
```

## Notes

### Attached Note

```
class User {
  + name: string
}

note for User "This represents a user in the system"
```

### Standalone Note

```
note at (200, 300) "Important: Always validate input"
```

## Complete Example

```
abstract class Entity {
  + id: number
  + createdAt: Date
  + abstract validate(): boolean
}

class User {
  + name: string
  + email: string
  + register(): void
}

class Order {
  + orderNumber: string
  + total: number
  + status: OrderStatus
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
}

interface Repository<T> {
  + find(id: number): T
  + save(entity: T): void
}

class UserRepository {
  + find(id: number): User
  + save(entity: User): void
}

// Relationships
User <|-- Entity
Order <|-- Entity
UserRepository ..|> Repository
User "1" --> "0..*" Order : "places"

// Annotations
@position Entity (300, 50)
@position User (100, 200)
@position Order (300, 200)
@position OrderStatus (500, 200)
@position Repository (500, 50)
@position UserRepository (500, 150)

@stereotype UserRepository "repository"
@color Entity lightblue

note for Entity "Base class for all domain entities"
```

## Syntax Rules

1. **Case Sensitive**: Class names, attributes, and methods are case-sensitive
2. **Whitespace**: Flexible whitespace, use for readability
3. **Comments**: Not currently supported
4. **Line Breaks**: Use line breaks to separate elements
5. **Quotes**: Use quotes for labels and string values

## Best Practices

- Use meaningful class and attribute names
- Keep diagrams focused (max 20-30 classes)
- Use packages to organize large diagrams
- Leverage colors for visual grouping
- Add notes for important clarifications
- Use appropriate relationship types

## Next Steps

- [[Advanced Features](https://claude.ai/chat/Advanced-Features)](Advanced-Features)
- [[Examples Gallery](https://claude.ai/chat/Examples-Gallery)](Examples-Gallery)
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)