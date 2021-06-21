# Interface: AATreeNode<T\>

An AATree node interface.

In addition to being a binary tree node,
each node requires a balancing mechanism in the form of a numeric 'level'
that has the following properties ([source](https://en.wikipedia.org/wiki/AA_tree)):
1. The level of every leaf node is one.
1. The level of every left child is exactly one less than that of its parent.
1. The level of every right child is equal to or one less than that of its parent.
1. The level of every right grandchild is strictly less than that of its grandparent.
1. Every node of level greater than one has two children.

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode)<T\>

  ↳ **AATreeNode**

## Properties

### left

• `Optional` **left**: [AATreeNode](../wiki/Interface:%20AATreeNode)<T\>

A link to the node's left child.

#### Inherited from

[BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode).[left](../wiki/Interface:%20BinaryTreeNode#left)

#### Defined in

[src/tree/binaryTreeNode.ts:10](https://github.com/havelessbemore/dastal/blob/5081892/src/tree/binaryTreeNode.ts#L10)

___

### level

• **level**: `number`

The level of the node.

#### Defined in

[src/tree/aaTreeNode.ts:19](https://github.com/havelessbemore/dastal/blob/5081892/src/tree/aaTreeNode.ts#L19)

___

### right

• `Optional` **right**: [AATreeNode](../wiki/Interface:%20AATreeNode)<T\>

A link to the node's right child.

#### Inherited from

[BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode).[right](../wiki/Interface:%20BinaryTreeNode#right)

#### Defined in

[src/tree/binaryTreeNode.ts:14](https://github.com/havelessbemore/dastal/blob/5081892/src/tree/binaryTreeNode.ts#L14)

___

### value

• **value**: `T`

The value of the node

#### Inherited from

[BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode).[value](../wiki/Interface:%20BinaryTreeNode#value)

#### Defined in

[src/tree/binaryTreeNode.ts:18](https://github.com/havelessbemore/dastal/blob/5081892/src/tree/binaryTreeNode.ts#L18)
