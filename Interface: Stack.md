# Interface: Stack<T\>

An ordered collection of elements in LIFO (last-in-first-out) order.

Typically LIFO refers to the insertion order of elements. However, it
can refer to other types of ordering via a different implementation or a given comparator.
FIFO stacks (e.g. queues) order elements in first-in-first-out order.

Regardless, a call to pop() should return the last element relative to its order.
Every implementation should specify its ordering properties. Otherwise, insertion order should be used.

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [Collection](../wiki/Interface:%20Collection)<T\>

  ↳ **Stack**

## Implemented by

- [ArrayStack](../wiki/Class:%20ArrayStack)
- [LinkedStack](../wiki/Class:%20LinkedStack)

## Properties

### size

• `Readonly` **size**: `number`

The number of elements in the collection.

#### Inherited from

[Collection](../wiki/Interface:%20Collection).[size](../wiki/Interface:%20Collection#size)

#### Defined in

[src/collection/collection.ts:5](https://github.com/havelessbemore/dastal/blob/351eddf/src/collection/collection.ts#L5)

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

[src/stack/stack.ts:17](https://github.com/havelessbemore/dastal/blob/351eddf/src/stack/stack.ts#L17)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the top of the stack

#### Returns

`undefined` \| `T`

The element at the top of the stack or `undefined` if empty.

#### Defined in

[src/stack/stack.ts:23](https://github.com/havelessbemore/dastal/blob/351eddf/src/stack/stack.ts#L23)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the top of the stack

#### Returns

`undefined` \| `T`

The element at the top of the stack or `undefined` if empty.

#### Defined in

[src/stack/stack.ts:29](https://github.com/havelessbemore/dastal/blob/351eddf/src/stack/stack.ts#L29)

___

### push

▸ **push**(`element`): `number`

Inserts an element into the stack

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | `T` | The element to be inserted |

#### Returns

`number`

The new size of the stack

#### Defined in

[src/stack/stack.ts:37](https://github.com/havelessbemore/dastal/blob/351eddf/src/stack/stack.ts#L37)
