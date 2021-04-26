# dastal - v1.0.0

## Table of contents

### Classes

- [ArrayList](../wiki/Class:%20ArrayList)
- [ArrayQueue](../wiki/Class:%20ArrayQueue)
- [ArrayStack](../wiki/Class:%20ArrayStack)
- [BinaryHeap](../wiki/Class:%20BinaryHeap)
- [BinaryMaxHeap](../wiki/Class:%20BinaryMaxHeap)
- [BinaryMinHeap](../wiki/Class:%20BinaryMinHeap)
- [HeapQueue](../wiki/Class:%20HeapQueue)
- [LinkedList](../wiki/Class:%20LinkedList)
- [ListQueue](../wiki/Class:%20ListQueue)
- [ListStack](../wiki/Class:%20ListStack)

### Interfaces

- [Comparator](../wiki/Interface:%20Comparator)
- [ComparatorFn](../wiki/Interface:%20ComparatorFn)
- [Heap](../wiki/Interface:%20Heap)
- [LinkedNode](../wiki/Interface:%20LinkedNode)
- [List](../wiki/Interface:%20List)
- [Queue](../wiki/Interface:%20Queue)
- [Sortable](../wiki/Interface:%20Sortable)
- [SortableFn](../wiki/Interface:%20SortableFn)
- [Sorted](../wiki/Interface:%20Sorted)
- [Stack](../wiki/Interface:%20Stack)

## Functions

### bubbleUp

▸ **bubbleUp**<T\>(`index`: *number*, `ate`: (`a`: T, `b`: T) => *boolean*, `array`: T[]): *void*

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `ate` | (`a`: T, `b`: T) => *boolean* |
| `array` | T[] |

**Returns:** *void*

Defined in: [algorithms/heapify.ts:18](https://github.com/havelessbemore/dastal/blob/5fab342/src/algorithms/heapify.ts#L18)

___

### heapify

▸ **heapify**<T\>(`ate`: (`a`: T, `b`: T) => *boolean*, `array`: T[]): *void*

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `ate` | (`a`: T, `b`: T) => *boolean* |
| `array` | T[] |

**Returns:** *void*

Defined in: [algorithms/heapify.ts:11](https://github.com/havelessbemore/dastal/blob/5fab342/src/algorithms/heapify.ts#L11)

___

### maxHeapify

▸ **maxHeapify**<T\>(`comparator`: [*Comparator*](../wiki/Interface:%20Comparator)<T\>, `array`: T[]): *void*

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `comparator` | [*Comparator*](../wiki/Interface:%20Comparator)<T\> |
| `array` | T[] |

**Returns:** *void*

Defined in: [algorithms/heapify.ts:3](https://github.com/havelessbemore/dastal/blob/5fab342/src/algorithms/heapify.ts#L3)

___

### minHeapify

▸ **minHeapify**<T\>(`comparator`: [*Comparator*](../wiki/Interface:%20Comparator)<T\>, `array`: T[]): *void*

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `comparator` | [*Comparator*](../wiki/Interface:%20Comparator)<T\> |
| `array` | T[] |

**Returns:** *void*

Defined in: [algorithms/heapify.ts:7](https://github.com/havelessbemore/dastal/blob/5fab342/src/algorithms/heapify.ts#L7)

___

### sinkDown

▸ **sinkDown**<T\>(`index`: *number*, `ate`: (`a`: T, `b`: T) => *boolean*, `array`: T[]): *void*

#### Type parameters:

| Name |
| :------ |
| `T` |

#### Parameters:

| Name | Type |
| :------ | :------ |
| `index` | *number* |
| `ate` | (`a`: T, `b`: T) => *boolean* |
| `array` | T[] |

**Returns:** *void*

Defined in: [algorithms/heapify.ts:39](https://github.com/havelessbemore/dastal/blob/5fab342/src/algorithms/heapify.ts#L39)
