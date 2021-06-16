# Class: InOrderSegmentTree<T\>

A [SegmentTree](../wiki/Interface:%20SegmentTree) with entries stored in in-order traversal.
Inspired by [Tristan Hume's IForestIndex](https://thume.ca/2021/03/14/iforests) ([github](https://github.com/trishume/gigatrace))

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [SegmentTree](../wiki/Interface:%20SegmentTree)<T\>

## Constructors

### constructor

• **new InOrderSegmentTree**<T\>(`combine`, `elements?`)

Construct a new segment tree

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `combine` | [CombineFn](../wiki/Home#combinefn)<T, T\> | `undefined` | The function used to aggregate segment information |
| `elements` | `Iterable`<T\> | [] | A set of elements to add into the initial tree |

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:33](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L33)

## Properties

### array

• `Protected` **array**: `T`[]

The set of elements and aggregation nodes for the tree

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:29](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L29)

___

### combine

• `Protected` **combine**: [CombineFn](../wiki/Home#combinefn)<T, T\>

The function used to aggregate elements

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:33](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L33)

___

### MAX\_SIZE

▪ `Static` `Readonly` **MAX\_SIZE**: `number`

The maximum amount of elements that can be added.

n elements require 2n memory.

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:25](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L25)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[size](../wiki/Interface:%20SegmentTree#size)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:107](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L107)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Return an iterator through the tree's elements

#### Returns

`Iterator`<T, any, undefined\>

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[[Symbol.iterator]](../wiki/Interface:%20SegmentTree#%5Bsymbol.iterator%5D)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:114](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L114)

___

### build

▸ `Protected` **build**(`elements`): `void`

A helper method used to build the tree

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements` | `Iterable`<T\> | The initial set of elements to add into the tree |

#### Returns

`void`

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:160](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L160)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[clear](../wiki/Interface:%20SegmentTree#clear)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:46](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L46)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the last element

#### Returns

`undefined` \| `T`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[pop](../wiki/Interface:%20SegmentTree#pop)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:50](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L50)

___

### push

▸ **push**(`element`): `number`

Appends an element to the tree

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`number`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[push](../wiki/Interface:%20SegmentTree#push)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:68](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L68)

___

### query

▸ **query**(`min`, `max`): `T`

Get the aggregated result of a given range in the tree

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `number` |
| `max` | `number` |

#### Returns

`T`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[query](../wiki/Interface:%20SegmentTree#query)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:81](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L81)

___

### set

▸ `Protected` **set**(`index`, `element`): `T`

A helper method to update complete aggregation nodes for an index

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `element` | `T` |

#### Returns

`T`

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:168](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L168)

___

### update

▸ **update**(`min`, `max`, `operation`): `void`

Update the elements of a given range in the tree

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `number` |
| `max` | `number` |
| `operation` | (`element`: `T`, `index`: `number`) => `T` |

#### Returns

`void`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[update](../wiki/Interface:%20SegmentTree#update)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:120](https://github.com/havelessbemore/dastal/blob/2fe24da/src/segmentTree/inOrderSegmentTree.ts#L120)
