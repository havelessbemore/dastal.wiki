# Class: BinaryHeap<T\>

A binary heap is a heap implemented as a binary tree with an additional shape property
([source](https://en.wikipedia.org/wiki/Binary_heap)).

**Shape property**: Must be a complete binary tree. This means all levels of the tree
(except possibly the last one) are fully filled. If the last level of the tree is incomplete,
the nodes of that level are filled from left to right.

#### Complexity

| Property | Average | Worst |
| :------- | :------ | :---- |
| Space    | O(n)    | O(n)
| Push     | O(1)    | O(log n)
| Peek     | O(1)	| O(1)
| Pop      | O(log n)| O(log n)
| Search   | O(n)    | O(n)

## Type parameters

| Name |
| :------ |
| `T` |

## Implements

- [Heap](../wiki/Interface:%20Heap)<T\>

## Constructors

### constructor

• **new BinaryHeap**<T\>(`compareFn`, `elements?`)

Instantiate a heap.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [CompareFn](../wiki/Home#comparefn)<T\> | The function to determine the order of elements. |
| `elements?` | `Iterable`<T\> | A set of elements to initialize the list with. |

#### Defined in

[src/heap/binaryHeap.ts:32](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L32)

## Properties

### array

• `Protected` **array**: `T`[]

The array containing every element.

#### Defined in

[src/heap/binaryHeap.ts:28](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L28)

___

### compare

• `Protected` **compare**: [CompareFn](../wiki/Home#comparefn)<T\>

The function to determine the order of elements.

#### Defined in

[src/heap/binaryHeap.ts:32](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L32)

## Accessors

### size

• `get` **size**(): `number`

The number of elements in the collection.

#### Returns

`number`

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[size](../wiki/Interface:%20Heap#size)

#### Defined in

[src/heap/binaryHeap.ts:186](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L186)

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

[src/heap/binaryHeap.ts:213](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L213)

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

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[addAll](../wiki/Interface:%20Heap#addall)

#### Defined in

[src/heap/binaryHeap.ts:45](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L45)

___

### clear

▸ **clear**(): `void`

Removes all elements.

#### Returns

`void`

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[clear](../wiki/Interface:%20Heap#clear)

#### Defined in

[src/heap/binaryHeap.ts:73](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L73)

___

### comparator

▸ **comparator**(): [CompareFn](../wiki/Home#comparefn)<T\>

#### Returns

[CompareFn](../wiki/Home#comparefn)<T\>

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[comparator](../wiki/Interface:%20Heap#comparator)

#### Defined in

[src/heap/binaryHeap.ts:77](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L77)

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

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[contains](../wiki/Interface:%20Heap#contains)

#### Defined in

[src/heap/binaryHeap.ts:81](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L81)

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

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[delete](../wiki/Interface:%20Heap#delete)

#### Defined in

[src/heap/binaryHeap.ts:85](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L85)

___

### merge

▸ **merge**(`heap`): [BinaryHeap](../wiki/Class:%20BinaryHeap)<T\>

Join with a different heap and modify the existing heap to
contain elements of both. Does not modify the input.

#### Parameters

| Name | Type |
| :------ | :------ |
| `heap` | [Heap](../wiki/Interface:%20Heap)<T\> |

#### Returns

[BinaryHeap](../wiki/Class:%20BinaryHeap)<T\>

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[merge](../wiki/Interface:%20Heap#merge)

#### Defined in

[src/heap/binaryHeap.ts:105](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L105)

___

### peek

▸ **peek**(): `undefined` \| `T`

Retrieves, but does not remove, the top of the heap.

#### Returns

`undefined` \| `T`

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[peek](../wiki/Interface:%20Heap#peek)

#### Defined in

[src/heap/binaryHeap.ts:124](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L124)

___

### pop

▸ **pop**(): `undefined` \| `T`

Remove the top of the heap (AKA extract).

#### Returns

`undefined` \| `T`

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[pop](../wiki/Interface:%20Heap#pop)

#### Defined in

[src/heap/binaryHeap.ts:128](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L128)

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

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[push](../wiki/Interface:%20Heap#push)

#### Defined in

[src/heap/binaryHeap.ts:147](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L147)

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

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[pushPop](../wiki/Interface:%20Heap#pushpop)

#### Defined in

[src/heap/binaryHeap.ts:156](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L156)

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

#### Implementation of

[Heap](../wiki/Interface:%20Heap).[replace](../wiki/Interface:%20Heap#replace)

#### Defined in

[src/heap/binaryHeap.ts:169](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L169)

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

[src/heap/binaryHeap.ts:190](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L190)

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

[Heap](../wiki/Interface:%20Heap).[update](../wiki/Interface:%20Heap#update)

#### Defined in

[src/heap/binaryHeap.ts:217](https://github.com/havelessbemore/dastal/blob/d5a812e/src/heap/binaryHeap.ts#L217)
