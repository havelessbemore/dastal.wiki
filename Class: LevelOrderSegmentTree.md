# Class: LevelOrderSegmentTree<T\>

A [SegmentTree](../wiki/Interface:%20SegmentTree) with entries stored in level-order traversal.

Memory usage: n elements require n - 1 + 2**(⌊log<sub>2</sub>(n-1)⌋ + 1) space.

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

[src/segmentTree/levelOrderSegmentTree.ts:34](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L34)

## Properties

### array

• `Protected` **array**: `T`[]

The internal array used to store elements and aggregation nodes

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:22](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L22)

___

### combine

• `Protected` **combine**: [CombineFn](../wiki/Home#combinefn)<T, T\>

The function used to aggregate elements

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:26](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L26)

___

### length

• `Protected` **length**: `number`

The used length (size) of our internal array

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:30](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L30)

___

### level

• `Protected` **level**: `number`

The start index for the lowest level

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:34](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L34)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[size](../wiki/Interface:%20SegmentTree#size)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:118](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L118)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Return an iterator through the elements

#### Returns

`Iterator`<T, any, undefined\>

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[[Symbol.iterator]](../wiki/Interface:%20SegmentTree#%5Bsymbol.iterator%5D)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:125](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L125)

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

[src/segmentTree/levelOrderSegmentTree.ts:155](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L155)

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

[src/segmentTree/levelOrderSegmentTree.ts:175](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L175)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[clear](../wiki/Interface:%20SegmentTree#clear)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:49](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L49)

___

### grow

▸ `Protected` **grow**(): `void`

Shift the tree down a level

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:224](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L224)

___

### pop

▸ **pop**(): `undefined` \| `T`

Retrieves and removes the last element

#### Returns

`undefined` \| `T`

#### Implementation of

[SegmentTree](../wiki/Interface:%20SegmentTree).[pop](../wiki/Interface:%20SegmentTree#pop)

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:55](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L55)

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

[src/segmentTree/levelOrderSegmentTree.ts:72](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L72)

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

[src/segmentTree/levelOrderSegmentTree.ts:90](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L90)

___

### shrink

▸ `Protected` **shrink**(): `void`

Shift the tree to the highest non-full level

#### Returns

`void`

#### Defined in

[src/segmentTree/levelOrderSegmentTree.ts:254](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L254)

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

[src/segmentTree/levelOrderSegmentTree.ts:131](https://github.com/havelessbemore/dastal/blob/5081892/src/segmentTree/levelOrderSegmentTree.ts#L131)
