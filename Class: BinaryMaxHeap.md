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

\+ **new BinaryMaxHeap**<T\>(`comparator`: *Comparator*<T\>, `array?`: T[]): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type | Default value |
| :------ | :------ | :------ |
| `comparator` | *Comparator*<T\> | - |
| `array` | T[] | [] |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:5](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L5)

## Properties

### \_comparator

• `Protected` **\_comparator**: *Comparator*<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap).[_comparator](../wiki/Class:%20BinaryHeap#_comparator)

Defined in: [structures/heap/binaryHeap.ts:5](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L5)

___

### array

• `Protected` **array**: T[]= []

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap).[array](../wiki/Class:%20BinaryHeap#array)

## Accessors

### size

• get **size**(): *number*

**Returns:** *number*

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

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:105](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L105)

___

### \_heapify

▸ `Protected`**_heapify**(`array`: T[]): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `array` | T[] |

**Returns:** *void*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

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

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:126](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L126)

___

### ate

▸ `Protected`**ate**(`a`: T, `b`: T): *boolean*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `a` | T |
| `b` | T |

**Returns:** *boolean*

Overrides: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryMaxHeap.ts:5](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryMaxHeap.ts#L5)

___

### clear

▸ **clear**(): *void*

**Returns:** *void*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:22](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L22)

___

### comparator

▸ **comparator**(): *Comparator*<T\>

**Returns:** *Comparator*<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:26](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L26)

___

### heapify

▸ **heapify**(`iterable`: *Iterable*<T\>): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `iterable` | *Iterable*<T\> |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Overrides: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryMaxHeap.ts:9](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryMaxHeap.ts#L9)

___

### meld

▸ **meld**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Overrides: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryMaxHeap.ts:15](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryMaxHeap.ts#L15)

___

### merge

▸ **merge**(`heap`: [*Heap*](../wiki/Interface:%20Heap)<T\>): [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `heap` | [*Heap*](../wiki/Interface:%20Heap)<T\> |

**Returns:** [*BinaryMaxHeap*](../wiki/Class:%20BinaryMaxHeap)<T\>

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:30](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L30)

___

### peek

▸ **peek**(): *undefined* \| T

**Returns:** *undefined* \| T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:39](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L39)

___

### pop

▸ **pop**(): *undefined* \| T

**Returns:** *undefined* \| T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:43](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L43)

___

### push

▸ **push**(`value`: T): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** *void*

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:63](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L63)

___

### pushPop

▸ **pushPop**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:72](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L72)

___

### replace

▸ **replace**(`value`: T): T

#### Parameters:

| Name | Type |
| :------ | :------ |
| `value` | T |

**Returns:** T

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:86](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L86)

___

### toArray

▸ **toArray**(): T[]

**Returns:** T[]

Inherited from: [BinaryHeap](../wiki/Class:%20BinaryHeap)

Defined in: [structures/heap/binaryHeap.ts:157](https://github.com/havelessbemore/dastal/blob/cbab567/src/structures/heap/binaryHeap.ts#L157)
