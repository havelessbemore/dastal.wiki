# Class: PriorityQueue<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Queue*](../wiki/Interface:%20Queue)<T\>
* *Sorted*<T\>

## Constructors

### constructor

\+ **new PriorityQueue**<T\>(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*PriorityQueue*](../wiki/Class:%20PriorityQueue)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*PriorityQueue*](../wiki/Class:%20PriorityQueue)<T\>

Defined in: [structures/queue/priorityQueue.ts:5](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L5)

## Properties

### heap

• `Protected` **heap**: [*Heap*](../wiki/Interface:%20Heap)<T\>

## Accessors

### size

• get **size**(): *number*

The number of elements in this queue

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

Defined in: [structures/queue/priorityQueue.ts:29](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L29)

## Methods

### clear

▸ **clear**(): *void*

Removes all elements from this queue

**Returns:** *void*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/priorityQueue.ts:8](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L8)

___

### comparator

▸ **comparator**(): *Comparator*<T\>

**Returns:** *Comparator*<T\>

Implementation of: Sorted.comparator

Defined in: [structures/queue/priorityQueue.ts:12](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L12)

___

### dequeue

▸ **dequeue**(): *undefined* \| T

Retrieves and removes the head of this queue

**Returns:** *undefined* \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/priorityQueue.ts:21](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L21)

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

Defined in: [structures/queue/priorityQueue.ts:16](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L16)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the head of this queue

**Returns:** *undefined* \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/priorityQueue.ts:25](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L25)

___

### toArray

▸ **toArray**(): T[]

Convert the queue into an array

**Returns:** T[]

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/priorityQueue.ts:33](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/priorityQueue.ts#L33)
