# Class: BinaryMaxHeap<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

* [*BinaryHeap*](../wiki/Class:%20BinaryHeap)<T\>

  ↳ **BinaryMaxHeap**

## Constructors

### constructor

\+ **new BinaryMaxHeap**<T\>(`comparator`: [*Comparator*](../wiki/Interface:%20Comparator)<T\>, `array?`: T[]): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Default value |
| :------ | :------ | :------ |
| `comparator` | [*Comparator*](../wiki/Interface:%20Comparator)<T\> | - |
| `array` | T[] | [] |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:6](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L6)

## Properties

### \_comparator

• `Protected` **\_comparator**: [*Comparator*](../wiki/Interface:%20Comparator)<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap).[_comparator](../wiki/Class:%20BinaryHeap#_comparator)

Defined in: [structures/heap/binaryHeap.ts:6](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L6)

___

### array

• `Protected` **array**: T[]= []

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap).[array](../wiki/Class:%20BinaryHeap#array)

## Accessors

### size

• get **size**(): *number*

**Returns:** *number*

Defined in: [structures/heap/binaryHeap.ts:116](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L116)

## Methods

### ate

▸ `Protected`**ate**(`a`: T, `b`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `a` | T |
| `b` | T |

**Returns:** *boolean*

Overrides: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryMaxHeap.ts:6](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryMaxHeap.ts#L6)

___

### clear

▸ **clear**(): *void*

**Returns:** *void*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:15](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L15)

___

### comparator

▸ **comparator**(): [*Comparator*](../wiki/Interface:%20Comparator)<T\>

**Returns:** [*Comparator*](../wiki/Interface:%20Comparator)<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:19](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L19)

___

### contains

▸ **contains**(`element`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:23](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L23)

___

### delete

▸ **delete**(`element`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:27](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L27)

___

### heapify

▸ **heapify**(...`iterables`: *Iterable*<T\>[]): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `...iterables` | *Iterable*<T\>[] |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Overrides: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryMaxHeap.ts:10](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryMaxHeap.ts#L10)

___

### merge

▸ **merge**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:46](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L46)

___

### peek

▸ **peek**(): *undefined* \| T

**Returns:** *undefined* \| T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:54](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L54)

___

### pop

▸ **pop**(): *undefined* \| T

**Returns:** *undefined* \| T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:58](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L58)

___

### push

▸ **push**(`value`: T): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *void*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:78](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L78)

___

### pushPop

▸ **pushPop**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:87](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L87)

___

### replace

▸ **replace**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:101](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L101)

___

### toArray

▸ **toArray**(): T[]

**Returns:** T[]

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:131](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L131)

___

### update

▸ **update**(`element`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `element` | T |

**Returns:** *boolean*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:120](https://github.com/havelessbemore/dastal/blob/5fab342/src/structures/heap/binaryHeap.ts#L120)
