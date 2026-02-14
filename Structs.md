# Structs (Future Feature)

Structs are user-defined composite types that group related data together. This feature is **planned for v0.4.x** and is not yet implemented.

**Status:** 🚧 Under Development

## Overview

Structs will allow you to create custom data types with named fields, similar to C structs but with Lync's ownership system integrated.

## Basic Syntax (Planned)

### Definition

```c
Point: struct {
    x: int;
    y: int;
}
```

### Allocation

```c
// Stack allocation
p: Point = Point { x: 10, y: 20 };

// Heap allocation
p: own Point = alloc Point;
p.x = 10;
p.y = 20;
```

### Field Access

```c
p: own Point = alloc Point;
p.x = 10;
p.y = 20;

print("Point:", p.x, p.y);

free p;
```

**Note:** The dot operator (`.`) will automatically dereference `own` pointers. No `->` operator needed.

## Owned Fields (Planned)

Structs will be able to contain owned fields:

```c
Player: struct {
    name: own string;
    health: int;
    inventory: own [10] Item;
}
```

### Automatic Cascading Free

When you free a struct with owned fields, all owned fields are automatically freed:

```c
def main(): int {
    p: own Player = alloc Player;
    p.name = alloc "Hero";
    p.health = 100;
    
    free p;  // Automatically frees p.name and p.inventory
    return 0;
}
```

**Generated C code:**
```c
// Free owned fields first
free(p->name);
for (int i = 0; i < 10; i++) {
    free(p->inventory[i]);
}
free(p->inventory);

// Then free the struct itself
free(p);
```

## Nested Structs (Planned)

Structs can contain other structs:

```c
Rectangle: struct {
    top_left: Point;
    bottom_right: Point;
}

def main(): int {
    rect: Rectangle = Rectangle {
        top_left: Point { x: 0, y: 0 },
        bottom_right: Point { x: 100, y: 50 }
    };
    
    print("Width:", rect.bottom_right.x - rect.top_left.x);
    return 0;
}
```

## Passing Structs (Planned)

### By Value (Stack)

```c
def print_point(p: Point): void {
    print("Point:", p.x, p.y);
}

def main(): int {
    point: Point = Point { x: 5, y: 10 };
    print_point(point);  // Passed by value
    return 0;
}
```

### By Reference (Borrow)

```c
def move_point(p: ref Point, dx: int, dy: int): void {
    p.x = p.x + dx;
    p.y = p.y + dy;
}

def main(): int {
    point: Point = Point { x: 0, y: 0 };
    move_point(point, 10, 20);
    print("New position:", point.x, point.y);
    return 0;
}
```

### By Ownership Transfer

```c
def consume_player(p: own Player): void {
    print("Player:", p.name);
    free p;  // Function owns and frees
}

def main(): int {
    player: own Player = alloc Player;
    player.name = alloc "Hero";
    
    consume_player(player);  // Ownership transferred
    // player is now invalid
    return 0;
}
```

## Enums with Struct Variants (Future)

After structs, enums will support struct-like variants:

```c
enum Shape {
    Circle { radius: int },      // Inline struct
    Rectangle(Point, Point),     // Tuple of structs
    Empty                        // No data
}
```

### Pattern Matching on Enums

```c
def area(shape: Shape): int {
    match shape {
        Circle(r): {
            return 3 * r * r;
        }
        Rectangle(p1, p2): {
            width: int = p2.x - p1.x;
            height: int = p2.y - p1.y;
            return width * height;
        }
        Empty: {
            return 0;
        }
    };
}
```

### Type Inference

The compiler infers the enum variant:

```c
s: Shape = Circle { radius: 5 };

match s {
    Circle(r): {
        print(r);  // Compiler knows this is Shape.Circle
    }
    Rectangle(p1, p2): {
        print(p1.x);  // Compiler knows this is Shape.Rectangle
    }
    Empty: {
        print("empty");  // Compiler knows this is Shape.Empty
    }
};
```

## Methods (Fake OOP)

Structs will support methods using a "this" parameter:

```c
Point: struct {
    x: int;
    y: int;
}

def distance(this: Point): int {
    return (this.x * this.x) + (this.y * this.y);
}

def main(): int {
    p: Point = Point { x: 3, y: 4 };
    d: int = distance(p);
    print("Distance:", d);
    return 0;
}
```

**Potential syntax sugar (under consideration):**
```c
d: int = p.distance();  // Method call syntax
```

This compiles to:
```c
d: int = distance(p);  // Regular function call
```

## Ownership and Structs

### Stack Structs

```c
// Stack allocation - no free needed
p: Point = Point { x: 10, y: 20 };
// Automatically cleaned up when out of scope
```

### Heap Structs

```c
// Heap allocation - must free
p: own Point = alloc Point;
p.x = 10;
free p;  // Required
```

### Const Structs

```c
const origin: Point = Point { x: 0, y: 0 };
origin.x = 10;  // Error: cannot modify const struct
```

### Struct Fields Can Be Const

```c
Player: struct {
    const max_health: int;  // Cannot be modified after initialization
    health: int;            // Can be modified
}

p: Player = Player { max_health: 100, health: 100 };
p.health = 50;      // OK
p.max_health = 200; // Error: max_health is const
```

## Implementation Status

### ✅ Completed (Prerequisites)

- Ownership system
- Type system
- Memory management
- Pattern matching
- References

### 🚧 In Progress

- Struct parsing
- Struct field access
- Struct initialization

### ⬜ Planned

- Nested structs
- Owned struct fields
- Cascading free for structs
- Methods syntax
- Struct pattern matching

## Design Considerations

### Auto-Dereferencing

Lync will use `.` for both stack and heap structs:

```c
// Stack
p: Point = Point { x: 10, y: 20 };
print(p.x);  // Direct access

// Heap
p: own Point = alloc Point;
p.x = 10;    // Auto-dereference (no -> needed)
```

This is different from C, which uses `->` for pointers.

### Field Validation

The compiler will validate field access:

```c
Point: struct {
    x: int;
    y: int;
}

p: Point = Point { x: 10, y: 20 };
print(p.z);  // Error: 'Point' has no field 'z'
```

### "Did You Mean" Suggestions

```c
print(p.xx);  // Error: 'Point' has no field 'xx'
              // Note: did you mean 'x'?
```

### Memory Layout

Structs will use C-style memory layout for compatibility:

```c
Point: struct {
    x: int;  // Offset 0
    y: int;  // Offset 4 (on 32-bit) or 8 (on 64-bit)
}
```

## Examples

### Coordinate System

```c
Point: struct {
    x: int;
    y: int;
}

def distance_from_origin(p: Point): int {
    return (p.x * p.x) + (p.y * p.y);
}

def main(): int {
    p: Point = Point { x: 3, y: 4 };
    dist: int = distance_from_origin(p);
    print("Distance:", dist);  // 25
    return 0;
}
```

### Player with Inventory

```c
Player: struct {
    name: own string;
    health: int;
    score: int;
}

def create_player(name: string): own Player {
    p: own Player = alloc Player;
    p.name = alloc name;
    p.health = 100;
    p.score = 0;
    return p;
}

def main(): int {
    player: own Player = create_player("Hero");
    print("Player:", player.name);
    print("Health:", player.health);
    
    free player;  // Automatically frees player.name
    return 0;
}
```

### Linked List Node

```c
Node: struct {
    value: int;
    next: own? Node;
}

def create_node(val: int): own Node {
    node: own Node = alloc Node;
    node.value = val;
    node.next = null;
    return node;
}

def main(): int {
    head: own Node = create_node(1);
    head.next = create_node(2);
    
    // Traverse
    current: ref? Node = head;
    match current {
        some(node): {
            print(node.value);
            current = node.next;
        }
        null: {
            // End of list
        }
    };
    
    free head;  // Cascading free for entire list
    return 0;
}
```

## Timeline

**Target Release:** v0.4.0

**Estimated:** Q2 2026

**Development Phases:**
1. Basic struct syntax (parsing)
2. Field access and initialization
3. Owned fields support
4. Cascading free implementation
5. Methods support
6. Enum integration

## Feedback Welcome

Struct design is still being finalized. If you have suggestions or use cases, please share them on [[GitHub Issues](https://github.com/TheHeliPilot/lync/issues)](https://github.com/TheHeliPilot/lync/issues).

## Related Pages

- [[Roadmap]] - Full feature roadmap
- [[Ownership System]] - How ownership will work with structs
- [[Types and Variables]] - Type system foundation
- [[Memory Management]] - Memory patterns for structs
- [[Pattern Matching]] - Future struct pattern matching