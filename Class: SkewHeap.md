# Class: SkewHeap<T\>

A skew heap is a heap implemented as a binary tree
([source](https://en.wikipedia.org/wiki/Skew_heap)).

A skew heap is a self-adjusting heap which attempts to maintain balance
by unconditionally swapping all nodes in the merge path when merging two heaps. Every
operation that modifies the heap (e.g. push, pop, merge) is considered a merge and is done
by using a skew heap merge.

Skew heaps can merge more quickly than binary heaps. This can seem contradictory, since
skew heaps have no structural constraints and no guarantee that the height of the tree is
logarithmic (i.e. balanced). However, amortized complexity analysis can demonstrate that
all operations on a skew heap can be done in O(log(n). More specifically, the
amortized complexity is known to be log<sub>φ</sub>(n) where φ is the golden ratio. This is
approximately 1.44*log<sub>2</sub>(n).

#### Complexity

| Property | Average  | Worst |
| :------- | :------  | :---- |
| Space    | O(n)     | O(n)
| Push     | O(log n) | O(log n)
| Peek     | O(1)	 | O(1)
| Pop      | O(log n) | O(log n)
| Search   | O(n)     | O(n)

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [Heap](../wiki/Interface:%20Heap)<T\>

## Constructors

### constructor

• **new SkewHeap**<T\>(`compareFn`, `elements?`)

Instantiate a heap.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the heap with. |

#### Defined in

[src/heap/skewHeap.ts:47](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L47)

## Properties

### compare

• `Protected` **compare**: [CompareFn](../wiki/Home#comparefn)<T\>

The function to determine the order of elements.

#### Defined in

[src/heap/skewHeap.ts:39](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L39)

___

### length

• `Protected` **length**: `number`

The number of elements in the list.

#### Defined in

[src/heap/skewHeap.ts:43](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L43)

___

### root

• `Protected` **root**: `undefined` \| [BinaryTreeNode](../wiki/Interface:%20BinaryTreeNode)<T\>

The node at the "top" of the heap.

#### Defined in

[src/heap/skewHeap.ts:47](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L47)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[size](../wiki/Interface:%20Heap#size)

#### Defined in

[src/heap/skewHeap.ts:168](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L168)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

Receive an iterator through the list.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterator`<T, any, undefined\>

An iterator through the list

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[[Symbol.iterator]](../wiki/Interface:%20Heap#%5Bsymbol.iterator%5D)

#### Defined in

[src/heap/skewHeap.ts:194](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L194)

___

### addAll

▸ **addAll**(`elements`): `number`

Insert a set of elements into the heap.

#### Parameters

| Name | Type |
| :------ | :------ |
| `elements` | `Iterable`<T\> |

#### Returns

`number`

The new size of the list.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[addAll](../wiki/Interface:%20Heap#addall)

#### Defined in

[src/heap/skewHeap.ts:60](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L60)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[clear](../wiki/Interface:%20Heap#clear)

#### Defined in

[src/heap/skewHeap.ts:75](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L75)

___

### comparator

▸ **comparator**(): [CompareFn](../wiki/Home#comparefn)<T\>

#### Returns

[CompareFn](../wiki/Home#comparefn)<T\>

The function with which elements are sorted

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[comparator](../wiki/Interface:%20Heap#comparator)

#### Defined in

[src/heap/skewHeap.ts:80](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L80)

___

### contains

▸ **contains**(`element`): `boolean`

Check if an element is in the heap.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`boolean`

`true` if the element was found, otherwise `false`.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[contains](../wiki/Interface:%20Heap#contains)

#### Defined in

[src/heap/skewHeap.ts:84](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L84)

___

### delete

▸ **delete**(`element`): `boolean`

Delete an element from the heap.

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |

#### Returns

`boolean`

`true` if the element was found and deleted, otherwise `false`.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[delete](../wiki/Interface:%20Heap#delete)

#### Defined in

[src/heap/skewHeap.ts:93](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L93)

___

### merge

▸ **merge**(`heap`): [SkewHeap](../wiki/Class:%20SkewHeap)<T\>

Join with a different heap and modify the existing heap to
contain elements of both. Does not modify the input.

#### Parameters

| Name | Type |
| :------ | :------ |
| `heap` | [Heap](../wiki/Interface:%20Heap)<T\> |

#### Returns

[SkewHeap](../wiki/Class:%20SkewHeap)<T\>

The heap.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[merge](../wiki/Interface:%20Heap#merge)

#### Defined in

[src/heap/skewHeap.ts:118](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L118)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the top of the heap.

#### Returns

`undefined` \| `T`

The element at the top of the heap or `undefined` if empty.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[peek](../wiki/Interface:%20Heap#peek)

#### Defined in

[src/heap/skewHeap.ts:133](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L133)

___

### pop

▸ **pop**(): `undefined` \| `T`

Remove the top of the heap (AKA extract).

#### Returns

`undefined` \| `T`

The element at the top of the heap or `undefined` if empty.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[pop](../wiki/Interface:%20Heap#pop)

#### Defined in

[src/heap/skewHeap.ts:137](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L137)

___

### push

▸ **push**(`value`): `number`

Inserts an element into the heap (AKA insert, add).

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

#### Returns

`number`

The new size of the heap.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[push](../wiki/Interface:%20Heap#push)

#### Defined in

[src/heap/skewHeap.ts:147](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L147)

___

### pushPop

▸ **pushPop**(`value`): `T`

Insert an element and then remove the top of the heap.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

#### Returns

`T`

The element at the top of the heap.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[pushPop](../wiki/Interface:%20Heap#pushpop)

#### Defined in

[src/heap/skewHeap.ts:152](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L152)

___

### replace

▸ **replace**(`value`): `undefined` \| `T`

Remove the top of the heap and then insert a new element (AKA popPush).

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

#### Returns

`undefined` \| `T`

The element at the top of the heap or `undefined` if empty.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[replace](../wiki/Interface:%20Heap#replace)

#### Defined in

[src/heap/skewHeap.ts:157](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L157)

___

### sorted

▸ **sorted**(): `Iterable`<T\>

Iterate through the heap in sorted order.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

#### Returns

`Iterable`<T\>

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[sorted](../wiki/Interface:%20Heap#sorted)

#### Defined in

[src/heap/skewHeap.ts:172](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L172)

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

`true` if curElement was found and updated, otherwise `false`.

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[update](../wiki/Interface:%20Heap#update)

#### Defined in

[src/heap/skewHeap.ts:200](https://github.com/havelessbemore/dastal/blob/5081892/src/heap/skewHeap.ts#L200)
