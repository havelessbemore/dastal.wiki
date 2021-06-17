# Class: ArrayQueue<T\>

An implementation of the [Queue](../wiki/Interface:%20Queue) interface using an array

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [Queue](../wiki/Interface:%20Queue)<T\>

## Constructors

### constructor

• **new ArrayQueue**<T\>(`elements?`)

Instantiate the queue.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the queue with. |

#### Defined in

[src/queue/arrayQueue.ts:10](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L10)

## Properties

### array

• `Protected` **array**: `T`[]

The array containing every element.

#### Defined in

[src/queue/arrayQueue.ts:10](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L10)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

#### Defined in

[src/queue/arrayQueue.ts:36](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L36)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Receive an iterator through the queue.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterator`<T, any, undefined\>

An iterator through the queue

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[[Symbol.iterator]](../wiki/Interface:%20Queue#%5Bsymbol.iterator%5D)

#### Defined in

[src/queue/arrayQueue.ts:46](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L46)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[clear](../wiki/Interface:%20Queue#clear)

#### Defined in

[src/queue/arrayQueue.ts:20](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L20)

___

### dequeue

▸ **dequeue**(): `undefined` \| `T`

Retrieves and removes the head of this queue

#### Returns

`undefined` \| `T`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[dequeue](../wiki/Interface:%20Queue#dequeue)

#### Defined in

[src/queue/arrayQueue.ts:24](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L24)

___

### enqueue

▸ **enqueue**(`element`): `number`

Inserts the specified value into this queue

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`number`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[enqueue](../wiki/Interface:%20Queue#enqueue)

#### Defined in

[src/queue/arrayQueue.ts:28](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L28)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the head of this queue

#### Returns

`undefined` \| `T`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[peek](../wiki/Interface:%20Queue#peek)

#### Defined in

[src/queue/arrayQueue.ts:32](https://github.com/havelessbemore/dastal/blob/351eddf/src/queue/arrayQueue.ts#L32)
