# Class: InOrderSegmentTree<T\>

A [SegmentTree](../wiki/Interface:%20SegmentTree) with entries stored in in-order traversal.
Inspired by [Tristan Hume's IForestIndex](https://thume.ca/2021/03/14/iforests) ([github](https://github.com/trishume/gigatrace))

Memory usage: n elements require 2n - 1 space.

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

[src/segmentTree/inOrderSegmentTree.ts:30](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L30)

## Properties

### array

• `Protected` **array**: `T`[]

The set of elements and aggregation nodes for the tree

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:26](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L26)

___

### combine

• `Protected` **combine**: [CombineFn](../wiki/Home#combinefn)<T, T\>

The function used to aggregate elements

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:30](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L30)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[size](../wiki/Interface:%20SegmentTree#size)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:104](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L104)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Return an iterator through the tree's elements

#### Returns

`Iterator`<T, any, undefined\>

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[[Symbol.iterator]](../wiki/Interface:%20SegmentTree#%5Bsymbol.iterator%5D)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:111](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L111)

___

### aggregate

▸ `Protected` **aggregate**(`index`): `T`

A helper method to update complete aggregation nodes for an index.

**`params`** index - The index whose aggregation nodes will be updated.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`T`

- The top aggregation node's new value.

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:157](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L157)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[clear](../wiki/Interface:%20SegmentTree#clear)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:45](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L45)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the last element

#### Returns

`undefined` \| `T`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[pop](../wiki/Interface:%20SegmentTree#pop)

#### Defined in

[src/segmentTree/inOrderSegmentTree.ts:49](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L49)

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

[src/segmentTree/inOrderSegmentTree.ts:61](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L61)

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

[src/segmentTree/inOrderSegmentTree.ts:78](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L78)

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

[src/segmentTree/inOrderSegmentTree.ts:117](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/inOrderSegmentTree.ts#L117)
