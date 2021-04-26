# Class: LinkedQueue<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Queue*](../wiki/Interface:%20Queue)<T\>

## Constructors

### constructor

\+ **new LinkedQueue**<T\>(): [*LinkedQueue*](../wiki/Class:%20LinkedQueue)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

**Returns:** [*LinkedQueue*](../wiki/Class:%20LinkedQueue)<T\>

Defined in: [structures/queue/linkedQueue.ts:10](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L10)

## Properties

### length

• `Protected` **length**: *number*

Defined in: [structures/queue/linkedQueue.ts:9](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L9)

___

### tail

• `Protected` `Optional` **tail**: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Defined in: [structures/queue/linkedQueue.ts:10](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L10)

## Accessors

### size

• get **size**(): *number*

The number of elements in this queue

**Returns:** *number*

Implementation of: [Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

Defined in: [structures/queue/linkedQueue.ts:54](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L54)

## Methods

### clear

▸ **clear**(): *void*

Removes all elements from this queue

**Returns:** *void*

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/linkedQueue.ts:16](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L16)

___

### dequeue

▸ **dequeue**(): ``null`` \| T

Retrieves and removes the head of this queue

**Returns:** ``null`` \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/linkedQueue.ts:21](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L21)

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

Defined in: [structures/queue/linkedQueue.ts:35](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L35)

___

### peek

▸ **peek**(): ``null`` \| T

Retrieves, but does not remove, the head of this queue

**Returns:** ``null`` \| T

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/linkedQueue.ts:50](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L50)

___

### toArray

▸ **toArray**(): T[]

Convert the queue into an array

**Returns:** T[]

Implementation of: [Queue](../wiki/Interface:%20Queue)

Defined in: [structures/queue/linkedQueue.ts:58](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/queue/linkedQueue.ts#L58)
