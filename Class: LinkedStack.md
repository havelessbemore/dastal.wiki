# Class: LinkedStack<T\>

A linked list implementation of the [Stack](../wiki/Interface:%20Stack) interface

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [Stack](../wiki/Interface:%20Stack)<T\>

## Constructors

### constructor

• **new LinkedStack**<T\>(`elements?`)

Instantiate the stack.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the stack with. |

#### Defined in

[src/stack/linkedStack.ts:11](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L11)

## Properties

### list

• `Protected` **list**: [List](../wiki/Interface:%20List)<T\>

The list containing every element.

#### Defined in

[src/stack/linkedStack.ts:11](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L11)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[Stack](../wiki/Interface:%20Stack).[size](../wiki/Interface:%20Stack#size)

#### Defined in

[src/stack/linkedStack.ts:40](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L40)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Receive an iterator through the stack.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterator`<T, any, undefined\>

An iterator through the stack

#### Implementation of

[Stack](../wiki/Interface:%20Stack).[[Symbol.iterator]](../wiki/Interface:%20Stack#%5Bsymbol.iterator%5D)

#### Defined in

[src/stack/linkedStack.ts:50](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L50)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[Stack](../wiki/Interface:%20Stack).[clear](../wiki/Interface:%20Stack#clear)

#### Defined in

[src/stack/linkedStack.ts:24](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L24)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the top of the stack

#### Returns

`undefined` \| `T`

#### Implementation of

[Stack](../wiki/Interface:%20Stack).[peek](../wiki/Interface:%20Stack#peek)

#### Defined in

[src/stack/linkedStack.ts:28](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L28)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the top of the stack

#### Returns

`undefined` \| `T`

#### Implementation of

[Stack](../wiki/Interface:%20Stack).[pop](../wiki/Interface:%20Stack#pop)

#### Defined in

[src/stack/linkedStack.ts:32](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L32)

___

### push

▸ **push**(`element`): `number`

Inserts an element into the stack

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`number`

#### Implementation of

[Stack](../wiki/Interface:%20Stack).[push](../wiki/Interface:%20Stack#push)

#### Defined in

[src/stack/linkedStack.ts:36](https://github.com/havelessbemore/dastal/blob/e94627b/src/stack/linkedStack.ts#L36)
