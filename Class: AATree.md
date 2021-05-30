# Class: AATree<T\>

An AA tree is a form of balanced tree used for storing and retrieving ordered data efficiently
([source](https://en.wikipedia.org/wiki/AA_tree)).

AA trees are named for Arne Andersson, their inventor. They are a variation of the red–black tree,
which supports efficient addition and deletion of entries. Unlike red–black trees, additional
constraints on the balancing mechanism greatly simplifies the implementation as well as
maintenance operations; While a red–black tree needs to consider seven different shapes
to properly balance the tree, an AA tree only needs to consider two shapes.

The performance of an AA tree is equivalent to the performance of a red–black tree.
While an AA tree makes more rotations than a red-black tree, the simpler algorithms
tend to be faster, which balances out to similar performance. A red-black tree is
more consistent in its performance, but an AA tree tends to be flatter, which results
in slightly faster search times.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [*SortedTree*](../wiki/Interface:%20SortedTree)<T\>

## Constructors

### constructor

\+ **new AATree**<T\>(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>, `elements?`: *Iterable*<T\>): [*AATree*](../wiki/Class:%20AATree)<T\>

Instantiate a tree.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [*CompareFn*](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `elements?` | *Iterable*<T\> | A set of elements to initialize the tree with. |

**Returns:** [*AATree*](../wiki/Class:%20AATree)<T\>

Defined in: [src/tree/aaTree.ts:54](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L54)

\+ **new AATree**<T\>(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>, `allowDuplicates`: *boolean*, `elements?`: *Iterable*<T\>): [*AATree*](../wiki/Class:%20AATree)<T\>

Instantiate a tree.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [*CompareFn*](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `allowDuplicates` | *boolean* | Whether to allow duplicates |
| `elements?` | *Iterable*<T\> | A set of elements to initialize the tree with. |

**Returns:** [*AATree*](../wiki/Class:%20AATree)<T\>

Defined in: [src/tree/aaTree.ts:61](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L61)

## Properties

### compare

• `Protected` **compare**: [*CompareFn*](../wiki/Home#comparefn)<T\>

The function to determine the order of elements.

Defined in: [src/tree/aaTree.ts:39](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L39)

___

### dupeWeight

• `Protected` **dupeWeight**: *number*

Indicates how to handle duplicates:
- < 0 : Add to left subtree
- = 0 : Do now allow duplicates
- > 0 : Add to right subtree

Defined in: [src/tree/aaTree.ts:46](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L46)

___

### length

• `Protected` **length**: *number*

The number of elements in the list.

Defined in: [src/tree/aaTree.ts:50](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L50)

___

### root

• `Protected` **root**: *undefined* \| [*AATreeNode*](../wiki/Interface:%20AATreeNode)<T\>

The node at the "top" of the heap.

Defined in: [src/tree/aaTree.ts:54](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L54)

## Accessors

### size

• get **size**(): *number*

The number of elements in the tree.

**Returns:** *number*

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree).[size](../wiki/Interface:%20SortedTree#size)

Defined in: [src/tree/aaTree.ts:180](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L180)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Receive an iterator through the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the list

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:196](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L196)

___

### add

▸ **add**(`element`: T): *number*

Inserts an element into the tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *number*

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:85](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L85)

___

### build

▸ `Protected` **build**(`obj`: *Iterable*<T\>): *void*

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | *Iterable*<T\> |

**Returns:** *void*

Defined in: [src/tree/aaTree.ts:210](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L210)

___

### clear

▸ **clear**(): *void*

Remove all elements.

**Returns:** *void*

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:114](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L114)

___

### comparator

▸ **comparator**(): [*CompareFn*](../wiki/Home#comparefn)<T\>

**Returns:** [*CompareFn*](../wiki/Home#comparefn)<T\>

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:119](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L119)

___

### contains

▸ **contains**(`element`: T): *boolean*

Check if an element is in the tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:123](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L123)

___

### delete

▸ **delete**(`element`: T): *boolean*

Delete an element from the tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:127](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L127)

___

### max

▸ **max**(): *undefined* \| T

Get the maximum element.

**Returns:** *undefined* \| T

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:140](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L140)

___

### min

▸ **min**(): *undefined* \| T

Get the minimum element.

**Returns:** *undefined* \| T

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:144](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L144)

___

### pop

▸ **pop**(): *undefined* \| T

Remove the maximum element.

**Returns:** *undefined* \| T

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:148](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L148)

___

### shift

▸ **shift**(): *undefined* \| T

Remove the minimum element.

**Returns:** *undefined* \| T

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:164](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L164)

___

### sorted

▸ **sorted**(): *Iterable*<T\>

Iterate through the tree in sorted order (i.e in-order traversal).

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterable*<T\>

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:184](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L184)

___

### update

▸ **update**(`curElement`: T, `newElement`: T): *boolean*

Update a specific element.

#### Parameters

| Name | Type |
| :------ | :------ |
| `curElement` | T |
| `newElement` | T |

**Returns:** *boolean*

Implementation of: [SortedTree](../wiki/Interface:%20SortedTree)

Defined in: [src/tree/aaTree.ts:202](https://github.com/havelessbemore/dastal/blob/99eb870/src/tree/aaTree.ts#L202)
