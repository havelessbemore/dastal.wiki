# Class: ArrayStack<T\>

An implementation of the [Stack](../wiki/Interface:%20Stack) interface using an array

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Stack*](../wiki/Interface:%20Stack)<T\>

## Constructors

### constructor

\+ **new ArrayStack**<T\>(`elements?`: *Iterable*<T\>): [*ArrayStack*](../wiki/Class:%20ArrayStack)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `elements?` | *Iterable*<T\> |

**Returns:** [*ArrayStack*](../wiki/Class:%20ArrayStack)<T\>

Defined in: [src/stack/arrayStack.ts:10](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L10)

## Accessors

### size

• get **size**(): *number*

The number of elements in the stack

**Returns:** *number*

Implementation of: [Stack](../wiki/Interface:%20Stack).[size](../wiki/Interface:%20Stack#size)

Defined in: [src/stack/arrayStack.ts:50](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L50)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Receive an iterator through the stack.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the stack

Implementation of: [Stack](../wiki/Interface:%20Stack)

Defined in: [src/stack/arrayStack.ts:60](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L60)

___

### clear

▸ **clear**(): *void*

Removes all elements from the stack

**Returns:** *void*

Implementation of: [Stack](../wiki/Interface:%20Stack)

Defined in: [src/stack/arrayStack.ts:18](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L18)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the top of the stack

**Returns:** *undefined* \| T

The element at the top of the stack or `undefined` if empty.

Implementation of: [Stack](../wiki/Interface:%20Stack)

Defined in: [src/stack/arrayStack.ts:26](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L26)

___

### pop

▸ **pop**(): *undefined* \| T

Retrieves and removes the top of the stack

**Returns:** *undefined* \| T

The element at the top of the stack or `undefined` if empty.

Implementation of: [Stack](../wiki/Interface:%20Stack)

Defined in: [src/stack/arrayStack.ts:34](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L34)

___

### push

▸ **push**(`element`: T): *number*

Inserts a element into the stack

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | T | The element to be inserted |

**Returns:** *number*

The new size of the stack

Implementation of: [Stack](../wiki/Interface:%20Stack)

Defined in: [src/stack/arrayStack.ts:44](https://github.com/havelessbemore/dastal/blob/cb5e8f6/src/stack/arrayStack.ts#L44)
