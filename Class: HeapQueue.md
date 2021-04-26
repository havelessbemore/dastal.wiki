# Class: HeapQueue<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Queue*](../wiki/Interface:%20Queue)<T\>
* [*Sorted*](../wiki/Interface:%20Sorted)<T\>

## Constructors

### constructor

\+ **new HeapQueue**<T\>(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*HeapQueue*](../wiki/Class:%20HeapQueue)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*HeapQueue*](../wiki/Class:%20HeapQueue)<T\>

Defined in: [structures/queue/heapQueue.ts:6](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L6)

## Properties

### heap

• `Protected` **heap**: [*Heap*](../wiki/Interface:%20Heap)<T\>

## Accessors

### size

• get **size**(): *number*

The number of elements in this queue

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

Defined in: [structures/queue/heapQueue.ts:30](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L30)

## Methods

### clear

▸ **clear**(): *void*

Removes all elements from this queue

**Returns:** *void*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/heapQueue.ts:9](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L9)

___

### comparator

▸ **comparator**(): [*Comparator*](../wiki/Interface:%20Comparator)<T\>

**Returns:** [*Comparator*](../wiki/Interface:%20Comparator)<T\>

Implementation of: [Sorted](../wiki/Interface:%20Sorted)

Defined in: [structures/queue/heapQueue.ts:13](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L13)

___

### dequeue

▸ **dequeue**(): *undefined* \| T

Retrieves and removes the head of this queue

**Returns:** *undefined* \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/heapQueue.ts:22](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L22)

___

### enqueue

▸ **enqueue**(`value`: T): *boolean*

Inserts the specified value into this queue

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *boolean*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/heapQueue.ts:17](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L17)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the head of this queue

**Returns:** *undefined* \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/heapQueue.ts:26](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L26)

___

### toArray

▸ **toArray**(): T[]

Convert the queue into an array

**Returns:** T[]

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/heapQueue.ts:34](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/queue/heapQueue.ts#L34)
