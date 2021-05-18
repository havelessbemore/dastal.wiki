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

Defined in: [src/list/doublyLinkedList.ts:12](https://github.com/havelessbemore/dastal/blob/f1eca00/src/list/doublyLinkedList.ts#L12)

___

### prev

• `Optional` **prev**: [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>

A link to the node's previous (left) neighbor

Defined in: [src/list/doublyLinkedList.ts:16](https://github.com/havelessbemore/dastal/blob/f1eca00/src/list/doublyLinkedList.ts#L16)

___

### value

• **value**: T

The value of the node

Defined in: [src/list/doublyLinkedList.ts:20](https://github.com/havelessbemore/dastal/blob/f1eca00/src/list/doublyLinkedList.ts#L20)
