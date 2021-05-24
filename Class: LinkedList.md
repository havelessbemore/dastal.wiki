# Class: LinkedList<T\>

A (circular) linked list implementation of the [List](../wiki/Interface:%20List) interface.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*List*](../wiki/Interface:%20List)<T\>

## Constructors

### constructor

\+ **new LinkedList**<T\>(`elements?`: *Iterable*<T\>): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Instantiate the list.

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements?` | *Iterable*<T\> | A set of elements to initialize the list with. |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Defined in: [src/list/linkedList.ts:21](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L21)

## Properties

### length

• `Protected` **length**: *number*

The number of elements in the list.

Defined in: [src/list/linkedList.ts:13](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L13)

___

### root

• `Protected` **root**: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

The sentinel node at the fron of the list.

Defined in: [src/list/linkedList.ts:17](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L17)

___

### tail

• `Protected` **tail**: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

The last node of the list.

Defined in: [src/list/linkedList.ts:21](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L21)

## Accessors

### size

• get **size**(): *number*

The number of elements in this list

**Returns:** *number*

Implementation of: [List](../wiki/Interface:%20List).[size](../wiki/Interface:%20List#size)

Defined in: [src/list/linkedList.ts:207](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L207)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Receive an iterator through the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the list

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:257](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L257)

___

### \_addAll

▸ `Protected`**_addAll**(`prev`: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>, `elements`: *Iterable*<T\>): [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `prev` | [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\> |
| `elements` | *Iterable*<T\> |

**Returns:** [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Defined in: [src/list/linkedList.ts:321](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L321)

___

### \_copyWithin

▸ `Protected`**_copyWithin**(`from`: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>, `to`: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>, `count`: *number*): [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Copy values from 'from' to 'to'.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `from` | [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\> | The initial node to copy from |
| `to` | [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\> | - |
| `count` | *number* | The number of values to copy |

**Returns:** [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Defined in: [src/list/linkedList.ts:339](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L339)

___

### \_get

▸ `Protected`**_get**(`index`: *number*, `root?`: [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>): [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

Get the node at the given index.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | *number* | The index to retrieve |
| `root` | [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\> | - |

**Returns:** [*LinkedNode*](../wiki/Interface:%20LinkedNode)<T\>

The node at the given index

Defined in: [src/list/linkedList.ts:354](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L354)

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

Defined in: [src/list/linkedList.ts:34](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L34)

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

Defined in: [src/list/linkedList.ts:45](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L45)

___

### clear

▸ **clear**(): *void*

Removes all elements

**Returns:** *void*

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:54](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L54)

___

### concat

▸ **concat**(...`lists`: *Iterable*<T\>[]): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Combines the list with multiple iterables into a new list. Does not modify the existing list or inputs.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `...lists` | *Iterable*<T\>[] |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:59](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L59)

___

### copyWithin

▸ **copyWithin**(`index`: *number*, `min?`: *number*, `max?`: *number*): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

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

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:67](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L67)

___

### fill

▸ **fill**(`element`: T, `min?`: *number*, `max?`: *number*): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Returns the this object after filling the section identified by min and max with element.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:110](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L110)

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

Defined in: [src/list/linkedList.ts:123](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L123)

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

Defined in: [src/list/linkedList.ts:130](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L130)

___

### pop

▸ **pop**(): *undefined* \| T

Retrieves and removes the end of the list.

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:140](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L140)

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

Defined in: [src/list/linkedList.ts:151](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L151)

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

Defined in: [src/list/linkedList.ts:158](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L158)

___

### reverse

▸ **reverse**(`min?`: *number*, `max?`: *number*): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Reverses the elements in the list in place.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:171](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L171)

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

Defined in: [src/list/linkedList.ts:193](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L193)

___

### shift

▸ **shift**(): *undefined* \| T

Retrieves and removes the first element in the list.

**Returns:** *undefined* \| T

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:203](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L203)

___

### slice

▸ **slice**(`min?`: *number*, `max?`: *number*): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Returns a copy of a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min?` | *number* |
| `max?` | *number* |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:211](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L211)

___

### sort

▸ **sort**(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Sorts the elements in place.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `compareFn` | [*CompareFn*](../wiki/Home#comparefn)<T\> |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:242](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L242)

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

Defined in: [src/list/linkedList.ts:215](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L215)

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

Defined in: [src/list/linkedList.ts:263](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L263)

___

### update

▸ **update**(`callback`: (`element`: T, `index`: *number*) => T): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Update the elements of the list

#### Parameters:

| Name | Type |
| :------ | :------ |
| `callback` | (`element`: T, `index`: *number*) => T |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:267](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L267)

▸ **update**(`min`: *undefined* \| *number*, `callback`: (`element`: T, `index`: *number*) => T): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Update the elements of the list

Negative indices can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min` | *undefined* \| *number* |
| `callback` | (`element`: T, `index`: *number*) => T |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:268](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L268)

▸ **update**(`min`: *undefined* \| *number*, `max`: *undefined* \| *number*, `callback`: (`element`: T, `index`: *number*) => T): [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Update the elements of the list

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `min` | *undefined* \| *number* |
| `max` | *undefined* \| *number* |
| `callback` | (`element`: T, `index`: *number*) => T |

**Returns:** [*LinkedList*](../wiki/Class:%20LinkedList)<T\>

Implementation of: [List](../wiki/Interface:%20List)

Defined in: [src/list/linkedList.ts:269](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L269)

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

Defined in: [src/list/linkedList.ts:300](https://github.com/havelessbemore/dastal/blob/5cebce9/src/list/linkedList.ts#L300)
