# Class: AVLTree<T\>

An AVL tree is a self-balancing binary search tree ([source](https://en.wikipedia.org/wiki/AVL_tree)).

It is named after inventors Georgy Adelson-Velsky and Evgenii Landis and was the first such
data structure to be invented. In an AVL tree, the heights of the two child
subtrees of any node differ by at most one; if at any time they differ by more
than one, rebalancing is done to restore this property.

Lookup, insertion, and deletion all take O(log(n)) time in both the average and worst cases,
where n is the number of nodes in the tree prior to the operation. Insertions and deletions
may require the tree to be rebalanced by one or more tree rotations.

AVL trees are often compared with red–black trees as both take O(log(n))
time for the basic operations. For lookup-intensive applications, AVL trees are
faster than red–black trees because they are more strictly balanced.
Similar to red–black trees, AVL trees are height-balanced.

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [SortedTree](../wiki/Interface:%20SortedTree)<T\>

## Constructors

### constructor

• **new AVLTree**<T\>(`compareFn`, `elements?`)

Instantiate a tree.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the tree with. |

#### Defined in

[src/tree/avlTree.ts:56](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L56)

• **new AVLTree**<T\>(`compareFn`, `allowDuplicates`, `elements?`)

Instantiate a tree.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `allowDuplicates` | `boolean` | Whether to allow duplicates |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the tree with. |

#### Defined in

[src/tree/avlTree.ts:63](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L63)

## Properties

### compare

• `Protected` **compare**: [CompareFn](../wiki/Home#comparefn)<T\>

The function to determine the order of elements.

#### Defined in

[src/tree/avlTree.ts:41](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L41)

___

### dupeWeight

• `Protected` **dupeWeight**: `number`

Indicates how to handle duplicates:
- < 0 : Add to left subtree
- = 0 : Do now allow duplicates
- > 0 : Add to right subtree

#### Defined in

[src/tree/avlTree.ts:48](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L48)

___

### length

• `Protected` **length**: `number`

The number of elements in the list.

#### Defined in

[src/tree/avlTree.ts:52](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L52)

___

### root

• `Protected` **root**: [AVLTreeNode](../wiki/Interface:%20AVLTreeNode)<T\>

The root of the tree.

#### Defined in

[src/tree/avlTree.ts:56](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L56)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[size](../wiki/Interface:%20SortedTree#size)

#### Defined in

[src/tree/avlTree.ts:180](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L180)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Receive an iterator through the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterator`<T, any, undefined\>

An iterator through the list

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[[Symbol.iterator]](../wiki/Interface:%20SortedTree#%5Bsymbol.iterator%5D)

#### Defined in

[src/tree/avlTree.ts:196](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L196)

___

### add

▸ **add**(`element`): [AVLTree](../wiki/Class:%20AVLTree)<T\>

Inserts an element into the tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

[AVLTree](../wiki/Class:%20AVLTree)<T\>

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[add](../wiki/Interface:%20SortedTree#add)

#### Defined in

[src/tree/avlTree.ts:88](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L88)

___

### build

▸ `Protected` **build**(`obj`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `Iterable`<T\> |

#### Returns

`void`

#### Defined in

[src/tree/avlTree.ts:210](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L210)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[clear](../wiki/Interface:%20SortedTree#clear)

#### Defined in

[src/tree/avlTree.ts:120](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L120)

___

### comparator

▸ **comparator**(): [CompareFn](../wiki/Home#comparefn)<T\>

#### Returns

[CompareFn](../wiki/Home#comparefn)<T\>

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[comparator](../wiki/Interface:%20SortedTree#comparator)

#### Defined in

[src/tree/avlTree.ts:125](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L125)

___

### delete

▸ **delete**(`element`): `boolean`

Delete an element from the tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`boolean`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[delete](../wiki/Interface:%20SortedTree#delete)

#### Defined in

[src/tree/avlTree.ts:129](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L129)

___

### has

▸ **has**(`element`): `boolean`

Check if an element is in the tree.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`boolean`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[has](../wiki/Interface:%20SortedTree#has)

#### Defined in

[src/tree/avlTree.ts:140](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L140)

___

### max

▸ **max**(): `undefined` \| `T`

Get the maximum element.

#### Returns

`undefined` \| `T`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[max](../wiki/Interface:%20SortedTree#max)

#### Defined in

[src/tree/avlTree.ts:144](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L144)

___

### min

▸ **min**(): `undefined` \| `T`

Get the minimum element.

#### Returns

`undefined` \| `T`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[min](../wiki/Interface:%20SortedTree#min)

#### Defined in

[src/tree/avlTree.ts:148](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L148)

___

### pop

▸ **pop**(): `undefined` \| `T`

Remove the maximum element.

#### Returns

`undefined` \| `T`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[pop](../wiki/Interface:%20SortedTree#pop)

#### Defined in

[src/tree/avlTree.ts:152](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L152)

___

### shift

▸ **shift**(): `undefined` \| `T`

Remove the minimum element.

#### Returns

`undefined` \| `T`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[shift](../wiki/Interface:%20SortedTree#shift)

#### Defined in

[src/tree/avlTree.ts:166](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L166)

___

### sorted

▸ **sorted**(): `Iterable`<T\>

Iterate through the tree in sorted order (i.e in-order traversal).

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterable`<T\>

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[sorted](../wiki/Interface:%20SortedTree#sorted)

#### Defined in

[src/tree/avlTree.ts:184](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L184)

___

### update

▸ **update**(`curElement`, `newElement`): `boolean`

Update a specific element.

#### Parameters

| Name | Type |
| :------ | :------ |
| `curElement` | `T` |
| `newElement` | `T` |

#### Returns

`boolean`

#### Implementation of

[SortedTree](../wiki/Interface:%20SortedTree).[update](../wiki/Interface:%20SortedTree#update)

#### Defined in

[src/tree/avlTree.ts:202](https://github.com/havelessbemore/dastal/blob/d5a812e/src/tree/avlTree.ts#L202)
