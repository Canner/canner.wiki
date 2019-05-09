## Canner Compiler

Canner Compiler compiles the data schema to a component tree that contains the Layout UI.

There are two parts of Canner Compiler: `Parser` and `Traverser`.

## Parser

Parser initializes the component tree from the data schema.

**interface**
```js
type Node = {
  nodeType: string,
  name?: string,
  [string]: any
}

type ParentNode = Node & {
  children: Array<Node>
}

type Tree = {
  [key: string]: ParentNode
}
```

## Traverser

Traverser transforms the tree generated from Parser with the given `visistors`.

The operation is same as the [Traveral of bable plugin](https://github.com/jamiebuilds/babel-handbook/blob/master/translations/en/plugin-handbook.md#traversal)

### Visitor
**interface**
```js
type Route = '';
type Path = {
  node: Node,
  parent: ParentNode,
  tree: Tree,
  route: Route
};
type Visitor = {
  [nodeType: $PropertyType<Node, 'node'>]: {
    enter?: (path: Path) => void;
    exit?: (path: Path) => void;
  }
}
```