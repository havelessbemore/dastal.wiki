# dastal - v4.1.1

## Namespaces

- [ArrayUtils](../wiki/Module:%20ArrayUtils)
- [IteratorUtils](../wiki/Module:%20IteratorUtils)
- [NumberUtils](../wiki/Module:%20NumberUtils)
- [StringUtils](../wiki/Module:%20StringUtils)
- [u32](../wiki/Module:%20u32)

## Classes

- [AATree](../wiki/Class:%20AATree)
- [AVLTree](../wiki/Class:%20AVLTree)
- [ArrayList](../wiki/Class:%20ArrayList)
- [ArrayQueue](../wiki/Class:%20ArrayQueue)
- [ArrayStack](../wiki/Class:%20ArrayStack)
- [BinaryHeap](../wiki/Class:%20BinaryHeap)
- [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)
- [InOrderSegmentTree](../wiki/Class:%20InOrderSegmentTree)
- [LevelOrderSegmentTree](../wiki/Class:%20LevelOrderSegmentTree)
- [LinkedList](../wiki/Class:%20LinkedList)
- [LinkedQueue](../wiki/Class:%20LinkedQueue)
- [LinkedStack](../wiki/Class:%20LinkedStack)
- [SkewHeap](../wiki/Class:%20SkewHeap)

## Interfaces

- [AATreeNode](../wiki/Interface:%20AATreeNode)
- [AVLTreeNode](../wiki/Interface:%20AVLTreeNode)
- [BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode)
- [Collection](../wiki/Interface:%20Collection)
- [DoublyLinkedNode](../wiki/Interface:%20DoublyLinkedNode)
- [Heap](../wiki/Interface:%20Heap)
- [LinkedNode](../wiki/Interface:%20LinkedNode)
- [List](../wiki/Interface:%20List)
- [Queue](../wiki/Interface:%20Queue)
- [SegmentTree](../wiki/Interface:%20SegmentTree)
- [Sortable](../wiki/Interface:%20Sortable)
- [Sorted](../wiki/Interface:%20Sorted)
- [SortedTree](../wiki/Interface:%20SortedTree)
- [Stack](../wiki/Interface:%20Stack)
- [Tree](../wiki/Interface:%20Tree)

## Type aliases

### CombineFn

Ƭ **CombineFn**<T, K\>: (`a`: `T`, `b`: `T`) => `K`

A function that combines two elements into another.
The output may or may not be of the same type as
the inputs, depending on the use case.

**`param`** The first element

**`param`** The second element

**`returns`** The combination of the given elements

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `K` | `K` = `T` |

#### Type declaration

▸ (`a`, `b`): `K`

##### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `T` |
| `b` | `T` |

##### Returns

`K`

#### Defined in

[src/index.ts:21](https://github.com/havelessbemore/dastal/blob/351eddf/src/index.ts#L21)

___

### CompareFn

Ƭ **CompareFn**<T\>: (`a`: `T`, `b`: `T`) => `number`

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

▸ (`a`, `b`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `T` |
| `b` | `T` |

##### Returns

`number`

#### Defined in

[src/index.ts:33](https://github.com/havelessbemore/dastal/blob/351eddf/src/index.ts#L33)

## Functions

### isCollection

▸ **isCollection**(`obj`): obj is Collection<unknown\>

Check if a value is a [Collection](../wiki/Interface:%20Collection).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The value to check. |

#### Returns

obj is Collection<unknown\>

- `true` if obj is a Collection, `false` otherwise.

#### Defined in

[src/collection/index.ts:15](https://github.com/havelessbemore/dastal/blob/351eddf/src/collection/index.ts#L15)
