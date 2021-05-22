# Class: SkewHeap<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Heap*](../wiki/Interface:%20Heap)<T\>

## Constructors

### constructor

\+ **new SkewHeap**<T\>(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>, `elements?`: *Iterable*<T\>): [*SkewHeap*](../wiki/Class:%20SkewHeap)<T\>

Instantiate a heap.

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [*CompareFn*](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `elements?` | *Iterable*<T\> | A set of elements to initialize the list with. |

**Returns:** [*SkewHeap*](../wiki/Class:%20SkewHeap)<T\>

Defined in: src/heap/skewHeap.ts:23

## Properties

### compare

• `Protected` **compare**: [*CompareFn*](../wiki/Home#comparefn)<T\>

The function to determine the order of elements.

Defined in: src/heap/skewHeap.ts:15

___

### length

• `Protected` **length**: *number*

The number of elements in the list.

Defined in: src/heap/skewHeap.ts:19

___

### root

• `Protected` **root**: *undefined* \| *BinaryTreeNode*<T\>

The node at the "top" of the heap.

Defined in: src/heap/skewHeap.ts:23

## Accessors

### size

• get **size**(): *number*

The number of elements in the heap.

**Returns:** *number*

Implementation of: [Heap](../wiki/Interface:%20Heap).[size](../wiki/Interface:%20Heap#size)

Defined in: src/heap/skewHeap.ts:140

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Iterate through the heap in sorted order.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the heap.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:150

___

### addAll

▸ **addAll**(`elements`: *Iterable*<T\>): *number*

Insert a set of elements into the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `elements` | *Iterable*<T\> |

**Returns:** *number*

The new size of the list.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:36

___

### clear

▸ **clear**(): *void*

Remove all elements.

**Returns:** *void*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:43

___

### comparator

▸ **comparator**(): [*CompareFn*](../wiki/Home#comparefn)<T\>

**Returns:** [*CompareFn*](../wiki/Home#comparefn)<T\>

The function with which elements are sorted

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:48

___

### contains

▸ **contains**(`element`: T): *boolean*

Check if an element is in the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

`true` if the element was found, otherwise `false`.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:52

___

### delete

▸ **delete**(`element`: T): *boolean*

Delete an element from the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

`true` if the element was found and deleted, otherwise `false`.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:61

___

### dump

▸ **dump**(): *Iterable*<T\>

Iterate through the heap.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterable*<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:86

___

### merge

▸ **merge**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*SkewHeap*](../wiki/Class:%20SkewHeap)<T\>

Join with a different heap and modify the existing heap to
contain elements of both. Does not modify the input.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*SkewHeap*](../wiki/Class:%20SkewHeap)<T\>

The new heap size.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:92

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the top of the heap.

**Returns:** *undefined* \| T

The element at the top of the heap or `undefined` if empty.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:105

___

### pop

▸ **pop**(): *undefined* \| T

Remove the top of the heap (AKA extract).

**Returns:** *undefined* \| T

The element at the top of the heap or `undefined` if empty.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:109

___

### push

▸ **push**(`value`: T): *number*

Inserts an element into the heap (AKA insert, add).

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *number*

The new size of the heap.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:119

___

### pushPop

▸ **pushPop**(`value`: T): T

Insert an element and then remove the top of the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

The element at the top of the heap.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:124

___

### replace

▸ **replace**(`value`: T): *undefined* \| T

Remove the top of the heap and then insert a new element (AKA popPush).

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *undefined* \| T

The element at the top of the heap or `undefined` if empty.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:129

___

### update

▸ **update**(`curElement`: T, `newElement`: T): *boolean*

Update a specific element.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `curElement` | T |
| `newElement` | T |

**Returns:** *boolean*

`true` if curElement was found and updated, otherwise `false`.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: src/heap/skewHeap.ts:165
