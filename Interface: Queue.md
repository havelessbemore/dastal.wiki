# Interface: Queue<T\>

An ordered collection of elements in FIFO (first-in-first-out) order
([source](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))).

Typically FIFO refers to the insertion order of elements. However, it
can refer to other types of ordering. For example, priority queues order elements
over the elements natural ordering (e.g. 2 before 4) or according to a given comparator.
LIFO queues (e.g. stacks) order elements in last-in-first-out order.

Regardless, a call to dequeue() should return the first element relative to its order.
Every implementation should specify its ordering properties. Otherwise, insertion order should be used.

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [Collection](../wiki/Interface:%20Collection)<T\>

  ↳ **Queue**

## Implemented by

- [ArrayQueue](../wiki/Class:%20ArrayQueue)
- [LinkedQueue](../wiki/Class:%20LinkedQueue)

## Properties

### size

• `Readonly` **size**: `number`

The number of elements in the collection.

#### Inherited from

[Collection](../wiki/Interface:%20Collection).[size](../wiki/Interface:%20Collection#size)

#### Defined in

[src/collection/collection.ts:5](https://github.com/havelessbemore/dastal/blob/d5a812e/src/collection/collection.ts#L5)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

#### Returns

`Iterator`<T, any, undefined\>

#### Inherited from

[Collection](../wiki/Interface:%20Collection).[[Symbol.iterator]](../wiki/Interface:%20Collection#%5Bsymbol.iterator%5D)

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:51

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Defined in

[src/queue/queue.ts:19](https://github.com/havelessbemore/dastal/blob/d5a812e/src/queue/queue.ts#L19)

___

### dequeue

▸ **dequeue**(): `undefined` \| `T`

Retrieves and removes the head of this queue

#### Returns

`undefined` \| `T`

The value at the head of the queue or `undefined` if this queue is empty.

#### Defined in

[src/queue/queue.ts:25](https://github.com/havelessbemore/dastal/blob/d5a812e/src/queue/queue.ts#L25)

___

### enqueue

▸ **enqueue**(`element`): `number`

Inserts the specified value into this queue

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | `T` | The element to be inserted |

#### Returns

`number`

The new size of the queue

#### Defined in

[src/queue/queue.ts:33](https://github.com/havelessbemore/dastal/blob/d5a812e/src/queue/queue.ts#L33)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the head of this queue

#### Returns

`undefined` \| `T`

The value at the head of the queue or `undefined` if this queue is empty.

#### Defined in

[src/queue/queue.ts:39](https://github.com/havelessbemore/dastal/blob/d5a812e/src/queue/queue.ts#L39)
