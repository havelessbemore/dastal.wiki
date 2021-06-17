# Class: LevelOrderSegmentTree<T\>

A [SegmentTree](../wiki/Interface:%20SegmentTree) with entries stored in level-order traversal.
Memory usage: n elements require between 2n-1 to 4(n-1)-1 entries

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [SegmentTree](../wiki/Interface:%20SegmentTree)<T\>

## Constructors

### constructor

• **new LevelOrderSegmentTree**<T\>(`combine`, `elements?`)

Construct a new [SegmentTree](../wiki/Interface:%20SegmentTree)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `combine` | [CombineFn](../wiki/Home#combinefn)<T, T\> | `undefined` | - |
| `elements` | `Iterable`<T\> | [] | Initial elements to build into the tree |

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:39](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L39)

## Properties

### array

• `Protected` **array**: `T`[]

The internal array used to store elements and aggregation nodes

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:27](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L27)

___

### combine

• `Protected` **combine**: [CombineFn](../wiki/Home#combinefn)<T, T\>

The function used to aggregate elements

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:31](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L31)

___

### length

• `Protected` **length**: `number`

The used length (size) of our internal array

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:35](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L35)

___

### level

• `Protected` **level**: `number`

The start index for the lowest level

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:39](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L39)

___

### MAX\_SIZE

▪ `Static` `Readonly` **MAX\_SIZE**: `number`

The maximum number of elements that can be added.

n elements require 2^⌈log2(2n)⌉ - 1 memory:

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:23](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L23)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[size](../wiki/Interface:%20SegmentTree#size)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:123](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L123)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Return an iterator through the elements

#### Returns

`Iterator`<T, any, undefined\>

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[[Symbol.iterator]](../wiki/Interface:%20SegmentTree#%5Bsymbol.iterator%5D)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:130](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L130)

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

[src/segmentTree/levelOrderSegmentTree.ts:160](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L160)

___

### build

▸ `Protected` **build**(`elements`): `void`

A helper method used to build the tree

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `elements` | `Iterable`<T\> \| [Collection](../wiki/Interface:%20Collection)<T\> | The initial set of elements to add into the tree |

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:180](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L180)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[clear](../wiki/Interface:%20SegmentTree#clear)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:54](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L54)

___

### grow

▸ `Protected` **grow**(): `void`

Shift the tree down a level

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:227](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L227)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the last element

#### Returns

`undefined` \| `T`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[pop](../wiki/Interface:%20SegmentTree#pop)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:60](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L60)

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

[src/segmentTree/levelOrderSegmentTree.ts:77](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L77)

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

[src/segmentTree/levelOrderSegmentTree.ts:95](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L95)

___

### shrink

▸ `Protected` **shrink**(): `void`

Shift the tree to the highest non-full level

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:256](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L256)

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

[src/segmentTree/levelOrderSegmentTree.ts:136](https://github.com/havelessbemore/dastal/blob/351eddf/src/segmentTree/levelOrderSegmentTree.ts#L136)
