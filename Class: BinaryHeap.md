# Class: BinaryHeap<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

* [*Heap*](../wiki/Interface:%20Heap)<T\>

## Constructors

### constructor

\+ **new BinaryHeap**<T\>(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>, `elements?`: *Iterable*<T\>): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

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

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Defined in: [src/heap/binaryHeap.ts:18](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L18)

## Properties

### array

• `Protected` **array**: T[]

The array containing every element.

Defined in: [src/heap/binaryHeap.ts:14](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L14)

___

### compare

• `Protected` **compare**: [*CompareFn*](../wiki/Home#comparefn)<T\>

The function to determine the order of elements.

Defined in: [src/heap/binaryHeap.ts:18](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L18)

## Accessors

### size

• get **size**(): *number*

The number of elements in the heap.

**Returns:** *number*

Implementation of: [Heap](../wiki/Interface:%20Heap).[size](../wiki/Interface:%20Heap#size)

Defined in: [src/heap/binaryHeap.ts:170](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L170)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): *Iterator*<T, any, undefined\>

Iterate through the heap in sorted order.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterator*<T, any, undefined\>

An iterator through the heap.

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:180](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L180)

___

### addAll

▸ **addAll**(`elements`: *Iterable*<T\>): *number*

Insert a set of elements into the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `elements` | *Iterable*<T\> |

**Returns:** *number*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:31](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L31)

___

### clear

▸ **clear**(): *void*

Remove all elements.

**Returns:** *void*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:51](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L51)

___

### comparator

▸ **comparator**(): [*CompareFn*](../wiki/Home#comparefn)<T\>

**Returns:** [*CompareFn*](../wiki/Home#comparefn)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:55](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L55)

___

### contains

▸ **contains**(`element`: T): *boolean*

Check if an element is in the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:59](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L59)

___

### delete

▸ **delete**(`element`: T): *boolean*

Delete an element from the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:63](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L63)

___

### dump

▸ **dump**(): *Iterable*<T\>

Iterate through the heap.

**Note:** Unexpected behavior can occur if the collection is modified during iteration.

**Returns:** *Iterable*<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:83](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L83)

___

### merge

▸ **merge**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Join with a different heap and modify the existing heap to
contain elements of both. Does not modify the input.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:89](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L89)

___

### peek

▸ **peek**(): *undefined* \| T

Retrieves, but does not remove, the top of the heap.

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:108](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L108)

___

### pop

▸ **pop**(): *undefined* \| T

Remove the top of the heap (AKA extract).

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:112](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L112)

___

### push

▸ **push**(`value`: T): *number*

Inserts an element into the heap (AKA insert, add).

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *number*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:131](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L131)

___

### pushPop

▸ **pushPop**(`value`: T): T

Insert an element and then remove the top of the heap.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:140](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L140)

___

### replace

▸ **replace**(`value`: T): *undefined* \| T

Remove the top of the heap and then insert a new element (AKA popPush).

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:153](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L153)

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

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [src/heap/binaryHeap.ts:197](https://github.com/havelessbemore/dastal/blob/dba59a5/src/heap/binaryHeap.ts#L197)
