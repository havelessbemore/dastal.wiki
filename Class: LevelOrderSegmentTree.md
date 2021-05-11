# Class: LevelOrderSegmentTree<T\>

A [SegmentTree](../wiki/Interface:%20SegmentTree) with entries stored in level-order traversal.
Memory usage: n elements require between 2n-1 to 4(n-1)-1 entries

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*SegmentTree*](../wiki/Interface:%20SegmentTree)<T\>

## Constructors

### constructor

\+ **new LevelOrderSegmentTree**<T\>(`combine`: [*CombineFn*](../wiki/Interface:%20CombineFn)<T\>, `values?`: *Iterable*<T\>): [*LevelOrderSegmentTree*](../wiki/Class:%20LevelOrderSegmentTree)<T\>

Construct a new [SegmentTree](../wiki/Interface:%20SegmentTree)

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `combine` | [*CombineFn*](../wiki/Interface:%20CombineFn)<T\> | - | - |
| `values` | *Iterable*<T\> | [] | Initial elements to build into the tree |

**Returns:** [*LevelOrderSegmentTree*](../wiki/Class:%20LevelOrderSegmentTree)<T\>

Defined in: src/segmentTree/levelOrderSegmentTree.ts:39

## Properties

### array

• `Protected` **array**: T[]

The internal array used to store elements and aggregation nodes

Defined in: src/segmentTree/levelOrderSegmentTree.ts:24

___

### combine

• `Protected` **combine**: [*CombineFn*](../wiki/Interface:%20CombineFn)<T\>

The function used to aggregate elements

Defined in: src/segmentTree/levelOrderSegmentTree.ts:29

___

### length

• `Protected` **length**: *number*

The used length (size) of our internal array

Defined in: src/segmentTree/levelOrderSegmentTree.ts:34

___

### level

• `Protected` **level**: *number*

The start index for the lowest level

Defined in: src/segmentTree/levelOrderSegmentTree.ts:39

___

### MAX\_SIZE

▪ `Static` `Readonly` **MAX\_SIZE**: ``2147483648``= 2147483648

The maximum number of elements that can be added.

According to [ECMA-262](https://tc39.es/ecma262/#array-index):
   0 <= array.length <= 2^32 - 1

So since n elements require 2^⌊log2(2n)⌋ - 1 memory:
   0 <= size <= 2^31

Defined in: src/segmentTree/levelOrderSegmentTree.ts:19

## Accessors

### size

• get **size**(): *number*

The number of values in the tree
   0 <= size <= [MAX_SIZE](../wiki/Class:%20LevelOrderSegmentTree#max_size)

**Returns:** *number*

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree).[size](../wiki/Interface:%20SegmentTree#size)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:228

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Return an iterator that iterates through the values

**Returns:** *Iterator*<T, any, undefined\>

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:235

___

### build

▸ `Protected`**build**(`values`: *Iterable*<T\> \| T[]): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `values` | *Iterable*<T\> \| T[] |

**Returns:** *void*

Defined in: src/segmentTree/levelOrderSegmentTree.ts:55

___

### clear

▸ **clear**(): *void*

Remove all elements

**Returns:** *void*

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:139

___

### grow

▸ `Protected`**grow**(): *void*

Shift the tree down a level

**Returns:** *void*

Defined in: src/segmentTree/levelOrderSegmentTree.ts:91

___

### pop

▸ **pop**(): *undefined* \| T

Remove the last added value

**Returns:** *undefined* \| T

The last added value or `undefined` if empty.

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:150

___

### push

▸ **push**(`value`: T): *void*

Insert the given value into the end of the tree

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | T | The value to be inserted |

**Returns:** *void*

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:172

___

### query

▸ **query**(`min`: *number*, `max`: *number*): T

Get the aggregated information for values in a given range

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | *number* | The start of the range, inclusive |
| `max` | *number* | The end of the range, exclusive |

**Returns:** T

The aggregated information for values in range [min, max)

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:196

___

### shrink

▸ `Protected`**shrink**(): *void*

Shift the tree up a level

**Returns:** *void*

Defined in: src/segmentTree/levelOrderSegmentTree.ts:115

___

### update

▸ **update**(`min`: *number*, `max`: *number*, `transform`: (`value`: T, `index`: *number*) => T): *void*

Update values in a given range

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | *number* | The start of the range, inclusive |
| `max` | *number* | The end of the range, exclusive |
| `transform` | (`value`: T, `index`: *number*) => T | The callback function doing the updating |

**Returns:** *void*

Implementation of: [SegmentTree](../wiki/Interface:%20SegmentTree)

Defined in: src/segmentTree/levelOrderSegmentTree.ts:248
