# Class: ArrayQueue<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Queue*](../wiki/Interface:%20Queue)<T\>

## Constructors

### constructor

\+ **new ArrayQueue**<T\>(`array?`: T[]): [*ArrayQueue*](../wiki/Class:%20ArrayQueue)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Default value |
| :------ | :------ | :------ |
| `array` | T[] | [] |

**Returns:** [*ArrayQueue*](../wiki/Class:%20ArrayQueue)<T\>

Defined in: [structures/queue/arrayQueue.ts:3](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L3)

## Properties

### array

• `Protected` **array**: T[]= []

## Accessors

### size

• get **size**(): *number*

The number of elements in this queue

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

Defined in: [structures/queue/arrayQueue.ts:23](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L23)

## Methods

### clear

▸ **clear**(): *void*

Removes all elements from this queue

**Returns:** *void*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/arrayQueue.ts:6](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L6)

___

### dequeue

▸ **dequeue**(): *undefined* \| T

Retrieves and removes the head of this queue

**Returns:** *undefined* \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/arrayQueue.ts:15](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L15)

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

Defined in: [structures/queue/arrayQueue.ts:10](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L10)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the head of this queue

**Returns:** *undefined* \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/arrayQueue.ts:19](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L19)

___

### toArray

▸ **toArray**(): T[]

Convert the queue into an array

**Returns:** T[]

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/arrayQueue.ts:27](https://github.com/havelessbemore/dastal/blob/563c214/src/structures/queue/arrayQueue.ts#L27)
