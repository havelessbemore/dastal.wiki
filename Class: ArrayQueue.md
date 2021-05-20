# Class: ArrayQueue<T\>

An implementation of the [Queue](../wiki/Interface:%20Queue) interface using an array

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Queue*](../wiki/Interface:%20Queue)<T\>

## Constructors

### constructor

\+ **new ArrayQueue**<T\>(`elements?`: *Iterable*<T\>): [*ArrayQueue*](../wiki/Class:%20ArrayQueue)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `elements?` | *Iterable*<T\> |

**Returns:** [*ArrayQueue*](../wiki/Class:%20ArrayQueue)<T\>

Defined in: [src/queue/arrayQueue.ts:10](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L10)

## Accessors

### size

• get **size**(): *number*

The number of elements in this queue

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

Defined in: [src/queue/arrayQueue.ts:48](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L48)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Receive an iterator through the queue.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the queue

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/arrayQueue.ts:58](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L58)

___

### clear

▸ **clear**(): *void*

Removes all elements from this queue

**Returns:** *void*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/arrayQueue.ts:18](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L18)

___

### dequeue

▸ **dequeue**(): *undefined* \| T

Retrieves and removes the head of this queue

**Returns:** *undefined* \| T

The element at the head of the queue or `undefined` if this queue is empty.

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/arrayQueue.ts:26](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L26)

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

Defined in: [src/queue/arrayQueue.ts:34](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L34)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the head of this queue

**Returns:** *undefined* \| T

The value at the head of the queue or `undefined` if this queue is empty.

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [src/queue/arrayQueue.ts:42](https://github.com/havelessbemore/dastal/blob/0f470df/src/queue/arrayQueue.ts#L42)
