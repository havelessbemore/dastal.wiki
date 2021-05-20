# Interface: DoublyLinkedNode<T\>

A doubly-linked node version of the [LinkedNode](../wiki/Interface:%20LinkedNode) interface.

Each node links to its neighbors on the left (prev) and right (next) of it.

## Type parameters

| Name |
| :------ |
| `T` |

## Properties

### next

• `Optional` **next**: [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>

A link to the node's next (right) neighbor

Defined in: [src/list/doublyLinkedList.ts:13](https://github.com/havelessbemore/dastal/blob/0f470df/src/list/doublyLinkedList.ts#L13)

___

### prev

• `Optional` **prev**: [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>

A link to the node's previous (left) neighbor

Defined in: [src/list/doublyLinkedList.ts:17](https://github.com/havelessbemore/dastal/blob/0f470df/src/list/doublyLinkedList.ts#L17)

___

### value

• **value**: T

The value of the node

Defined in: [src/list/doublyLinkedList.ts:21](https://github.com/havelessbemore/dastal/blob/0f470df/src/list/doublyLinkedList.ts#L21)
