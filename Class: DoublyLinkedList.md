# Class: DoublyLinkedList<T\>

A (circular) doubly-linked list implementation of the [List](../wiki/Interface:%20List) interface.

Operations that index into the list will traverse the list from the beginning or the end, whichever is closer to the specified index.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [List](../wiki/Interface:%20List)<T\>

## Constructors

### constructor

• **new DoublyLinkedList**<T\>(`elements?`)

Instantiate the list.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the list with. |

#### Defined in

[src/list/doublyLinkedList.ts:20](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L20)

## Properties

### length

• `Protected` **length**: `number`

The number of elements in the list

#### Defined in

[src/list/doublyLinkedList.ts:16](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L16)

___

### root

• `Protected` **root**: [DoublyLinkedNode](../wiki/Interface:%20DoublyLinkedNode)<T\>

The sentinel node at the fron of the list

#### Defined in

[src/list/doublyLinkedList.ts:20](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L20)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[size](../wiki/Interface:%20List#size)

#### Defined in

[src/list/doublyLinkedList.ts:201](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L201)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Receive an iterator through the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterator`<T, any, undefined\>

An iterator through the list

#### Implementation of

[List](../wiki/Interface:%20List).[[Symbol.iterator]](../wiki/Interface:%20List#%5Bsymbol.iterator%5D)

#### Defined in

[src/list/doublyLinkedList.ts:250](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L250)

___

### \_addAll

▸ `Protected` **_addAll**(`next`, `elements`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `next` | [DoublyLinkedNode](../wiki/Interface:%20DoublyLinkedNode)<T\> |
| `elements` | `Iterable`<T\> |

#### Returns

`void`

#### Defined in

[src/list/doublyLinkedList.ts:319](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L319)

___

### \_get

▸ `Protected` **_get**(`index`): [DoublyLinkedNode](../wiki/Interface:%20DoublyLinkedNode)<T\>

A helper method to iterate and return the node at the given index.

Depending on the index, the list will be traversed from beginning or end; whichever is closest to the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to retrieve |

#### Returns

[DoublyLinkedNode](../wiki/Interface:%20DoublyLinkedNode)<T\>

The node at the given index

#### Defined in

[src/list/doublyLinkedList.ts:339](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L339)

___

### add

▸ **add**(`index`, `value`): `number`

Add the element at the specified index.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `value` | `T` |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[add](../wiki/Interface:%20List#add)

#### Defined in

[src/list/doublyLinkedList.ts:33](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L33)

___

### addAll

▸ **addAll**(`index`, `elements`): `number`

Add elements at the specified index.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `elements` | `Iterable`<T\> |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[addAll](../wiki/Interface:%20List#addall)

#### Defined in

[src/list/doublyLinkedList.ts:44](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L44)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[List](../wiki/Interface:%20List).[clear](../wiki/Interface:%20List#clear)

#### Defined in

[src/list/doublyLinkedList.ts:51](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L51)

___

### concat

▸ **concat**(...`lists`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Combines the list with multiple iterables into a new list. Does not modify the existing list or inputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `...lists` | `Iterable`<T\>[] |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[concat](../wiki/Interface:%20List#concat)

#### Defined in

[src/list/doublyLinkedList.ts:56](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L56)

___

### copyWithin

▸ **copyWithin**(`index`, `min?`, `max?`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Copies a section of the list identified by min and max to the same array at position index.

Negative indices can be used for index, min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

Note that this method will not change the size of the list. If index is after min,
the copied sequence will be trimmed to fit list.size

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[copyWithin](../wiki/Interface:%20List#copywithin)

#### Defined in

[src/list/doublyLinkedList.ts:64](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L64)

___

### fill

▸ **fill**(`element`, `min?`, `max?`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Returns the this object after filling the section identified by min and max with element.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[fill](../wiki/Interface:%20List#fill)

#### Defined in

[src/list/doublyLinkedList.ts:102](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L102)

___

### get

▸ **get**(`index`): `undefined` \| `T`

Return the element at the specified index.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[get](../wiki/Interface:%20List#get)

#### Defined in

[src/list/doublyLinkedList.ts:115](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L115)

___

### getSet

▸ **getSet**(`index`, `callback`): `undefined` \| `T`

Update the element at the specified index.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `callback` | (`element`: `T`) => `T` |

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[getSet](../wiki/Interface:%20List#getset)

#### Defined in

[src/list/doublyLinkedList.ts:119](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L119)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the end of the list.

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[pop](../wiki/Interface:%20List#pop)

#### Defined in

[src/list/doublyLinkedList.ts:129](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L129)

___

### push

▸ **push**(`value`): `number`

Inserts the specified value into the end of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[push](../wiki/Interface:%20List#push)

#### Defined in

[src/list/doublyLinkedList.ts:140](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L140)

___

### remove

▸ **remove**(`index`): `undefined` \| `T`

Retrieves and removes the element at the given index.

A negative index can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[remove](../wiki/Interface:%20List#remove)

#### Defined in

[src/list/doublyLinkedList.ts:147](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L147)

___

### reverse

▸ **reverse**(`min?`, `max?`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Reverses the elements in the list in place.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[reverse](../wiki/Interface:%20List#reverse)

#### Defined in

[src/list/doublyLinkedList.ts:158](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L158)

___

### set

▸ **set**(`index`, `element`): `undefined` \| `T`

Update the element at the specified index.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `element` | `T` |

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[set](../wiki/Interface:%20List#set)

#### Defined in

[src/list/doublyLinkedList.ts:180](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L180)

___

### shift

▸ **shift**(): `undefined` \| `T`

Retrieves and removes the first element in the list.

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[shift](../wiki/Interface:%20List#shift)

#### Defined in

[src/list/doublyLinkedList.ts:190](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L190)

___

### slice

▸ **slice**(`min?`, `max?`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Returns a copy of a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[slice](../wiki/Interface:%20List#slice)

#### Defined in

[src/list/doublyLinkedList.ts:205](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L205)

___

### sort

▸ **sort**(`compareFn`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Sorts the elements in place.

#### Parameters

| Name | Type |
| :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[sort](../wiki/Interface:%20List#sort)

#### Defined in

[src/list/doublyLinkedList.ts:235](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L235)

___

### splice

▸ **splice**(`start?`, `count?`, `elements?`): [List](../wiki/Interface:%20List)<T\>

Removes elements from the list and optionally inserts new elements in their place.
Returns any deleted elements.

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `count?` | `number` |
| `elements?` | `Iterable`<T\> |

#### Returns

[List](../wiki/Interface:%20List)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[splice](../wiki/Interface:%20List#splice)

#### Defined in

[src/list/doublyLinkedList.ts:209](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L209)

___

### unshift

▸ **unshift**(`value`): `number`

Inserts the specified value into the front of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[unshift](../wiki/Interface:%20List#unshift)

#### Defined in

[src/list/doublyLinkedList.ts:256](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L256)

___

### update

▸ **update**(`callback`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Update the elements of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/doublyLinkedList.ts:263](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L263)

▸ **update**(`min`, `callback`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Update the elements of the list

Negative indices can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `undefined` \| `number` |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/doublyLinkedList.ts:264](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L264)

▸ **update**(`min`, `max`, `callback`): [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

Update the elements of the list

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `undefined` \| `number` |
| `max` | `undefined` \| `number` |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/doublyLinkedList.ts:265](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L265)

___

### view

▸ **view**(`min?`, `max?`): `Iterable`<T\>

Receive an iterator through a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

`Iterable`<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[view](../wiki/Interface:%20List#view)

#### Defined in

[src/list/doublyLinkedList.ts:296](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/doublyLinkedList.ts#L296)
