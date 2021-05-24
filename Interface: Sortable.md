# Interface: Sortable<T\>

Represents an object containing a set of elements that can be sorted.

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

* **Sortable**

  ↳ [*List*](../wiki/Interface:%20List)

## Methods

### sort

▸ **sort**(`compareFn`: [*CompareFn*](../wiki/Home#comparefn)<T\>): [*Sortable*](../wiki/Interface:%20Sortable)<T\>

Sorts the elements in place.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn` | [*CompareFn*](../wiki/Home#comparefn)<T\> | A function used to determine the order of elements.  It is expected to return: - A negative value if first argument < second argument - Zero if first argument == second argument - A positive value if first argument > second argument |

**Returns:** [*Sortable*](../wiki/Interface:%20Sortable)<T\>

The object this method was called on

Defined in: [src/index.ts:38](https://github.com/havelessbemore/dastal/blob/5cebce9/src/index.ts#L38)
