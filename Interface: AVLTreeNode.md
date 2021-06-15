# Interface: AVLTreeNode<T\>

An AVLTree node interface ([source](https://en.wikipedia.org/wiki/AVL_tree)).

In an AVL tree, the heights of the two child subtrees of any node differ by at most one.
If at any time they differ by more than one, rebalancing is done to restore this property.

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode)<T\>

  ↳ **AVLTreeNode**

## Properties

### balanceFactor

• **balanceFactor**: `number`

The delta rank of the node.

#### Defined in

[src/tree/avlTreeNode.ts:13](https://github.com/havelessbemore/dastal/blob/e94627b/src/tree/avlTreeNode.ts#L13)

___

### left

• `Optional` **left**: [AVLTreeNode](../wiki/Interface:%20AVLTreeNode)<T\>

A link to the node's left child.

#### Inherited from

[BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode).[left](../wiki/Interface:%20BinaryTreeNode#left)

#### Defined in

[src/tree/binaryTreeNode.ts:10](https://github.com/havelessbemore/dastal/blob/e94627b/src/tree/binaryTreeNode.ts#L10)

___

### right

• `Optional` **right**: [AVLTreeNode](../wiki/Interface:%20AVLTreeNode)<T\>

A link to the node's right child.

#### Inherited from

[BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode).[right](../wiki/Interface:%20BinaryTreeNode#right)

#### Defined in

[src/tree/binaryTreeNode.ts:14](https://github.com/havelessbemore/dastal/blob/e94627b/src/tree/binaryTreeNode.ts#L14)

___

### value

• **value**: `T`

The value of the node

#### Inherited from

[BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode).[value](../wiki/Interface:%20BinaryTreeNode#value)

#### Defined in

[src/tree/binaryTreeNode.ts:18](https://github.com/havelessbemore/dastal/blob/e94627b/src/tree/binaryTreeNode.ts#L18)
