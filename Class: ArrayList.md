# Class: ArrayList<T\>

An implementation of the [List](../wiki/Interface:%20List) interface using an array

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [List](../wiki/Interface:%20List)<T\>

## Constructors

### constructor

• **new ArrayList**<T\>(`elements?`)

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

[src/list/arrayList.ts:13](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L13)

## Properties

### array

• `Protected` **array**: `T`[]

The array containing every element.

#### Defined in

[src/list/arrayList.ts:13](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L13)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[size](../wiki/Interface:%20List#size)

#### Defined in

[src/list/arrayList.ts:116](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L116)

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

[src/list/arrayList.ts:146](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L146)

___

### add

▸ **add**(`index`, `element`): `number`

Add the element at the specified index.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `element` | `T` |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[add](../wiki/Interface:%20List#add)

#### Defined in

[src/list/arrayList.ts:23](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L23)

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

[src/list/arrayList.ts:30](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L30)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[List](../wiki/Interface:%20List).[clear](../wiki/Interface:%20List#clear)

#### Defined in

[src/list/arrayList.ts:40](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L40)

___

### concat

▸ **concat**(...`lists`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

Combines the list with multiple iterables into a new list. Does not modify the existing list or inputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `...lists` | `Iterable`<T\>[] |

#### Returns

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[concat](../wiki/Interface:%20List#concat)

#### Defined in

[src/list/arrayList.ts:44](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L44)

___

### copyWithin

▸ **copyWithin**(`index`, `min?`, `max?`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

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

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[copyWithin](../wiki/Interface:%20List#copywithin)

#### Defined in

[src/list/arrayList.ts:52](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L52)

___

### fill

▸ **fill**(`element`, `min?`, `max?`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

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

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[fill](../wiki/Interface:%20List#fill)

#### Defined in

[src/list/arrayList.ts:60](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L60)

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

[src/list/arrayList.ts:67](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L67)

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

[src/list/arrayList.ts:71](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L71)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the end of the list.

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[pop](../wiki/Interface:%20List#pop)

#### Defined in

[src/list/arrayList.ts:80](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L80)

___

### push

▸ **push**(`element`): `number`

Inserts the specified value into the end of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[push](../wiki/Interface:%20List#push)

#### Defined in

[src/list/arrayList.ts:84](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L84)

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

[src/list/arrayList.ts:88](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L88)

___

### reverse

▸ **reverse**(`min?`, `max?`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

Reverses the elements in the list in place.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[reverse](../wiki/Interface:%20List#reverse)

#### Defined in

[src/list/arrayList.ts:92](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L92)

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

[src/list/arrayList.ts:103](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L103)

___

### shift

▸ **shift**(): `undefined` \| `T`

Retrieves and removes the first element in the list.

#### Returns

`undefined` \| `T`

#### Implementation of

[List](../wiki/Interface:%20List).[shift](../wiki/Interface:%20List#shift)

#### Defined in

[src/list/arrayList.ts:112](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L112)

___

### slice

▸ **slice**(`min?`, `max?`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

Returns a copy of a section of the list.

Negative indices can be used for min and max to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min?` | `number` |
| `max?` | `number` |

#### Returns

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[slice](../wiki/Interface:%20List#slice)

#### Defined in

[src/list/arrayList.ts:120](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L120)

___

### sort

▸ **sort**(`compareFn`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

Sorts the elements in place.

#### Parameters

| Name | Type |
| :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> |

#### Returns

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[sort](../wiki/Interface:%20List#sort)

#### Defined in

[src/list/arrayList.ts:135](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L135)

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

[src/list/arrayList.ts:124](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L124)

___

### unshift

▸ **unshift**(`element`): `number`

Inserts the specified value into the front of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`number`

#### Implementation of

[List](../wiki/Interface:%20List).[unshift](../wiki/Interface:%20List#unshift)

#### Defined in

[src/list/arrayList.ts:150](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L150)

___

### update

▸ **update**(`callback`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

Update the elements of the list

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/arrayList.ts:154](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L154)

▸ **update**(`min`, `callback`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

Update the elements of the list

Negative indices can be used to indicate an offset from the
end of the list. For example, -2 refers to the second to last element of the list.

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `undefined` \| `number` |
| `callback` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/arrayList.ts:155](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L155)

▸ **update**(`min`, `max`, `callback`): [ArrayList](../wiki/Class:%20ArrayList)<T\>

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

[ArrayList](../wiki/Class:%20ArrayList)<T\>

#### Implementation of

[List](../wiki/Interface:%20List).[update](../wiki/Interface:%20List#update)

#### Defined in

[src/list/arrayList.ts:156](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L156)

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

[src/list/arrayList.ts:184](https://github.com/havelessbemore/dastal/blob/e94627b/src/list/arrayList.ts#L184)
