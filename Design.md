A set of nodes. There are a named set of edge types, and that set defines the allowable properties of each node (other than description and ID). Each property on a node is a single number. 

There is a single implied root node (ID ‘’) that has a base value (or 0) for each type value. 

Each node enumerates the edges it takes from parent nodes. This set of references must form a DAG. For every non-root node, the values are fully computed based on the edge values. Edges on each node have a type, a value definition, optionally a node ID reference (if omitted it defaults to ‘’, the root node) and optionally a set of named number constants (specific for that edge type). 

Each instance of an edge must define a type. It will then copy over that edge type’s default instantiation and apply any overrides (eg constants, node ref). The value definition is fixed for each edge type and may not be overridden. 

Every node that doesn’t have at least one edge of one of the types to any other nodes will have an implied pass through valued edge to the root node for that type. 

To compute the value for each named edge type, the value definition for that edge type is calculated.

A value definition defines a way to calculate an array of numbers. At the end the first item is extracted. (In the future an edge type can define a non default final reduction type). The definition runs once for each edge type. When a value selects an array of numbers for that edge type, the array is ordered based on the order of the edge definition on that node. 

A value definition is either:

- A single literal number, which is equivalent to an array of numbers with precisely one item. 
- An array of numbers with 1 or more items, which evaluates to precisely those numbers. 
- A value reference that selects a value from another context. Those are: 
  - context of node, which selects this type’s final value from the indicated parent node, where multiple edges to different nodes each supply one number in the array. 
  - Context of edge, which selects a constant property on this edge of the given name, with each number in the array representing one edge of that type. 
  - Context of other, which selects the final value of that other named type for this node that is being calculated. It can only use properties it predeclared as possibly relying on which helps detect illegal cycles at load time. 
- a value reference which is a string and directly and invisibly copies that named value definition out of a shared map defined at the top level
- A named function (described by type). (True is a non-zero value, false is precisely 0). The functions are one of: 
  - reduce : which takes all of the input numbers and combines them according to the reduction type: min, max, first, last, mean, sum, multiply, and, or
  - Multiply, which takes a left and right. It returns an array the same length as the left argument, where each item is that number multiplied by the number at the same index in right (where the index wraps around if it overflows, meaning the base case of single number in right works like a constant multiply)
  - Add, which works like multiply (maybe just a subtype)
  - or, which takes children (2 or more value defintions) and produces an array of numbers as long as the longest input where each number is non-zero (true) if any of the children values had a non-zero number at that index.
  - and, which is like 'or' but does an and operation

The value definition for an edge types defaults to being a value reference of type node, effectively just passing through its previous value from the previous node. 

There are various edge types that are built in and are used by the renderer. They start out with the prefix ‘core:’ to avoid overlapping with user-land numbers. These include `core:radius`, `core:r`, `core:g`, `core:b`, `core:a` which select the color components, `core:hide` which selects if the edge should be hidden if a non-zero value. These default to pass through value definitions

The format of the toplevel JSON is like:
```
{
  types: {
    'engineering': {
      value: {
        a : '+',
        left: { parent: true},
        right: { constant: 'weight'}
      },
      //Edges of this type that don't explicitly define a weight will get this default.
      weight: 1.0  
    }
  },
  //Root is the starter values for each edge type for the special root node, ref of ''.
  root: {
    //One for each key in types, where omitted keys default to 0.
    'engineering' : 1.0,
  }
  nodes: {
    'a': {
      description: 'Node a',
      //Not having any values implies that it has implicit edges, one of each, to root node.
      values: []
    },
    'b': {
      description: 'A description for node a',
      values: [
        {
          type: 'engineering',
          ref: 'a',
          weight: 1.0,
        }
      ]
    }
  },
  overrides: {
    'a': {
      'engineering': 5.0,
    }
  }
}
```

There is also a notion of overrides, which sets a given node's final computed value for a given edge type to a specific value. These can be applied after the data is loaded, which means that the nodes have to maintain a dirty flag, a setDirty(), and when they have an override set on them in a way that raises a previously lowered dirty flag high, call all of their descednants setDirty(), too, letting them all know they have to recalculate.
