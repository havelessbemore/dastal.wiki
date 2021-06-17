# Class: LinkedList<T\>

A (circular) linked list implementation of the [List](../wiki/Interface:%20List) interface.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [List](../wiki/Interface:%20List)<T\>

## Constructors

### constructor

• **new LinkedList**<T\>(`elements?`)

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

[src/list/linkedList.ts:22](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L22)

## Properties

### length

• `Protected` **length**: `number`

The number of elements in the list.

#### Defined in

[src/list/linkedList.ts:14](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L14)

___

### root

• `Protected` **root**: [LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

The sentinel node at the front of the list.

#### Defined in

[src/list/linkedList.ts:18](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L18)

___

### tail

• `Protected` **tail**: [LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

The last node of the list.

#### Defined in

[src/list/linkedList.ts:22](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L22)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[size](../wiki/Interface:%20List#size)

#### Defined in

[src/list/linkedList.ts:208](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L208)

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

[src/list/linkedList.ts:258](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L258)

___

### \_addAll

▸ `Protected` **_addAll**(`prev`, `elements`): [LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `prev` | [LinkedNode](../wiki/Interface:%20LinkedNode)<T\> |
| `elements` | `Iterable`<T\> |

#### Returns

[LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

#### Defined in

[src/list/linkedList.ts:322](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L322)

___

### \_copyWithin

▸ `Protected` **_copyWithin**(`from`, `to`, `count`): [LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

Copy values from 'from' to 'to'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `from` | [LinkedNode](../wiki/Interface:%20LinkedNode)<T\> | The initial node to copy from |
| `to` | [LinkedNode](../wiki/Interface:%20LinkedNode)<T\> | - |
| `count` | `number` | The number of values to copy |

#### Returns

[LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

#### Defined in

[src/list/linkedList.ts:340](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L340)

___

### \_get

▸ `Protected` **_get**(`index`, `root?`): [LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

Get the node at the given index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to retrieve |
| `root` | [LinkedNode](../wiki/Interface:%20LinkedNode)<T\> | - |

#### Returns

[LinkedNode](../wiki/Interface:%20LinkedNode)<T\>

The node at the given index

#### Defined in

[src/list/linkedList.ts:355](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L355)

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

[src/list/linkedList.ts:35](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L35)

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

[src/list/linkedList.ts:46](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L46)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[List](../wiki/Interface:%20List).[clear](../wiki/Interface:%20List#clear)

#### Defined in

[src/list/linkedList.ts:55](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L55)

___

### concat

▸ **concat**(...`lists`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

Combines the list with multiple iterables into a new list. Does not modify the existing list or inputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `...lists` | `Iterable`<T\>[] |

#### Returns

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[concat](../wiki/Interface:%20List#concat)

#### Defined in

[src/list/linkedList.ts:60](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L60)

___

### copyWithin

▸ **copyWithin**(`index`, `min?`, `max?`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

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

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[copyWithin](../wiki/Interface:%20List#copywithin)

#### Defined in

[src/list/linkedList.ts:68](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L68)

___

### fill

▸ **fill**(`element`, `min?`, `max?`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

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

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[fill](../wiki/Interface:%20List#fill)

#### Defined in

[src/list/linkedList.ts:111](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L111)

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

[src/list/linkedList.ts:124](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L124)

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

[src/list/linkedList.ts:131](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L131)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the end of the list.

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[pop](../wiki/Interface:%20List#pop)

#### Defined in

[src/list/linkedList.ts:141](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L141)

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

[src/list/linkedList.ts:152](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L152)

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

[src/list/linkedList.ts:159](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L159)

___

### reverse

▸ **reverse**(`min?`, `max?`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

Reverses the elements in the list in place.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[reverse](../wiki/Interface:%20List#reverse)

#### Defined in

[src/list/linkedList.ts:172](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L172)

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

[src/list/linkedList.ts:194](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L194)

___

### shift

▸ **shift**(): `undefined` \| `T`

Retrieves and removes the first element in the list.

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[shift](../wiki/Interface:%20List#shift)

#### Defined in

[src/list/linkedList.ts:204](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L204)

___

### slice

▸ **slice**(`min?`, `max?`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

Returns a copy of a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[slice](../wiki/Interface:%20List#slice)

#### Defined in

[src/list/linkedList.ts:212](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L212)

___

### sort

▸ **sort**(`compareFn`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

Sorts the elements in place.

#### Parameters

| Name | Type |
| :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> |

#### Returns

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[sort](../wiki/Interface:%20List#sort)

#### Defined in

[src/list/linkedList.ts:243](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L243)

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

[src/list/linkedList.ts:216](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L216)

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

[src/list/linkedList.ts:264](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L264)

___

### update

▸ **update**(`callback`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

Update the elements of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/linkedList.ts:268](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L268)

▸ **update**(`min`, `callback`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

Update the elements of the list

Negative indices can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `undefined` \| `number` |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/linkedList.ts:269](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L269)

▸ **update**(`min`, `max`, `callback`): [LinkedList](../wiki/Class:%20LinkedList)<T\>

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

[LinkedList](../wiki/Class:%20LinkedList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/linkedList.ts:270](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L270)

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

[src/list/linkedList.ts:301](https://github.com/havelessbemore/dastal/blob/351eddf/src/list/linkedList.ts#L301)
