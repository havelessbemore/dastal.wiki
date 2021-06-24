[dastal - v5.0.0](../README.md) / LevelOrderSegmentTree

# Class: LevelOrderSegmentTree<T\>

A [SegmentTree](../interfaces/segmenttree.md) with entries stored in level-order traversal.

Memory usage: n elements require n - 1 + 2**(⌊log<sub>2</sub>(n-1)⌋ + 1) space.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [SegmentTree](../interfaces/segmenttree.md)<T\>

## Table of contents

### Constructors

- [constructor](levelordersegmenttree.md#constructor)

### Properties

- [array](levelordersegmenttree.md#array)
- [combine](levelordersegmenttree.md#combine)
- [length](levelordersegmenttree.md#length)
- [level](levelordersegmenttree.md#level)

### Accessors

- [size](levelordersegmenttree.md#size)

### Methods

- [[iterator]](levelordersegmenttree.md#[iterator])
- [aggregate](levelordersegmenttree.md#aggregate)
- [build](levelordersegmenttree.md#build)
- [clear](levelordersegmenttree.md#clear)
- [grow](levelordersegmenttree.md#grow)
- [pop](levelordersegmenttree.md#pop)
- [push](levelordersegmenttree.md#push)
- [query](levelordersegmenttree.md#query)
- [shrink](levelordersegmenttree.md#shrink)
- [update](levelordersegmenttree.md#update)

## Constructors

### constructor

• **new LevelOrderSegmentTree**<T\>(`combine`, `elements?`)

Construct a new [SegmentTree](../interfaces/segmenttree.md)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `combine` | [CombineFn](../README.md#combinefn)<T, T\> | `undefined` | - |
| `elements` | `Iterable`<T\> | [] | Initial elements to build into the tree |

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:35](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L35)

## Properties

### array

• `Protected` **array**: `T`[]

The internal array used to store elements and aggregation nodes

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:23](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L23)

___

### combine

• `Protected` **combine**: [CombineFn](../README.md#combinefn)<T, T\>

The function used to aggregate elements

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:27](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L27)

___

### length

• `Protected` **length**: `number`

The used length (size) of our internal array

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:31](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L31)

___

### level

• `Protected` **level**: `number`

The start index for the lowest level

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:35](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L35)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[SegmentTree](../interfaces/segmenttree.md).[size](../interfaces/segmenttree.md#size)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:119](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L119)

## Methods

### [iterator]

▸ **[iterator]**(): `Iterator`<T, any, undefined\>

Return an iterator through the elements

#### Returns

`Iterator`<T, any, undefined\>

#### Implementation of

[SegmentTree](../interfaces/segmenttree.md).[[iterator]](../interfaces/segmenttree.md#[iterator])

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:126](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L126)

___

### aggregate

▸ `Protected` **aggregate**(`min`, `max`): `void`

A helper method to aggregate a range of elements

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `number` |
| `max` | `number` |

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:156](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L156)

___

### build

▸ `Protected` **build**(`elements`): `void`

A helper method used to build the tree

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements` | `Iterable`<T\> \| [Collection](../interfaces/collection.md)<T\> | The initial set of elements to add into the tree |

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:176](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L176)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[SegmentTree](../interfaces/segmenttree.md).[clear](../interfaces/segmenttree.md#clear)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:50](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L50)

___

### grow

▸ `Protected` **grow**(): `void`

Shift the tree down a level

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:225](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L225)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the last element

#### Returns

`undefined` \| `T`

#### Implementation of

[SegmentTree](../interfaces/segmenttree.md).[pop](../interfaces/segmenttree.md#pop)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:56](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L56)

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

[SegmentTree](../interfaces/segmenttree.md).[push](../interfaces/segmenttree.md#push)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:73](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L73)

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

[SegmentTree](../interfaces/segmenttree.md).[query](../interfaces/segmenttree.md#query)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:91](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L91)

___

### shrink

▸ `Protected` **shrink**(): `void`

Shift the tree to the highest non-full level

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:255](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L255)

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

[SegmentTree](../interfaces/segmenttree.md).[update](../interfaces/segmenttree.md#update)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:132](https://github.com/havelessbemore/dastal/blob/ac22125/src/segmentTree/levelOrderSegmentTree.ts#L132)
