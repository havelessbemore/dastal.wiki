# Class: DoublyLinkedList<T\>

A (circular) doubly-linked list implementation of the [List](../wiki/Interface:%20List) interface.

Operations that index into the list will traverse the list from the beginning or the end, whichever is closer to the specified index.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*List*](../wiki/Interface:%20List)<T\>

## Constructors

### constructor

\+ **new DoublyLinkedList**<T\>(`elements?`: *Iterable*<T\>): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Instantiate the list.

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements?` | *Iterable*<T\> | A set of elements to initialize the list with. |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Defined in: [src/list/doublyLinkedList.ts:37](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L37)

## Properties

### length

• `Protected` **length**: *number*

The number of elements in the list

Defined in: [src/list/doublyLinkedList.ts:33](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L33)

___

### root

• `Protected` **root**: [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>

The sentinel node at the fron of the list

Defined in: [src/list/doublyLinkedList.ts:37](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L37)

## Accessors

### size

• get **size**(): *number*

The number of elements in this list

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List).[size](../wiki/Interface:%20List#size)

Defined in: [src/list/doublyLinkedList.ts:218](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L218)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Receive an iterator through the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the list

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:267](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L267)

___

### \_addAll

▸ `Protected`**_addAll**(`next`: [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>, `elements`: *Iterable*<T\>): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `next` | [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\> |
| `elements` | *Iterable*<T\> |

**Returns:** *void*

Defined in: [src/list/doublyLinkedList.ts:336](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L336)

___

### \_get

▸ `Protected`**_get**(`index`: *number*): [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>

A helper method to iterate and return the node at the given index.

Depending on the index, the list will be traversed from beginning or end; whichever is closest to the specified index.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | *number* | The index to retrieve |

**Returns:** [*DoublyLinkedNode*](../wiki/Interface:%20DoublyLinkedNode)<T\>

The node at the given index

Defined in: [src/list/doublyLinkedList.ts:356](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L356)

___

### add

▸ **add**(`index`: *number*, `value`: T): *number*

Add the element at the specified index.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `value` | T |

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:50](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L50)

___

### addAll

▸ **addAll**(`index`: *number*, `elements`: *Iterable*<T\>): *number*

Add elements at the specified index.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `elements` | *Iterable*<T\> |

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:61](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L61)

___

### clear

▸ **clear**(): *void*

Removes all elements

**Returns:** *void*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:68](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L68)

___

### concat

▸ **concat**(...`lists`: *Iterable*<T\>[]): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Combines the list with multiple iterables into a new list. Does not modify the existing list or inputs.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `...lists` | *Iterable*<T\>[] |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:73](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L73)

___

### copyWithin

▸ **copyWithin**(`index`: *number*, `min?`: *number*, `max?`: *number*): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Copies a section of the list identified by min and max to the same array at position index.

Negative indices can be used for index, min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

Note that this method will not change the size of the list. If index is after min,
the copied sequence will be trimmed to fit list.size

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:81](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L81)

___

### fill

▸ **fill**(`element`: T, `min?`: *number*, `max?`: *number*): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Returns the this object after filling the section identified by min and max with element.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:119](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L119)

___

### get

▸ **get**(`index`: *number*): *undefined* \| T

Return the element at the specified index.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:132](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L132)

___

### getSet

▸ **getSet**(`index`: *number*, `callback`: (`element`: T) => T): *undefined* \| T

Update the element at the specified index.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `callback` | (`element`: T) => T |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:136](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L136)

___

### pop

▸ **pop**(): *undefined* \| T

Retrieves and removes the end of the list.

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:146](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L146)

___

### push

▸ **push**(`value`: T): *number*

Inserts the specified value into the end of the list

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:157](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L157)

___

### remove

▸ **remove**(`index`: *number*): *undefined* \| T

Retrieves and removes the element at the given index.

A negative index can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:164](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L164)

___

### reverse

▸ **reverse**(`min?`: *number*, `max?`: *number*): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Reverses the elements in the list in place.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:175](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L175)

___

### set

▸ **set**(`index`: *number*, `element`: T): *undefined* \| T

Update the element at the specified index.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `element` | T |

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:197](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L197)

___

### shift

▸ **shift**(): *undefined* \| T

Retrieves and removes the first element in the list.

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:207](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L207)

___

### slice

▸ **slice**(`min?`: *number*, `max?`: *number*): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Returns a copy of a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:222](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L222)

___

### sort

▸ **sort**(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Sorts the elements in place.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `compareFn` | [*CompareFn*](../wiki/Home#comparefn)<T\> |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:252](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L252)

___

### splice

▸ **splice**(`start?`: *number*, `count?`: *number*, `elements?`: *Iterable*<T\>): [*List*](../wiki/Interface:%20List)<T\>

Removes elements from the list and optionally inserts new elements in their place.
Returns any deleted elements.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `start?` | *number* |
| `count?` | *number* |
| `elements?` | *Iterable*<T\> |

**Returns:** [*List*](../wiki/Interface:%20List)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:226](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L226)

___

### unshift

▸ **unshift**(`value`: T): *number*

Inserts the specified value into the front of the list

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:273](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L273)

___

### update

▸ **update**(`callback`: (`element`: T, `index`: *number*) => T): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Update the elements of the list

#### Parameters:

| Name | Type |
| :------ | :------ |
| `callback` | (`element`: T, `index`: *number*) => T |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:280](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L280)

▸ **update**(`min`: *undefined* \| *number*, `callback`: (`element`: T, `index`: *number*) => T): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Update the elements of the list

Negative indices can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min` | *undefined* \| *number* |
| `callback` | (`element`: T, `index`: *number*) => T |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:281](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L281)

▸ **update**(`min`: *undefined* \| *number*, `max`: *undefined* \| *number*, `callback`: (`element`: T, `index`: *number*) => T): [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Update the elements of the list

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min` | *undefined* \| *number* |
| `max` | *undefined* \| *number* |
| `callback` | (`element`: T, `index`: *number*) => T |

**Returns:** [*DoublyLinkedList*](../wiki/Class:%20DoublyLinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:282](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L282)

___

### view

▸ **view**(`min?`: *number*, `max?`: *number*): *Iterable*<T\>

Receive an iterator through a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** *Iterable*<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/doublyLinkedList.ts:313](https://github.com/havelessbemore/dastal/blob/ae4a0f6/src/list/doublyLinkedList.ts#L313)
