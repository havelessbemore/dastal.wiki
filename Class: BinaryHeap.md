# Class: BinaryHeap<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

* **BinaryHeap**

  ↳ [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)

  ↳ [*BinaryMinHeap*](../wiki/Class:%20BinaryMinHeap)

## Implements

* [*Heap*](../wiki/Interface:%20Heap)<T\>

## Constructors

### constructor

\+ **new BinaryHeap**<T\>(`comparator`: [*Comparator*](../wiki/Interface:%20Comparator)<T\>, `array?`: T[]): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Default value |
| :------ | :------ | :------ |
| `comparator` | [*Comparator*](../wiki/Interface:%20Comparator)<T\> | - |
| `array` | T[] | [] |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Defined in: [structures/heap/binaryHeap.ts:6](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L6)

## Properties

### \_comparator

• `Protected` **\_comparator**: [*Comparator*](../wiki/Interface:%20Comparator)<T\>

Defined in: [structures/heap/binaryHeap.ts:6](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L6)

___

### array

• `Protected` **array**: T[]= []

## Accessors

### size

• get **size**(): *number*

**Returns:** *number*

Implementation of: [Heap](../wiki/Interface:%20Heap).[size](../wiki/Interface:%20Heap#size)

Defined in: [structures/heap/binaryHeap.ts:116](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L116)

## Methods

### ate

▸ `Protected` `Abstract`**ate**(`a`: T, `b`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `a` | T |
| `b` | T |

**Returns:** *boolean*

Defined in: [structures/heap/binaryHeap.ts:12](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L12)

___

### clear

▸ **clear**(): *void*

**Returns:** *void*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:15](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L15)

___

### comparator

▸ **comparator**(): [*Comparator*](../wiki/Interface:%20Comparator)<T\>

**Returns:** [*Comparator*](../wiki/Interface:%20Comparator)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:19](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L19)

___

### contains

▸ **contains**(`element`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Defined in: [structures/heap/binaryHeap.ts:23](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L23)

___

### delete

▸ **delete**(`element`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Defined in: [structures/heap/binaryHeap.ts:27](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L27)

___

### heapify

▸ `Abstract`**heapify**(...`iterables`: *Iterable*<T\>[]): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `...iterables` | *Iterable*<T\>[] |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:13](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L13)

___

### merge

▸ **merge**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:46](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L46)

___

### peek

▸ **peek**(): *undefined* \| T

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:54](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L54)

___

### pop

▸ **pop**(): *undefined* \| T

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:58](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L58)

___

### push

▸ **push**(`value`: T): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *void*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:78](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L78)

___

### pushPop

▸ **pushPop**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:87](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L87)

___

### replace

▸ **replace**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:101](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L101)

___

### toArray

▸ **toArray**(): T[]

**Returns:** T[]

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:131](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L131)

___

### update

▸ **update**(`element`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Defined in: [structures/heap/binaryHeap.ts:120](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L120)
