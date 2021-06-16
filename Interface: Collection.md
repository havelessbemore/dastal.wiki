# Interface: Collection<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- `Iterable`<T\>

  ↳ **Collection**

  ↳↳ [Heap](../wiki/Interface:%20Heap)

  ↳↳ [List](../wiki/Interface:%20List)

  ↳↳ [Queue](../wiki/Interface:%20Queue)

  ↳↳ [SegmentTree](../wiki/Interface:%20SegmentTree)

  ↳↳ [Stack](../wiki/Interface:%20Stack)

  ↳↳ [Tree](../wiki/Interface:%20Tree)

## Properties

### size

• `Readonly` **size**: `number`

The number of elements in the collection.

#### Defined in

[src/collection/collection.ts:5](https://github.com/havelessbemore/dastal/blob/2fe24da/src/collection/collection.ts#L5)

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Iterator`<T, any, undefined\>

#### Returns

`Iterator`<T, any, undefined\>

#### Inherited from

Iterable.\_\_@iterator

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:51
