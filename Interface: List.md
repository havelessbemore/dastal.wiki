# Interface: List<T\>

An ordered collection (also known as a sequence). A list allows exactly stating
where an element is inserted. Elements can be accessed by their integer index (position in the list)

#### Iterate
- Iterate the entire list: {@link [Symbol.iterator]}
- Iterate a subset of the list: [view](../wiki/Interface:%20List#view)

#### Get
- Get the size of the list: [size](../wiki/Interface:%20List#size)
- Get the element at a given index: [get](../wiki/Interface:%20List#get)
- Get the elements in a given range: [slice](../wiki/Interface:%20List#slice)

#### Add
- Add 1 at the start: [unshift](../wiki/Interface:%20List#unshift)
- Add 1 at the end: [push](../wiki/Interface:%20List#push)
- Add 1 at a given index: [add](../wiki/Interface:%20List#add)
- Add 1+ at a given index: [addAll](../wiki/Interface:%20List#addall)
- Add 1+ into a new list: [concat](../wiki/Interface:%20List#concat)

#### Set
- Set 1 index: [set](../wiki/Interface:%20List#set)
- Get and set 1 index: [getSet](../wiki/Interface:%20List#getset)
- Set a range to 1 element: [fill](../wiki/Interface:%20List#fill)
- Set a range to a copy of another range within the list: [copyWithin](../wiki/Interface:%20List#copywithin)
- Set a range: [update](../wiki/Interface:%20List#update)
- Sort the list: [sort](../wiki/Interface:%20List#sort)
- Reverse the list [reverse](../wiki/Interface:%20List#reverse)

#### Remove
- Remove 1 from the start: [shift](../wiki/Interface:%20List#shift)
- Remove 1 from the end: [pop](../wiki/Interface:%20List#pop)
- Remove 1 from a given index: [remove](../wiki/Interface:%20List#remove)
- Remove a range (and add new elements): [splice](../wiki/Interface:%20List#splice)
- Remove all elements: [clear](../wiki/Interface:%20List#clear)

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [Collection](../wiki/Interface:%20Collection)<T\>

- [Sortable](../wiki/Interface:%20Sortable)<T\>

  ↳ **List**

## Implemented by

- [ArrayList](../wiki/Class:%20ArrayList)
- [DoublyLinkedList](../wiki/Class:%20DoublyLinkedList)
- [LinkedList](../wiki/Class:%20LinkedList)

## Properties

### size

• `Readonly` **size**: `number`

The number of elements in the collection.

#### Inherited from

[Collection](../wiki/Interface:%20Collection).[size](../wiki/Interface:%20Collection#size)

#### Defined in

[src/collection/collection.ts:5](https://github.com/havelessbemore/dastal/blob/5081892/src/collection/collection.ts#L5)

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

### add

▸ **add**(`index`, `element`): `number`

Add the element at the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to add into (0 <= index <= size) |
| `element` | `T` | The element to add |

#### Returns

`number`

The new size of the list

#### Defined in

[src/list/list.ts:49](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L49)

___

### addAll

▸ **addAll**(`index`, `elements`): `number`

Add elements at the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to add into (0 <= index <= size) |
| `elements` | `Iterable`<T\> | - |

#### Returns

`number`

The new size of the list

#### Defined in

[src/list/list.ts:58](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L58)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Defined in

[src/list/list.ts:62](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L62)

___

### concat

▸ **concat**(...`lists`): [List](../wiki/Interface:%20List)<T\>

Combines the list with multiple iterables into a new list. Does not modify the existing list or inputs.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...lists` | `Iterable`<T\>[] | — Additional iterables to add to the end of the list. |

#### Returns

[List](../wiki/Interface:%20List)<T\>

A new list consisting of the elements in the list on which it is called,
followed in order by the elements of each argument (if the argument is an iterable)
or the argument itself. It does not recurse into nested iterable arguments

#### Defined in

[src/list/list.ts:72](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L72)

___

### copyWithin

▸ **copyWithin**(`index`, `min?`, `max?`): [List](../wiki/Interface:%20List)<T\>

Copies a section of the list identified by min and max to the same array at position index.

Negative indices can be used for index, min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

Note that this method will not change the size of the list. If index is after min,
the copied sequence will be trimmed to fit list.size

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | Where to copy the sequence to |
| `min?` | `number` | Where to start copying elements from, inclusive. Defaults to 0 |
| `max?` | `number` | Where to end copying elements from, exclusive. Defaults to list.size |

#### Returns

[List](../wiki/Interface:%20List)<T\>

The list

#### Defined in

[src/list/list.ts:88](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L88)

___

### fill

▸ **fill**(`element`, `min?`, `max?`): [List](../wiki/Interface:%20List)<T\>

Returns the this object after filling the section identified by min and max with element.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | `T` | — element to fill list section with |
| `min?` | `number` | Where to start filling the list, inclusive. Defaults to 0 |
| `max?` | `number` | - |

#### Returns

[List](../wiki/Interface:%20List)<T\>

The list on which this method was called

#### Defined in

[src/list/list.ts:101](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L101)

___

### get

▸ **get**(`index`): `undefined` \| `T`

Return the element at the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to retrieve (0 <= index < size) |

#### Returns

`undefined` \| `T`

The element at the index, or `undefined` if index is invalid

#### Defined in

[src/list/list.ts:109](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L109)

___

### getSet

▸ **getSet**(`index`, `callback`): `undefined` \| `T`

Update the element at the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to retrieve (0 <= index < size) |
| `callback` | (`element`: `T`) => `T` | A function that receives the previous element and returns the new element. The function is only called if the index is valid |

#### Returns

`undefined` \| `T`

The previous element at the index, or `undefined` if index is invalid

#### Defined in

[src/list/list.ts:119](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L119)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the end of the list.

#### Returns

`undefined` \| `T`

The value at the end of the list, or `undefined` if empty.

#### Defined in

[src/list/list.ts:125](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L125)

___

### push

▸ **push**(`element`): `number`

Inserts the specified value into the end of the list

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | `T` | The element to be inserted |

#### Returns

`number`

The new size of the list

#### Defined in

[src/list/list.ts:133](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L133)

___

### remove

▸ **remove**(`index`): `undefined` \| `T`

Retrieves and removes the element at the given index.

A negative index can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to remove |

#### Returns

`undefined` \| `T`

The value at the index, or `undefined` if the index is invalid

#### Defined in

[src/list/list.ts:144](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L144)

___

### reverse

▸ **reverse**(`min?`, `max?`): [List](../wiki/Interface:%20List)<T\>

Reverses the elements in the list in place.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min?` | `number` | The beginning index of the specified portion of the list, inclusive. Defaults to 0 |
| `max?` | `number` | The end index of the specified portion of the list, exclusive. Defaults to list.size |

#### Returns

[List](../wiki/Interface:%20List)<T\>

a reference to the same list

#### Defined in

[src/list/list.ts:156](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L156)

___

### set

▸ **set**(`index`, `element`): `undefined` \| `T`

Update the element at the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The index to retrieve (0 <= index < size) |
| `element` | `T` | The new element to insert at index |

#### Returns

`undefined` \| `T`

The previous element in the index, or undefined if the index is invalid

#### Defined in

[src/list/list.ts:165](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L165)

___

### shift

▸ **shift**(): `undefined` \| `T`

Retrieves and removes the first element in the list.

#### Returns

`undefined` \| `T`

The value at the front of the list or `undefined` if this list is empty.

#### Defined in

[src/list/list.ts:171](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L171)

___

### slice

▸ **slice**(`min?`, `max?`): [List](../wiki/Interface:%20List)<T\>

Returns a copy of a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min?` | `number` | The beginning index of the specified portion of the list, inclusive. Defaults to 0 |
| `max?` | `number` | The end index of the specified portion of the list, exclusive. Defaults to list.size |

#### Returns

[List](../wiki/Interface:%20List)<T\>

A new list with a copy of the indicated section of the original list

#### Defined in

[src/list/list.ts:183](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L183)

___

### sort

▸ **sort**(`compareFn`): [List](../wiki/Interface:%20List)<T\>

Sorts the elements in place.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> | A function used to determine the order of elements.  It is expected to return: - A negative value if first argument < second argument - Zero if first argument == second argument - A positive value if first argument > second argument |

#### Returns

[List](../wiki/Interface:%20List)<T\>

The object this method was called on

#### Inherited from

[Sortable](../wiki/Interface:%20Sortable).[sort](../wiki/Interface:%20Sortable#sort)

#### Defined in

[src/index.ts:50](https://github.com/havelessbemore/dastal/blob/5081892/src/index.ts#L50)

___

### splice

▸ **splice**(`start?`, `count?`, `elements?`): [List](../wiki/Interface:%20List)<T\>

Removes elements from the list and optionally inserts new elements in their place.
Returns any deleted elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start?` | `number` | The index from which to start removing elements. Defaults to 0  If > size, start will be set to size. In this case, no element will be deleted but the method can still add elements to the end of the list.  If < 0, start will indicate an offset from the end of the list. For example, -2 refers to the second to last element of the list.  If < -size, start will be set to 0 |
| `count?` | `number` | The number of elements to remove. Defaults to size - start  If >= size - start (that is, if it's >= than the number of elements from start until the end of the list), then all the elements from start until the end of the list will be removed.  If <= 0, no elements are removed |
| `elements?` | `Iterable`<T\> | The new elements to insert at start. Defaults to none |

#### Returns

[List](../wiki/Interface:%20List)<T\>

A new list of deleted elements

#### Defined in

[src/list/list.ts:208](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L208)

___

### unshift

▸ **unshift**(`element`): `number`

Inserts the specified value into the front of the list

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | `T` | The element to be inserted |

#### Returns

`number`

The new size of the list

#### Defined in

[src/list/list.ts:216](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L216)

___

### update

▸ **update**(`callback`): [List](../wiki/Interface:%20List)<T\>

Update the elements of the list

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`element`: `T`, `index`: `number`) => `T` | A function called for each index. Returns the new element |

#### Returns

[List](../wiki/Interface:%20List)<T\>

The list on which this method was called

#### Defined in

[src/list/list.ts:224](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L224)

▸ **update**(`min`, `callback`): [List](../wiki/Interface:%20List)<T\>

Update the elements of the list

Negative indices can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `undefined` \| `number` | Where to start filling the list, inclusive. Defaults to 0 |
| `callback` | (`element`: `T`, `index`: `number`) => `T` | A function called for each index. Returns the new element |

#### Returns

[List](../wiki/Interface:%20List)<T\>

The list on which this method was called

#### Defined in

[src/list/list.ts:236](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L236)

▸ **update**(`min`, `max`, `callback`): [List](../wiki/Interface:%20List)<T\>

Update the elements of the list

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `undefined` \| `number` | Where to start filling the list, inclusive. Defaults to 0 |
| `max` | `undefined` \| `number` | Where to stop filling the list, exclusive. Defaults to list.size |
| `callback` | (`element`: `T`, `index`: `number`) => `T` | A function called for each index. Returns the new element |

#### Returns

[List](../wiki/Interface:%20List)<T\>

The list on which this method was called

#### Defined in

[src/list/list.ts:249](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L249)

___

### view

▸ **view**(`min?`, `max?`): `Iterable`<T\>

Receive an iterator through a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min?` | `number` | The beginning index of the specified portion of the list, inclusive. Defaults to 0 |
| `max?` | `number` | The end index of the specified portion of the list, exclusive. Defaults to list.size |

#### Returns

`Iterable`<T\>

An iterator through the indicated section of the list

#### Defined in

[src/list/list.ts:267](https://github.com/havelessbemore/dastal/blob/5081892/src/list/list.ts#L267)
