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

\+ **new BinaryHeap**<T\>(`comparator`: *Comparator*<T\>, `array?`: T[]): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Default value |
| :------ | :------ | :------ |
| `comparator` | *Comparator*<T\> | - |
| `array` | T[] | [] |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Defined in: [structures/heap/binaryHeap.ts:5](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L5)

## Properties

### \_comparator

• `Protected` **\_comparator**: *Comparator*<T\>

Defined in: [structures/heap/binaryHeap.ts:5](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L5)

___

### array

• `Protected` **array**: T[]= []

## Accessors

### size

• get **size**(): *number*

**Returns:** *number*

Implementation of: [Heap](../wiki/Interface:%20Heap).[size](../wiki/Interface:%20Heap#size)

Defined in: [structures/heap/binaryHeap.ts:101](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L101)

## Methods

### \_bubbleUp

▸ `Protected`**_bubbleUp**(`index`: *number*, `array`: T[]): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `array` | T[] |

**Returns:** *void*

Defined in: [structures/heap/binaryHeap.ts:105](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L105)

___

### \_heapify

▸ `Protected`**_heapify**(`array`: T[]): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `array` | T[] |

**Returns:** *void*

Defined in: [structures/heap/binaryHeap.ts:15](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L15)

___

### \_sinkDown

▸ `Protected`**_sinkDown**(`index`: *number*, `array`: T[]): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `array` | T[] |

**Returns:** *void*

Defined in: [structures/heap/binaryHeap.ts:126](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L126)

___

### ate

▸ `Protected` `Abstract`**ate**(`a`: T, `b`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `a` | T |
| `b` | T |

**Returns:** *boolean*

Defined in: [structures/heap/binaryHeap.ts:11](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L11)

___

### clear

▸ **clear**(): *void*

**Returns:** *void*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:22](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L22)

___

### comparator

▸ **comparator**(): *Comparator*<T\>

**Returns:** *Comparator*<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:26](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L26)

___

### heapify

▸ `Abstract`**heapify**(`arr`: *Iterable*<T\>): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `arr` | *Iterable*<T\> |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:12](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L12)

___

### meld

▸ `Abstract`**meld**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:13](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L13)

___

### merge

▸ **merge**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:30](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L30)

___

### peek

▸ **peek**(): *undefined* \| T

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:39](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L39)

___

### pop

▸ **pop**(): *undefined* \| T

**Returns:** *undefined* \| T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:43](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L43)

___

### push

▸ **push**(`value`: T): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *void*

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:63](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L63)

___

### pushPop

▸ **pushPop**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:72](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L72)

___

### replace

▸ **replace**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:86](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L86)

___

### toArray

▸ **toArray**(): T[]

**Returns:** T[]

Implementation of: [Heap](../wiki/Interface:%20Heap)

Defined in: [structures/heap/binaryHeap.ts:157](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L157)
