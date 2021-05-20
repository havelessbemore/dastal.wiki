# Class: LinkedQueue<T\>

A linked list implementation of the [Queue](../wiki/Interface:%20Queue) interface

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Queue*](../wiki/Interface:%20Queue)<T\>

## Constructors

### constructor

\+ **new LinkedQueue**<T\>(`elements?`: *Iterable*<T\>): [*LinkedQueue*](../wiki/Class:%20LinkedQueue)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `elements?` | *Iterable*<T\> |

**Returns:** [*LinkedQueue*](../wiki/Class:%20LinkedQueue)<T\>

Defined in: [src/queue/linkedQueue.ts:11](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L11)

## Accessors

### size

• get **size**(): *number*

The number of elements in this queue

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

Defined in: [src/queue/linkedQueue.ts:49](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L49)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Receive an iterator through the queue.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the queue

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/linkedQueue.ts:59](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L59)

___

### clear

▸ **clear**(): *void*

Removes all elements from this queue

**Returns:** *void*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/linkedQueue.ts:19](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L19)

___

### dequeue

▸ **dequeue**(): *undefined* \| T

Retrieves and removes the head of this queue

**Returns:** *undefined* \| T

The element at the head of the queue or `undefined` if this queue is empty.

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/linkedQueue.ts:27](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L27)

___

### enqueue

▸ **enqueue**(`element`: T): *number*

Inserts the specified element into this queue

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | T | The element to be inserted |

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/linkedQueue.ts:35](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L35)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the head of this queue

**Returns:** *undefined* \| T

The element at the head of the queue or `undefined` if this queue is empty.

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/linkedQueue.ts:43](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/linkedQueue.ts#L43)
