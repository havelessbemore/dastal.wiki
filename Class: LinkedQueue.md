# Class: LinkedQueue<T\>

A linked list implementation of the [Queue](../wiki/Interface:%20Queue) interface

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [Queue](../wiki/Interface:%20Queue)<T\>

## Constructors

### constructor

• **new LinkedQueue**<T\>(`elements?`)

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

[src/queue/linkedQueue.ts:11](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L11)

## Properties

### list

• `Protected` **list**: [List](../wiki/Interface:%20List)<T\>

The list containing every element.

#### Defined in

[src/queue/linkedQueue.ts:11](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L11)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[size](../wiki/Interface:%20Queue#size)

#### Defined in

[src/queue/linkedQueue.ts:37](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L37)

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

[src/queue/linkedQueue.ts:47](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L47)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[clear](../wiki/Interface:%20Queue#clear)

#### Defined in

[src/queue/linkedQueue.ts:21](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L21)

___

### dequeue

▸ **dequeue**(): `undefined` \| `T`

Retrieves and removes the head of this queue

#### Returns

`undefined` \| `T`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[dequeue](../wiki/Interface:%20Queue#dequeue)

#### Defined in

[src/queue/linkedQueue.ts:25](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L25)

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

[src/queue/linkedQueue.ts:29](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L29)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the head of this queue

#### Returns

`undefined` \| `T`

#### Implementation of

[Queue](../wiki/Interface:%20Queue).[peek](../wiki/Interface:%20Queue#peek)

#### Defined in

[src/queue/linkedQueue.ts:33](https://github.com/havelessbemore/dastal/blob/2fe24da/src/queue/linkedQueue.ts#L33)
