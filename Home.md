# dastal - v2.0.1

## Classes

- [AATree](../wiki/Class:%20AATree)
- [AVLTree](../wiki/Class:%20AVLTree)
- [ArrayList](../wiki/Class:%20ArrayList)
- [ArrayQueue](../wiki/Class:%20ArrayQueue)
- [ArrayStack](../wiki/Class:%20ArrayStack)
- [BinaryHeap](../wiki/Class:%20BinaryHeap)
- [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)
- [LinkedList](../wiki/Class:%20LinkedList)
- [LinkedQueue](../wiki/Class:%20LinkedQueue)
- [LinkedStack](../wiki/Class:%20LinkedStack)
- [SkewHeap](../wiki/Class:%20SkewHeap)

## Interfaces

- [AATreeNode](../wiki/Interface:%20AATreeNode)
- [AVLTreeNode](../wiki/Interface:%20AVLTreeNode)
- [BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode)
- [DoublyLinkedNode](../wiki/Interface:%20DoublyLinkedNode)
- [Heap](../wiki/Interface:%20Heap)
- [LinkedNode](../wiki/Interface:%20LinkedNode)
- [List](../wiki/Interface:%20List)
- [Queue](../wiki/Interface:%20Queue)
- [Sortable](../wiki/Interface:%20Sortable)
- [Sorted](../wiki/Interface:%20Sorted)
- [SortedTree](../wiki/Interface:%20SortedTree)
- [Stack](../wiki/Interface:%20Stack)
- [Tree](../wiki/Interface:%20Tree)

## Type aliases

### CompareFn

Ƭ **CompareFn**<T\>: (`a`: T, `b`: T) => *number*

A function used to determine the order of a set of elements.

**`param`** The first element

**`param`** The second element

**`returns`**
- A negative value if a < b
- Zero if a == b
- A positive value if a > b

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`a`: T, `b`: T): *number*

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | T |
| `b` | T |

**Returns:** *number*

Defined in: [src/index.ts:21](https://github.com/havelessbemore/dastal/blob/8c69c82/src/index.ts#L21)
